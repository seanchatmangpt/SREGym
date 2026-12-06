# code-alignment — SREGym v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/SREGym`
- Branch at generation: sota-trial-runner
- HEAD: 0eca5f5774c164c6e7f62007f2cfe6a2a2dec6b4
- Tracked files: 826
- Tracked docs markdown: 4

## Build manifests (tracked at the commit above)
- `pyproject.toml`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 15
- `.devcontainer`: 5
- `.github`: 6
- `assets`: 2
- `atif_converter`: 24
- `clients`: 72
- `docker`: 8
- `docs`: 4
- `kind`: 6
- `llm_backend`: 4
- `logger`: 2
- `mcp_server`: 33
- `scripts`: 19
- `sregym`: 493
- `tests`: 122
- `visualizer`: 11

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/SREGym
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
