---
name: v2-visual-audit
description: Compare real renders against approved visual targets and correct root causes.
---
# visual-audit
## Trigger
G10; read AGENTS.md and active task contract.
## Procedure
Use Playwright web screenshots and native emulator/device captures separately. Stabilize fixture, fonts, locale, time and viewport. Inspect 320/360/393/430 widths, text scale and clipping. Rank P0 broken, P1 major, P2 polish; fix smallest sufficient change and rerender. Never call stock image a screenshot or web export a native device pass.
## Required output
Before/after screenshot manifest and issue matrix.
## Stop conditions
Missing source or execution tool: record BLOCKED. Preserve approved work and financial semantics. Do not declare PASS without evidence. Record source, tests, unresolved issues and next action in evidence manifest.
