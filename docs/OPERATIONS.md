# OPERATIONS — cdeck-mcp

## Use

```json
{ "mcpServers": { "cdeck": { "command": "uvx", "args": ["cdeck-mcp"] } } }
```

| Env var | Default | Purpose |
|---|---|---|
| `CDECK_SERVER` | `https://cdeck.happymonkey.dev` | relay base URL |
| `CDECK_CONFIG_DIR` | `~/.config/cdeck` | `decks.json` (tokens + keys) and `audit.log` |

## Develop

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -e . pytest
pytest -q
python server.py          # runs the stdio server
```

## Release

1. Bump the version in `pyproject.toml`, `server.py` (`__version__`) and both places in `server.json`.
2. `python -m build` (outputs to `dist/`, gitignored).
3. Upload to PyPI (`twine upload dist/cdeck_mcp-<ver>*`).
4. Publish `server.json` to the MCP registry. Keep `description` under the registry's 100-character limit.
5. Tag/push to GitHub.

## Health checks

- `cdeck_list()` shows paired TVs locally.
- `cdeck_status()` round-trips to the relay with the push token.
- `~/.config/cdeck/audit.log` records each pair/push/unpair.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| 403 / blocked from relay | Missing custom User-Agent (fixed in 0.2.0) or relay bot protection |
| 422 on push | Deck exceeds limits; the message names the field |
| Pair fails | Code expired or already claimed; get a new code from the TV's gear menu |
| TV shows nothing / can't decrypt | TV was re-paired or `decks.json` replaced; pair again |
| "no TV paired" | `decks.json` missing (new machine or different `CDECK_CONFIG_DIR`) |

## Backup

`~/.config/cdeck/decks.json` is the only state. Without it you must re-pair; there is nothing to restore from the relay.
