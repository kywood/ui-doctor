# Sample diagnosis

Input: a settings screen screenshot + Compose source.

## Scores

| Axis | Before | After |
|---|---|---|
| Hierarchy | 4 | 8 |
| Spacing | 5 | 9 |
| Typography | 6 | 8 |
| Contrast | 5 | 9 |
| Alignment | 6 | 9 |
| Touch targets | 4 | 10 |
| States | 3 | 7 |
| Consistency | 6 | 8 |

## Defects found

| # | Defect | Where | Severity | Fix |
|---|---|---|---|---|
| 1 | Primary button text contrast 3.1:1 | Save button | major | Use `onPrimary` token instead of hard-coded gray |
| 2 | Row tap target 36dp tall | Every settings row | major | `heightIn(min = 56.dp)` + full-row clickable |
| 3 | Two competing primary actions | Save + Delete same weight | major | Delete becomes text button in error color, moved to bottom |
| 4 | Spacing values 10/14/22dp off-grid | Section gaps | minor | Snap to 8/16/24 scale |
| 5 | No empty state | Connected devices list | major | Icon + one-line explanation + Add action |

## What changed

- `SettingsScreen.kt`: tokens, target sizes, button hierarchy
- `EmptyDevices.kt`: new empty state

## Deliberately not changed

- Brand accent color: extracted from theme, kept as-is.
- Navigation structure: out of scope for a polish pass.
