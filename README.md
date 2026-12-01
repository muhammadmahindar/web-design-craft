# web-design-craft

An agent skill for designing, building, critiquing and polishing web interfaces that look deliberately crafted rather than AI-generated.

Ask for a page, and the skill runs the whole craft process without you naming any of it: a brief, a written plan, a fresh-eyes review of that plan before any code exists, a build on shadcn/ui and Tailwind CSS v4 against bundled rulebooks, a render check at phone, tablet and desktop widths, and a second fresh-eyes review of the result.

## What's bundled

| Source | What it contributes |
|---|---|
| [shadcn/ui](https://ui.shadcn.com) (official skill) | The default component layer: CLI, component selection, composition, forms, icons and theming rules |
| [Tailwind CSS v4](https://tailwindcss.com) | The default styling layer: `@theme` tokens, the shadcn variable bridge, dark mode (a guide written for this skill) |
| [Impeccable](https://github.com/pbakaus/impeccable) | Surface modes, the craft floor and its bans, playbooks for typography, layout, color, motion, hardening, responsiveness, performance and polish |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | An offline search tool over product patterns, 141 UX rules, stack guidelines, charts and icons |
| [Chrome Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) | 214 guides for native HTML/CSS/JS patterns with Baseline status and fallbacks |
| [Vercel agent skills](https://github.com/vercel-labs/agent-skills) | React/Next.js performance rules, composition patterns, view transitions, React Native rules, Web Interface Guidelines, writing guidelines |
| [Anthropic design plugin](https://github.com/anthropics/knowledge-work-plugins/tree/main/design) | Critique, accessibility review, UX copy, handoff, design systems, research synthesis |
| [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model) | Reviewer personas for the two fresh-context reviews |

Everything is read from `skills/web-design-craft/references/`, so the guidance works offline. Building with shadcn needs network for `npx shadcn` and `npm install`.

## How it works

| Gate | What happens |
|---|---|
| G1 Brief | Audience, surface mode (Persuade, Operate, Read, Experience), the page's one job, constraints, stack, and the facts you supplied |
| G2 Plan | A direction taken from what's being built: UI UX Pro Max reads the product type and suits a style family to it, Impeccable sets the quality bar and vetoes AI-slop treatments. Imagery is decided up front. Tokens are mapped onto shadcn's variables; sections, components and the guides each feature needs are written to `design-plan.md` |
| G3 Goldfish on the plan | A reviewer with no memory of the conversation paraphrases the plan and checks it for category defaults, fit and appeal for this kind of product, scope creep, invented claims and contrast before any code exists |
| G4 Build | Required reading per feature (Tailwind, shadcn rules, Impeccable playbooks, Modern Web Guidance, Vercel rules). The tokens and first screen are built first and checked by a fresh reviewer before the rest is built on themed shadcn components |
| G5 Render and measure | `scripts/render_check.py` screenshots 375/768/1280px in light and dark, and reports overflow, errors, heading structure, small targets, failed fonts, slop tells and stock Tailwind classes |
| G6 Goldfish on the result | A fresh visual reviewer each round until a round is clean (three at most), then one fresh code reviewer. Severity is judged by what a visitor would notice. Every finding is fixed, contested with evidence, or escalated to you |
| G7 Deliver | Direction, what the reviews changed, open trade-offs, and a list of every source applied |

Default stack: shadcn/ui on Tailwind CSS v4, with Next.js for marketing sites and Vite for app screens. An existing project keeps its own stack, and a request for a single HTML file uses Tailwind's browser build. The skill themes shadcn from the chosen direction, because untouched shadcn defaults are now an AI look of their own.

It also covers design critiques, code audits, UX copy and developer handoff specs.

## Install

**Claude Code (plugin marketplace)**

```
/plugin marketplace add muhammadmahindar/web-design-craft
/plugin install web-design-craft@web-design-craft
```

**Skills CLI (Claude Code, Cursor, Codex and other agents)**

```
npx skills add muhammadmahindar/web-design-craft
```

**Manual:** copy `skills/web-design-craft/` into your agent's skills folder (for Claude Code, `~/.claude/skills/`).

The render check needs Python Playwright: `pip install playwright && playwright install chromium`. The UI UX Pro Max search tool needs only Python 3.

## Usage

The skill triggers on its own for UI work. For example:

- "Build a landing page for a small coffee roaster that sells beans by subscription."
- "Make a React screen for credit analysts to track loan applications through review stages."
- "Here's our landing page. It feels generic. Critique it and fix the worst problems."
- "Write the empty state and error messages for this upload form."

## Tests

`skills/web-design-craft/evals/` holds test cases in the `claude plugin eval` layout.

## License and credits

Apache-2.0 for this project's own files. Bundled files keep their upstream licenses (Apache-2.0 or MIT); see [NOTICE](NOTICE) for what was copied from where, at which commit, and each folder's LICENSE file. This project is not affiliated with or endorsed by any of the bundled projects.
