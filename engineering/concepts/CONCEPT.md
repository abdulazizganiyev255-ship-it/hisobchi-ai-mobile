# Precision Finance
Status: candidate; not approved production target. Base 2301b8ec39ad54de7086aae6fe640a980dad97b0.
## Art direction
Structured balance panel, inline income/expense columns, safe-spend explanation, primary expense and secondary income actions, proportional category distribution and recent records.
## Type
System sans, tabular figures and strong hierarchy; no unverified custom font.
## Chart
Stacked horizontal category distribution; widths = expense / total * available width; text labels and exact amounts, no distortion from fixed gaps.
## UX contract
Preserve four tabs and all existing handlers. Both expense and income actions required. Demo label and net-not-bank-balance disclosure visible. Safe-to-Spend unavailable, explanation works. No fake AI or persistence. Recent entries navigate to editor. Keep source semantics and backend untouched. All concepts use identical fixture; compare first glance, action visibility, readability and chart accuracy.
## Geometry targets
393dp baseline, 18–20dp horizontal padding, 4/8/12/16/24/32 spacing, 44dp touch minimum internal target, 320/360/393/430 widths and 1.3x/2x font scale. Allow wrapping; no silent truncation. Actual render and device verification pending. Reference pixel audit still pending; this is original composition not clone.
## Acceptance
Check fixture arithmetic and chart proportions, contrast, long/negative/zero values, empty state, keyboard and safe areas. No production implementation before visual target approval. Do not change src in this task.
