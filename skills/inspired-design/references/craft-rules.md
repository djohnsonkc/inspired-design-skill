# Craft rules

Apply under every policy. Under Strict or Controlled extension, the system's tokens decide the values; these rules decide how they are used.

This file has three layers:
- **Universal principles** hold on any platform.
- **Platform conventions** depend on the platform. Items marked "Web:" apply to the web; on native platforms, apply the platform's own equivalent.
- **Implementation techniques** are ways of achieving the principles. Each says when it works and when another approach is better; none is a default.

## Universal principles

### Structure and effort
- Group content and actions the way users think about the task, most important first. Reveal advanced options when they are needed, not all at once.
- Show options and current values rather than asking people to remember them. Make behavior discoverable and predictable; let people act directly on things where that is clearer than a form.
- Make it clear where people are, where they can go and how to get back: active states, consistent labels, global navigation distinct from local. Keep their place, filters and input when they leave and return.
- Let the system carry the work it can: sensible defaults, remembered input, fewer choices at each step, targets that are large and close to where attention already is, familiar conventions unless breaking one pays for itself.
- Make frequent tasks the fastest. Where work repeats, add shortcuts and bulk actions for experts without hiding the path for newcomers.
- Order content for how it will be scanned: down the headings of long text, along the rows of a table, toward one point in a sparse layout, mirrored for right-to-left languages. These are tendencies, not fixed eye paths.
- Prevent errors before reporting them. Scale safeguards to the consequence: undo for what can be reversed, confirmation for what cannot, and destructive actions kept apart from routine ones.
- Ask: what is the interface making people do that the system could do?

### Hierarchy
- Give each decision one dominant action; secondary and tertiary actions step down visibly. Independent tasks on one screen may each have their own. Place each action beside what it affects, and style the same action the same way everywhere.
- Reserve strong emphasis for the most important information or action. People should see the purpose, the key information and the next step without reading everything.
- Squint test: blur your eyes at the screenshot; the most important thing should still stand out.
- Make hierarchy with size, weight and space first. Color, borders and boxes come last.
- Borders, dividers, labels and numbering must carry information. If removing one loses nothing, remove it.

### Layout and spacing
- Let content determine layout; do not force every section into the same grid.
- One consistent spacing scale, varied on purpose: tight inside a group, clearly more between groups.
- Align to few edges. Every new alignment line adds noise. Sections share content widths and edges unless a break is deliberate.
- At narrow widths, recompose the layout rather than shrinking the wide one.
- Density follows the surface: spacious for reading and persuading, compact for tools used repeatedly.

### Type
- Convention (practitioner guidance): about 45 to 75 characters per line, for sustained reading only. Headings, labels, captions and data are not held to it.
- Tight line height for large headings; looser for body. Serif body text needs a little more line height than sans.
- Tabular numerals for columns and comparisons.
- Convention (practitioner guidance): heading and button case depends on language, brand, audience and platform. The product's existing convention comes first; with none, sentence case is a common starting point.
- When type is a visual element (headline, big figure), its size, weight and spacing are part of the design.

### Color
- Use color for actions, states and identity, one meaning per color across the product.
- Never signal state by color alone; pair it with text, an icon or a shape.
- Check dark mode on its own terms; do not just invert.

### Motion
- Motion should communicate orientation, relationships or state changes.
- Motion answering a user action (open, expand, confirm, reorder, drag) is welcome.
- Convention (practitioner guidance): about 150 to 250ms with ease-out, for small UI state transitions only. Larger movements need their own timing.
- Keep motion interruptible.
- Requirement (WCAG 2.2 SC 2.2.2 Pause, Stop, Hide, Level A): content that moves, blinks or scrolls, starts automatically, lasts more than 5 seconds and is shown alongside other content needs a way to pause, stop or hide it, unless the movement is essential. Auto-updating content shown alongside other content (live feeds, tickers, auto-refreshing lists) needs a way to pause, stop or hide the updates themselves, or to control how often they come, unless the updates are essential; this holds whatever their duration, not only for flashing or animation.
- Strongly recommended, not an AA requirement (WCAG 2.2 SC 2.3.3 Animation from Interactions is Level AAA): honor the user's reduced-motion preference, and let people turn off motion triggered by their interactions unless it is essential. Motion that can trigger vestibular problems should be avoidable.

### States
- Interactive elements: default, hover (where there is a pointer), focus, active, disabled, loading, and success or error where an action has a result.
- Data views and flows: empty, no results, loading, error, success, partial, overflow, no permission, offline, interrupted.
- Empty states say what to do next, with the action right there. A first visit may need different help from a return visit.
- Keep submit enabled until the request starts; then show progress.

### Copy
- Headings communicate the idea; supporting copy adds information rather than repeating it.
- Name things the way users would, not the way the system stores them. Explain unfamiliar terms where they appear.
- Buttons say exactly what happens ("Save draft"); confirmations reuse the verb ("Draft saved").
- Errors say what happened and how to fix it. No apologies, no vagueness.
- Second person, active voice, plain verbs, consistent terminology, no filler.

### Accessibility and robustness
- Requirement (WCAG 2.2 SC 1.4.3 Contrast (Minimum), Level AA): text at least 4.5:1, large text at least 3:1, except text in inactive controls, pure decoration and logotypes. Large means at least 18pt, or 14pt bold (Web: 24 CSS px, or about 18.7 CSS px bold); small bold text is not large. Measure text on tints and in hover and selected states too.
- Requirement (WCAG 2.2 SC 1.4.11 Non-text Contrast, Level AA): UI component boundaries, their states and meaningful graphics at least 3:1 against adjacent colors, except inactive components and components whose appearance is determined by the user agent.
- Everything keyboard operable, visible focus, logical order.
- Real buttons and links, headings in order, labels on inputs, alt text on meaningful images.
- Requirement (WCAG 2.2 SC 2.5.3 Label in Name, Level A): a control's accessible name contains its visible label text, so people who speak the visible label can operate it. The label's words appear in the name as whole words, and the name starts with them. Abbreviations do not count: a button showing "Ack" needs a name starting "Ack", or a visible label "Acknowledge".
- Overlays follow their pattern. Modal dialogs move focus in, contain it, close with Escape and return focus on close. Non-modal popovers, menus and drawers do not trap focus, close predictably and return focus where people expect.
- Responsive at the widths the surface actually supports; no sideways scroll.
- Long strings and large numbers do not break layout.
- Format dates and numbers for the user's locale, not with hardcoded formats.
- No new dependencies without a reason and, under Strict, without approval.

## Platform conventions

- Web: body text 16px or larger; dense tools and data-heavy interfaces may go to 14px with care.
- Web: hover and `:focus-visible` states on interactive elements.
- Web: the reduced-motion preference is `prefers-reduced-motion`.
- Web: skip link on full pages.
- Web: ARIA only where native semantics fall short.
- Web, requirement (WCAG 2.2 SC 2.5.8 Target Size (Minimum), Level AA): pointer targets are at least 24 by 24 CSS px, except when undersized targets are spaced so that a 24 CSS px circle centered on each does not overlap another target or another undersized target's circle; an equivalent control on the same page meets the size; the target is inline in a sentence or its size is constrained by the line height of the surrounding text; the size is set by the user agent and not changed by the author; or a particular presentation is essential or legally required.
- Web: aim for 44 by 44 CSS px on touch (WCAG 2.2 SC 2.5.5 Target Size (Enhanced), Level AAA).
- Web, requirement (WCAG 2.2 SC 1.4.4 Resize Text, Level AA): text resizes to 200% without loss of content or function, except captions and images of text.
- Web, requirement (WCAG 2.2 SC 1.4.10 Reflow, Level AA): content fits a 320 CSS px wide viewport without scrolling in two directions, except parts that need two-dimensional layout, such as data tables, maps and diagrams.

## Implementation techniques

### Visual design

- **Palette size.** A small palette, such as four to six colors with named roles, works when the product needs a calm, consistent surface, because each color's meaning is easy to learn. It is a starting point, not a limit. Data visualization, illustration-led work and expressive briefs may need many more colors, organized by role.
- **Typeface and weight counts.** One family, or two clearly different ones, with two or three weights reads as cohesive, because each change of style then signals something. Use more when the brief's voice or a complex hierarchy needs them, as long as each has a role.
- **Focal hierarchy.** Concentrating the strongest treatment in one place gives the eye a clear entry point, which suits a page with one main message or action. Pages built for scanning, comparison or exploration may work better with several focal points, and an energetic brief may call for a busy, high-contrast surface. Decide where the focal points are and how strong each one is.
- **Neutral-dominant palettes.** Letting neutrals carry most of the surface and using the accent rarely keeps the accent's meaning clear, which suits tools and content-heavy pages. It is one valid approach among several. Saturated, multi-color or dark and vivid palettes are right when the brief's personality or subject calls for them, as long as each color keeps one meaning.
- **Tinted neutrals.** Tinting greys slightly toward the main hue is an optional way to make neutrals feel part of the palette. Pure greys are better when color accuracy matters, such as for photography, product imagery or data, or when the system already defines its neutrals.
- **Grouping with spacing, boundaries or surfaces.** Spacing alone groups well when groups are few and clearly separated, and it keeps a layout light. Lines and borders work better when space is tight, in dense tables and lists, or when items must align across a long row. A filled surface works when a group is one object people act on, or must stand apart from a busy background. Choose whichever makes the groups easiest to tell apart.
- **Unprompted motion.** Judge it by purpose (does it show orientation, relationships or state, or set a mood the brief asks for?), by distraction (does it pull attention from the task or the reading?) and by accessibility (does it meet the motion requirements above?). There is no fixed count.

### Motion and polish

- **Motion that explains change.** Animating something entering, leaving, reordering or changing state, or a control causing a result elsewhere, shows people what happened. An immediate change is correct when motion adds nothing, such as for actions repeated many times a minute or changes people already expect.
- **Orchestrated entrances.** A staged entrance can set the tone on a page people arrive at for the first time. Skip it on screens people return to often, where it delays work. More than one per view competes with itself.
- **Pending and result.** Async actions show that they started and how they ended. Delay the pending indicator briefly so fast responses do not flash it.
- **Skeletons.** A placeholder shaped like the final layout suits longer waits where the layout is known, and should hand over to the content without a jump. For short waits, show nothing.
- **Spatial continuity.** When a panel, menu or detail view belongs to the element that opened it, opening from and closing back to that element helps people keep their place. When the relationship is not spatial, a fade or an immediate change is clearer.
- **Timing with roles.** Name durations by role (feedback, transition, entrance) and reuse them. Under a system, use its motion tokens.
- **Reduced motion keeps the meaning.** Replace movement with a crossfade, a still keyframe or an instant change; keep the feedback itself. Scroll stories become readable static sequences; 3D becomes a still with controls.

### Code

- Web: animate `transform` and `opacity`; list transition properties explicitly.
- Web: images have width and height, and below-the-fold images lazy-load; no layout shift on load.
- Web: critical fonts preloaded with `font-display: swap`.
- Web: truncating flex children get `min-width: 0`.
