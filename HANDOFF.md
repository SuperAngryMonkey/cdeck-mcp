# HANDOFF — cdeck-mcp

**State as of 2026-12-09.** Version **0.2.0** (2026-10-30). Python stdio MCP server that pairs with the CDeck Apple TV app by its on-screen code and pushes end-to-end encrypted "decks" through the cdeck-api relay. Public repo, MIT.

## Where it runs / distribution

- Runs locally on the user's machine as a stdio MCP (`uvx cdeck-mcp`), entry point `server:main`.
- Packaged for PyPI as `cdeck-mcp` (hatchling, single module `server.py`); MCP registry entry in `server.json` as `io.github.SuperAngryMonkey/cdeck`.
- Default relay: `https://cdeck.happymonkey.dev` (override with `CDECK_SERVER`). The relay itself lives in the CDeck repo (`api/`).

## Current state

- Tools: `cdeck_pair`, `cdeck_schema`, `cdeck_push`, `cdeck_status`, `cdeck_list`, `cdeck_unpair`.
- 0.2.0 added E2E encryption (X25519 → HKDF → AES-256-GCM), HMAC tags for check-off ids, local deck validation, a custom User-Agent (Cloudflare bot protection rejects the python-requests default).
- `pytest` tests: full flow, demo decrypt, tampered-ciphertext rejection.
- `dist/` (gitignored) holds 0.1.0 and 0.2.0 wheels/sdists. **Not published** (checked 2026-12-11): `pip index`/PyPI has no `cdeck-mcp`, and no git tags exist. Publishing waits on PyPI access (see the lethe/kairos PyPI account notes).

## Needs attention

- **README "Privacy" section is stale:** it says the service stores "the last deck JSON your Claude pushed". Since 0.2.0 the relay stores only ciphertext it has no key for, plus HMAC-tagged check-off ids.
- Version is duplicated in `pyproject.toml`, `server.json` (twice) and `server.py` `__version__` — bump all together.
- No CI.

## Where to look

- `server.py` — everything (module docstring is the best overview).
- `docs/DESIGN.md`, `docs/OPERATIONS.md`, `docs/SECURITY.md`, `docs/CHANGELOG.md`.
- CDeck repo — tvOS app and the `api/` Worker relay.
