# AI tells: what to avoid and what to do instead

A tell is evidence of a default nobody chose. One of these on its own can be fine. Several together read as machine-made within a second. Fix by making a deliberate choice drawn from the product, not by swapping to the next default.

## Wave 1: the classic defaults

| Tell | Why it happens | Do instead |
| --- | --- | --- |
| Indigo/violet accent, blue-to-purple gradient hero | Most common brand color in training data | Hue from the product's domain or brand. Flat color or a same-hue gradient. |
| Inter or system font everywhere | Highest-frequency font in templates | Choose a typeface for the product, pair display + body, tighten heading tracking. |
| Centered hero, pill badge, two buttons, logo row, 3 feature cards, pricing, CTA | Canonical SaaS template | Start from the most characteristic thing in this product. Vary section shapes. Left align. |
| Three equal cards with icon in a rounded square | Same | Unequal emphasis, a list, a table, a real screenshot, or just text. |
| One radius and one soft shadow on everything | Library defaults (`rounded-xl shadow-lg`) | Radius scale by size, designed elevation, hairlines. |
| Card inside a card inside a card | Habit | One surface, hairline dividers, space. |
| Glassmorphism, backdrop blur, glow | Trend over-representation | Solid surfaces. Blur only for genuinely layered UI (sticky nav over content, a sheet). |
| Fade-up on every section, bounce easing, count-up stats | Default motion gesture | One deliberate moment. Motion only responds to user actions or explains something. |
| Same padding (24px) everywhere | Single token reuse | Vary rhythm to show grouping and importance. |
| Emoji as feature icons | Marketing habit | One icon set, or none. |
| Sparkle, wand, brain, bot icons for "AI" | Reflex | Icon that says what the feature does. |
| Rainbow status pills | Dashboard reflex | One or two status hues, dot plus text. |
| Fake product screenshot built from divs and grey bars | Placeholder pretending to be content | Real screenshot, real code snippet, or leave it out. |
| Vague headlines ("Build the future of work"), generic CTAs ("Get Started") | Language default | Specific claim, CTA that names the next step ("Start a free workspace"). |
| Lorem ipsum, Acme, John Doe, "10,000+ happy users" | Filler | Real or realistic content. Never invent metrics, testimonials, logos. |
| Em dashes in every other sentence, "not just X but Y" | Machine prose | Commas, periods, plain sentences. Zero em dashes in UI copy. |

## Wave 2: what you get when told "make it less AI"

- Warm cream background, serif headline, terracotta/orange accent.
- Near-black page with one acid-green or neon accent.
- Broadsheet hairlines everywhere, all-caps mono eyebrow labels over every heading.
- Giant serif italics for one word in the headline.
- Uppercase label above each section title ("FEATURES", "HOW IT WORKS") on every section. Position already says what a section is.

Rule: if the first palette or font pairing that comes to mind is on either list, stop and ask what this product's world looks, feels and sounds like. A bookkeeping tool for sole traders, a game server host, a children's school app and a legal firm should not share a palette.

## Craft tells (the quiet ones)

- No `:focus-visible` style, no hover or active state on buttons.
- Mixed icon sizes and stroke widths in one row.
- Icons not vertically centered with text, or no breathing room inside buttons.
- Text under 12px used to fit things in.
- Perfectly even spacing between every section.
- Disabled or loading states missing, buttons that do not show progress.
- Layout shift when content loads.
- Dropdown arrows and chevrons not aligned with the field's right padding.
- Every heading same weight and every card same visual weight, so nothing leads.
- Stock-photo people, gradient orbs as imagery.

## How to self-audit

1. Cover the logo. Could this be any other SaaS? If yes, find which choices were defaults.
2. For each of font, accent color, radius, shadow, hero layout, motion: write one sentence on why this and not the default. If the reason is "modern" or "clean", change it.
3. Count: eyebrows, equal-card rows, gradients, shadows, fades, em dashes. Cut each to the minimum.
4. Ask for the plan you would write for a similar but different product. Anything that matches is a default.
