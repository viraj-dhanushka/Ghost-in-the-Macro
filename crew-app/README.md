# Ghost in the Macro: Kiro Crew app

This folder is a Kiro Crew app. It gives Crew the `ghost` MCP server (14 tools) and eight skills (`autopsy`, `getting-started`, `guardrails`, `implement-from-rules`, `record-decision`, `route-migration`, `verify-migration`, `write-rules-spec`). With them, Crew can examine an Excel workbook, write its business logic as plain-English rules traced to cells, and check a Python rewrite against the original workbook recalculated by headless LibreOffice. The tools and skills are the same ones as in the repository's Kiro Power (`plugin/`).

The app has no UI page, no backend process, no cron job and no install script. It runs no macro, runs no AWS command and needs no credential.

## Not in the Crew App Store

This app is not in the Crew App Store and has not been submitted to its registry. It is installed from this git subfolder.

## Needs

- Kiro Crew 0.13.0 or later (the version the docs name for installing from a git URL).
- [`uv`](https://docs.astral.sh/uv/). The server starts with `uvx`, which downloads Ghost from GitHub on first use. The manifest declares `uv` as a required command.
- LibreOffice Calc (`soffice`). Verification uses it as the referee. Set `GHOST_SOFFICE` if `soffice` is not on the path. LibreOffice is not declared in the manifest, so Crew does not check for it.

## Install and enable

```
kirocrew app install https://github.com/viraj-dhanushka/Ghost-in-the-Macro.git --ref main --subdirectory crew-app
```

The app starts disabled. Enable it in the Crew dashboard (Apps, Library, the app's tile, Enable), or with the Gateway API:

```
curl -X POST http://localhost:5476/api/apps/ghost-in-the-macro/enable
```

Check that Crew read the manifest:

```
curl http://localhost:5476/api/apps/ghost-in-the-macro/manifest | python3 -m json.tool
```

## Try it

Ask Crew in chat: "Run an autopsy of `graveyard/haunted.xlsx` from the Ghost-in-the-Macro repository (give the full path to your clone) and list the findings." The expected result is Finding F-001: free delivery uses `>50` while the discount uses `>=50`.

## What was checked

| Check | Result |
|---|---|
| Manifest required fields, paths inside this folder, skill copies identical to `plugin/skills/`, MCP command identical to `plugin/mcp.json`, no `package.json`, `pyproject.toml` or `setup.py` | Run by `tests/test_crew_app.py` in the repository; passes |
| `kirocrew doctor` | not checked |
| Manifest endpoint of the Crew Gateway | not checked |
| Install from the git subfolder, enable, 14 tools and 8 skills listed in Crew | not checked in Crew |
| Autopsy of `graveyard/haunted.xlsx` through Crew reporting F-001 | not checked in Crew |
| Whether the manifest needs `permissions` entries for an MCP server | not checked in Crew |

The skills in `skills/` are copies of `plugin/skills/`. A test fails if they differ.
