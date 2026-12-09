# Quality gate

Mark each relevant dimension **Pass**, **Needs work** or **Not verified**, with evidence (what you rendered, ran or read). Do not invent numerical scores. Do not claim WCAG conformance from automated checks alone.

| Dimension | Pass means |
|---|---|
| Purpose | The primary task and action are apparent on each surface; content supports the decision being made. |
| Hierarchy | Type, spacing, contrast, alignment and density communicate importance; the squint test works. |
| Composition | Layout fits the content; every container and decoration earns its place. |
| Distinctiveness | No unjustified Reflex tells (`tells.md`); the signature idea from the brief is visible. Also look for patterns this skill itself tends to repeat across projects. |
| System fidelity | Approved components, semantic tokens and conventions are reused; gaps are reported, not papered over. |
| Affordance | Interactive and informational elements are distinguishable; nothing informational looks clickable. |
| Workflow | Navigation, actions, feedback, recovery and all relevant states work. |
| Accessibility | Keyboard, focus visibility and order, names and labels, contrast, zoom and reflow, target size, auto-moving content; WCAG 2.2 AA unless the project says otherwise. Reduced motion honored as strongly recommended practice (AAA). |
| Responsiveness | Relevant widths, overflow, touch targets and supported themes inspected. |
| Content | Real or clearly labeled content; no invented claims; current vs future features distinguished; consistent terms. |
| Craft | Consistent alignment, iconography, copy and motion; Finish tells addressed where cheap. |
| Engineering | Existing behavior preserved; relevant build and tests run; no unnecessary dependencies. |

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
- Focus moves into opened dialogs and menus and returns to its origin on close.

**Forms**
- Pasting never blocked.
- Errors inline, first error focused on submit, each error says how to fix it.
- Warn before leaving with unsaved changes.

**Content robustness**
- Long text truncates, clamps or wraps on purpose.
- Empty, loading and error states render real UI.
- Works with short, average and very long content.

**Motion**
- Auto-moving content that lasts more than 5 seconds can be paused, stopped or hidden, unless the movement is essential (SC 2.2.2, Level A).
- Reduced-motion preference respected (strongly recommended; SC 2.3.3 is Level AAA). Animations interruptible.

**Navigation and state**
- Destructive actions confirmed or undoable.

**Performance**
- Very long lists stay responsive.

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
