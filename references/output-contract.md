# Output Contract

The exact shape of the generated bundle. Write all four files into the output
directory (default `<slug>-design-system/`, where `slug` is the kebab-cased
brand name).

```
<slug>-design-system/
├── manifest.json   ← source of truth (machine-readable)
├── tokens.css      ← derived view: what code imports
├── README.md       ← derived view: human brand guide
└── SKILL.md        ← makes this bundle an invocable skill
```

## 1. manifest.json — source of truth

Conforms to `assets/manifest.schema.json`. Include only the sections the
references support; omit unsupported ones (they're optional in the schema).
Annotate inferred values with `"confidence": "low"` where it matters.

```json
{
  "schemaVersion": "1.0",
  "brand": {
    "name": "Acme",
    "slug": "acme",
    "tagline": "Optional one-line tagline.",
    "sources": ["screenshots/home.png", "brand-guidelines.pdf"]
  },
  "generated": "2026-06-23",
  "color": {
    "palette": [
      { "token": "navy",  "hex": "#001627", "role": "bg-dark / strong text / button text" },
      { "token": "cream", "hex": "#f0ede8", "role": "bg-light (not pure white)" }
    ],
    "accent": {
      "token": "teal", "hex": "#19C3B2",
      "rule": "single accent — CTAs, links, icons, emphasis. Differentiate by treatment, not by adding colors.",
      "variants": { "hover": "#22ddd0", "dim": "rgba(25,195,178,0.15)", "glow": "rgba(25,195,178,0.35)" }
    },
    "text": {
      "dark":  { "text": "#e8edf2", "muted": "#7a8fa6", "faint": "#3d5368" },
      "light": { "text": "#001627", "muted": "#4a6278", "faint": "#8ca0b0" }
    },
    "border": { "light": "rgba(0,22,39,0.10)", "dark": "rgba(255,255,255,0.08)" },
    "antiPatterns": [ { "hex": "#FF6B35", "reason": "stale draft color — never use" } ]
  },
  "type": {
    "display": { "family": "Fraunces", "fallback": "Georgia, serif", "role": "headings, pull quotes", "emphasis": "italic" },
    "body":    { "family": "Inter", "fallback": "system-ui, sans-serif", "role": "body, UI", "weights": [300,400,500,600] },
    "mono":    { "family": "JetBrains Mono", "fallback": "monospace", "role": "code, prompts" },
    "scale": { "hero": "clamp(3rem, 7.5vw, 7rem)", "section": "clamp(2rem, 5vw, 3.5rem)", "body": "1rem/1.6" },
    "label": "uppercase, 0.12em letter-spacing, accent color"
  },
  "shape": {
    "radius": "12px", "radiusLg": "20px", "radiusPill": "100px",
    "border": "1px solid var(--border)",
    "button": "pill, solid accent fill, neutral text",
    "elevation": "no box-shadow; depth via border + subtle gradient + hover lift"
  },
  "motion": {
    "easeOut": "cubic-bezier(0.16, 1, 0.3, 1)",
    "spring":  "cubic-bezier(0.34, 1.56, 0.64, 1)",
    "notes": ["reveal-up: opacity 0 + translateY(40px) → visible, 0.7s"]
  },
  "voice": {
    "language": "es-MX", "person": "first person, addresses 'tú'",
    "tagline": "Where tech becomes freedom.",
    "casing": "sentence case; uppercase only via CSS",
    "ctaStyle": "short, action-first, first person",
    "rules": ["anti-hype", "no emoji in main UI copy", "numbers as proof"]
  },
  "antiPatterns": [
    "Pure white background — use the cream surface.",
    "A second accent color — one accent only.",
    "Generic system display fonts — use the named families."
  ]
}
```

## 2. tokens.css — derived view

Generated **from** the manifest. Two layers: raw token vars, then a semantic
layer apps actually consume. Start from `assets/tokens.template.css`. Keep names
stable across brands so consumers can swap brands by swapping the file. Example:

```css
:root {
  /* raw tokens (from manifest.color/type/shape) */
  --navy:#001627; --cream:#f0ede8; --teal:#19C3B2; --teal-hover:#22ddd0;
  --font-display:"Fraunces",Georgia,serif;
  --font-body:"Inter",system-ui,sans-serif;
  --radius:12px; --radius-lg:20px; --radius-pill:100px;
}
/* semantic layer — dark default */
:root {
  --bg:var(--navy); --text:#e8edf2; --muted:#7a8fa6;
  --accent:var(--teal); --accent-hover:var(--teal-hover);
  --border:rgba(255,255,255,0.08);
}
:root[data-theme="light"] {
  --bg:var(--cream); --text:var(--navy); --muted:#4a6278;
  --border:rgba(0,22,39,0.10);
}
```

## 3. README.md — derived view

Human-facing brand guide. Sections (drop any the manifest lacks):

1. **Title + tagline + source list.**
2. **Color** — palette table (token / hex / role), the accent rule, text ramp,
   anti-pattern colors.
3. **Typography** — families + roles, scale, emphasis/label conventions.
4. **Shape** — radius scale, border, button, elevation rule.
5. **Motion** — easing + signature interactions (if present).
6. **Voice** — language, person, tagline, casing, CTA, rules (if present).
7. **Anti-patterns** — the don't list.
8. **How to consume this design system** — paste the consumer contract below.

## 4. SKILL.md — make the bundle reusable

So the brand can be invoked later ("design X in the Acme brand"). Frontmatter:

```yaml
---
name: <slug>-design
description: >-
  Generate on-brand interfaces, mocks, and assets in the <Brand> design system.
  Use whenever building or styling anything for <Brand> — web, decks, emails,
  carousels, prototypes. Colors, type, shape, and voice are defined in
  manifest.json (source of truth); import tokens.css for code.
user-invocable: true
---
```

Body: point to `manifest.json` as truth and `tokens.css` for import, summarize
the accent rule + anti-patterns, and instruct: read the manifest live, don't
hardcode values.

## The consumer contract (embed verbatim in the generated README)

> ## How to consume this design system
>
> **`manifest.json` is the single source of truth. Read it; don't copy from it.**
>
> - **Code** imports `tokens.css` and uses the semantic vars (`--bg`, `--text`,
>   `--accent`, `--border`). Never paste raw hex values into components.
> - **Skills / agents / docs** reference `manifest.json` at run time to answer
>   "what's the accent?", "which fonts?", "what's forbidden?". They must not
>   cache values into their own files — when the brand changes, it changes here
>   once and every consumer inherits it (read-don't-store).
> - **Changing the brand**: edit `manifest.json`, then regenerate `tokens.css`
>   and this README from it. Don't hand-edit the derived files.
> - **Path**: consumers should resolve this manifest by its known location, not
>   by duplicating its contents.

This read-don't-store rule is what makes the bundle behave like one shared brand
across a whole second-brain / multi-skill system instead of N drifting copies.
