# Quality gate

Mark each relevant dimension **Pass**, **Needs work** or **Not verified**, with evidence (what you rendered, ran or read), and say briefly why any dimension does not apply. No numerical scores. When an automated accessibility checker can be run, run it on the rendered interface and fix violations before hand-off; report what it found, what was fixed and any that remain. Enable its label-in-name rule, which some tools treat as experimental and skip by default; otherwise check SC 2.5.3 by hand. Do not claim WCAG conformance from automated checks alone. Mark motion, scroll and interaction Not verified when only static screenshots were inspected.

Check in this order: foundation, then identity, then polish. A strong result in a later group never excuses a failure in an earlier one.

| Dimension | Pass means |
|---|---|
| **Foundation** | |
| Purpose | The purpose, key information and next step are apparent at a glance on each surface, without reading everything; content supports the decision being made. |
| Hierarchy | Type, spacing, contrast, alignment and density communicate importance; the squint test works. |
| Composition | Layout fits the content; at every width, sections share widths and edges unless a break is deliberate; every container and decoration earns its place. |
| Affordance | Interactive and informational elements are distinguishable; nothing informational looks clickable; the same action looks the same everywhere. |
| Workflow | People can tell where they are and get back; actions, feedback, recovery and all relevant states work; the interface does not make people do work the system could do. |
| Accessibility | The requirements in `craft-rules.md` hold: keyboard, focus visibility and order, names and labels including label in name (SC 2.5.3), contrast (SC 1.4.3, 1.4.11), resize (SC 1.4.4), reflow (SC 1.4.10), target size (SC 2.5.8), moving and auto-updating content (SC 2.2.2), overlay focus; WCAG 2.2 AA unless the project says otherwise. Reduced motion honored (strongly recommended, AAA). |
| Responsiveness | Relevant widths, overflow, touch targets and supported themes inspected; narrow layouts recomposed, not shrunk. |
| Content | Real or clearly labeled content and fact discipline as in SKILL.md step 5; current vs future features distinguished; consistent terms. |
| Engineering | Existing behavior preserved; relevant build and tests run; no unnecessary dependencies. |
| **Identity** | |
| System fidelity | Approved components, semantic tokens and conventions are reused; gaps are reported, not papered over. |
| Distinctiveness | No unjustified Reflex tells (`tells.md`); the signature moment, or the plan's reason for having none, fits the brief's ambition, comes from the subject and works with reduced motion. Also look for patterns this skill itself tends to repeat across projects. |
| **Polish** | |
| Craft | Consistent alignment, iconography, copy and motion; state changes animated where motion helps people follow them, immediate where it adds nothing; Finish tells addressed where cheap. |

Priority when fixing: blockers (broken task or accessibility), then major usability, then polish. In Audit mode, report rather than edit. In other modes, fix within scope, then recheck.

## Detailed checks

Use these when a dimension needs a closer look, or for an audit. They come in three layers: universal checks, platform conventions and implementation techniques. Items marked "Web:" apply to the web; on native platforms, check the platform's equivalent of each.

### Universal

**Accessibility and semantics** (requirements in `craft-rules.md`)
- Buttons for actions, links for navigation; labels are clickable.
- Each visible label appears at the start of its control's accessible name.
- Decorative images and icons are hidden from assistive tech.
- Async updates (toasts, validation) announced politely.
- Sticky headers, footers and overlays never cover the focused element; open and close each overlay by keyboard.

**Forms**
- Pasting never blocked.
- Errors inline, first error focused on submit, each error says how to fix it.
- Warn before leaving with unsaved changes.

**Content robustness**
- Test with short, average and very long content and with empty, loading and error data; each renders real UI, and long text truncates, clamps or wraps on purpose.

**Type**
- Font sourcing verified as `typography.md` requires.

**Motion**
- Moving and auto-updating content can be paused as `craft-rules.md` requires; for a live feed, ticker or auto-refreshing list, check that the updates themselves stop.
- Reduced motion verified with the preference turned on (Web: `prefers-reduced-motion`), not by reading code.
- Animations interruptible.

**Imagery**
- Text over imagery stays legible while the image loads or fails, as well as in every crop and theme.
- Source and license recorded for every asset not supplied or created for the project.

**Navigation and state**
- Destructive actions confirmed or undoable.

**Performance**
- Very long lists stay responsive.
- Loading of the main content, layout shift and long tasks measured on a throttled profile; unmeasured is Not verified.

### Platform conventions

- Web: the platform conventions in `craft-rules.md` hold; anchored headings not hidden under sticky headers.
- Web: inputs have the correct `type`, `inputmode`, `autocomplete` and `name`.
- Web: filters, tabs, pagination and open panels reflected in the URL where practical.
- Web: real anchors so modifier-click and middle-click work.

### Implementation techniques

- Web: the Code techniques in `craft-rules.md` are in place.

## Report format

The hand-off covers decisions traced to the brief, what was borrowed from each reference, assumptions, system gaps (if any), suggestions beyond the named deliverable (if any), unverified facts (if any), what was actually verified, and what was not.

```
Quality gate
- Purpose: Pass. Primary action visible above the fold at 360, 768, 1280 (screenshots).
- Accessibility: Needs work. Icon button lacks a name (search button in the site header). Keyboard pass done; screen reader not tested.
- Responsiveness: Not verified. No browser tool available in this session.
...
Verified: [what was actually rendered, run or tested]
Not verified: [what was not, and why]
Assumptions: [list]
System gaps: [list, if any]
```

## Audit punch list

Order items by: (1) blocks the main task, (2) accessibility and broken states, (3) major usability and hierarchy, (4) Reflex tells and polish. Each item: location, problem in one line, fix in one line, and whether it was verified by rendering or inferred from code.
