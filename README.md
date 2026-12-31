# skills

AI agent skills for designing better UI and writing like a real person.

Works with Claude Code, Cursor, and any agent that supports the [Agent Skills](https://agentskills.io) format. Installable via [skills.sh](https://www.skills.sh).

| Skill | What it does |
|---|---|
| [minimal-ui-craft](#minimal-ui-craft) | Full design spec for building minimal, accessible, responsive UI without the generic "AI slop" look |
| [ui-design](#ui-design) | Step-by-step workflow and checklist for designing and reviewing polished UI |
| [humanizer](#humanizer) | Writes in simple, natural, everyday Indian English instead of formal AI language |

Install any of them by name:

```bash
npx skills add huamanraj/skills --skill <skill-name>
```

## minimal-ui-craft

An AI agent skill for building coherent, accessible, responsive user interfaces and eliminating generic "AI slop" styling from generated UI.

### What it does

Gives your AI coding agent a complete, theme-agnostic design specification for high-craft minimal UI, from page composition down to pixels:

- **Anti-slop diagnostic matrix:** spot and fix saturated gradients, muddy shadows, emoji clutter, loud badges, repetitive card grids, and other AI-generation tells.
- **Product adaptation:** classify the interface (SaaS, landing page, e-commerce, mobile, editorial, developer tool) and adapt priorities before choosing tokens.
- **Color & surface system:** the 90/8/2 neutral ratio as a tunable default, neutral micro-tinting, 4-tier luminance ladders, text contrast tiers, semantic color restraint.
- **Depth & lighting physics:** hairline borders, multi-layer whisper shadows, specular top-edge rim lighting for dark surfaces and primary buttons.
- **Spatial math:** 4px/8px base grid with optical judgment, proximity rule, concentric border-radius rule of thumb, layout proportions.
- **Typography system:** font pairing archetypes, optical tracking/leading starting points, tonal compound typography, `tabular-nums`.
- **Page composition:** focal points, asymmetry, intentional whitespace, card restraint, visual storytelling at the page level.
- **Responsive layout:** breakpoints, fluid typography, grid collapse rules, adaptive density, overflow audits.
- **Interaction & motion:** full state sets (hover, focus, pressed, loading, disabled, empty, error, success), async feedback, transition timing and easing, reduced motion.
- **Accessibility:** WCAG contrast, keyboard navigation, focus visibility, touch targets, screen reader support.
- **Media & content craft:** photography selection and crops, image-to-text balance, realistic content, truncation, empty states, complete component patterns and edge cases.
- **Visual QA protocol:** a mandatory render-inspect-refine loop with real screenshots at 375px, 768px, and 1440px, fixing the biggest defects first.
- **17-point quality checklist:** a mandatory self-audit before any UI ships.

The goal is not to make every component look polished in isolation; it is to make the whole product feel coherent, intentional, and easy to use. The skill adapts to any brand color, light or dark mode, and any framework (React, Tailwind, plain CSS). It never hardcodes a single style.

### Install

```bash
npx skills add huamanraj/skills --skill minimal-ui-craft
```

Or find it from your agent with [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills): search for "minimal ui", "ui design", or "anti-slop".

### Structure

```
minimal-ui-craft/
├── SKILL.md                            # Triggering, core philosophy, 8-stage pipeline, checklist
└── references/
    ├── product-adaptation.md           # Product-type classification, per-type design priorities
    ├── color-and-surfaces.md           # Color ratio, luminance ladder, shadows, rim lighting
    ├── spacing-and-layout.md           # Base grid, proximity rule, radius math, proportions
    ├── typography.md                   # Font pairings, tracking/leading, tabular numbers
    ├── page-composition.md             # Page-level hierarchy, focal points, card restraint
    ├── responsive-layout.md            # Breakpoints, fluid type, grid collapse, overflow audits
    ├── content-and-components.md       # Realistic content, empty states, component edge cases
    ├── media-and-imagery.md            # Photography selection, crops, image-to-text balance
    ├── interaction-and-motion.md       # State sets, async feedback, timing, reduced motion
    ├── accessibility.md                # Contrast, keyboard, focus, touch targets, screen readers
    ├── components-and-icons.md         # Nav, cards, charts, icons, microcopy
    └── visual-qa.md                    # Render-inspect-refine protocol, browser precision
```

### When it triggers

Ask your agent to design, build, review, or restyle any web UI, including dashboards, landing pages, SaaS apps, admin panels, and settings screens, and it will apply the spec. This is especially useful when output looks generic or "AI-generated."

## ui-design

A shorter skill for designing and reviewing web and app UI, so that it looks like one person with taste made it for this specific product.

### What it does

- **Workflow:** seven steps, from reading the brief and setting the tokens to checking real screenshots and fixing the biggest problems first.
- **10 main rules:** hierarchy, spacing, alignment, type, color, borders and shadows, fewer boxes, icons, motion, and small details.
- **AI tells:** a list of the defaults that make UI look AI-generated, why they happen, and what to do instead.
- **Reviews:** reports issues in a Before, After, Why table, ordered by impact.

If your project already has a design system or brand, the skill follows that.

### Install

```bash
npx skills add huamanraj/skills --skill ui-design
```

### Structure

```
ui-design/
├── SKILL.md                            # Workflow, 10 main rules, output rules
└── references/
    ├── foundations.md                  # Type, spacing, color, radius, shadow, grid tokens
    ├── ai-tells.md                     # What looks AI-generated and what to do instead
    ├── states-and-motion.md            # Component states, forms, loading, empty, error, animation
    ├── copy-and-content.md             # UI text, buttons, errors, empty states, imagery
    ├── responsive-and-a11y.md          # Mobile-first rules, touch, keyboard, contrast, zoom
    ├── review-checklist.md             # Pre-ship checklist and screenshot review method
    └── sources.md                      # Where the guidance came from
```

### When it triggers

Ask your agent to build, redesign or review a screen, page or component, or tell it the UI looks "AI generated", "generic" or "not polished".

## humanizer

Makes your agent write the way a friendly, smart person explains something to a colleague, in simple everyday Indian English.

### What it does

- **Keeps the meaning:** gives the real definition first, and uses examples only after it.
- **Common words:** picks the words people use when they speak, and explains technical terms the first time they come up.
- **Flow:** connects the thoughts in normal paragraphs, so you can read it once from top to bottom.
- **No AI habits:** avoids phrases like "Certainly!" and "delve", em dashes, and bullets and bold everywhere.
- **Fits the situation:** relaxed in chat, short in work emails, and no fillers in docs or formal text.

For example, "what is an API" gets an answer that starts like this:

> An API (Application Programming Interface) is a set of rules that lets one piece of software talk to another. It says what you can ask for, how you have to ask, and what you'll get back, and you don't need to know how the other side works inside.

### Install

```bash
npx skills add huamanraj/skills --skill humanizer
```

Everything is in one file, `humanizer/SKILL.md`.

### When it triggers

Ask your agent to explain something, write an email, post or doc, or fix text that sounds like AI. Saying "humanize this", "too formal" or "simple English" works too.

## License

MIT
