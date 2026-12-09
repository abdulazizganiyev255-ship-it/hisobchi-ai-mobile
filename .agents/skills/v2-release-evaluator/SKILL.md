---
name: v2-release-evaluator
description: Enforce evidence-based acceptance and regression protection.
---
# release-evaluator
## Trigger
G12; read AGENTS.md and active task contract.
## Procedure
Check every mandatory gate and scope diff; use component-quality-gate and finance-ux-audit. Overall S+ target 95/100 is internal and requires independent evidence; any P0/P1 blocks release. Unknown is NOT_TESTED; never auto-approve from score or CI alone. No merge or deployment without explicit authorization.
## Required output
Acceptance report, rollback and unresolved blockers.
## Stop conditions
Missing source or execution tool: record BLOCKED. Preserve approved work and financial semantics. Do not declare PASS without evidence. Record source, tests, unresolved issues and next action in evidence manifest.
