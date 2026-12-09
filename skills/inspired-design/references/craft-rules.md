# Craft rules

Apply under every policy. Under Strict or Controlled extension, the system's tokens decide the values; these rules decide how they are used.

This file has three layers:
- **Universal principles** hold on any platform.
- **Platform conventions** depend on the platform. Items marked "Web:" apply to the web; on native platforms, apply the platform's own equivalent.
- **Implementation techniques** are ways of achieving the principles.

## Universal principles

### Hierarchy
- One primary action per view. Reserve strong emphasis for the most important information or action.
- Squint test: blur your eyes at the screenshot; the most important thing should still stand out.
- Make hierarchy with size, weight and space first. Color, borders and boxes come last.
- Borders, dividers, labels and numbering must carry information. If removing one loses nothing, remove it.

### Layout and spacing
- Let content determine layout; do not force every section into the same grid.
- One consistent spacing scale, varied on purpose: tight inside a group, clearly more between groups.
- Prefer space over lines to separate things.
- Align to few edges. Every new alignment line adds noise.
- Density follows the surface: spacious for reading and persuading, compact for tools used repeatedly.

### Type
- Convention (practitioner guidance): about 45 to 75 characters per line, for sustained reading only. Headings, labels, captions and data are not held to it.
- Tight line height for large headings; looser for body. Serif body text needs a little more line height than sans.
- Two or three weights at most.
- Tabular numerals for columns and comparisons.
- Convention (practitioner guidance): heading and button case depends on language, brand, audience and platform. The product's existing convention comes first; with none, sentence case is a common starting point.
- When type is a visual element (headline, big figure), its size, weight and spacing are part of the design.

### Color
- Neutrals do most of the work. The accent is rare and means something.
- Use color for actions, states and identity, one meaning per color across the product.
- Never signal state by color alone; pair it with text, an icon or a shape.
- Tint neutrals slightly toward the brand hue rather than pure grey.
- Check dark mode on its own terms; do not just invert.

### Motion
- Motion should communicate orientation, relationships or state changes.
- Motion answering a user action (open, expand, confirm, reorder, drag) is welcome.
- Convention (practitioner guidance): about 150 to 250ms with ease-out, for small UI state transitions only. Larger movements need their own timing.
- Unprompted motion: at most one orchestrated moment per page.
- Keep motion interruptible.
- Requirement (WCAG 2.2 SC 2.2.2 Pause, Stop, Hide, Level A): content that moves, blinks or scrolls, starts automatically, lasts more than 5 seconds and is shown alongside other content needs a way to pause, stop or hide it, unless the movement is essential.
- Strongly recommended, not an AA requirement (WCAG 2.2 SC 2.3.3 Animation from Interactions is Level AAA): honor the user's reduced-motion preference, and let people turn off motion triggered by their interactions unless it is essential. Motion that can trigger vestibular problems should be avoidable.

### States
- Interactive elements: default, focus, active, disabled, loading.
- Data views and flows: empty, loading, error, success, partial, overflow, no permission.
- Empty states say what to do next, with the action right there.
- Keep submit enabled until the request starts; then show progress.
- Destructive actions get confirmation or an undo window.

### Copy
- Use the brief's real content. Clearly label representative data as such.
- Headings communicate the idea; supporting copy adds information rather than repeating it.
- Name things the way users would, not the way the system stores them.
- Buttons say exactly what happens ("Save draft"); confirmations reuse the verb ("Draft saved").
- Errors say what happened and how to fix it. No apologies, no vagueness.
- Second person, active voice, plain verbs, consistent terminology, no filler.

### Accessibility and robustness
- Contrast 4.5:1 for text, 3:1 for large text and UI boundaries.
- Everything keyboard operable, visible focus, logical order.
- Real buttons and links, headings in order, labels on inputs, alt text on meaningful images.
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
- Web: reflow at 200% zoom.

## Implementation techniques

- Web: animate `transform` and `opacity`; list transition properties explicitly.
- Web: images have width and height; no layout shift on load.
- Web: truncating flex children get `min-width: 0`.
