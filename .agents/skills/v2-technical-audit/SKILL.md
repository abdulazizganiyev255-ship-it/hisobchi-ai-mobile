---
name: v2-technical-audit
description: Run applicable technical and accessibility checks with honest evidence.
---
# technical-audit
## Trigger
G11; read AGENTS.md and active task contract.
## Procedure
Use existing npm scripts, Expo export, Playwright and native smoke where available. Verify CI head SHA and actual step conclusions. Check contrast, accessible labels, focus and screen reader manually where possible; axe web checks are not complete native accessibility. Apply SEO only to public web pages. Report commands, exit codes, missing tests and blockers.
## Required output
Test report and performance/accessibility findings.
## Stop conditions
Missing source or execution tool: record BLOCKED. Preserve approved work and financial semantics. Do not declare PASS without evidence. Record source, tests, unresolved issues and next action in evidence manifest.
