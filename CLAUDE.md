# web-design-craft: project notes for Claude Code

## What this repo is

A Claude Code plugin (and skills.sh-compatible repo) shipping one agent skill, `skills/web-design-craft/SKILL.md`. Since v2.0.0 the skill is a router: it runs seven gates (brief, plan, goldfish review of the plan, build, render and measure, goldfish review of the result, deliver) and tells Claude which bundled reference files to read at each gate, so users never have to name a source. The default build stack is shadcn/ui on Tailwind CSS v4, themed from a chosen visual world.

Layout:
- `skills/web-design-craft/SKILL.md`: the router and the always-loaded build defaults (about 360 lines; keep it under 500)
- `skills/web-design-craft/references/<source>/`: bundled upstream files, each folder with its license. These are reference files, not skills: none is named `SKILL.md` (upstream skill files are renamed `UPSTREAM-SKILL.md`) so they don't trigger on their own or compete with `web-design-craft`
- `skills/web-design-craft/scripts/render_check.py`: Playwright screenshots at 375/768/1280 plus dark, with mechanical checks (overflow, errors, headings, targets, fonts, slop tells, stock Tailwind classes)
- `skills/web-design-craft/evals/`: test cases in the `claude plugin eval` layout
- `tools/build_mwg_index.py`: regenerates `references/modern-web-guidance/INDEX.md` after refreshing the guides
- `.claude-plugin/plugin.json` and `marketplace.json`: plugin manifest; the repo root is the plugin (`"source": "./"`)
- `README.md`, `LICENSE` (Apache-2.0), `NOTICE` (every copied file, its source and commit)
- `web-design-craft-workspace/` (git-ignored): test run outputs

## Bundled sources

| Source | Commit | License | Folder |
|---|---|---|---|
| https://github.com/shadcn-ui/ui (skills/shadcn) | c1ead5c | MIT (c) 2023 shadcn | `references/shadcn/` |
| Tailwind CSS v4 docs | v4.3 docs | docs unlicensed, so nothing copied | `references/tailwind/tailwind-v4.md` (original writing) |
| https://github.com/pbakaus/impeccable | f203ac0 | Apache-2.0 | `references/impeccable/` (24 reference files) |
| https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | b9f48bb | MIT (c) 2024 Next Level Builder | `references/ui-ux-pro-max/` (search tool + data) |
| https://github.com/GoogleChrome/modern-web-guidance | 9eb7c28 | Apache-2.0 | `references/modern-web-guidance/` (214 guides) |
| https://github.com/vercel-labs/agent-skills (+ web-interface-guidelines 434b7f9, writing-guidelines 83e2316) | 5a37a63 | MIT | `references/vercel/` |
| https://github.com/anthropics/knowledge-work-plugins/tree/main/design | 0f94653 | Apache-2.0 | `references/anthropic-design/` |
| https://github.com/google/elephant-goldfish-model | d306fb1 | Apache-2.0 | `references/egm/` (reviewer personas) |

Deliberately not bundled: Vercel's deploy-to-vercel, vercel-cli-with-tokens and vercel-optimize (deployment and billing, not design guidance); shadcn's migrate-radix-to-base; impeccable references that only work with its binary (new-work, new-work-comp, critique, live, hooks, doctor, generate and others). SKILL.md has a substitution table for the upstream commands the bundled files mention.

## Maintaining the bundle

- Refreshing a source: re-copy its files, update the commit in `NOTICE` and the table above, rerun `tools/build_mwg_index.py` if the guides changed, and check that every path SKILL.md mentions still exists.
- Copied files carry license duties: keep each folder's LICENSE, add the MIT notice text for MIT sources, keep Apache NOTICE content, and record anything new in `NOTICE`.
- Never name a bundled file `SKILL.md`.
- Bump `version` in both `.claude-plugin` files when the plugin changes.

## Testing

Run test cases from `skills/web-design-craft/evals/` by following the skill in a fresh subagent, with outputs in `web-design-craft-workspace/iteration-N/<case>/`. Cases: coffee-roaster-landing, analyst-review-queue-react, critique-fix-generic-saas, hive-landing-rebuild (rebuilds https://www.get-hive.ai/).

Bugs earlier tests caught, now rules in SKILL.md: a missing `box-sizing` made buttons too tall; `tabular-nums` on `body` widened punctuation in prices; decorative tags and long emails caused mobile overflow; template strings produced duplicated copy; a near-invented marketing claim.

## Status

- Commits on `main`: `cf686d4` (skill v1) and `77f6603` (this file, first version). The v2 changes are uncommitted until the user asks.
- GitHub repo `muhammadmahindar/web-design-craft` exists (public, empty). `origin` is set; push with your own git credentials: `git push -u origin main`.
