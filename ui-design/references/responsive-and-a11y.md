# Responsive and accessibility

## Responsive

- Design mobile first from 320 to 390px, then widen. Breakpoints by content, commonly 640, 768, 1024, 1280.
- Verify at 390, 768, 1440 and a very wide screen (zoom out to 50% to simulate). Also a small phone with large system text, which breaks layouts that look fine otherwise.
- Touch targets at least 44px on mobile, 24px minimum on desktop, expand hit areas of small icons with padding.
- Body text never shrinks below 16px on mobile for inputs, 14 minimum elsewhere.
- Fluid type with `clamp()` for large headings. Do not scale body text with viewport.
- Navigation: collapse to a menu or bottom bar on mobile. Important actions stay reachable with a thumb.
- Respect safe areas (`env(safe-area-inset-*)`), use `dvh` not `vh` for full-height mobile sections.
- Avoid horizontal scroll. Tables: scroll container or stacked cards on mobile.
- Test slow network and no network. Content and layout should not jump while loading.
- Do not hide a close or primary button where a small screen can push it off screen.

## Accessibility (non-negotiable floor)

- Everything works with keyboard: logical tab order, Enter and Space on buttons, Esc closes overlays, arrow keys in menus and tabs.
- Visible focus on every focusable element, not covered by sticky bars.
- Semantic HTML first: `button` for actions, `a` for navigation, real headings in order, `label` tied to inputs, `nav`, `main`.
- Contrast 4.5:1 for text, 3:1 for large text and UI parts. Do not rely on color alone, add text or icon.
- Icon-only buttons have `aria-label`. Images have meaningful `alt` or empty alt if decorative.
- Never disable browser zoom. Do not block paste.
- Announce async updates (toasts, inline validation) with `aria-live="polite"`.
- Honor `prefers-reduced-motion` and `prefers-color-scheme`.
- Gestures (swipe, drag) always have a button or keyboard alternative.
