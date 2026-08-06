# TTManagerAPI Wiki

**TTManagerAPI** is the Manager API for TickTrader Server (TTS) — a programmatic interface for
administrative and dealing operations: managing accounts, orders, positions, symbols, groups,
history queries, and server configuration.

This repository provides ready-to-use Manager API clients for three environments:

| Client | Folder | Description |
|--------|--------|-------------|
| **C# / .NET** | [`TTManApi/`](https://github.com/SoftFx/TTManagerAPI/tree/master/TTManApi) | `TickTraderManagerModel` — the full-featured .NET client with samples |
| **PowerShell** | [`psTTManApi/`](https://github.com/SoftFx/TTManagerAPI/tree/master/psTTManApi) | `ManagerModelModule.psm1` module + example scripts |
| **R** | [`rTTManApi/`](https://github.com/SoftFx/TTManagerAPI/tree/master/rTTManApi) | R package for analytics and reporting scenarios |

In addition to these clients, a subset of Manager API operations is exposed over HTTP as the
**REST Manager API** (`/api/v{1|2}/manager/...` endpoints of the TTS Web API).

## Getting started

1. Obtain a **manager account** on your TickTrader Server (address, login, password).
2. Pick a client from the table above, or use the REST Manager API directly.
3. For the C# client: clone the repository and open `TTManApi/TTManApi.sln`.
4. For PowerShell: edit `psTTManApi/config.xml` (address, login, password), then run one of the
   example scripts or `Import-Module .\ManagerModelModule.psm1` in your own script.

The manager's permissions on the server define which operations are available — each API call is
authorized against the rights of the manager account used for the connection.

## Documentation

| Page | Covers |
|------|--------|
| [[PASETO Bearer Tokens]] | Issuing short-lived PASETO bearer tokens for the TTS REST API via Manager API |

> The wiki is a work in progress — pages are added as functionality gets documented.
