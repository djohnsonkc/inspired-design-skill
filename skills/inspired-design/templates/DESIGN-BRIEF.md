# Design brief

Use the inspired-design skill.

Starred fields matter most. Leave optional sections blank and the AI will use reasonable defaults and state them.

## Who
- Readers or users (list each group, and what each one scans for or needs first):
- Expertise, environment, device, time pressure:
- What they already know and expect (including wrong expectations you need to overturn):
- Accessibility needs beyond WCAG 2.2 AA, if any:

## What
- Product or feature:
- Surfaces in scope (marketing site / app screens / admin / email ...):
- * Single most important job, per surface (one sentence, name the action):
- * Real content and data (paste real copy, real rows, real error text, real numbers; no lorem ipsum):
- Primary tasks and flows:
- States that matter (empty, no results, loading, error, success, partial, overflow, no permission, offline, first visit vs return, mobile, reduced motion):

## Why
- Problem being solved, and what people do today without this:
- Desired user and business outcomes:
- What it must NOT become (and why):

## Feel (optional)
- Personality as "X but not Y" pairs (three or four):
- The one thing that should make it unmistakably this product:
- Ambition (if blank, inferred only from words about stakes or scale, such as quiet or launch, never from personality words; Balanced with no such signal). It sets how far craft and the signature moment go, not what gets built. Avenues: composition and rhythm, expressive typography, color relationships and richness, imagery and illustration, content and storytelling, interaction craft, meaningful motion, remarkable task efficiency; motion is one avenue, not the measure.
  - Quiet: finish in states, typography and detail; the signature moment may be still.
  - Balanced: one signature moment people clearly notice, plus designed transitions for the main state changes.
  - Showpiece: the signature moment is the centerpiece (an orchestrated entrance, an interactive sequence, or rich visual material); foundation and reduced motion still apply.
- Desired emotional response, per audience:
- Visual qualities to embrace or avoid:

## How (optional)
- Mode: Create / Extend / Refine / Audit
- Deliverable: critique / concept / clickable prototype / production implementation
- Options: one direction, or N options that differ in structure
- Technical constraints (stack, performance budget, browser support, breakpoints):
- Visual character and density, per surface:
- What must remain unchanged:

## Existing design system (optional; filling this in sets the policy)
- Policy: Strict / Controlled extension / Creative freedom
- Design system name:
- Built on (styling approach, component library, platform):
- Component library and import paths:
- Component documentation URLs:
- Token and theme locations (token or theme definitions, configuration files):
- Existing screens or patterns to match:
- Restrictions on dependencies and new components:
- Known gaps or deprecated components:

## Inspiration (optional)
For each reference:
- URL or screenshot:
  - * What to learn from it (a principle, in your words):
  - What not to imitate:
- Anti-reference (what this must not resemble) and why:

## Acceptance criteria (optional, strongly recommended)
Per surface, write criteria someone could check:
- "A first-time visitor can ___ within ___."
- "A returning user can ___ without ___."
- Required flows and states:
- Accessibility and responsive targets:
- Verification expectations (rendered screenshots, tests, keyboard pass, screen reader spot check):

---

Use reasonable defaults for blank optional fields. Inspect existing project context before asking questions. Explain material assumptions, follow the quality gate, and report what was actually verified.

## Short form, for small tasks

```
Use the inspired-design skill.
Build [thing] for [who] so they can [job]. Real content: [paste].
Mode: [Create / Extend / Refine / Audit]. Design system: [name, path, policy] or "none".
Reference: [URL], learn [principle], ignore [what].
Done when: [checkable criterion].
```

## Design system block example

An example of a filled-in block. Replace the bracketed parts with your own details.

```
## Existing design system
- Policy: Strict for product screens; Controlled extension for exploratory prototypes
- Design system name: [Your design system]
- Built on: [styling approach], [component library]
- Component library and import paths: [package name or path alias]
- Component documentation URLs: [URL]
- Token and theme locations: [token or theme file path], [configuration file path]
- Existing screens or patterns to match: [screen name and file path]
- Restrictions: no new UI libraries; no raw values outside the tokens; new components proposed, not added
- Known gaps or deprecated components: [list]
```
