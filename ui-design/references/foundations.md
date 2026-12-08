# Foundations: concrete values

Pick values once, put them in tokens, reuse everywhere. Numbers below are starting points, adjust to the product.

## Spacing

- Scale (px): 4, 8, 12, 16, 24, 32, 48, 64, 96, 128. Do not invent in-between values like 13 or 27.
- Inside a component: 8 to 16. Between components: 16 to 32. Between page sections: 64 to 128.
- Proximity is grouping. Label to its input: 4 to 8. Field to next field: 16 to 24. Group to group: 32+.
- Vary section spacing. Hero sections and important moments get more air. The same padding on every section reads as a template.
- Start with too much space and remove. Dense is easy to fix later, cramped layouts rarely get relief.
- Padding around an icon inside a button or chip: icon needs at least 8px from the edge, and equal optical padding on all sides.
- Equal-height paired controls: input, button and select next to each other share one height (36, 40 or 44) and one radius.

## Typography

- Families: one for UI (a neutral or characterful sans), optionally one display face for headings. A mono for numbers or code. Do not default to Inter or the system stack without a reason. Good options by feel: Geist (clean, technical), Instrument Sans, DM Sans, Manrope, Plus Jakarta Sans, Satoshi or General Sans (via Fontshare), Newsreader or Fraunces (editorial serif, use only when the brand is editorial).
- Scale (px, 1.2 to 1.25 ratio): 12, 14, 16, 18, 20, 24, 30, 36, 48, 60. Use 4 to 6 of them per product.
- Body 16px on marketing pages, 14px acceptable in dense app UI. Nothing real under 12px.
- Line height: body 1.5 to 1.65, small text 1.4, headings 1.1 to 1.25, huge display 1.0 to 1.1. Line height shrinks as size grows.
- Line length: 45 to 75 characters. Use `max-width: 65ch` on prose.
- Weight: 400 body, 500 labels and UI, 600 headings. Avoid 700+ on everything. Do not use light weights under 16px.
- Letter spacing: -0.02em to -0.04em on headings 32px and above. 0 on body. +0.04em to +0.08em on small uppercase labels.
- Left align anything longer than 2 to 3 lines. Center only short, focal text.
- Numbers in tables and prices: `font-variant-numeric: tabular-nums`.
- Avoid widows and orphans: `text-wrap: balance` on headings, `text-wrap: pretty` on paragraphs.
- Use real typographic characters: curly quotes, the ellipsis character, a non-breaking space between a number and its unit.

## Color

- Neutral ramp of 9 to 11 steps (50 to 950). Tint it slightly toward the accent hue (chroma 0.005 to 0.02 in OKLCH). Pure #000 text on pure #fff is harsh: use near-black like #111 on near-white.
- One accent with 5 to 10 steps. Pick the hue from the product or its domain, not from the default (indigo/violet). The accent appears on primary actions, links, active states and one or two highlights. If more than about 10% of the screen is accent, it is too much.
- Semantic colors (success, warning, danger, info) only for status and used at low saturation as backgrounds with a darker text of the same hue.
- Build ramps in OKLCH or HSL, not by eyeballing hex.
- Contrast: body text 4.5:1, large text and UI borders and icons 3:1. Placeholder text still needs 4.5:1 if it carries meaning.
- Dark mode is not inverted light mode. Background near-black (#0a0a0a to #141414), surfaces slightly lighter for elevation, text off-white (not #fff), reduce accent saturation, borders as low-alpha white (6 to 12%). Shadows barely show on dark, use lighter surfaces for elevation instead.
- Gradients: avoid by default. If used, stay within one hue family or a very close pair, low angle, and have a reason. No gradient text on body headings. No blue to purple.
- Define semantic tokens (`--bg`, `--surface`, `--text`, `--text-muted`, `--border`, `--accent`, `--danger`), not raw `blue-500` in components.

## Borders, radius, shadows

- Border: 1px, low contrast (neutral 200 on light, white 8 to 12% on dark). Thick or dark borders look amateur. Often a border OR a shadow, not both.
- Faint stroke around white cards on light backgrounds lifts them just enough.
- Radius: pick a set such as 4 (inputs, chips), 8 (buttons, cards), 12 to 16 (large cards, modals), 999 (pills, avatars). Radius grows with element size. Nested: inner radius = outer radius minus the gap between them.
- Shadows: decide one light source and keep it. Offsets share one ratio (vertical about 2x horizontal), and as elevation rises offset and blur grow while opacity falls. Layer 2 to 3 shadows for realism (tight and soft). Tint shadows with the background hue instead of pure black. Elevation levels: flat (0), raised (cards, small), floating (menus, popovers), overlay (modals).
- Do not stack shadow, border, gradient and blur on the same card.

## Layout

- Use a container with max width (1100 to 1280 for pages, 640 to 720 for reading). Side padding 16 on mobile, 24 to 32 on tablet, up to 48+ on desktop.
- 12-column grid or simple flex/grid with consistent gutters (16 to 32).
- Asymmetry and varied section shapes beat centered stacks. Let content decide the structure, not a template.
- Sizes follow a system: widths of 4/8/12 multiples, fixed sidebar widths (240 to 280), consistent icon sizes (16, 20, 24).
- Sticky headers: 56 to 72px tall, and anchor links need `scroll-margin-top` to clear them.
- Use `min-width: 0` on flex children so long text does not blow out rows. Set explicit width and height (or aspect-ratio) on images.
- Let CSS handle flow: flex, grid, intrinsic sizing. Do not measure in JS.

## Icons and imagery

- One icon set, one stroke width, sizes 16/20/24, vertically centered with the text cap height. Stroke weight should match the text weight next to it.
- Do not scale small icons up or screenshots down in ways that make them blurry or illegible.
- Real photos or real product screenshots. If you must illustrate, use one consistent style. No stock-handshake photos, no gradient blobs standing in for images, no div-made fake dashboards.
- Avatars: initial fallback on a color fixed per person. Always handle the broken image case.
- Logos: use the real one at correct clear space. Grayscale logo rows only with real customers.
