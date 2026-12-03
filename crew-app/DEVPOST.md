https://github.com/viraj-dhanushka/Ghost-in-the-Macro/tree/main/crew-app

The app is the `crew-app/` folder of the repository. It gives Kiro Crew the `ghost` MCP server (14 tools, started with `uvx`) and eight skills: autopsy, write-rules-spec, implement-from-rules, verify-migration, record-decision, route-migration, getting-started and guardrails. With them Crew can examine an Excel workbook, write its logic as plain-English rules traced to cells, check a Python rewrite against the original workbook recalculated by headless LibreOffice, and record a human decision when the workbook contradicts itself. It runs no macros and needs no credentials.

Install: `kirocrew app install https://github.com/viraj-dhanushka/Ghost-in-the-Macro.git --ref main --subdirectory crew-app`

It is not in the Crew App Store. Tested by the owner in Kiro Crew 0.14.1 on 3 December 2026: installed from the git subfolder, enabled, and an autopsy of the haunted workbook reported F-001. Not checked in Crew: the listing of the 14 tools and eight skills, which tools the chat called, and every other tool.
