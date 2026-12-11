# Quality gate

Mark each relevant dimension **Pass**, **Needs work** or **Not verified**, with evidence (what you rendered, ran or read), and say briefly why any dimension does not apply. Do not invent numerical scores. When an automated accessibility checker can be run, run it on the rendered interface and fix violations before hand-off; report what it found, what was fixed and any that remain. Do not claim WCAG conformance from automated checks alone. Mark motion, scroll and interaction Not verified when only static screenshots were inspected.

Check in this order: foundation, then identity, then polish. A strong result in a later group never excuses a failure in an earlier one.

| Dimension | Pass means |
|---|---|
| **Foundation** | |
| Purpose | The purpose, key information and next step are apparent at a glance on each surface, without reading everything; content supports the decision being made. |
| Hierarchy | Type, spacing, contrast, alignment and density communicate importance; the squint test works. |
| Composition | Layout fits the content; sections share widths and edges unless a break is deliberate; every container and decoration earns its place through information, function or character. |
| Affordance | Interactive and informational elements are distinguishable; nothing informational looks clickable; the same action looks the same everywhere. |
| Workflow | People can tell where they are and get back; actions, feedback, recovery and all relevant states work; the interface does not make people do work the system could do. |
| Accessibility | Keyboard, focus visibility and order, names and labels, contrast (SC 1.4.3 and 1.4.11, AA; for SC 1.4.11, except inactive components and components whose appearance is determined by the user agent), text resize to 200% (SC 1.4.4, AA), reflow (Web: 320 CSS px; SC 1.4.10, AA), target size (SC 2.5.8, AA), auto-moving content (SC 2.2.2, A); WCAG 2.2 AA unless the project says otherwise. Reduced motion honored as strongly recommended practice (AAA). |
| Responsiveness | Relevant widths, overflow, touch targets and supported themes inspected; narrow layouts recomposed, not shrunk. |
| Content | Real or clearly labeled content; no invented claims; facts beyond the brief and supplied sources (dates, names, places, attributions, specifications) checked against those sources, marked unverified in the hand-off, or left out; current vs future features distinguished; consistent terms. |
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

**Accessibility and semantics**
- Buttons for actions, links for navigation.
- Every input and icon-only button has an accessible name; labels are clickable.
- Headings in order.
- Meaningful images have alt text; decorative images and icons are hidden from assistive tech.
- Async updates (toasts, validation) announced politely.

**Focus**
- Visible focus on everything interactive.
- Sticky headers, footers and overlays never cover the focused element.
- Modal dialogs move focus in, contain it, close with Escape and return focus on close. Non-modal popovers, menus and drawers do not trap focus, close predictably and return focus where people expect.

**Forms**
- Pasting never blocked.
- Errors inline, first error focused on submit, each error says how to fix it.
- Warn before leaving with unsaved changes.

**Content robustness**
- Long text truncates, clamps or wraps on purpose.
- Empty, loading and error states render real UI.
- Works with short, average and very long content.

**Layout**
- At every width, sections share content widths and edges unless a break is deliberate.

**Type**
- No font exists only on the build machine. An identity face is openly licensed or already licensed by the project and loaded with the product (Web: self-hosted or embedded), with a fallback stack metric-matched across major platforms and a stated performance budget; otherwise a cross-platform stack, with the identity checked on each platform's fallback. Fallbacks you could not render are Not verified.

**Motion**
- Auto-moving content that lasts more than 5 seconds can be paused, stopped or hidden, unless the movement is essential (SC 2.2.2, Level A).
- Reduced-motion preference respected (strongly recommended; SC 2.3.3 is Level AAA), verified with the preference turned on.
- Animations interruptible; no content or control waits on decorative animation.

**Imagery**
- Text over imagery legible in every crop and theme, and while the image loads or fails.
- Source and license recorded for every asset not supplied or created for the project.

**Navigation and state**
- Destructive actions confirmed or undoable.

**Performance**
- Very long lists stay responsive.
- Loading of the main content, layout shift and long tasks measured on a throttled profile; unmeasured is Not verified.

### Platform conventions

- Web: skip link on full pages; anchored headings not hidden under sticky headers.
- Web: focus styles use `:focus-visible`.
- Web: inputs have the correct `type`, `inputmode`, `autocomplete` and `name`.
- Web: filters, tabs, pagination and open panels reflected in the URL where practical.
- Web: real anchors so modifier-click and middle-click work.

### Implementation techniques

- Web: only `transform` and `opacity` animated; no `transition: all`.
- Web: images sized; below-the-fold images lazy-load.
- Web: critical fonts preloaded with `font-display: swap`.

## Report format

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
