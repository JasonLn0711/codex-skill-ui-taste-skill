# UI Taste Skill

<p>
  <img alt="Codex Skill" src="https://img.shields.io/badge/Codex-Skill-24292f?style=flat-square&logo=github">
  <img alt="Frontend Design" src="https://img.shields.io/badge/focus-frontend_taste-0969da?style=flat-square">
  <img alt="Agent Skills" src="https://img.shields.io/badge/format-agent_skills-1f883d?style=flat-square">
  <img alt="MIT License" src="https://img.shields.io/badge/license-MIT-6f42c1?style=flat-square">
</p>

A Codex skill bundle for raising the visual quality of AI-built frontends:
layout, typography, spacing, motion, image direction, and anti-template review.

This adapted repo turns the upstream Taste Skill project into a practical local
toolkit for Jason's Codex workflows. It keeps the useful upstream skills, makes
the repo easier to scan, and documents how to install one skill or use the whole
bundle as a frontend taste calibration layer.

## Quick Navigation

- [What This Repo Does](#what-this-repo-does): the operating scope.
- [Skill Map](#skill-map): all bundled skills and install names.
- [Use The Skills](#use-the-skills): install, copy, or source a skill.
- [Working Rules](#working-rules): how this repo should guide agents.
- [Repository Layout](#repository-layout): where the important files live.
- [Origin And Adaptation](#origin-and-adaptation): upstream and adapter record.
- [Attribution](#attribution): project ownership and license boundary.

## What This Repo Does

This repository provides portable `SKILL.md` files for AI coding agents that
need stronger frontend judgment. The skills help an agent read a brief, choose
an appropriate design language, and avoid common AI UI defaults such as generic
centered heroes, purple-blue gradients, repeated card grids, weak contrast, and
unfinished placeholder output.

It works best for:

- landing pages
- portfolio pages
- marketing sites
- frontend redesigns
- image-to-code website workflows
- design-reference image generation
- brand-kit and visual-direction boards

It is not the canonical home for a single product UI. Treat it as a reusable
agent-skill library that can be installed into Codex, Cursor, Claude Code, or
another agent environment that can read skill instructions.

## Skill Map

Each skill has one job. Install only the skill that matches the task, or install
the whole repository when you want the agent to discover the full bundle.

| Skill Folder | Install Name | Use When |
| --- | --- | --- |
| `taste-skill` | `design-taste-frontend` | Default frontend taste skill. Reads the brief, sets design dials, and ships less templated landing pages, portfolios, and redesigns. |
| `taste-skill-v1` | `design-taste-frontend-v1` | Compatibility copy of the original v1 behavior. Use when a workflow depends on the older rules. |
| `gpt-tasteskill` | `gpt-taste` | Stricter GPT/Codex-oriented variant with stronger layout variance and motion enforcement. |
| `image-to-code-skill` | `image-to-code` | Image-first website workflow: generate references, analyze them, then implement the frontend. |
| `redesign-skill` | `redesign-existing-projects` | Existing frontend projects that need audit-first visual cleanup. |
| `soft-skill` | `high-end-visual-design` | Calm, polished, premium UI direction. |
| `minimalist-skill` | `minimalist-ui` | Quiet editorial/product UI with restrained structure. |
| `brutalist-skill` | `industrial-brutalist-ui` | Hard industrial, Swiss, tactical, or terminal-like visual systems. |
| `stitch-skill` | `stitch-design-taste` | Google Stitch-oriented design-system instructions and optional `DESIGN.md` output. |
| `output-skill` | `full-output-enforcement` | Cases where an agent keeps truncating, hand-waving, or leaving placeholders. |
| `imagegen-frontend-web` | `imagegen-frontend-web` | Generate premium website section references as images only. |
| `imagegen-frontend-mobile` | `imagegen-frontend-mobile` | Generate mobile app screen or flow references as images only. |
| `brandkit` | `brandkit` | Generate logo, identity, palette, and brand-system boards as images only. |

## Gallery

The included upstream example shows the type of frontend polish these skills
are meant to push agents toward: clearer composition, stronger hierarchy, and
more deliberate visual rhythm.

<p>
  <img src="examples/floria-top.webp" alt="Taste Skill frontend example top section" width="48%">
  <img src="examples/floria-bottom.webp" alt="Taste Skill frontend example lower section" width="48%">
</p>

Full example image:
[examples/floria-full.webp](examples/floria-full.webp)

## Use The Skills

Clone this adapted repository:

```bash
git clone git@github.com:JasonLn0711/codex-skill-ui-taste-skill.git
cd codex-skill-ui-taste-skill
```

Install the full skill bundle with the Agent Skills CLI:

```bash
npx skills add https://github.com/JasonLn0711/codex-skill-ui-taste-skill
```

Install one skill by its install name:

```bash
npx skills add https://github.com/JasonLn0711/codex-skill-ui-taste-skill --skill "design-taste-frontend"
```

Use a skill in a Codex request:

```text
Use $design-taste-frontend redesign this landing page. Keep the existing brand
copy, improve spacing, hierarchy, mobile layout, and button contrast.
```

Use the image-first workflow:

```text
Use $image-to-code for this marketing site. Generate section references first,
analyze them, then implement the page to match the chosen direction.
```

Use an image-generation skill only:

```text
Use $imagegen-frontend-web to create six separate horizontal reference images
for a premium research-lab website: hero, trust, method, proof, workflow, CTA.
Do not write code yet.
```

For local shell lookup, this repo also includes `skill.sh`:

```bash
source ./skill.sh taste-skill
source ./skill.sh image-to-code-skill
source ./skill.sh brandkit
```

## Working Rules

Use this repo as a frontend taste control layer, not as decorative prompt
padding. A good run should produce a clear design read, a coherent visual
system, complete responsive states, and a final UI that matches the task
instead of the agent's default style.

Core rules:

- Read the brief before choosing a visual direction.
- Match the audience and product category before applying a style.
- Prefer official design-system packages when the brief clearly names one.
- Use image-generation skills for references, not as a substitute for code.
- Keep implementation skills and image-only skills separate.
- Preserve v1 only for backward compatibility.
- Treat `CHANGELOG.md` as the update record for skill behavior changes.
- Keep upstream attribution visible when adapting or publishing.

Quality failure signals:

- The UI looks like a generic AI SaaS template.
- Every section repeats the same centered text plus three-card grid.
- The page claims motion but ships static or broken interactions.
- The design uses random accent colors across sections.
- Buttons, nav text, or image overlays fail contrast or readability.
- The agent skips requested sections or leaves placeholder comments.

## Repository Layout

```text
.
|-- README.md
|-- CHANGELOG.md
|-- LICENSE
|-- skill.sh
|-- assets/
|   |-- readme-banner.png
|   `-- taste-skill-logo.webp
|-- examples/
|   |-- floria-full.webp
|   |-- floria-top.webp
|   `-- floria-bottom.webp
|-- research/
|   `-- laziness/
`-- skills/
    |-- brandkit/
    |-- brutalist-skill/
    |-- gpt-tasteskill/
    |-- image-to-code-skill/
    |-- imagegen-frontend-mobile/
    |-- imagegen-frontend-web/
    |-- minimalist-skill/
    |-- output-skill/
    |-- redesign-skill/
    |-- soft-skill/
    |-- stitch-skill/
    |-- taste-skill/
    `-- taste-skill-v1/
```

## Origin And Adaptation

This repository is adapted from the original Taste Skill project:
[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill).

The upstream project defines the anti-slop frontend skill set, install names,
example assets, research notes, and the v2 experimental direction for
`design-taste-frontend`.

This adapted version keeps the core skill bundle while adding a Jason-facing
README structure that makes the repo easier to use as a local Codex skill
library:

- Clear operating scope for the adapted repo.
- Skill map organized by task.
- Jason repository install commands.
- Explicit working rules for agent use.
- Separated upstream attribution and adapter ownership.

## Attribution

- Original project: [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill), created by Leonxlnx.
- Adapted by: Jason-C.S. / [JasonLn0711](https://github.com/JasonLn0711)
- Contact: <JasonLn0711@users.noreply.github.com>

## License

MIT License. See [LICENSE](LICENSE).
