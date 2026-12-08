# Review checklist and method

## Method

1. Render the real screen. Capture 390, 768 and 1440 px wide (full page), light and dark if supported. Use Playwright or the browser.
2. Open the images and look. Then zoom to 100% and inspect edges, icons, text baselines.
3. Squint test: blur your eyes or downscale. The primary element and the page structure should still be obvious.
4. Walk the states: hover, focus (Tab through), loading, empty, error, long text.
5. Fix by severity: structure, spacing and alignment, type, color, motion and decoration.
6. Re-capture and compare after fixes. Do not report done on code reading alone.

## Checklist

Hierarchy and layout
- [ ] One clear primary action per screen, one clear focal point
- [ ] Sections differ in shape or spacing, not one stacked template
- [ ] Alignment lines are consistent, nothing floats arbitrarily
- [ ] Content max-width set, line length 45 to 75 characters

Spacing
- [ ] All spacing comes from the scale
- [ ] Related items closer than unrelated items
- [ ] Paired elements share height and radius
- [ ] Equal, intentional padding around icons inside buttons and inputs

Type
- [ ] 1 to 2 families, 4 to 6 sizes, consistent weights
- [ ] Body 16px (14 in dense UI), no text under 12px
- [ ] Line height and heading tracking set deliberately
- [ ] Tabular numbers on data, balanced heading wraps

Color and surfaces
- [ ] Neutral base with one accent, accent under about 10% of area
- [ ] Contrast passes, status not color-only
- [ ] Borders thin and quiet, shadows consistent, no stacked effects
- [ ] Dark mode designed, not inverted

Components
- [ ] All six states on buttons and inputs
- [ ] Loading buttons keep label and width
- [ ] Skeletons match layout, empty and error states exist
- [ ] Destructive actions confirmed or undoable
- [ ] Dropdown chevrons and icons align with field padding

Motion
- [ ] Every animation has a purpose, under 300ms (modals up to 500)
- [ ] ease-out for entering, transform and opacity only, no `transition: all`
- [ ] Reduced motion handled

Content
- [ ] No lorem, no invented stats, no em dashes
- [ ] Buttons name outcomes, errors say how to fix

Robustness
- [ ] No layout shift, no overflow, no horizontal scroll at 390px
- [ ] Long names, missing images, zero and many items handled
- [ ] Keyboard path works, focus visible

AI-tell audit
- [ ] Run `ai-tells.md` self-audit. Each default replaced by a reasoned choice
