# Ghost in the Macro: Kiro Crew app

This folder is a Kiro Crew app. It gives Crew the `ghost` MCP server (14 tools) and eight skills (`autopsy`, `getting-started`, `guardrails`, `implement-from-rules`, `record-decision`, `route-migration`, `verify-migration`, `write-rules-spec`). With them, Crew can examine an Excel workbook, write its business logic as plain-English rules traced to cells, and check a Python rewrite against the original workbook recalculated by headless LibreOffice. The tools and skills are the same ones as in the repository's Kiro Power (`plugin/`).

The app has no UI page, no backend process, no cron job and no install script. It runs no macro, runs no AWS command and needs no credential.

## Not in the Crew App Store

This app is not in the Crew App Store and has not been submitted to its registry. It is installed from this git subfolder. Crew labels such an install with origin "local" and keeps the source in its own git checkout.

## Needs

- Kiro Crew 0.13.0 or later (the version the docs name for installing from a git URL). The checks below were run on 0.14.1.
- [`uv`](https://docs.astral.sh/uv/). The server starts with `uvx`, which downloads Ghost from GitHub on first use. The manifest declares `uv` as a required command.
- LibreOffice Calc (`soffice`). Verification uses it as the referee. Set `GHOST_SOFFICE` if `soffice` is not on the path. LibreOffice is not declared in the manifest, so Crew does not check for it.

If `kirocrew doctor` reports the KAS engine (Crew's chat engine) as missing, run `kirocrew kas install`.

## Install and enable

```
kirocrew app install https://github.com/viraj-dhanushka/Ghost-in-the-Macro.git --ref main --subdirectory crew-app
```

The app starts disabled. Crew refuses to enable a third-party app from the command line until you trust it. The first time, enable it in the Crew dashboard: Apps, Library, Ghost in the Macro, Enable, and trust it when Crew asks. What that trust covers, this app only or all third-party apps: not checked. After that first trust, `kirocrew app enable ghost-in-the-macro` is expected to work (not checked).

To show the manifest Crew read, and whether the app is enabled:

```
kirocrew app info ghost-in-the-macro
```

## Try it

First clone the repository: `git clone https://github.com/viraj-dhanushka/Ghost-in-the-Macro.git`. Then, in a new Crew chat, ask: "Run an autopsy of `<full path to your clone>/graveyard/haunted.xlsx` and list the findings." Use the full path to `graveyard/haunted.xlsx` in that clone. The expected result is Finding F-001: free delivery uses `>50` while the discount uses `>=50`.

## What was checked

Checks marked "Owner" were run by the repository owner on 3 December 2026 in Kiro Crew 0.14.1.

| Check | Result |
|---|---|
| Manifest required fields, paths inside this folder, skill copies identical to `plugin/skills/`, MCP command identical to `plugin/mcp.json`, no `package.json`, `pyproject.toml` or `setup.py` | Run by `tests/test_crew_app.py` in the repository; passes |
| `kirocrew doctor` | Owner: its only failure was the missing KAS engine. `kirocrew kas install` then installed KAS 0.66.117. Doctor has not been run again since: not checked |
| Install from the git subfolder | Installed at commit bfd4cc0. Crew shows origin "local", with the source in its own git checkout |
| Enable | The command-line enable was refused until the app was trusted in the dashboard. Enabled in the dashboard; `kirocrew app info ghost-in-the-macro` then showed `"enabled": true` |
| Permissions | The app asked for none. The autopsy below ran with no permissions entries. The other tools: not checked in Crew |
| Autopsy of `graveyard/haunted.xlsx` in a Crew chat (model auto, 38 s, 0.32 credits) | Owner: one finding, F-001, an operator conflict on `Calculator!B2` with the constant 50 (`Calculator!B7` uses `>= 50`, `Calculator!B9` uses `> 50`). Workbook facts reported: sheets Calculator and Tests, 6 formulas, inputs B2, B3 and B4, output B11, no VBA, external links, volatile functions or unsupported constructs, nothing not converted. Crew listed as not checked: no Excel-saved values in the file, and `boundary_cases` was not run. The Owner reports this matches Ghost's own `analyze_workbook` output for the same file |
| Crew lists the 14 `ghost` tools and the 8 skills | not checked in Crew |
| Which tools the chat's two steps called | not checked in Crew |
| Manifest endpoint of the Crew Gateway | not checked (it needs a gateway token) |
| Every tool other than the autopsy | not checked in Crew |

The skills in `skills/` are copies of `plugin/skills/`. A test fails if they differ.
