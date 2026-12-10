# SECURITY — cdeck-mcp

## Model

- **No accounts.** Pairing claims a short code shown on the TV; the relay returns a push token and the TV's X25519 public key.
- **End-to-end encryption (since 0.2.0).** Decks are sealed with AES-256-GCM using a key derived (HKDF-SHA256) from an X25519 exchange between this MCP and the TV. The relay stores ciphertext only.
- **Check-off ids** travel as HMAC-SHA256 tags under a separate derived key; the relay can't read them.
- Tampered ciphertext fails to decrypt (covered by `tests/test_server.py`).

## Secrets

| Secret | Location |
|---|---|
| Push token per TV | `$CDECK_CONFIG_DIR/decks.json`, mode 0600 |
| X25519 private key per TV | same file |

Nothing secret is in the repo or the package. The push token can only replace one TV's deck, read its status and unpair it.

## Exposure

- Outbound HTTPS to `CDECK_SERVER` only; stdio to the local MCP client. No listening ports.
- Audit log (`audit.log`) records events, not deck contents.

## What the relay can see

Device and push tokens, timestamps, ciphertext size, HMAC tags, request metadata (IP, User-Agent) as seen by its host. Not deck text.

## Known gaps

- Pairing-code security depends on the relay's code length, expiry and rate limits (implemented in the CDeck repo, not here).
- `decks.json` is plaintext on disk (0600); anyone with the user's account can push to their TV.
- No key rotation other than unpair + re-pair.

## Reporting

Open a private security advisory on the GitHub repository rather than a public issue.
