# PASETO Bearer Tokens

The Manager API can issue short-lived **PASETO v4.local bearer tokens** that authenticate requests
to the TTS REST API on behalf of a client account.

The intended flow: a trusted backend (e.g. a cabinet/portal backend) connects to TTS over the
Manager API, requests a token **for a specific account**, and hands it to the end-user application.
The application then calls the TTS REST API with `Authorization: Bearer <token>` — it never needs
the account's credentials, and TTS never trusts an account id sent by the client itself.

## Token properties

| Property | Value |
|----------|-------|
| Format | PASETO `v4.local` — encrypted, authenticated, self-contained (~285 characters) |
| Lifetime | Short-lived, **hard cap 300 seconds**; the actual expiry is returned in `AccessExpiration` |
| Storage | Stateless — nothing is persisted at issuance; every request is validated cryptographically |
| Scope | One account; account policy (block status, access lists, Web API enabled) is re-checked on **every** request |
| Refresh tokens | Not supported — issue a new token instead |

## Prerequisites

- TT Server with Manager API version **4.273** or later (the `Purpose` field of `AuthTokenRequest`).
- A manager account with the **Create Authentication Tokens** right.

## Creating a token — C# (TTManApi)

Use `RequestAuthenticationToken` with `Purpose = RestBearer`. Note that for this purpose
`Username` carries the **target AccountId rendered as a string**:

```csharp
using TickTrader.BusinessObjects;
using TickTrader.BusinessObjects.Requests;
using TickTrader.Manager.Model;

var manager = new TickTraderManagerModel();
manager.Connect("tts.example.com", 1000, "manager-password");

AuthToken token = manager.RequestAuthenticationToken(new AuthTokenRequest
{
    Username   = "100001",                      // target AccountId as a string
    Purpose    = AuthTokenPurpose.RestBearer,
    Expiration = 0                              // ms; 0 = maximum allowed (300 s)
});

Console.WriteLine(token.AccessToken);       // v4.local.…
Console.WriteLine(token.AccessExpiration);  // authoritative UTC expiry
```

The requested `Expiration` (milliseconds) is **clamped** to the maximum lifetime (300 s): any
value above the maximum yields a token with the maximum lifetime. `0` means "maximum allowed",
and an omitted or `null` field is treated as `0`. Negative values are rejected. Always read the
real expiry from `AccessExpiration`.

## Creating a token — PowerShell (psTTManApi)

```powershell
Import-Module .\ManagerModelModule.psm1
Connect

$request = New-Object TickTrader.BusinessObjects.Requests.AuthTokenRequest
$request.Username   = "100001"
$request.Purpose    = [TickTrader.BusinessObjects.AuthTokenPurpose]::RestBearer
$request.Expiration = 0

$token = $mm.RequestAuthenticationToken($request)
$token.AccessToken
$token.AccessExpiration

Disconnect
```

## Creating a token — REST Manager API

`POST /api/v{1|2}/manager/account/authtoken`, authenticated with manager credentials
(HMAC or Basic):

```http
POST /api/v2/manager/account/authtoken HTTP/1.1
Content-Type: application/json

{
  "Username": "100001",
  "Purpose": "RestBearer",
  "Expiration": 0
}
```

Response `200 OK`:

```json
{
  "Username": "100001",
  "Type": "PasetoV4Local",
  "Purpose": "RestBearer",
  "AccessToken": "v4.local.xxxxxxxx…",
  "AccessExpiration": "2026-08-06T12:05:00Z"
}
```

| Status | Meaning |
|--------|---------|
| `200` | Token issued |
| `400` | Invalid request (e.g. `Username` is not a valid account id) |
| `401` | Manager authentication failed |
| `403` | Manager lacks the Create Authentication Tokens right |
| `404` | Account not found |
| `429` | Too many requests — issuance is throttled |

> `Purpose: "Login"` (the default when the field is omitted) issues the classic one-time SFX login
> token instead — the original behavior of this endpoint. This page covers only `RestBearer`.

## Using the token

Send it in the `Authorization` header of TTS REST API requests — and only there, never in a URL,
query string, request body, or cookie:

```http
GET /api/v2/account HTTP/1.1
Authorization: Bearer v4.local.xxxxxxxx…
```

The token grants the same access to the REST API as the account itself, bounded per request by the
account and group policy.

| Status | Meaning | Client action |
|--------|---------|---------------|
| `401` | Token invalid or expired | Request a new token once and retry once |
| `403` | Token valid, but denied by policy (account blocked, access list, Web API disabled, throttling) | Do **not** retry with a new token — the account is denied by policy |

## Renewal guidelines

- Renew **proactively** shortly before `AccessExpiration` rather than reacting to `401`s.
- Deduplicate concurrent renewals (single-flight): one renewal per account at a time.
- A token cannot be extended or refreshed — renewal always means issuing a new token. Renewing
  does not interrupt an active REST session of the account.
- Note: a token may be issued for a blocked account — blocking is enforced when the token is
  *used* (`403`), not when it is issued.
