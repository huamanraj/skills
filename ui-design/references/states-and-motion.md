# States, interaction and motion

## Every interactive element has these states

Default, hover, focus-visible, active (pressed), disabled, loading. Add selected and error where relevant.

- Hover: subtle shift in background or color. Only on devices that hover (`@media (hover: hover)`).
- Active: `transform: scale(0.97)` and slightly darker, 100 to 160ms. The UI should feel it heard the press.
- Focus-visible: 2px ring, offset 2px, high contrast, never removed without a replacement. Use `:focus-visible`, not `:focus`.
- Disabled: lower contrast but still readable, `cursor: not-allowed`, and say why when it is not obvious.
- Loading: spinner inside the button, keep the label and width so nothing jumps, block double submit.

## Forms

- Label above the input, always visible. Placeholder is an example, not a label.
- Input font size at least 16px on mobile to stop iOS zoom. Height 40 to 48.
- Right input type and `autocomplete`, `inputmode`. Never block paste.
- Validate on blur or submit, not on every keystroke. Message sits under the field, says what is wrong and how to fix it. Mark required fields clearly.
- Prefer short single-screen steps over one long form. Keep entered data when the user goes back.
- Primary button text says the action ("Create account", "Save changes"). Destructive action gets a confirm dialog or an undo window.
- Success is confirmed (toast or inline). Do not leave users guessing whether it saved.

## Loading, empty, error

- Skeletons mirror the final layout exactly. Show after ~150 to 300ms, keep visible at least ~300 to 500ms to avoid flicker.
- Empty state: one line on what goes here, one clear action to fill it. Not a blank panel.
- Error state: plain words, what happened, what to do, a retry. Keep the user's input.
- Optimistic updates when success is likely, with rollback and an error if it fails.
- Handle: zero items, one item, very long text, very long names without spaces, missing images, slow network, offline.

## Overlays

- Modals: focus moves in, is trapped, returns to trigger on close. Esc closes. Backdrop click closes unless data would be lost.
- Popovers and dropdowns scale from their trigger (transform-origin at the trigger). Modals stay centered.
- Tooltips: delay the first one, no delay for neighbors, never put essential info only in a tooltip.
- Toasts: one consistent corner, auto dismiss 4 to 6s, pausable, announced with `aria-live="polite"`.

## Motion

Ask in order: should it animate, why, which easing, how fast.

1. **Frequency decides.** Used 100+ times a day (command palette, keyboard shortcuts, tab switching)? No animation. Tens of times a day? Minimal. Occasional (modals, drawers, toasts)? Standard. Rare (onboarding, success)? Can be playful.
2. **Purpose.** Valid: show where something came from or went, confirm a press, show a state change, explain a feature, soften an abrupt change. "Looks cool" on something seen often is not enough.
3. **Easing.** Entering or leaving: ease-out. Moving on screen: ease-in-out. Hover or color change: ease. Constant motion (progress, marquee): linear. Never ease-in for UI, it feels slow. Built-in CSS curves are weak, use stronger ones:
   - `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`
   - `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)`
   - `--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1)`
4. **Duration.** Press feedback 100 to 160ms. Tooltips and small popovers 125 to 200ms. Dropdowns and selects 150 to 250ms. Modals and drawers 200 to 500ms. UI stays under 300ms in general. Exit is faster than enter.

Rules:
- Animate only `transform` and `opacity`. Never `transition: all`, list properties.
- Things do not appear from nothing: start from `scale(0.95)` plus `opacity: 0`, not `scale(0)`.
- Prefer CSS transitions over keyframes for interactive things, they are interruptible and retarget smoothly.
- Stagger lists by 30 to 50ms, short. Do not fade-up every section on scroll.
- Respect `prefers-reduced-motion`: replace movement with a fade or nothing.
- Springs feel natural for drag, gestures and layout changes. Keep them tight (little bounce) for utility UI.
- Keep motion cohesive: one easing and duration family across the product, matching its personality.
- Review animations the next day with fresh eyes, and at slowed speed to see flaws.
