# Implementation Plan: kiro-crew-app

## Overview

Build `crew-app/` and its repository tests. Everything that needs Crew is left as "not checked in Crew".

## Standing rules

- Baseline: 2154 passed, 4 skipped at commit 07b40a8, from the agent's own run in this session (not recorded elsewhere).
- No change in `ghost/`, `web/`, `mcp_server/`, `plugin/`, the Dockerfile or existing tests unless a test fails because of the new folder.
- No push, no co-author line, no AWS command.

## Tasks

- [x] 1. Write `crew-app/app.json` (Requirements 1.1 to 1.10)
- [x] 2. Copy `plugin/skills/` into `crew-app/skills/` as real files (Requirements 1.6, 2.6)
- [x] 3. Write `tests/test_crew_app.py` with Properties 1 to 8 (Requirements 2, 4, 6, 7)
  - [ ]* 3.1 Property tests for paths and manifest fields
- [x] 4. Write `crew-app/README.md` (Requirement 4)
- [x] 5. Write `crew-app/DEVPOST.md` (Requirement 6)
- [x] 6. Add the "Kiro Crew app" section to `README.md` (Requirements 5.1 to 5.3)
- [x] 7. Add the usage-log entry in `docs/KIRO_USAGE.md` (Requirements 5.4, 5.5)
- [x] 8. Regenerate the ledger outputs with `scripts/kiro_ledger.py` and run `--check`
- [x] 9. Run the new tests, the full suite and `scripts/preflight_demo.sh --submit`
- [x] 10. Commit locally, no push
- [x] 11. Owner checks in Crew, done on 3 December 2026 in Kiro Crew 0.14.1: doctor run and reported (its only failure was the missing KAS engine), install, dashboard enable, and the F-001 autopsy
- [x] 12. After the Owner's report: write-up lines (Requirement 5.6) and Submission_Text (Requirement 6.6) updated
- [ ] 13. Owner checks in Crew still open (not checked in Crew): Crew listing the 14 tools and 8 skills, which tools the chat called, the manifest endpoint, every tool other than the autopsy, and doctor after the KAS install
