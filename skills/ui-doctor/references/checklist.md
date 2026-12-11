# UI Diagnosis Checklist

Use this when scoring a screen. Each item is a yes/no check;
a "no" becomes a defect row with a severity.

## Hierarchy
- [ ] One clear primary action, visually dominant
- [ ] Title > section > body sizes form a readable ladder
- [ ] The most important information is above the fold / first in scan order
- [ ] Secondary actions are visually quieter than the primary

## Spacing & Layout
- [ ] All spacing values come from one scale (4/8/12/16/24/32)
- [ ] Screen edge padding is consistent on all sides
- [ ] Related items are closer to each other than to other groups
- [ ] No element touches the screen edge without intent (full-bleed)
- [ ] Lists have consistent row height and divider treatment

## Typography
- [ ] <= 3 font sizes carry the hierarchy; weights do the rest
- [ ] Body text >= 14sp/pt, line height >= 1.4
- [ ] No text truncated mid-word; ellipsis only where designed
- [ ] Numbers that align in columns use tabular figures

## Color & Contrast
- [ ] Body text contrast >= 4.5:1, large text / icons >= 3:1
- [ ] State (error/success/selected) is not conveyed by color alone
- [ ] Accent color used sparingly — it still means "look here"
- [ ] Dark mode checked if the app supports it

## Alignment
- [ ] Left edges of stacked elements share one axis
- [ ] Icons optically centered, not just mathematically
- [ ] Baselines align across columns

## Touch & Interaction
- [ ] Targets >= 48dp (Android) / 44pt (iOS)
- [ ] >= 8dp gap between adjacent targets
- [ ] Pressed/ripple/disabled feedback exists
- [ ] Destructive actions are separated and confirmed

## States
- [ ] Empty state explains what to do next
- [ ] Loading state does not shift layout when content arrives
- [ ] Error state says what happened and how to recover
- [ ] Long text / large font scale (1.3x) does not break layout

## Consistency
- [ ] One corner-radius family, one shadow family, one icon set
- [ ] Same component looks identical on every screen
- [ ] Terminology consistent (no Save/Done/OK for the same action)
