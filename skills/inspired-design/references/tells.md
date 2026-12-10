# Tells

Defaults that appear regardless of subject. Any of them can be right when the brief gives a reason. Sorted by tier.

- **Floor**: failures, not defaults. Never ships. Fix it.
- **Reflex**: a default. Allowed only with a one-line reason tied to the brief. "It looks modern" is not a reason.
- **Finish**: polish. Fix what you can; never blocks a ship.

None of the Reflex patterns is categorically forbidden. Where the brief explicitly asks for one, the brief wins. Novelty is not a substitute for quality.

## Floor (never ships)

- Text below 4.5:1 or large text below 3:1 (SC 1.4.3, Level AA); UI boundaries, states or meaningful graphics below 3:1, except inactive components and components whose appearance is determined by the user agent (SC 1.4.11, Level AA). Small bold text is not large text.
- No visible keyboard focus, or outlines removed with no replacement.
- Clickable non-interactive elements (Web: `div` or `span`) instead of a button or link; informational elements that look like buttons.
- Inputs or icon-only buttons without an accessible name.
- Layout that breaks at supported widths; text that cannot resize to 200% without loss (SC 1.4.4, Level AA); content that scrolls in two directions on a narrow viewport (Web: 320 CSS px), outside parts that need two-dimensional layout (SC 1.4.10, Level AA).
- Content or controls that wait on decorative animation before they can be read or used.
- Text unreadable over imagery in any crop or theme.
- Auto-moving content that lasts more than 5 seconds with no way to pause, stop or hide it, unless the movement is essential (SC 2.2.2, Level A).
- Invented facts presented as real: testimonials, customer logos, usage statistics, ratings.
- Future features presented as available.
- A form that shows success without doing anything.
- Links or buttons that go nowhere (Web: `href="#"` placeholders).
- An action with no feedback while it runs or when it fails.
- The same action styled two different ways.
- Only the happy path: no empty, loading, error or overflow state for a data view or flow.
- Overlays with no clear exit, or focus that does not fit the pattern: a modal dialog that does not move focus in, contain it, close with Escape and return it; a non-modal popover, menu or drawer that traps focus or does not close predictably.
- Long strings, missing values or very large numbers that break the layout.
- Fonts that exist only on the machine doing the build: an identity face not loaded with the product, so everyone else sees a fallback nobody checked.

## Reflex (justify or change)

### Whole look
- Purple or indigo to blue gradient on white; gradient text; glowing blobs behind the hero.
- Warm cream background, high-contrast serif headline, terracotta or clay accent.
- Near-black background with one acid-green or vermilion accent.
- Newspaper pastiche: hairline rules, zero radius, dense columns, with no editorial reason.
- Glass and blur on everything; dark mode with neon glows.
- Tinted near-black standing in for a considered dark color.
- Flat by default: nothing memorable, by omission rather than decision, or a signature moment too small to notice at the stated ambition. Stillness is not the problem; a still design with a deliberate, noticeable identity passes. Generic minimalism is a default too.

### Structure
- Everything chopped into identical rounded cards; cards inside cards.
- One radius and one soft grey shadow on every element, whatever its importance.
- Hero built from a big number, small label, three stats and a gradient.
- Habitual three-column grids: three equal features, each with an icon in a rounded tile above a heading.
- Everything centered. Every section the same height and rhythm.
- Numbered markers (01, 02, 03) on content that is not a sequence.
- A colored left-border strip as the only way to mark a callout or status.
- Four KPI tiles and a line chart as the answer to every dashboard.
- Pills and badges everywhere; decorative icons beside every heading.
- Oversized headings inside application screens.
- An email sign-up block at the bottom of every page.
- Stock imagery or empty frames where real product examples belong.

### Type and copy
- One default sans for everything, with no deliberate scale.
- One word of the headline in italic, bold or the accent color.
- A tracked-out all-caps eyebrow label above every heading.
- Meta text joined with middle dots ("A · B · C").
- An arrow appended to every link and button.
- Monospace for small labels purely as decoration.
- Emoji used as icons.
- Headlines like "Supercharge your workflow" or "Unlock the power of next-generation engagement".
- Buttons that say "Get started", "Submit" or "Continue" when a specific verb exists.
- Redundant instructions that restate what the UI already shows.
- Selling copy inside a product ("Effortlessly manage...") instead of saying what things do.
- Inconsistent terms for the same thing across screens.

### Motion
- Fade-up reveal on every section as it scrolls into view.
- Parallax or cinematic scroll used by default rather than for a story that needs it.
- Replacing or hiding the native cursor.
- Hover lift or scale on every card.
- Bounce or elastic easing.
- Web: `transition: all`.
- Artificial urgency (countdowns, "only today").

## Finish (polish)

- Three periods instead of an ellipsis; straight quotes instead of curly.
- Proportional numerals in columns of numbers (use tabular).
- Headings that wrap with a single orphan word (use balanced wrapping).
- Units and values split across lines (use a non-breaking space).
- Hover, active and focus states no more visible than the rest state.
- Uniform spacing everywhere, instead of tight within groups and looser between them.
- Placeholder data that could belong to any company.
- A border, label or decoration that adds neither information nor character the brief asks for.
- Icon sets mixed in weight or style.
