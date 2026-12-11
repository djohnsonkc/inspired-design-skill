# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this repo is

`inspired-design-skill` publishes one AI design skill, `inspired-design`, which helps AI agents design interfaces that are distinctive, usable, accessible and faithful to an existing design system. Inspired Effect, LLC maintains it. The status is experimental.

## Intent

The goal is an exceptional interface design skill, not merely an anti-slop filter. It should combine design judgment, creative expression, usability, craft, accessibility and production-quality code, and it must never settle into a recognizable house style of its own.

Inspired Design has a strong point of view about design quality, a broad repertoire of techniques, and no predetermined preference about how the finished product should look.

Every change to the skill is benchmarked before it ships (see "Testing a change").

## Standing principles

Protect these in every file, inside and outside `skills/`:

- **A methodology, not a preset.** Inspired Design is a platform-independent design methodology, not an aesthetic preset or a provider-specific extension.
- **Three essential disciplines.** UX foundations, design intelligence and thoughtful craftsmanship. Their expression fits the product, audience and context; a remarkable enterprise app and a remarkable marketing site look very different.
- **Teach design judgment, not design taste.** Strong standards of quality, no recognizable house style.
- **No predictable conventions.** Challenge generic decoration and generic minimalism equally. Familiar patterns stay when they serve people; never swap one predictable convention for another.
- **Ambition sets craft, not scope.** Quiet, Balanced and Showpiece set how far craft goes, never what gets built.

## Layout

```
skills/inspired-design/          The skill. This folder is what users install.
  SKILL.md                       Process and routing. Always loaded when the skill triggers.
  references/                    Loaded on demand:
    composition.md               Layout judgment: weight, proportion, rhythm, density, grids, recomposition.
    typography.md                Type judgment and font sourcing.
    motion-and-interaction.md    Motion language, choreography, scroll, transitions, interaction, 3D, reduced motion.
    art-direction-and-assets.md  Visual idea across imagery, asset sourcing and media craft.
    aesthetic-range.md           Vocabulary for distinct aesthetics: what makes each convincing and what it costs.
    craft-rules.md               Principles, platform conventions and techniques for building.
    system-fidelity.md           Rules for working inside a design system.
    tells.md                     Floor, Reflex and Finish defaults.
    quality-gate.md              Evaluation dimensions, detailed checks and report format.
  templates/DESIGN-BRIEF.md      The brief users fill in.
docs/DESIGN-INSTRUCTIONS.md      Condensed paste-in alternative for tools without the skill. Not an equivalent.
docs/SOURCES.md                  Attribution and further reading. Kept outside the skill so it is never loaded.
README.md                        Public landing page.
AGENTS.md                        This file. CLAUDE.md imports it.
```

## Rules for changing the skill

- **Runtime files only inside `skills/inspired-design/`.** Agents may read every file in a skill folder, so anything placed there becomes context. Notes, research, changelogs and assessments go outside it.
- **No product-specific examples inside `skills/`.** Anything there is treated as authority.
- **Keep `SKILL.md` small.** Put detail in a reference file, and route to it from `SKILL.md`.
- **Keep `docs/DESIGN-INSTRUCTIONS.md` in step.** When the skill's process or rules change, update the paste-in version to match.
- **Keep the name.** The skill is `inspired-design` (frontmatter `name`, folder name, and "use the inspired-design skill" in templates). The repo is `inspired-design-skill`.
- **Give a reason for every addition.** A new rule needs a plausible way of changing the model's output. A rule that is merely true doesn't qualify.
- **Avoid fixed visual recipes.** Don't add example palettes, fonts or layouts that the model could copy as a house style. Teach decisions instead, with contrasting examples where needed.
- **Universal first, platform second.** Design requirements stay platform-neutral. Web-specific verification and techniques carry a "Web:" label, so other platforms apply their own equivalent.
- **Write sources in your own words.** Paraphrase anything from other skills, articles or books, and name them in `docs/SOURCES.md`. Never name a source, site, product, company or person inside `skills/`.
- **House style for all text:** plain language, sentence case headings, no em dashes.

## Rules for the README

- Scannable, with a clear hierarchy and progressive disclosure: the essentials first, detail further down.
- Quick access to installation and usage.
- Accurate, evidence-based claims. Never describe capabilities, modes, terms or platform support the skill does not have or that this project has not tested.
- No redundancy between sections.

## Testing a change

Design quality is judged visually, so verify by building, not by reading.

**What needs a benchmark.** Comparative benchmarking is required for any change that can affect skill behavior: anything in `skills/` that can change output, and the paste-in text below the line in `docs/DESIGN-INSTRUCTIONS.md`. Documentation corrections outside the runtime need an accuracy check against the skill, not a benchmark.

**How to benchmark.**

- **Three comparison groups:** no skill, the previous version, and the candidate.
- **Frozen commits.** Pin each version to a commit and benchmark against the pin, never a moving branch.
- **Never run benchmark builds inside this repo.** Its agent instructions would load into every build. Use a separate folder with a clone pinned to the commit under test.
- **Identical conditions:** the same briefs, model and tools for every group.
- **Fresh, independent sessions.** Each build runs in its own session with no shared context.
- **Multiple runs** per brief, to check creative divergence and catch a house style forming.
- **Ablation** for changes that can be separated, so each one's effect is known.
- **Regression checks** on what earlier rounds got right.
- **Instruction cost and procedural overhead** across task sizes, from a small visual fix to a new product.
- **UX quality and visual quality judged separately,** so a visual gain never hides a loss in usability, accessibility or completeness. Render at the widths that matter (for example 360, 768 and 1280 px) and compare side by side.

Benchmark briefs and results are kept outside this repository.

**Acceptance.** A candidate is accepted when it improves on the previous version without regressing anything. A clear gain in integrity, accessibility, portability or efficiency qualifies even when visual quality is unchanged. If it improves nothing, the change probably doesn't belong.

## Layered workflow

- **Main is a stack of accepted layers.** Everything pushed has passed a benchmark round, except documentation-only changes, which need an accuracy check.
- **Each candidate is a local branch named `candidate-<letter>`,** created from main. Never push a candidate branch.
- **Each round compares main with the candidate branch,** each pinned to its commit.
- **Accepted:** merge the candidate branch into main, push main, and delete the branch. The next candidate branches from the new main.
- **Rejected:** delete the branch, then revise on a new candidate branch and test again. Never revert on GitHub.

## Packaging a release

```bash
cd skills && zip -r ../inspired-design-skill.zip inspired-design && cd ..
```

Attach `inspired-design-skill.zip` to the GitHub release for users of AI apps that accept skill uploads. Don't commit zips.
