# Design System Forge

A portable [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills) that
turns **reference material into a structured, machine-readable design system** —
one any other skill, agent, or document can consume by reference.

Hand it screenshots, a PDF brand guide, a live URL, or a pile of brand docs. It
extracts the visual DNA — color, type, shape, motion, voice, anti-patterns — and
forges a four-file bundle:

| File | Role |
|---|---|
| `manifest.json` | **Source of truth.** Machine-readable, schema-validated. |
| `tokens.css` | Derived view — the CSS custom properties code imports. |
| `README.md` | Derived view — the human brand guide. |
| `SKILL.md` | Makes the bundle itself invocable: "design X in <brand>" later. |

## The core idea

**The manifest is the source of truth; everything else is a view.** Downstream
consumers *read* `manifest.json` and *import* `tokens.css` — they never copy hex
values into their own files. Change the brand once in the manifest and every
consumer inherits it. That read-don't-store discipline is what lets a whole
second-brain or multi-skill system share one brand instead of N drifting copies.

## Install

This skill is **not** meant to live permanently in `~/.claude/skills`. Clone it,
point Claude at it, or symlink it when you need to forge a new brand:

```bash
git clone https://github.com/hackeryisus/design-system-forge.git
# then, to use it in Claude Code:
ln -s "$(pwd)/design-system-forge" ~/.claude/skills/design-system-forge
```

Or just tell Claude: *"use the skill at ./design-system-forge to turn these
screenshots into a design system."*

## Usage

> "Turn these three screenshots into a design system for Acme."
> "Extract the brand from this PDF and give me design tokens."
> "Codify the colors and fonts on https://example.com so my deck skill can reuse them."

The skill will gather references, extract the DNA (asking when sources conflict),
and write the bundle to `<brand-slug>-design-system/`.

## What's in this repo

```
design-system-forge/
├── SKILL.md                       ← skill definition + workflow
├── references/
│   ├── extraction-guide.md        ← how to read images/docs/URLs into tokens
│   └── output-contract.md         ← exact shape of the generated bundle
└── assets/
    ├── manifest.schema.json       ← JSON Schema the generated manifest validates against
    └── tokens.template.css        ← starter tokens.css with semantic var layer
```

## License

MIT — see [LICENSE](LICENSE).
