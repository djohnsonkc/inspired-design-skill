# Inspired Design

**Grounded in UX. Elevated by design intelligence.**

An AI design skill that combines foundational UX principles with creative direction, design judgment, and thoughtful craftsmanship to elevate digital experiences beyond the ordinary.

Built to help AI create experiences that are intuitive, distinctive, intentional, and visually compelling.

Because good design should be more than functional. It should be remarkable.

## About

Inspired Design is an open-source AI design skill from Inspired Effect, LLC. It guides AI through a deliberate design process informed by the audience, purpose, context and desired experience, rather than predefined aesthetics or fashionable patterns.

It is intended for web and application interfaces: pages, screens, flows, components, prototypes and dashboards, new or existing. Native platforms are only partly covered; web-specific checks are labeled, and the AI applies each platform's own equivalent elsewhere.

**Status: experimental.** Being benchmarked and refined.

## Quick start

1. Install the skill (Windows, manual and other options are under [installation](#installation-and-platform-compatibility)):

   ```bash
   npx skills add https://github.com/djohnsonkc/inspired-design-skill
   ```

   The CLI asks which agents to install it for. No skill support? Paste [the condensed instructions](docs/DESIGN-INSTRUCTIONS.md) into your tool's standing instructions instead.

2. Ask for interface work and name the skill:

   ```
   Use the inspired-design skill. Build a booking page for first-time clinic patients so they can pick a time without calling.
   ```

For better results, fill in [the design brief template](skills/inspired-design/templates/DESIGN-BRIEF.md).

## Design philosophy

> **Teach design judgment, not design taste.**

Inspired Design aims for strong standards of quality and no recognizable house style. It is a design methodology for AI-assisted creation, not an aesthetic preset, and it is not tied to one AI provider.

It brings together three disciplines. All three are essential, and none excuses a failure in another.

- **UX foundations.** Information hierarchy, clear navigation and wayfinding, reduced effort, progressive disclosure, complete interaction states, accessibility (WCAG 2.2 AA) and responsive layouts.
- **Design intelligence.** A concept derived from the subject, composition and rhythm, expressive typography, purposeful color, imagery, and motion with a purpose.
- **Thoughtful craftsmanship.** Fidelity to existing design systems, attention to detail, working behavior rather than its appearance, and honest reporting of what was and was not verified.

How these show depends on the product, audience and context. A remarkable enterprise application and a remarkable marketing site look very different.

It is designed to challenge generic decoration and generic minimalism equally; both are defaults nobody questioned. Familiar patterns stay when they serve people. It aims never to swap one predictable convention for another.

## How it works

The process scales to the job: every step for a new product, page or flow; a short version for a component; scope preserved for a small fix; read-only for an audit.

1. **Context and mode.** Work from a brief. For a loose request, the AI drafts the brief, marks its guesses and confirms before large work.
2. **Design authority.** Inspect the existing project and decide how much freedom the design system allows (see [design systems](#design-systems)).
3. **References.** Learn transferable principles from inspiration, never layouts, branding or copy. The AI is instructed to say when it could not see a reference.
4. **Plan, then check.** Hierarchy, flows and states first. Then one organizing concept; for new work, three directions that differ in concept, chosen on fit to the brief. Then ambition, a signature moment and theme. Any choice that would suit any product is justified or changed.
5. **Build.** Semantic structure, real content, every relevant state, accessible interaction, and existing behavior preserved.
6. **Evaluate and hand off.** Render and inspect where tools allow, fix within scope, and report what was verified.

### Ambition

Ambition sets how far craft and the signature moment go, never what gets built. The deliverable stays the one the brief names; anything beyond it is offered as a suggestion.

| Level | What it means |
| --- | --- |
| **Quiet** | Finish lives in states, typography and detail. The signature moment may be still. |
| **Balanced** | One signature moment people clearly notice, plus designed transitions for the main state changes. The plan may omit a separate moment if it gives a reason from the brief; only at Showpiece must the brief itself waive it. The default. |
| **Showpiece** | The signature moment is the centerpiece, where the brief supports it. Accessibility and reduced motion still apply. |

When the brief leaves ambition blank, it is inferred only from words about stakes or scale, such as "quiet" or "launch", never from personality words, and the inference is stated.

## Design modes

| Mode | Purpose |
| --- | --- |
| **Create** | A new surface with no existing visual language to follow. |
| **Extend** | Add to an existing product or design system. |
| **Refine** | Improve something that exists without changing what it does. |
| **Audit** | Review and report, without editing unless asked. |

## Design systems

Good design does not always mean something new. Inside an established product, consistency and familiarity are often worth more than a new direction.

| Policy | Approach |
| --- | --- |
| **Strict** | Approved components and semantic tokens only; gaps are reported, not papered over. The default for an established system. |
| **Controlled extension** | Follow the system and propose justified, labeled additions. |
| **Creative freedom** | Define a coherent visual language for this audience and task, as reusable tokens. The default for new work. |

Product requirements, accessibility and design system constraints outrank aesthetic preferences.

## Installation and platform compatibility

There are two integration methods, and they are not equivalent.

The `main` branch is the working branch and may include changes still being benchmarked. Once release tags exist, install from the latest tag.

- **The full skill** (recommended): the complete process, plus reference files loaded on demand for composition, typography, craft, system fidelity, common defaults and the quality gate.
- **The condensed instructions:** [one file](docs/DESIGN-INSTRUCTIONS.md) to paste into any tool's standing instructions. It is a condensed alternative that has not been benchmarked and may be less effective, because it lacks the reference files.

### Full skill

With the `skills` CLI:

```bash
npx skills add https://github.com/djohnsonkc/inspired-design-skill
```

Or copy it into your agent's skills folder manually. These examples use Claude Code's location; check your platform's documentation for its own.

macOS and Linux:

```bash
git clone https://github.com/djohnsonkc/inspired-design-skill
mkdir -p ~/.claude/skills
cp -r inspired-design-skill/skills/inspired-design ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/djohnsonkc/inspired-design-skill
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse inspired-design-skill\skills\inspired-design "$HOME\.claude\skills\"
```

For AI apps that accept skill uploads, a release zip is planned but not yet published.

### Condensed instructions

Paste everything below the line in [DESIGN-INSTRUCTIONS.md](docs/DESIGN-INSTRUCTIONS.md) into project or custom assistant instructions, a repository-level agent instructions file, or the start of a conversation.

### Compatibility

| Platform | Method | Status |
| --- | --- | --- |
| Claude Code | Full skill | Verified |
| Claude apps with skill upload | Full skill | Not tested |
| OpenAI Codex | Full skill (skills CLI) or condensed instructions | Experimental |
| ChatGPT | Condensed instructions | Not tested |
| Cursor | Full skill (skills CLI) or condensed instructions | Experimental |
| GitHub Copilot | Full skill (skills CLI) or condensed instructions | Experimental |

**Verified:** installation and representative behavior tested. **Experimental:** an integration method exists but is not sufficiently validated. **Not tested:** no testing yet. A status changes only with evidence from this project's own testing.

## Quality and verification

Before hand-off, the skill directs the AI to check its work in a fixed order, and a later group never excuses a failure in an earlier one:

1. **Foundation:** purpose, hierarchy, composition, affordance, workflow, accessibility, responsiveness, content and engineering.
2. **Identity:** design system fidelity and distinctiveness.
3. **Polish:** craft.

Where tools allow, it renders the real interface at the widths and themes that matter and checks functional behavior, interaction and accessibility, such as keyboard use, focus and every relevant state, not only the visuals. Each check is reported as **Pass**, **Needs work** or **Not verified**, with evidence; the AI is instructed never to claim verification it did not perform, and not to treat code that compiles as finished.

## Credits and license

Created by Dywayne Johnson (Inspired Effect, LLC) in collaboration with Claude (Anthropic) and ChatGPT (OpenAI). It draws on established UX principles and public design resources listed in [SOURCES.md](docs/SOURCES.md), used as references for learning, not templates to reproduce.

Open source under the [MIT License](LICENSE).
