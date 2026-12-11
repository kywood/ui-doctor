# ui-doctor 🩺

**Your UI has bugs too. This Claude Code skill finds and fixes them.**

Give Claude Code a screenshot or your UI code. `ui-doctor` scores the
screen on hierarchy, spacing, typography, contrast, alignment, touch
targets, states, and consistency — then fixes the worst defects in
code and shows you the before/after.

Not design opinions. Diagnosis, ranked by impact, with the patch applied.

![ui-doctor before/after demo](docs/demo.svg)

## Install

As a Claude Code plugin:

```
/plugin marketplace add kywood/ui-doctor
/plugin install ui-doctor@ui-doctor
```

Or copy the skill manually into your project (or your user skills directory):

```bash
# project-level
mkdir -p .claude/skills
cp -r skills/ui-doctor .claude/skills/

# or user-level, available everywhere
mkdir -p ~/.claude/skills
cp -r skills/ui-doctor ~/.claude/skills/
```

## Use

In Claude Code, just ask:

```
이 화면 디자인 진단하고 고쳐줘  (attach a screenshot)
Review this screen's design and fix the problems
이 컴포넌트 여백이랑 타이포 좀 다듬어줘
```

You get back:

1. A diagnosis table — defect, location, severity, fix
2. The code changes, minimal and in your platform's idiom
   (Material 3, HIG, or your existing design system)
3. Before/after scores per axis
4. What was deliberately left alone, and why

## What it checks

| Axis | Examples |
|---|---|
| Hierarchy | One primary action? 3-second comprehension? |
| Spacing | One 4/8pt scale, real grouping, consistent edges |
| Typography | <= 3 sizes, line height, truncation |
| Contrast | WCAG 4.5:1 body text, state not by color alone |
| Alignment | Shared axes, optical centering |
| Touch targets | >= 48dp Android / 44pt iOS |
| States | Empty / loading / error / disabled designed |
| Consistency | One radius, shadow, and icon family |

Full checklist: [`skills/ui-doctor/references/checklist.md`](skills/ui-doctor/references/checklist.md)

## Philosophy

- **Polish, don't redesign.** Same screen, executed well — unless you ask.
- **Accessibility is not polish.** Contrast and target-size defects
  are major by default.
- **Depth over breadth.** One fixed screen beats ten opinions.

## Roadmap

- [ ] Before/after screenshot diffing built in
- [ ] Design-token extraction from existing themes
- [ ] Figma frame input
- [ ] Whole-app audit mode with a prioritized fix list

## License

MIT
