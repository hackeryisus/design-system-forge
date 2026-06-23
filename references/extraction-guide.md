# Extraction Guide

How to turn reference material into a faithful design manifest. The goal is a
manifest a stranger could hand to a designer and get back something on-brand.

## Source priority

When sources disagree, trust in this order:

1. **Pasted tokens / CSS / a live stylesheet** — exact, machine-truth.
2. **Brand documents** — declared hex codes, font names, written voice rules.
3. **Screenshots / images** — inferred from pixels; good for *treatment* and
   *feel*, weaker for exact values.

If a doc declares `#19C3B2` and a screenshot reads `#1AC4B3`, use the declared
value and note the screenshot was close. If sources conflict materially, ask.

## Color

For every meaningful color, capture **token name · hex · role**. Roles matter
more than names — `role: "single accent — CTAs, links, icons, emphasis"` tells a
consumer how to use it.

Look for and label:

- **Backgrounds** — primary and any alternating/secondary surface. Note if the
  "light" background is *not* pure white (warm cream, off-white) — that's a
  deliberate brand choice worth flagging.
- **Strong text / ink** color (often the dark bg reused on light).
- **The accent.** Most strong brands run **one** accent and differentiate by
  treatment (solid fill vs. tint vs. outline) rather than adding colors. If you
  see one dominant non-neutral, name it the accent and write the rule: e.g.
  "button = solid accent + neutral text; emphasis = accent bold; highlight =
  accent at low alpha." Capture hover/dim/glow variants if present.
- **Text ramp per mode** — `text / muted / faint` for dark mode and for light
  mode separately. Muted = secondary copy; faint = timestamps, dividers.
- **Borders** — usually a low-alpha neutral; record the rgba.
- **Anti-pattern colors** — anything the brand explicitly forbids or that's
  stale from old drafts. Record `hex + reason`. These prevent regressions.

Sample pixels from flat regions, not gradients or anti-aliased edges. Convert
everything to hex (or rgba when alpha matters).

## Typography

Capture each role with **family · fallback · usage**:

- **Display / headings** — often a serif or distinctive face; note if emphasis
  is done via italic of the display face.
- **Body / UI** — the workhorse sans; list the weights actually in use.
- **Mono** — only if code/data/prompts appear. Many brands have none; omit it
  rather than inventing one.

Then the **scale**: hero, section, body — prefer fluid `clamp(min, vw, max)` if
the references suggest responsive sizing; otherwise fixed rem. Note tracking
(letter-spacing) and leading (line-height) where they're clearly intentional
(tight negative tracking on big display, loose uppercase tracking on labels).

Record the **emphasis convention** (e.g. "italic display for in-heading
emphasis"; "uppercase 0.12em label in accent color").

Infer families from letterforms when no doc names them, but mark inferred
families low-confidence and offer the user a chance to correct.

## Shape

- **Radius scale** — standard (cards/inputs), large (modals/images), pill
  (buttons). Record each.
- **Border** — width + color (usually 1px low-alpha neutral).
- **Button shape** — pill vs. rounded-rect; fill vs. outline; what the primary
  looks like.
- **Elevation** — does the brand use shadows, or depth-via-border + subtle
  gradient + hover lift? Record the actual approach; "no box-shadow" is a real,
  useful rule.

## Motion (optional)

Only if observable (a live site, a video, or documented). Capture signature
easing curves (`cubic-bezier(...)`), reveal patterns, and any signature
micro-interaction. Skip entirely for static brand docs — don't invent motion.

## Voice (optional)

Only when copy or a voice/tone doc is present. Capture:

- **Language / locale** and **person** (first person? speaks to "you"?).
- **Tagline / signature lines.**
- **Casing** (sentence case vs. title case; uppercase only via CSS?).
- **CTA style** (short/action-first? first person?).
- **Anti-hype / tone rules**, emoji policy, and any do/don't list.

Voice is part of a brand's DNA but is not visual — keep it clearly sectioned so
purely-visual consumers can ignore it.

## Anti-patterns

Always produce an anti-pattern list. Pull from explicit "don't" rules in docs,
from stale colors, and from obvious inversions of the brand's choices ("no pure
white background", "never a second accent", "no generic system fonts"). This is
the single most effective drift-prevention tool in the bundle.

## Confidence and gaps

- Mark inferred-from-pixels values as lower confidence than declared ones.
- If a whole category is unsupported by the references (e.g. no motion, no
  voice), **omit it** rather than guessing. The schema allows partial manifests.
- Surface gaps to the user: "I have color + type solid, but nothing on motion —
  want to add references or leave it out?"
