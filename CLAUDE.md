# web-design-craft: project notes for Claude Code

## What this repo is

A Claude Code plugin (and skills.sh-compatible repo) shipping one agent skill, `skills/web-design-craft/SKILL.md`. It merges six design sources into a single workflow: brief, visual world, build, render-and-measure, goldfish review, resolve.

Layout:
- `skills/web-design-craft/SKILL.md`: the skill (about 430 lines, self-contained, no bundled files yet)
- `.claude-plugin/plugin.json` and `marketplace.json`: plugin manifest; the repo root is the plugin (`"source": "./"`)
- `README.md`: install and usage
- `LICENSE` (Apache-2.0) and `NOTICE` (credits for the six sources, with upstream commit hashes)

## Sources the skill was distilled from

| Source | Upstream commit | License |
|---|---|---|
| https://github.com/pbakaus/impeccable | f203ac0 | Apache-2.0 |
| https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | b9f48bb | MIT (Copyright (c) 2024 Next Level Builder) |
| https://github.com/GoogleChrome/modern-web-guidance | 9eb7c28 | Apache-2.0 |
| https://github.com/vercel-labs/agent-skills | 5a37a63 | MIT (declared in skill metadata) |
| https://github.com/anthropics/knowledge-work-plugins/tree/main/design | 0f94653 | Apache-2.0 |
| https://github.com/google/elephant-goldfish-model | d306fb1 | Apache-2.0 |

The current SKILL.md is rewritten guidance, not copied files.

## If you bundle upstream skills or files

- Put each bundled skill in its own folder under `skills/` (the plugin exposes every `skills/*/SKILL.md`). Large reference material belongs in `skills/<name>/references/`, linked from SKILL.md with a note on when to read it.
- Copied files carry license duties: keep upstream copyright and license headers, add the MIT notice text for MIT sources, and keep Apache NOTICE content. Update `NOTICE` for anything copied verbatim, and record the upstream commit.
- Watch trigger overlap. If upstream skills (for example `impeccable`, `ui-ux-pro-max`, `web-design-guidelines`) are bundled next to `web-design-craft`, their descriptions compete for the same requests. Either make `web-design-craft` the router that tells Claude when to read the others, or narrow their descriptions.
- Some upstream skills depend on tools: impeccable ships a CLI/binary (`npx impeccable`), ui-ux-pro-max needs Python plus its CSV data, and modern-web-guidance is an `npx` search CLI. Bundling the SKILL.md without those tools leaves broken instructions.
- Bump `version` in both `.claude-plugin` files when the plugin changes.

## How the skill was tested

Three prompts, built by following the skill and rendered with Playwright and Chrome at 375, 768 and 1280px in light and dark mode:
1. A landing page for a KL specialty coffee roaster (Persuade mode)
2. A React review queue for credit analysts (Operate mode)
3. Critique and fix of a deliberately generic purple-gradient SaaS page

Bugs the tests caught, all now rules in SKILL.md: a missing `box-sizing` made buttons too tall; `tabular-nums` on `body` widened punctuation in prices; decorative tags and long emails caused mobile overflow; template strings produced duplicated copy; and there was a near-invented marketing claim. The overflow and screenshot check is the Python snippet in SKILL.md section 7; reuse it for new tests.

## Status

- Local commit `cf686d4` ("Add web-design-craft skill") plus this file.
- GitHub repo `muhammadmahindar/web-design-craft` exists (public, empty). `origin` is set; push with your own git credentials: `git push -u origin main`.
