# Changelog — cdeck-mcp

Format loosely follows Keep a Changelog 1.1. Reconstructed from git history on 2026-12-09.

## [Unreleased]
- **Docs:** CLAUDE.md entry point; HANDOFF, DESIGN, OPERATIONS, SECURITY and CHANGELOG added.

## [0.2.0] — 2026-10-30
- **Added:** end-to-end encryption (X25519 / HKDF / AES-GCM); HMAC tags for check-off ids; local deck validation.
- **Changed:** default server is the public hosted relay.
- **Fixed:** send a `cdeck-mcp` User-Agent (Cloudflare bot protection rejected the python-requests default).
- **Fixed:** `server.json` description under the registry's 100-character limit.

## [0.1.0] — 2026-10-29
- **Added:** `cdeck_pair`, `cdeck_schema`, `cdeck_push`, `cdeck_status`, `cdeck_list`, `cdeck_unpair`.
- **Changed:** friendlier pair/push errors, limits included in guidance; pytest suite.
