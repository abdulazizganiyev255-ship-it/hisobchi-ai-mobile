# Hisobchi AI — Design Engineering Governance v1
Status: proposed, not yet merged or enforced by CI.
Baseline inspected: main @ 7d4e846e8c3045bd7e5e61dd523f5f006ff5417d.
Do not assume main is the most complete implementation; compare existing design/feature branches and select a verified integration baseline before branching new concepts.

## Branch ownership
- main: stable releases; no direct changes from design agents.
- develop or integration/design-v2: approved integration baseline, selected after audit; do not create from stale main blindly.
- design/v2-concept-a, design/v2-concept-b: independent experiments from the same pinned integration commit.
- feat/v2-dashboard, feat/v2-transactions, feat/v2-analytics, feat/v2-ai, feat/v2-profile: scoped implementation after concept selection.
- fix/<scope>, chore/<scope>: narrow fixes and tooling.
- Existing branches are retained. No force-push, deletion, merge or deployment without explicit authorization.
- One owner/worktree per active task. No simultaneous edits of shared files without coordination.
- Shared tokens, navigation, data contracts and dependencies have a designated integration owner.

## Task contract (required before edits)
Record task ID, base branch and SHA, target branch, goal, allowed files, protected files, dependencies, acceptance criteria, test commands, evidence location and rollback plan. If scope expands, amend contract before editing.
Do not change backend contracts, financial calculation logic, authentication or unrelated screens as part of visual work.

## Execution sequence
1. Fetch refs and inspect status, current branch and baseline commit. Never run git changes outside repository.
2. Compare existing branches; select baseline with evidence.
3. Create isolated branch/worktree from pinned SHA. Check clean working tree.
4. G00 audit -> G01 research -> G02 reference decomposition -> G03 art direction -> G04 UX -> G05 tokens -> G06 assets -> G07 components -> G08 screens -> G09 interaction -> G10 screenshot audit -> G11 technical tests -> G12 acceptance.
5. Commit small coherent changes with task ID; inspect staged diff and secrets before remote publication.
6. Push only task branch; record remote SHA, screenshots and test outcomes. No fabricated test success.
7. Open review PR to intended parent; compare scope, verify build, typecheck, applicable regression tests, accessibility and real render.
8. Merge only after authorization and passing mandatory gates. Re-test integration. Retain rollback commit/PR.
9. New experiments start from same pinned baseline, not from competing concept branches.

## Shared-file conflict policy
App.tsx, package.json, lockfile, src/theme and src/data require explicit ownership when shared. Exact file allowlist is task-specific; inspect actual tree first. Resolve conflicts by preserving both intended behaviors, not wholesale ours/theirs. If behavior unclear, stop integration and document conflict. Never overwrite approved work to improve a score.

## Evidence and status
Each task records base SHA, head SHA, paths changed, actual commands/results, screenshot before/after, unresolved issues and acceptance decision. Status: NOT_STARTED, IN_PROGRESS, VERIFYING, FAILED, BLOCKED, PASSED, SKIPPED (with reason). Gates are not passed merely because documentation exists.
No real build or regression test has been executed for this governance document. Branch protection/CI enforcement not yet configured.
