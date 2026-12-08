---
name: ui-design
description: Design and review polished, human-looking web and app UI with high attention to detail. Use when building, redesigning or reviewing any screen, page or component, when the user says the UI looks "AI generated", "AI slop", "not polished" or "generic", or asks for spacing, typography, color, layout, motion, states or responsive work. Covers a decision workflow, the AI-tells to avoid, and a pre-ship detail checklist.
---

# UI Design

Goal: UI that looks like one person with taste made it for this specific product, not the average of every SaaS template.

Core idea: AI-looking UI is a pile of defaults nobody chose. Polish is a pile of small, consistent decisions. So every visible choice (font, color, radius, shadow, spacing, copy) needs a reason that comes from the product, not "it's modern" or "it's clean".

If the project already has a design system, brand or a user-supplied direction, that wins over everything here. Use this skill to execute it with more care, not to replace it.

## Workflow

1. **Read the brief in one line.** Before code, write: "This is a [page kind] for [audience], with a [tone] feel, closest to [1-2 real reference products]." If the audience or tone is unclear, pick the most specific reasonable reading and say it.
2. **Set the system before screens.** Decide once: type scale, spacing scale, 1 neutral ramp, 1 accent, radius set, border style, shadow set, motion durations. Write them as tokens (CSS variables). See `references/foundations.md`.
3. **Design in grayscale first.** Get hierarchy, spacing and alignment right with no color. Add the accent last and sparingly.
4. **Build with real content.** Real copy, real numbers or none. No lorem, no "John Doe", no invented stats or testimonials. See `references/copy-and-content.md`.
5. **Design every state.** Hover, focus, active, disabled, loading, empty, error, success, long text, zero items, 1 item, 1000 items. See `references/states-and-motion.md`.
6. **Look at it.** Screenshot at 390, 768, 1440 px, light and dark if supported. Open the images and inspect them. Describing the page in words is not the same as looking at it. See `references/review-checklist.md`.
7. **Fix in this order:** structure and hierarchy, spacing and alignment, type, color, then motion and decoration. A spacing fix is wasted if the structure changes after.

## The 10 rules that matter most

1. **Hierarchy first.** One primary action per view. Make things important by weight, color and space, not only size. De-emphasize secondary things (lighter color, smaller, less contrast) instead of making the primary louder.
2. **Spacing rhythm.** One scale (4/8 based). Group related things tight, separate groups wide. When unsure, add more space. Inconsistent spacing is the number one reason UI feels cheap.
3. **Alignment.** Every element aligns to something on purpose: a grid line, an edge, a baseline. Nudge 1px optically for icons next to text.
4. **Type does the heavy lifting.** 1 to 2 families, 4 to 6 sizes, 2 to 3 weights. Body 16px (14 min for dense app UI), line-height 1.5 for body and 1.1 to 1.25 for large headings, 45 to 75 characters per line. Tighten tracking on big headings, loosen on small caps. Use tabular numbers for data.
5. **Color with restraint.** Neutral base, one accent, semantic colors only for status. Never use color alone to carry meaning. Tint your grays toward the accent hue a little. Check contrast (4.5:1 body text, 3:1 large text and UI parts).
6. **Borders and shadows are quiet.** Thin 1px low-contrast borders, or a light shadow, rarely both. No default `shadow-lg` on every card. Scale radius with element size and keep nested radius = outer radius minus padding.
7. **Fewer boxes.** Cards inside cards, borders on everything, backgrounds behind every section. Separate with space and a hairline first. Remove an element before adding one.
8. **Real icons, one set.** One icon library, one stroke weight, aligned to the text. No emoji as icons. No sparkle icon for "AI". Icon plus label beats icon alone.
9. **Motion is feedback, not decoration.** Under 300ms for UI, ease-out for things entering, transform and opacity only, respect reduced motion. Never animate things used hundreds of times a day.
10. **Details are the product.** Focus rings, hit targets 44px on touch, loading and empty states, error messages that say how to fix it, no layout shift, no text overflow. Run the checklist before saying done.

## What makes UI look AI-generated

Read `references/ai-tells.md` before starting any visual work and again before finishing. Short version: unchosen defaults. Purple/indigo gradients, Inter everywhere, centered hero then three equal icon cards, same radius and soft shadow on everything, glass blur panels, fade-up on every section, uppercase eyebrow above every heading, fake dashboard screenshots made of divs, sparkle icons, vague copy ("Elevate your workflow"), em dashes in every other line. The second wave is just as bad: cream background with serif headline and terracotta accent, near-black with one neon accent. Avoiding one default by jumping to the next default is not a fix. Choose from the product.

## Reference files

- `references/foundations.md`: tokens for type, spacing, color, radius, shadow, borders, layout grid. Concrete numbers.
- `references/ai-tells.md`: the tells, why they happen, what to do instead.
- `references/states-and-motion.md`: component states, forms, loading, empty and error states, animation rules with timings and curves.
- `references/copy-and-content.md`: writing UI text, buttons, errors, empty states, imagery.
- `references/responsive-and-a11y.md`: mobile-first rules, touch, keyboard, contrast, zoom, safe areas.
- `references/review-checklist.md`: pre-ship checklist, screenshot review method, severity order.
- `references/sources.md`: where this knowledge came from, so claims can be traced.

## Output rules

- When reviewing existing UI, report issues as a table: Before, After, Why. One row per issue, ordered by impact.
- Do not use em dashes in any UI copy you write.
- When the user gives feedback like "not polished" or "looks off", check spacing consistency, alignment, icon padding, border weight and states first. That is almost always the cause.
