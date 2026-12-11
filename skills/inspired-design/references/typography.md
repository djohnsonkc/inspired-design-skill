# Typography

How to choose and set type so it carries hierarchy, voice and content. Use it to diagnose and find alternatives, not as faces or scales to copy. Under Strict or Controlled extension, `system-fidelity.md` decides what may be applied.

Familiar, quiet type is right when it serves people. Choose by effect, never for novelty. Type choices follow the concept and the plan's dimensions; reusing the same few families across unrelated projects is a habit to question.

## Font sourcing (requirement)

Never depend on fonts that exist only on the machine doing the build; everyone else sees a fallback nobody designed.

- When identity depends on a specific face, load an openly licensed font, or one the project already licenses, with the product (Web: self-hosted or embedded). Give it a fallback stack metric-matched across major platforms (Web: metric overrides on the fallback face) and a stated performance budget: files, weights, total size, and what shows while loading.
- When a display face carries identity, choose fallbacks that keep its key quality, whether weight, width or style, and check them in a render.
- Otherwise, use a cross-platform stack and check that the identity survives on each platform's fallback.
- Verify by rendering with the loaded font and preferred faces unavailable. A platform fallback you could not render is Not verified.

## Hierarchy and scale
- **Purpose:** show importance and grouping through size, weight, case, color and space.
- **Helps:** every surface.
- **Hurts:** many close sizes that blur levels; display sizes crowding out content in tools.
- **Alternatives:** a few widely spaced sizes for expressive surfaces; a compact scale separated by weight and color for dense tools.
- **Execution:** make adjacent steps distinct; use weight and space before adding sizes; shrink display sizes most at narrow widths.
- **Verify:** list the levels visible in the render; they should match the plan, none ambiguous.

## Personality
- **Purpose:** let letterforms carry the brief's voice.
- **Helps:** when type is a main avenue for the brief's character.
- **Hurts:** a face chosen from habit or fashion; a personality fighting the content.
- **Alternatives:** neutral faces that let content speak; characterful faces that are the identity.
- **Execution:** judge candidates in real content at real sizes, not specimens.
- **Verify:** compare the key text in a default face; if nothing is lost, the face does no work, unless quiet was intended.

## Functional and expressive type
- **Purpose:** decide whether type mainly transmits or mainly makes an impression.
- **Helps:** functional for reading, tasks and data; expressive for moments of identity.
- **Hurts:** expressive treatment slowing working text; purely functional type leaving an identity-led surface flat.
- **Alternatives:** most surfaces mix them, rationing expressive type to a few places.
- **Execution:** decide where each applies; expressive type stays real text meeting contrast and resize rules.
- **Verify:** working text reads at a glance; expressive moments survive narrow widths and 200% text.

## Pairing
- **Purpose:** combine faces so each role is clear.
- **Helps:** when one family cannot cover the voice and functions needed.
- **Hurts:** faces too similar to tell apart; faces without a role.
- **Alternatives:** one family with weight and size contrast; two clearly different faces with distinct roles.
- **Execution:** contrast in structure, harmony in proportion, such as similar x-heights.
- **Verify:** name the role of each face in the render; if you cannot, simplify.

## Optical balance and tracking by size
- **Purpose:** make type look right rather than measure right.
- **Helps:** large headings, small labels, all caps, mixed faces on one line.
- **Hurts:** one letter-spacing at every size; mathematical alignment that looks off.
- **Alternatives:** the face's default spacing at body sizes; adjusted spacing at the extremes.
- **Execution:** large sizes usually want tighter tracking, small sizes and caps looser; align punctuation and icons by eye; match mixed faces by x-height.
- **Verify:** zoom in on headings, caps and icon pairs for gaps, crowding and misaligned edges.

## Line height and measure
- **Purpose:** keep reading comfortable and blocks coherent.
- **Helps:** any multi-line text, especially sustained reading.
- **Hurts:** loose headings; cramped long text; lines so long the eye loses its place.
- **Alternatives:** generous leading and narrow measure for reading; tighter leading and wider lines for scanning short items.
- **Execution:** line height falls as size rises and grows with measure and x-height. The measure convention is in `craft-rules.md`.
- **Verify:** read a paragraph at each width; the next line should be easy to find.

## Numerals and alignment
- **Purpose:** make numbers easy to compare and text edges easy to follow.
- **Helps:** tables, prices, metrics, timers.
- **Hurts:** proportional figures in columns; centered or justified text with ragged entry points.
- **Alternatives:** tabular figures for columns and changing values; proportional or old-style figures in running text.
- **Execution:** align numbers right or on the decimal; confirm the face has the figure styles you need.
- **Verify:** digits in a column line up and do not shift when values update.

## Language coverage
- **Purpose:** render every script and character the product will show.
- **Helps:** names, user content, more than one locale.
- **Hurts:** missing glyphs falling back mid-word; tall marks clipped by tight line height; translations overflowing.
- **Alternatives:** one family for every script; a matched face per script.
- **Execution:** list scripts, accents and symbols before choosing; leave room for longer and taller text.
- **Verify:** render real strings in each language, with accented names and long words.

## Performance
- **Purpose:** keep type from delaying or shifting content.
- **Helps:** every surface that loads fonts.
- **Hurts:** unused weights; invisible text while loading; layout jumping when fonts arrive.
- **Alternatives:** a cross-platform stack, free to load; a small subset or variable font where identity needs it.
- **Execution:** load only what is used; show fallback text at once; match fallback metrics to limit shift (Web: preload critical files; `font-display`).
- **Verify:** on a throttled connection, check for invisible text and shift; compare font file size with the budget.
