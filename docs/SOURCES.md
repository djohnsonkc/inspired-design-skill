# Sources

Attribution for the ideas in the inspired-design skill, and optional further reading. This file sits outside the skill folder, so the skill never loads it and never steers toward any named source. Nothing here is bundled, fetched or installed by the skill. Review their current contents and licenses before installing or redistributing anything, and prefer pinned, reviewed revisions.

The quality gate's detailed checks are condensed from Vercel's Web Interface Guidelines and common accessibility practice.

## Specialist agent skills

| Source | Best for | License (check current) |
|---|---|---|
| Anthropic `frontend-design`, github.com/anthropics/skills | Create: visual direction, the plan / check / build / critique loop, named look clichés, writing in design | See repo |
| Impeccable (Paul Bakaus), github.com/pbakaus/impeccable | Refine and Audit: critique and polish vocabulary; capturing an existing system | Apache 2.0 |
| Vercel Web Interface Guidelines, github.com/vercel-labs/web-interface-guidelines and github.com/vercel-labs/agent-skills | Audit: detailed interaction, form, accessibility and performance rules | See repo |
| Hallmark (Hassan El Mghari), github.com/Nutlope/hallmark | Floor / Reflex / Finish gate tiers; anti-pattern catalog | MIT |
| Emil Kowalski's skills, github.com/emilkowalski/skills | Interaction and motion detail | See repo |
| UI UX Pro Max, github.com/nextlevelbuilder/ui-ux-pro-max-skill | Create: UX pattern and palette exploration | MIT |
| Taste Skill, github.com/Leonxlnx/taste-skill | Create: marketing and company sites | MIT |

If you install any of them alongside this skill:
- Choose one lead and at most two supporting skills for the surface at hand. Never stack conflicting aesthetic presets.
- For Extend, the project's own design system documentation is the lead authority, not any generic aesthetic skill.
- For Refine and Audit, prefer critique guidance (Impeccable, Vercel).
- For Create, pick product-UI or marketing guidance according to the actual surface.
- If one of these is installed, use this skill for the brief, policy and gate, and defer to the installed skill for its specialty.

## Human-authored references

- Refactoring UI, refactoringui.com: visual craft. Respect paid-content access.
- Laws of UX, lawsofux.com: interaction psychology.
- Nielsen Norman Group, ten usability heuristics: nngroup.com/articles/ten-usability-heuristics/
- WCAG 2.2, w3.org/TR/WCAG22/: accessibility requirements.
- GOV.UK Design System, design-system.service.gov.uk: task-oriented, accessible patterns.

## Motion, interaction and art direction

The motion and art direction references were shaped by a research brief that named the following as starting points. They are listed for attribution and further reading, not as styles to follow; award recognition was not treated as evidence of good usability.

- Example experiences: apple.com/airpods-pro, stripe.com, linear.app, lusion.co, immersive-g.com, locomotive.ca, activetheory.net, obys.agency, cuberto.com, bruno-simon.com, hellomonday.com, resn.com.
- Discovery galleries: awwwards.com, thefwa.com, cssdesignawards.com, recent.design, siteinspire.com, land-book.com, hoverstat.es, minimal.gallery, mobbin.com, pageflows.com, regards.design.
- Techniques: Codrops (tympanus.net/codrops), GSAP showcase (gsap.com/showcase), Olivier Larose's blog (blog.olivierlarose.com), Osmo (osmo.supply), Motion (motion.dev), scroll-driven-animations.style, MDN View Transition API (developer.mozilla.org/en-US/docs/Web/API/View_Transition_API).
- Requirements: WCAG 2.2 SC 2.2.2 Pause, Stop, Hide; SC 2.3.3 Animation from Interactions; SC 2.5.1 Pointer Gestures; SC 2.5.7 Dragging Movements.

## Known disagreements

- Heading and button case: Vercel's guidelines suggest Title Case; Anthropic's skill suggests sentence case. This skill follows the product's existing convention and falls back to sentence case.
- How bold to be: Anthropic's skill moved from "bold on every axis" to "one justified risk". This skill follows the newer position.
