---
name: web-design-craft
description: Design, build, critique and polish web interfaces so they look deliberately crafted rather than AI-generated - landing pages, dashboards, app screens, components, forms, design systems and React/Next.js UIs. Merges Impeccable and UI UX Pro Max (anti-AI-slop taste), Chrome Modern Web Guidance (modern HTML/CSS/JS), Vercel agent skills (React performance, composition, web interface rules), Anthropic's design plugin (critique, UX copy, handoff, accessibility) and the Elephant-Goldfish fresh-eyes review loop. Use this whenever the user asks to build, redesign, restyle, polish, review, critique or audit any UI, page, screen or component, writes frontend HTML/CSS/React, or says a design looks generic, bland, templated or AI-made, even if they never say the word design.
---

# Web Design Craft

One skill for building interfaces that a stranger would not guess were generated. It combines six sources into a single workflow:

| Source | What it contributes here |
|---|---|
| Impeccable (pbakaus/impeccable) | Surface modes, the "visual world" method, the craft floor, the AI-slop tell catalog |
| UI UX Pro Max (nextlevelbuilder) | Priority order for UX rules, product-type reasoning, pre-delivery checklist |
| Chrome Modern Web Guidance (GoogleChrome) | Modern CSS architecture, native HTML primitives, Baseline fallback policy, accessibility rules |
| Vercel agent skills | React/Next.js performance priorities, composition patterns, Web Interface Guidelines |
| Anthropic design plugin | Critique framework, UX copy patterns, handoff specs, accessibility review |
| Elephant-Goldfish Model (google) | Build with full context, review with fresh eyes, resolve findings with evidence |

The core belief: models drift to the statistical middle. Every unforced choice (font, palette, layout, copy) lands on the same defaults, and those defaults are what make UI read as "AI-made". This skill makes each of those choices deliberate, then checks the result with eyes that have not seen the reasoning.

## 1. Route the request

Pick the path that matches what was asked, and do only that path.

| Request | Path |
|---|---|
| New page, screen, site or redesign | Full workflow (sections 2-7) |
| Change part of an existing UI ("make the pricing cards bolder", "fix the spacing") | Refinement: read the existing code and tokens, keep the identity, change only the target, then run the craft floor (section 5) |
| "Review / critique / what do you think of this" | Critique (section 8). Don't edit unless asked. |
| "Audit this code / check accessibility" | Code audit (section 8) |
| Button labels, errors, empty states, onboarding text | UX copy (section 9) |
| "Spec this for the developers" | Handoff (section 10) |

**Refinement preserves, redesign replaces.** In a refinement keep the incumbent look, behavior, copy and everything outside scope; ask before replacing factual copy or adding claims. In a redesign keep product truth, content, function and constraints, but treat the old look as evidence of what not to repeat. Never split the difference by polishing a look the user asked to replace.

## 2. Elephant phase: write the brief before any code

The building agent holds the context (the "elephant"). Before writing markup, settle a short brief. Infer what you can from the request, the codebase and any existing DESIGN.md / tokens / brand files; ask only for what you genuinely cannot infer, in one message.

```
Who:        the audience and the real scene of use (where, when, on what device, in what light)
Mode:       Persuade | Operate | Read | Experience (see below)
Job:        the one thing this surface must achieve, and what it must prove in the first viewport
World:      the visual world chosen in section 3, in one line
Constraints: brand assets, required content, browser support, stack, deadline
Stack:      detected from the project (package.json, framework files); never assume one
```

**The brief wins.** If the user pins an aesthetic, era, font, palette or reference, honor it even when it appears in the slop catalog below. Steering a clear brief toward your own taste is a failure, not a fix.

### Surface modes

The mode describes what success looks like for the visitor, and it sets how much ambition to spend. Choose it from the surface, not the company: a developer tool's landing page is still Persuade; a fashion brand's docs are still Read.

- **Persuade** - landing pages, marketing, pricing, campaigns. The visitor decides and acts. Full commitment: a distinct point of view, real imagery, one memorable moment.
- **Operate** - dashboards, admin, editors, settings, internal tools. The visitor completes tasks. Scanability, density, consistency and familiar patterns outrank expression; the brand lives in precise details (type, numerals, focus states, empty states).
- **Read** - docs, articles, help, changelogs. The visitor understands something. Structure for comprehension, then make reading pleasant: measure, rhythm, navigation.
- **Experience** - portfolios, galleries, showcases. The work leads from the first viewport and the interface recedes.

## 3. Choose a visual world (the anti-default method)

Skip this section for refinements; the incumbent world stands.

1. **Name the rut.** Write down the page this category always ships (for a SaaS: purple gradient hero, three icon cards, logo strip, pricing table) and its predictable opposite. Both are off the table unless the brief asks for them.
2. **Mine the audience's world, not the tool.** List five to seven concrete things the audience knows by heart: printed matter, places, rituals, signage, publications, data graphics, objects. Ask "what would this be as a physical object?" and "what did this world look like before the web?". For each, note its ground color, its type voice and its one signature trait. If most candidates come from one material family, keep digging.
   - On Operate/Read surfaces, avoid costuming the UI as the instrument the user operates (a fake terminal for developers, a fake cockpit for analysts). Draw on the audience's graphic traditions instead.
3. **Commit to one** and derive the system from it: palette, type pairing, shape language, texture, motion character, imagery. Record it as tokens (section 4) so later screens stay consistent.
4. **Choose light or dark from the use scene** (who, where, what ambient light), never from the category ("dev tools are dark").

Product cues that usually hold (the brief overrides them):

| Product | Lean toward |
|---|---|
| Finance, banking, insurance | Trust through restraint: strong hierarchy, tabular numerals, sober accent, plain-language copy, no hype motion |
| B2B tools, dashboards | Operate mode: density, neutral surfaces, one accent reserved for action and state |
| E-commerce | Product imagery leads; type and color recede; fast, clear purchase path |
| Health, wellness | Calm palette, high legibility, generous spacing, reassuring copy |
| Editorial, docs | Read mode: excellent measure and rhythm, minimal chrome |
| Portfolio, creative | Experience mode: let the work fill the first viewport |
| Kids, games, consumer fun | Bolder color and motion are earned here, still with real contrast |

## 4. Build to the system

### Tokens first

Define custom properties on `:root` and use them everywhere; avoid literal colors and sizes inside components (trivial values like `0` or `transparent` are fine). Scale the tiers to the project: a one-off demo needs one tier; a product needs literal -> semantic -> UI -> component tokens. Check for existing token names before inventing new ones.

```css
@layer reset, base, tokens, components, utilities;
@layer tokens {
  :root {
    color-scheme: light dark;
    --ink: oklch(22% 0.02 250);           /* text, tinted toward the brand hue, never pure gray */
    --paper: oklch(98.5% 0.004 250);      /* a ground chosen from the world, not reflexive cream */
    --accent: oklch(58% 0.16 35);         /* used sparingly: actions and state */
    --accent-soft: color-mix(in oklab, var(--accent), var(--paper) 85%);
    --font-display: "Your Display Face", serif;
    --font-text: "Your Text Face", system-ui, sans-serif;
    --step-0: 1rem;  --step-1: 1.25rem;  --step-2: 1.563rem;  --step-3: clamp(1.95rem, 1.4rem + 2.2vw, 3.05rem);
    --space-1: .25rem; --space-2: .5rem; --space-3: 1rem; --space-4: 1.5rem; --space-5: 3rem; --space-6: 6rem;
    --radius-s: 4px; --radius-m: 10px;
    --shadow-1: 0 1px 2px oklch(0% 0 0 / .08), 0 4px 12px oklch(0% 0 0 / .06);
    --ease-out: cubic-bezier(.16, 1, .3, 1);
  }
}
```

### Typography

- Pair a display face with real character and a workhorse text face. Load real fonts (self-hosted or a font service); a system face as the display voice of a branded page reads as unfinished.
- Make the scale obvious: at least a 1.25x step between heading and body roles, with weight changes reinforcing it.
- Body measure 60-75 characters (`max-inline-size: 65ch`), unitless `line-height` around 1.5 for body, tighter (1.05-1.2) for display.
- Sizes in `rem`, never `px`. Fluid display sizes with `clamp(min-rem, rem + vw, max-rem)`, keeping max at most 2.5x min so browser zoom can still reach 200%.
- `text-wrap: balance` on headings, `text-wrap: pretty` on body paragraphs (not on `*`). No justified text unless `hyphens: auto` and `lang` are set.
- Don't track display type tighter than about -0.04em; don't widen tracking on body text; uppercase only for short labels.
- Never set a fixed `height` on anything that contains text; use `min-block-size` so text spacing and zoom don't clip.
- `font-variant-numeric: tabular-nums` where digits must line up: counters, timers, columns of figures. Apply it to those elements, not to `body`: in many fonts tabular figures also widen commas, periods and colons, so prose and amounts like "RM 4.8M" come out gappy. Check a rendered number before committing.
- Check where display lines break. An emphasized phrase in a headline should start its own line (`display: block`) rather than begin mid-line.

### Color

- One committed palette: a neutral ramp tinted toward the brand hue, one accent, semantic success/warning/danger colors. Use the accent sparingly so it keeps meaning.
- Contrast: 4.5:1 for body text, 3:1 for large text, icons, input borders, focus indicators and other component boundaries.
- On colored surfaces, tint secondary text from that surface's hue (or use near-white/near-black); gray text on color looks washed out.
- Never use color alone for state; pair it with an icon, text or shape.
- Generate tints with `color-mix(in oklab, ...)` toward white/black or the paper color. Don't mix neutrals in `oklch` (low-chroma colors can shift pink in Chromium), and don't rely on changing only the `oklch` lightness channel (no gamut mapping yet).
- Support `prefers-color-scheme` with `color-scheme` set so native controls match, and give tokens `@media (forced-colors: active)` fallbacks with system colors (`CanvasText`, `LinkText`, `Highlight`) where you rely on shadows or gradients to show boundaries.

### Space, shape and depth

- Vary spacing deliberately: tight inside groups, generous between groups, more space above a heading than below it. One spacing value everywhere reads as machine-made.
- A consistent radius scale. Shadows have an offset and a soft blur and come from one elevation scale.
- Prefer spacing, type and dividers over boxes. Cards are a container of last resort, and never nest cards.

### Theme the parts you didn't draw

The cheapest signal that a page was designed rather than assembled: style `::selection`, `caret-color`, `accent-color` for native checkboxes/radios/ranges, `scrollbar-color`, `:focus-visible` rings, `text-underline-offset` and link underlines, plus `<meta name="theme-color">` matching the page background.

### Icons and imagery

- One icon library, one stroke weight, one style per hierarchy level (don't mix filled and outline at the same level). No emoji standing in for icons.
- Real imagery or none. Don't build hero illustrations from piles of SVG circles and rectangles; don't ship empty or placeholder `src`; don't bury an image under a near-opaque gradient.
- Images get `width`/`height` or `aspect-ratio`; below-the-fold images get `loading="lazy"`; the hero image gets `fetchpriority="high"`.

### Motion

- One authored moment per view beats scattered effects. Don't give every section the same fade-up entrance.
- Animate `transform` and `opacity` (plus `clip-path`, `filter`, `backdrop-filter` when smooth); never `transition: all`. Exponential ease-out (quart/quint/expo); no bounce or elastic easing.
- Micro-interactions around 150-250ms; exits faster than entrances (about two-thirds); list stagger 30-50ms per item.
- Elements start visible. A reveal must never leave content at `opacity: 0` if a script fails.
- Respect reduced motion per rule, not with a global `0.01ms` hack: opt in with `@media (prefers-reduced-motion: no-preference)` when the animation is purely decorative; use `@media (prefers-reduced-motion: reduce)` to soften parameters when the motion carries meaning. Keep color and opacity transitions.
- Auto-moving content that lasts more than five seconds needs a visible pause control. Nothing flashes more than three times per second.

## 5. Modern platform defaults (and the craft floor)

### CSS architecture

- Declare `@layer` order up front; use `:where()` to keep incidental selectors at zero specificity. No BEM needed for specificity management.
- Reset specific elements (`body`, headings, `figure`, `fieldset`...) rather than styling everything through `*`. The one `*` rule worth having is `box-sizing: border-box`, kept in the lowest layer: without it, `min-block-size` plus padding makes buttons and inputs taller than intended.
- Express intent: `li:not(:last-child)` instead of setting then undoing; `button:hover:not(:disabled)` so rule order can't break states.
- `:has()` for parent-from-child state instead of JS-managed classes; `@scope` when proximity should win; native nesting for grouping.
- Prefer built-ins over variables: `currentColor`, `inherit`, `em`, container units. Use logical properties where the layout should flip in right-to-left languages, physical ones where it shouldn't.

### Layout and responsiveness

- Container queries (`container-type: inline-size`, `@container`, `cqi` units) so components adapt to the space they get; media queries for page-level structure.
- `dvh`/`svh` instead of `vh` on mobile; `env(safe-area-inset-*)` for full-bleed layouts.
- Grid and flex over JS measurement. Use `minmax(0, 1fr)` rather than bare `1fr` for tracks holding text, give flex children `min-inline-size: 0`, and let emails, URLs and IDs wrap with `overflow-wrap: anywhere`; one long string otherwise blows out the whole layout on phones.
- Wide data tables: wrap them in a focusable, labeled scroll region with a visible scroll affordance (edge shadows), make the first column sticky, and put the columns people decide on first.
- Decorative elements that hang outside their box (ribbons, tags, offset shapes) need a clipping ancestor (`overflow-x: clip`) or a smaller offset on narrow screens.
- No horizontal scroll at 320px wide; text reflows at 200% zoom. Never disable zoom in the viewport meta.
- Keep sticky bars to one compact row (well under 12% of the viewport); consider hiding the header while scrolling down. Don't open modals, newsletter prompts or interstitials on page load.

### Native primitives before JavaScript

Reach for the platform first, then adapt it to the framework:

- `<dialog>` with `showModal()` for modal tasks (focus trapping and Esc come free); use a blocking dialog only for consequential actions.
- The `popover` attribute with `popovertarget` (or `commandfor`/`command`) for menus, tooltips and overflow actions: top layer, light dismiss and Esc without z-index fights.
- `<details>`/`<summary>` for FAQs and secondary content.
- CSS anchor positioning for tooltips and dropdowns; view transitions for state and page changes; scroll-driven animations (`animation-timeline`) for scroll effects; `@starting-style` with `transition-behavior: allow-discrete` for entry/exit of `display:none` and top-layer elements.

**Baseline policy.** Features that are Baseline "widely available" can be used without fallbacks. For newer or limited features, feature-detect (`@supports`, `'popover' in HTMLElement.prototype`) and provide a graceful fallback, unless the user has stated their own browser-support policy. Load polyfills only when the feature is missing.

### Accessibility floor

- Landmarks (`header`, `nav`, `main`, `footer`), one `h1`, no skipped heading levels, real lists and tables, `lang` on `<html>`, a unique `<title>`.
- Native elements before ARIA: `<button>` for actions, `<a href>` for navigation, never a clickable `<div>`.
- Every input has a visible `<label for>`; placeholders are examples, not labels; hints and errors connect with `aria-describedby`.
- Visible `:focus-visible` indicators with 3:1 contrast; never remove outlines without a replacement; sticky UI must not cover the focused element.
- Pointer targets at least 24x24 CSS px, primary touch targets about 44x44, with spacing between them.
- Icon-only buttons get an accessible name; decorative icons get `aria-hidden="true"`; meaningful images get alt text.
- Async messages (toasts, validation) announce through `aria-live="polite"` without stealing focus. Drag, swipe and gesture actions have a button or keyboard alternative.

### Forms

Correct `type`, `inputmode`, `name` and `autocomplete` on every field; never block paste; validate after the user leaves a field, not while typing; show errors inline beside the field, clear them as soon as the value is valid, and on a failed submit focus the first error (or a linked error summary). Keep the submit button enabled until the request starts, then show progress. Keep the user's input on error, and warn before leaving with unsaved changes.

### The craft floor (check on the rendered result, not in your head)

Run these together on each look at the render:

- **Contrast** of body, placeholder and secondary text; text on images and colored surfaces.
- **Hierarchy**: the eye lands on the right thing first; scale steps are obvious.
- **Spacing rhythm** and heading proximity; no text touching container or viewport edges.
- **Type**: measure, stragglers (one-word last lines), overflow with real copy at every width.
- **States**: hover, focus, active, disabled, loading, error, empty, and very long or missing content.
- **Browser surfaces** themed (selection, caret, scrollbars, focus, underlines, numerals).
- **Coverage**: every requirement in the brief is present and findable within seconds.

## 6. The AI-slop catalog

Each item below is a default that generators reach for when nothing forces a choice. They are not illegal: a brief can ask for any of them. But if one appears and the brief did not ask for it, you were not deciding. Rewrite the element instead of softening it.

**Color and surface**
- Purple-to-blue or violet gradients; cyan or neon ink on near-black. -> A palette derived from the chosen world.
- Warm cream/beige page background picked as the "tasteful" safe choice. -> A ground that comes from the world, or plain white/near-black.
- Gradient text on headings or metrics. -> Solid color; emphasis through weight and size.
- Colored glow shadows, zero-offset halos, radial "spotlight" blobs behind the hero. -> Neutral offset shadows from the elevation scale, or none.
- Frosted glass and blur as decoration. -> Blur only where it signals a layer above (sheets, modals).
- Hairline border plus wide soft shadow on every card in a row; decorative grid-line or stripe backgrounds. -> Plain surfaces, or a texture that belongs to the world.

**Layout and components**
- The feature grid of identical cards, each a rounded icon tile above a heading and two lines of text. -> Vary the structure; put icons inline with headings; use lists, tables or prose.
- Cards nested inside cards. -> Flatten with spacing, type and dividers.
- A colored stripe down one side of a rounded box (border-left, inset shadow), or a thick accent border on a rounded card. -> Full border, background tint or a leading label/icon.
- The hero-metric block (giant number, small label, three supporting stats). -> Show the real evidence: a screenshot, a quote, a table.
- Tiny uppercase kicker/eyebrow or pill chip above the headline; "01 / 02 / 03" section numbers. -> Let the heading carry its own weight. Treat kickers as banned unless the user explicitly asks; numbers only when the sequence matters.
- Everything centered; every section the same height and the same entrance animation; one spacing value everywhere.
- Pulsing "live" dots without live data, decorative blinking cursors, auto-scrolling marquees, hard 4px offset shadows outside a deliberate neobrutalist world, monospace used as a "technical" costume.
- Emoji as icons; hero illustrations assembled from primitive SVG shapes.

**Type**
- Overused faces chosen by reflex: Inter, Roboto, Geist, Plus Jakarta Sans, Space Grotesk, Fraunces (fine when the brand already uses them).
- An oversized italic serif headline as the hero; a full sentence blown up to display size; crushed negative tracking; a flat scale with less than 1.25x between levels.

**Copy**
- Buzzwords: streamline, empower, supercharge, unlock, seamless, world-class, enterprise-grade, next-generation, cutting-edge, revolutionize. -> A specific verb and noun saying what the product literally does.
- Manufactured cadence: "Not a tool. A platform." / "X. No Y." repeated across sections; em-dash saturation; calling things "theater".
- Generic CTAs ("Get started", "Learn more") everywhere; lorem ipsum or obviously fake testimonials and logos. -> Real or clearly placeholder content the user can swap.

**Quality failures that look generated**
- Low contrast, gray text on colored backgrounds, tight leading, lines over about 80 characters, cramped padding, body text flush to the viewport edge, headings floating closer to the previous block than their own content, skipped heading levels, text overflowing or overlapping, content stuck invisible after a failed reveal.

## 7. Look, then goldfish review, then resolve

### Look at it

Render the page and look at screenshots at about 375px, 768px and 1280px wide, plus dark mode if supported. If a headless browser is available (Playwright, Puppeteer, Chrome), use it; otherwise open the file in a browser tool. Batch your checks: fix everything one look reveals before looking again. Scan the result against the slop catalog and the craft floor.

Measure as well as look: at 375px, `document.documentElement.scrollWidth` must equal the viewport width. If it doesn't, list the elements whose right edge passes the viewport and fix the cause instead of hiding overflow on `body`. A minimal Playwright pass:

```python
from playwright.sync_api import sync_playwright
import pathlib, sys
url = pathlib.Path(sys.argv[1]).resolve().as_uri()
with sync_playwright() as p:
    b = p.chromium.launch()  # or executable_path="/usr/bin/google-chrome"
    for w, scheme in [(375, "light"), (768, "light"), (1280, "light"), (1280, "dark")]:
        pg = b.new_page(viewport={"width": w, "height": 900}, color_scheme=scheme)
        errors = []; pg.on("pageerror", lambda e: errors.append(str(e)))
        pg.goto(url); pg.wait_for_timeout(1200)
        sw, wide = pg.evaluate("""(() => {
          const vw = document.documentElement.clientWidth;
          const inScroller = el => { for (let a = el.parentElement; a && a !== document.body; a = a.parentElement)
            if (/auto|scroll|hidden|clip/.test(getComputedStyle(a).overflowX)) return true; return false; };
          const wide = [...document.querySelectorAll('body *')]
            .filter(e => e.getBoundingClientRect().right > vw + 1 && !inScroller(e))
            .map(e => e.tagName + '.' + e.className).slice(0, 8);
          return [document.documentElement.scrollWidth, wide];
        })()""")
        pg.screenshot(path=f"shot-{w}-{scheme}.png", full_page=True)
        print(w, scheme, "scrollWidth:", sw, "overflowing:", wide, "errors:", errors)
    b.close()
```

Then use it: click through the main controls, open and close dialogs with the keyboard, trigger the empty and error states, and read any text the interface generates from templates (summaries, counts, plurals). Stitched strings often produce copy like "whole beans, whole beans".

### Goldfish review (fresh eyes)

The agent that built the page cannot see its own defaults; it remembers what it meant, not what it made. So the review is done by a "goldfish": a reviewer with no memory of the conversation.

- **With a subagent tool:** spawn a fresh, read-only reviewer. Give it only the screenshots (or the rendered file path), the brief from section 2, and the rubric below. Do not pass your reasoning, the conversation, or your opinion of the work; that context is exactly what the review is meant to be free of.
- **Without one:** do a cold read. Look at the screenshots before re-reading any code, answer the rubric literally, and tell the user it was a self-review rather than an independent one. A same-context review is weaker; say so instead of implying otherwise.

Reviewer rubric:

1. **First two seconds.** What draws the eye first, and is that right? Is the purpose obvious? Would a stranger guess this was AI-generated? Name the specific tells.
2. **Brief fit.** Does it serve the stated audience, mode and job? Is every required element present and easy to find?
3. **Hierarchy and layout.** Reading order, emphasis, spacing rhythm, alignment, density for the mode.
4. **Consistency.** Tokens, type, radius, icons and component behavior applied evenly.
5. **Accessibility.** Contrast, focus visibility, target sizes, text size, labels, alt text.
6. **Copy.** Specific, human, consistent; no buzzwords or filler.

Each finding: severity (Blocker / Major / Nit), where it is, what is wrong, and a concrete fix.

### Resolve (back in the elephant's context)

Sort every finding into one bucket:

- **Fix** - the finding is valid. Change the design.
- **Contest** - the reviewer misread something. Cite evidence it could have seen: a line in the brief, an explicit user instruction, a visible element. "It was intentional" is not evidence.
- **Escalate** - it is a real trade-off only the user can decide (brand risk, content they must supply, a pinned choice the reviewer dislikes). Put it to the user; don't silently pick.
- **Decline** - a nit not worth changing. Note it.

Two guards: don't add things only to satisfy a reviewer who lacks context the real visitor would have; and never contest a comprehension gap. If a fresh reader can't tell what the page is for, the page is missing something.

**When to stop:** two consecutive rounds with no unsettled Blocker or Major findings, or three rounds at most. Then list any open findings by severity and ask the user how to proceed. Scale the loop to the work: a small refinement needs only the craft floor; a new page or redesign gets the full loop.

## 8. Critique and audit formats

### Design critique (screenshots, mockups, live pages)

Match the feedback to the stage: exploration gets direction-level notes, final polish gets details. Be specific ("the CTA competes with the nav for attention" not "the layout is confusing"), explain why, propose a fix, and say what works.

```markdown
## Design critique: [name]

**Overall impression** - one or two sentences: the strongest thing and the biggest opportunity.
**Generated-looking?** - yes/no, and which tells.

| Finding | Severity | Recommendation |
|---|---|---|
| ... | Blocker / Major / Nit | ... |

**Hierarchy** - what draws the eye first; reading flow; emphasis.
**Consistency** - type, spacing, color, components.
**Accessibility** - contrast, targets, readability, labels.
**What works** - two or three genuine strengths.
**Top three changes** - in priority order, each with why and how.
```

### Code audit (HTML/CSS/JSX files)

Group by file, one terse line per issue in `file:line - issue -> fix` form, no preamble, `✓ pass` for clean files. Order by the priority list below.

### Priority when rules compete

1. The user's brief and explicit choices
2. Accessibility (contrast, focus, labels, keyboard)
3. Touch and interaction (targets, feedback, no hover-only actions)
4. Performance (layout shift, image weight, main-thread work)
5. Style coherence with the chosen world
6. Layout and responsiveness
7. Typography and color
8. Motion
9. Forms and feedback
10. Navigation and state (URL reflects filters, tabs and pagination; back works)
11. Charts and data display (legends, labels, not color alone)

## 9. UX copy

Write the product's own language: clear, concise, consistent, useful, human. Active voice, second person, numerals for counts, the same term for the same thing everywhere.

- **Buttons and CTAs**: verb plus object, matching the outcome ("Save changes", "Download statement"), never "Submit" or "OK".
- **Errors**: what happened, why, and how to fix it ("Card declined by your bank. Try another card or contact your bank.").
- **Empty states**: what this area is, why it's empty, and the action that fills it.
- **Confirmations**: name the action and its consequence ("Delete 3 files? This can't be undone.") with action-labeled buttons ("Delete files" / "Keep files").
- **Loading**: say what is happening and end with an ellipsis character ("Saving…").
- Typography details: `…` not `...`, curly quotes, a non-breaking space between number and unit (`10&nbsp;MB`), `translate="no"` on brand names and code tokens.
- **Don't invent facts.** Statistics, prices, delivery times, customer counts, testimonials, guarantees and addresses come from the user. When the layout needs one you don't have, write a clearly marked placeholder and list it in your summary, or ask. A made-up "10x faster" is both slop and a liability.

When asked for copy, give a recommended version, two or three alternatives with the tone each suits, a one-line rationale, and localization notes (idioms, text expansion).

## 10. Developer handoff

When a design is ready for engineering, spec what a developer would otherwise guess, using token names rather than raw values and explaining the why behind non-obvious choices:

- Overview (what it does, who uses it) and layout grid with breakpoints
- Tokens used (name, value, usage)
- Components with variants and props
- A states table: default, hover, focus, active, disabled, loading, error, empty
- Responsive behavior per breakpoint
- Edge cases: minimum and maximum content, long translations, slow network, missing data
- Motion: trigger, property, duration, easing, reduced-motion behavior
- Accessibility: focus order, names and roles, keyboard interactions, announcements

## 11. React and Next.js

Apply these when the stack is React. They are ordered by impact; fix higher ones first.

1. **Waterfalls**: start independent work together (`Promise.all`), move `await` into the branch that needs it, check cheap conditions before awaiting, stream slow parts behind `<Suspense>`.
2. **Bundle size**: import from the source module, not barrel files; `next/dynamic` or `lazy()` for heavy, below-the-fold or rarely used components; load analytics and third-party scripts after hydration; preload on hover/focus intent.
3. **Server**: dedupe per-request work with `React.cache()`; pass only the fields client components need; no mutable module-level request state; authenticate server actions like API routes; use `after()` for non-blocking work.
4. **Client data**: dedupe fetching (SWR, React Query); passive scroll/touch listeners; version anything kept in localStorage.
5. **Re-renders**: derive values during render instead of syncing state in effects; functional `setState`; primitive effect dependencies; never define components inside components; `startTransition`/`useDeferredValue` for non-urgent updates; refs for fast-changing values that don't affect render.
6. **Rendering**: `content-visibility: auto` or virtualization for lists over about 50 items; ternaries instead of `&&` for conditional JSX; hoist static JSX; guard date/locale rendering against hydration mismatch.

**Composition**: avoid boolean-prop proliferation (`<Card compact bordered withHeader>`); prefer compound components (`<Card><Card.Header/></Card>`) or explicit variant components; `children` over `renderX` props; let a provider own state and expose a small interface. On React 19, skip `forwardRef` (refs are props) and prefer `use()` over `useContext()`.

**Platform features inside React**: keep newly shipped HTML attributes (`popover`, `commandfor`, `interestfor`) instead of deleting them to silence types; spread or cast them. Generate per-instance IDs and anchor names with `useId()`. Call `showModal()` through a ref. Keep `:root` tokens and `@starting-style` blocks global, not inside scoped CSS. Guard `window` and polyfill imports for SSR.

**Interface rules**: links for navigation (so Cmd/Ctrl-click works), URL state for filters/tabs/pagination, `Intl.NumberFormat` and `Intl.DateTimeFormat` instead of hand formatting, `width`/`height` on images, inputs with `value` also get `onChange`, destructive actions get confirmation or undo.

## 12. Pre-delivery checklist

Before handing anything over, confirm on the rendered result:

- [ ] Brief honored; the chosen world is visible; nothing from the slop catalog appears unless the brief asked for it
- [ ] Screenshots checked at ~375, ~768 and ~1280px (and dark mode if supported); no horizontal scroll, no overflow, no clipped text
- [ ] Body text 4.5:1, large text and UI boundaries 3:1, in every theme
- [ ] Visible focus on every interactive element; full keyboard path; nothing hidden under sticky bars
- [ ] Targets large enough; hover, active, disabled, loading, error and empty states all designed
- [ ] Semantic HTML: landmarks, one h1, ordered headings, labeled inputs, named icon buttons, alt text
- [ ] Tokens used consistently; no stray literal colors or sizes
- [ ] Real fonts load (with `font-display: swap`); type scale has clear steps; measure 60-75ch
- [ ] Images sized (no layout shift), lazy below the fold, hero prioritized
- [ ] Motion purposeful, interruptible, reduced-motion handled per rule, pause control for long auto-motion
- [ ] Copy specific and human: action-labeled buttons, helpful errors and empty states, no buzzwords or lorem ipsum
- [ ] No invented stats, prices, claims or testimonials; every placeholder is marked and listed for the user
- [ ] Controls exercised in the browser: filters, dialogs (keyboard open/close, focus return), empty and error states, generated text read back
- [ ] Browser surfaces themed (selection, caret, accent-color, scrollbars, focus, underlines, tabular numerals)
- [ ] Goldfish review done (or self-review disclosed) and open findings listed for the user

When you deliver, say in a few lines what direction you took and why, what the review changed, and any trade-offs left for the user to decide.

## Optional: use the original tools when available

This skill is self-contained, but when the environment allows running npm packages and the user is happy for you to do so, the upstream tools add depth:

- **Modern Web Guidance search**: `npx -y modern-web-guidance@latest search "<2-5 word capability, e.g. light dismiss dialog>"`, then `npx -y modern-web-guidance@latest retrieve "<id>"` for the full guide with Baseline data and fallbacks. Search one capability at a time, without framework names; adapt the vanilla examples to the project's framework.
- **Impeccable detector**: `npx impeccable detect <file, folder or http://localhost:port>` runs deterministic slop and quality rules (a rendered URL catches contrast and text-size issues that source scans miss). Treat findings as review prompts, not verdicts.
- If the user already has the original skills installed (impeccable, ui-ux-pro-max, vercel-react-best-practices, web-design-guidelines, the Anthropic design plugin, EGM), their deeper references can be consulted for a specific topic; this skill's workflow still leads.

If a command is blocked or offline, continue with the guidance above; nothing here depends on those tools.

---
Distilled and rewritten from: pbakaus/impeccable (Apache-2.0), nextlevelbuilder/ui-ux-pro-max-skill (MIT), GoogleChrome/modern-web-guidance (Apache-2.0), vercel-labs/agent-skills (MIT), anthropics/knowledge-work-plugins/design (Apache-2.0), google/elephant-goldfish-model (Apache-2.0).
