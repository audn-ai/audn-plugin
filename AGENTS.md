# audn-plugin

## What this is
- The plugins our team installs in Claude Code, Cursor and Codex. Each one bundles a tool server or logging hooks.
- The packages are generated and managed by [Speakeasy](https://getgram.ai). Change them there where you can: an edit made here may be overwritten by the next export.
- Live branch: `main`. People install straight from this repo, so a push to `main` can reach everyone's tools.

## Where things are
- `default/` (Claude Code), `default-codex/`, `cursor-plugins/default-cursor/`: our tool server at mcp.audn.ai.
- `audn-observability/`, `audn-observability-codex/`, `cursor-plugins/audn-observability-cursor/`: hooks that report what the coding tool does.

## Commands
None. No build and no tests. Check that edited files are valid: `jq . FILE.json`, `bash -n hooks/bootstrap.sh`.

## Traps
- The hooks run on every teammate's laptop. Read `hooks/bootstrap.sh` before you change or approve anything in it.
- The same change is usually needed three times: Claude Code, Codex and Cursor.

## More detail
- `README.md`: how to install in each tool.
