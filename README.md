# web-design-craft

An agent skill for designing, building, critiquing and polishing web interfaces that look deliberately crafted rather than AI-generated.

It merges six open-source projects into one workflow:

| Source | What it contributes |
|---|---|
| [Impeccable](https://github.com/pbakaus/impeccable) | Surface modes, the "visual world" method, the craft floor, the AI-slop tell catalog |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Priority order for UX rules, product-type reasoning, pre-delivery checklist |
| [Chrome Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) | Modern CSS architecture, native HTML primitives, Baseline fallback policy, accessibility |
| [Vercel agent skills](https://github.com/vercel-labs/agent-skills) | React/Next.js performance priorities, composition patterns, Web Interface Guidelines |
| [Anthropic design plugin](https://github.com/anthropics/knowledge-work-plugins/tree/main/design) | Critique framework, UX copy patterns, handoff specs, accessibility review |
| [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model) | Build with full context, review with fresh eyes, resolve findings with evidence |

## What it does

1. **Brief first.** Audience, surface mode (Persuade, Operate, Read, Experience), the one job of the page, constraints and stack.
2. **Choose a visual world** from the audience's own world instead of the category default.
3. **Build to the system:** tokens, typography, color, motion and modern platform features (`<dialog>`, `popover`, container queries, `@starting-style`), with an accessibility floor.
4. **Look and measure:** render at phone, tablet and desktop widths, check for overflow, exercise the controls.
5. **Goldfish review:** a fresh-context reviewer critiques the result against a rubric; findings are fixed, contested with evidence, or escalated to the user.

It also covers design critiques, code audits, UX copy, developer handoff specs and React/Next.js rules, all in one self-contained `SKILL.md`.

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

**Manual:** copy `skills/web-design-craft/` into your agent's skills folder (for Claude Code, `~/.claude/skills/`), or zip that folder and upload it as a custom skill in Claude.

## Usage

The skill triggers on its own for UI work. Some example requests:

- "Build a landing page for a small coffee roaster that sells beans by subscription."
- "Make a React screen for credit analysts to track loan applications through review stages."
- "Here's our landing page. It feels generic. Critique it and fix the worst problems."
- "Write the empty state and error messages for this upload form."

## Optional upstream tools

When your environment can run npm packages, the skill can also use `npx modern-web-guidance` (platform guides with Baseline data) and `npx impeccable detect` (deterministic slop checks). Neither is required.

## License and credits

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). The guidance is distilled and rewritten from the projects above, each under its own license; this project is not affiliated with or endorsed by any of them.
