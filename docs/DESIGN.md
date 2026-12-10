# DESIGN — cdeck-mcp

## Goal

Let a user's own Claude keep an Apple TV dashboard current, with no accounts: the 6-character code on the TV is the account, and the relay never sees deck contents.

## Components

```
Claude --stdio MCP--> cdeck-mcp (server.py, FastMCP)
                         | ~/.config/cdeck/decks.json (0600): per-TV push token, X25519 private key, TV public key
                         | ~/.config/cdeck/audit.log
                         | HTTPS (User-Agent cdeck-mcp)
                         v
                  cdeck-api relay (Cloudflare Worker + KV, CDeck repo)  <--polls-- CDeck tvOS app
```

## Relay API used

| Tool | Request |
|---|---|
| `cdeck_pair(code, name)` | `POST /v1/pair/claim` → push token + TV public key; generates local keypair |
| `cdeck_schema()` | `GET /v1/schema` (falls back to built-in guidance) |
| `cdeck_push(deck, name)` | validate locally → seal → `PUT /v1/deck` (Bearer push token) |
| `cdeck_status(name)` | `GET /v1/status` → last update + checked-off tags, mapped back to plain ids locally |
| `cdeck_list()` | local only |
| `cdeck_unpair(name)` | `POST /v1/unpair`, then delete locally |

## Encryption (0.2.0)

- X25519 shared secret between the MCP's per-TV private key and the TV's public key.
- HKDF-SHA256 derives two keys: `cdeck-v1-aes` (AES-256-GCM for the deck) and `cdeck-v1-hmac` (check-off id tags).
- Item ids are replaced by HMAC tags before upload, so even check-offs are opaque to the relay.

## Deck format (v1)

Sections of type `stats`, `list` (flat items or groups), `calendar`, `text`. Items with an `id` get a checkbox on the TV. Limits (validated locally and enforced by the server with 422): 8 sections, 60 rows total, 6 stats, strings ≤ 300 chars, text ≤ 2000 chars. Full format and composition guidance is returned by `cdeck_schema()` and shown in `README.md`.

## Decisions

- **Pairing code as identity** — no login, no account database.
- **Push token scope is minimal**: it can only replace one TV's deck and read its status.
- **Local state only in one 0600 file**; losing it means re-pairing (nothing on the relay is recoverable without it).
- **Single-file package** (`only-include = ["server.py"]`) for a trivial `uvx` install.
- **Self-hostable**: `CDECK_SERVER` points at any deployment of the relay.

## Not included

The relay and the TV app (both in the CDeck repo); scheduling refreshes (left to the user's Claude scheduled tasks).
