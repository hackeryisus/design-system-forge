---
name: design-system-forge
description: >-
  Extract a brand's visual DNA from reference material (images, screenshots,
  PDFs, web pages, brand docs) and forge it into a structured, machine-readable
  design system: a manifest.json (source of truth), a tokens.css, a human README,
  and a SKILL.md so the result is itself a reusable design skill. Use this skill
  WHENEVER the user wants to capture, codify, reverse-engineer, document, or
  generate a design system / brand guidelines / style guide / visual identity
  from references they provide — even if they don't say "design system". Trigger
  on phrases like "turn these screenshots into a design system", "extract the
  brand from this PDF", "build a style guide from these images", "codify my
  brand's colors and fonts", "make a design tokens file from this site", "I want
  Claude to design in this brand later", or when someone drops reference images
  and asks to capture the look. Designed to live in a second-brain / agent
  system so other skills and documents can consume the output by reference.
license: MIT
---

# Design System Forge

Turn reference material into a portable, machine-readable design system that
other skills, agents, and documents can consume by reference.

The core idea: **the manifest is the source of truth.** Everything else
(`tokens.css`, the README, the generated SKILL.md) is a *view* derived from
`manifest.json`. Downstream consumers read the manifest live — they never copy
values into their own files. This keeps one brand, one truth, and lets a whole
fleet of skills stay in sync when the brand changes in one place.

## When to use this

- The user hands over **reference images, screenshots, PDFs, a live URL, or
  brand docs** and wants the look captured.
- They want a design system / brand guidelines / style guide / design tokens
  that something else (a website skill, a deck skill, an email generator, an
  agent) can reuse.
- They're building a second-brain or multi-skill system and want a single
  canonical place for "the brand."

If the user only wants a one-off mockup in a known brand, they don't need this —
they need that brand's generated skill. Forge is for *creating* that skill.

## Workflow

Work through these phases. Don't skip the extraction discipline — the quality of
the manifest is the quality of everything downstream.

### 1. Gather references

Accept whatever the user provides:

- **Images / screenshots** → read them with vision. Sample actual pixel colors,
  read rendered text to infer font families, note radii/spacing/shadows.
- **PDFs / brand docs** → read for declared values (hex codes, font names,
  voice/tone rules, do/don't lists). Declared values beat inferred ones.
- **Live URL** → if you can fetch it, prefer the real CSS (custom properties,
  computed styles) over eyeballing a screenshot.
- **Existing tokens / CSS the user pastes** → treat as ground truth.

Ask for the **brand name** and, if you'll write files, the **output directory**.
If references conflict (e.g. a doc says one hex, a screenshot shows another),
surface the conflict and ask which wins — don't silently pick.

### 2. Extract the visual DNA

Read `references/extraction-guide.md` for the full method. In short, extract:

- **Color**: every meaningful color with a **token name + hex + role**
  (background, strong text, accent, muted, border…). Identify the **single
  accent** if there is one — most strong brands differentiate by *treatment*,
  not by piling on accent colors. Capture text colors per mode (dark/light) and
  any **anti-pattern colors** (stale/forbidden).
- **Typography**: display/body/mono families with fallbacks and roles, the type
  scale (hero/section/body, ideally `clamp()`), and the emphasis convention.
- **Shape**: radius scale, border treatment, button shape.
- **Motion** (if observable): easing curves, signature transitions — optional.
- **Voice** (if docs/copy are present): language, person, tagline, casing,
  CTA style, anti-hype rules. Optional; only include what the references show.
- **Anti-patterns**: what NOT to do. These are gold — they prevent drift.

Do not invent values to fill a template. **An empty section is better than a
guessed one.** Record confidence where it matters (e.g. inferred vs. declared).

### 3. Generate the output bundle

Read `references/output-contract.md` for the exact shape. Write, into the output
directory (default `<slug>-design-system/`), these four files:

| File | Role |
|---|---|
| `manifest.json` | **Source of truth.** Machine-readable. Conforms to `assets/manifest.schema.json`. Everything else derives from it. |
| `tokens.css` | CSS custom properties + semantic vars, generated from the manifest. What code actually imports. |
| `README.md` | Human-facing brand guide: palette table, type, shape, voice, anti-patterns, and a "how to consume" section. |
| `SKILL.md` | Makes the generated bundle itself an invocable skill, so "design in <brand>" works later. |

Use `assets/tokens.template.css` and `assets/manifest.schema.json` as starting
shapes. Fill only what the references support.

### 4. Wire it for interconnection

The whole point is reuse. In the generated README, include a **"How to consume
this design system"** section stating the **read-don't-store** rule: other
skills/docs reference `manifest.json` (and import `tokens.css`), they do **not**
copy hex values into their own files. When the brand changes, it changes in the
manifest once and every consumer inherits it. See `references/output-contract.md`
for the exact consumer contract to paste in.

### 5. Report

Tell the user what you extracted, flag anything low-confidence or conflicting,
and show the four file paths. Offer a quick visual sanity check (e.g. a throwaway
HTML swatch sheet) if they want to eyeball the palette — but that's optional and
not part of the core bundle.

## Principles

- **Manifest is truth; the rest are views.** Never let `tokens.css` and the
  README drift from `manifest.json`. Regenerate them from it.
- **One accent, differentiate by treatment.** When a brand has a single accent,
  say so loudly and capture the *rule*, not just the color.
- **Declared beats inferred.** A brand doc's hex wins over a screenshot's pixel.
- **Empty over invented.** Drop sections the references don't support.
- **Anti-patterns are first-class.** "Never use pure white / never a second
  accent" prevents more drift than any positive rule.
- **Portable, not personal.** This skill ships on GitHub for anyone. Hardcode no
  user-, brand-, or path-specific values in the skill itself.

## Reference files

- `references/extraction-guide.md` — how to read images/docs/URLs into tokens,
  per-category method, confidence handling, conflict resolution.
- `references/output-contract.md` — exact required shape of `manifest.json`,
  `tokens.css`, `README.md`, and the generated `SKILL.md`, plus the consumer
  contract to embed.
- `assets/manifest.schema.json` — JSON Schema the generated manifest validates
  against.
- `assets/tokens.template.css` — starter `tokens.css` with semantic var layer.
