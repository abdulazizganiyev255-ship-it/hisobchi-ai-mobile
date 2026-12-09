---
name: v2-screen-engineering
description: Build isolated components and screens from approved contracts.
---
# screen-engineering
## Trigger
G07-G08; read AGENTS.md and active task contract.
## Procedure
Read component-quality-gate. Inspect existing components before reuse. Separate financial logic from presentation; keep demo/live provenance. Implement one screen slice, render, check long currency amounts, negative/zero balances, keyboard and safe area. Keep protected files unchanged; avoid unnecessary dependencies. Use typed props and semantic tokens.
## Required output
Component contracts, screen implementation, evidence.
## Stop conditions
Missing source or execution tool: record BLOCKED. Preserve approved work and financial semantics. Do not declare PASS without evidence. Record source, tests, unresolved issues and next action in evidence manifest.
