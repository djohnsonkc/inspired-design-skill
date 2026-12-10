# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this repo is

`inspired-design-skill` publishes one AI design skill, `inspired-design`, which helps AI agents design interfaces that are distinctive, usable, accessible and faithful to an existing design system. Inspired Effect, LLC maintains it. The status is experimental.

## Intent

The goal is an exceptional interface design skill, not merely an anti-slop filter. It should combine design judgment, creative expression, usability, craft, accessibility and production-quality code, and it must never settle into a recognizable house style of its own.

Inspired Design has a strong point of view about design quality, a broad repertoire of techniques, and no predetermined preference about how the finished product should look.

Test every change by building the same task with and without it and comparing the rendered results before shipping.

## Layout

```
skills/inspired-design/      The skill. This folder is what users install.
  SKILL.md                   Process and routing. Always loaded when the skill triggers.
  references/                Loaded on demand: tells, craft rules, system fidelity, quality gate.
  templates/DESIGN-BRIEF.md  The brief users fill in.
docs/DESIGN-INSTRUCTIONS.md  Compact paste-in version for people who don't install the skill.
docs/SOURCES.md              Attribution and further reading. Kept outside the skill so it is never loaded.
README.md                    Public landing page. Keep it short.
```

## Rules for changing the skill

- **Runtime files only inside `skills/inspired-design/`.** Agents may read every file in a skill folder, so anything placed there becomes context. Notes, research, changelogs and assessments go outside it.
- **No product-specific examples inside `skills/`.** Anything there is treated as authority.
- **Keep `SKILL.md` small.** Put detail in a reference file, and route to it from `SKILL.md`.
- **Keep `docs/DESIGN-INSTRUCTIONS.md` in step.** When the skill's process or rules change, update the paste-in version to match.
- **Keep the name.** The skill is `inspired-design` (frontmatter `name`, folder name, and "use the inspired-design skill" in templates). The repo is `inspired-design-skill`.
- **Give a reason for every addition.** A new rule needs a plausible way of changing the model's output. A rule that is merely true doesn't qualify.
- **Avoid fixed visual recipes.** Don't add example palettes, fonts or layouts that the model could copy as a house style. Teach decisions instead, with contrasting examples where needed.
- **Write sources in your own words.** Paraphrase anything from other skills, articles or books, and name them in `docs/SOURCES.md`. Never name a source, site, product, company or person inside `skills/`.
- **House style for all text:** plain language, sentence case headings, no em dashes.

## Checking a change

Design quality is judged visually, so verify by building, not by reading:

1. Pick a real task (a landing page, a product screen, a small edit to an existing form).
2. Run it once with the changed skill and once without, using the same prompt.
3. Render both at 360, 768 and 1280 px wide and compare them side by side. Look at hierarchy, craft, distinctiveness, interaction, accessibility, and whether the existing code was preserved.
4. Note what changed. If the skill's output didn't improve, the change probably doesn't belong.

## Packaging a release

```bash
cd skills && zip -r ../inspired-design-skill.zip inspired-design && cd ..
```

Attach `inspired-design-skill.zip` to the GitHub release for users of AI apps that accept skill uploads. Don't commit zips.
