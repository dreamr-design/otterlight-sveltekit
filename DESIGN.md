# Otterlight Dental Studio: design DNA

Otterlight Dental Studio, a fictional eleven-person dental studio on Alder Street in Burlington, Vermont, selling calm general, restorative and kids' care, written treatment plans with every price on them, and four membership plans for patients without insurance (Little Otters, Everyday, Gum Care, Household). The site is soft and unclinical: warm enamel and sea-foam grounds, deep tide green, apricot pebble shapes that breathe on a slow cycle, and a readable treatment plan where a stock clinic would put a smiling photo.

This file is for whoever extends the site next, a person or an AI assistant. Read it before adding a page or a section, then match the voice below instead of inventing a new one.

## Identity

- Business: Otterlight Dental Studio
- Niche: A modern dental clinic: calm, friendly, treatment plans
- Voice: real copy, specific numbers, no filler. Never lorem ipsum.
- Art direction: Scandinavian spa calm by way of a Lake Champlain shoreline: smooth beach pebbles and sea glass, warm enamel paper, soft rounded serif headlines, after the new wave of patient-first dental studios (Tend, Sweet Magnolia) rather than clinical blue-and-white.
- Signature move: the readable three-visit treatment plan card in the hero, itemized down to "You pay $184.00", with the apricot pebble breathing behind it on a 10-second cycle.

## Palette

| Token | Hex | Use |
|---|---|---|
| `--shell` | `#f7f5ef` | Page background, warm enamel |
| `--paper` | `#ffffff` | Cards, plan card, calm menu panel, tables |
| `--foam` | `#e4efec` | Calm bands (calm menu, first visit, compare, FAQ, values), chips |
| `--foam-2` | `#cde2dd` | Active nav, featured table header, timeline line, avatar tint |
| `--tide` | `#0e4f4b` | Primary buttons, plan steps band, numbers band, featured plan, focus rings |
| `--tide-deep` | `#0a3936` | Button hover, footer |
| `--ink` | `#15302e` | Body text and headings |
| `--ink-2` | `#4b605d` | Secondary text |
| `--line` | `#d6e0da` | Hairlines and card borders |
| `--apricot` | `#f4ae88` | Breathing orb, badges, step numerals on tide, timeline dots |
| `--apricot-soft` | `#fbe4d5` | Closing call-to-action cards, big testimonial, service icon tint |
| `--apricot-text` | `#a3421a` | Accent text on light grounds (AA safe) |
| `--butter` | `#f4e19b` | Headline highlighter swipe |
| `--lilac` / `--sky` | `#dcd6f3` / `#d3e4f4` | Avatar and icon tints |
| `--on-tide` / `--mist` | `#f2f8f6` / `#b8d4cd` | Text and secondary text on tide |

Every text pairing measures at least 4.5:1.

Accent (primary buttons, the chat button): `#0e4f4b`, the tide green.

## Type

Young Serif (a soft, rounded old-style serif; friendly rather than clinical) for headlines, plan names, prices, numerals and pull quotes, paired with Lexend (a sans drawn for reading ease) for body copy, labels and UI. Fluid `clamp()` scale on `:root`, `--step--1` to `--step-5`.

Families loaded: Lexend, Young Serif.

## Scale and spacing

- `--step--1`: `clamp(0.84rem, 0.8rem + 0.15vw, 0.92rem)`
- `--step-0`: `clamp(1rem, 0.96rem + 0.2vw, 1.08rem)`
- `--step-1`: `clamp(1.18rem, 1.08rem + 0.45vw, 1.4rem)`
- `--step-2`: `clamp(1.4rem, 1.2rem + 0.9vw, 1.9rem)`
- `--step-3`: `clamp(1.75rem, 1.4rem + 1.6vw, 2.65rem)`
- `--step-4`: `clamp(2.1rem, 1.55rem + 2.7vw, 3.6rem)`
- `--step-5`: `clamp(2.5rem, 1.7rem + 3.9vw, 4.6rem)`

## Signature moves

1. **A readable treatment plan in the hero.** Where a stock clinic hero shows a smiling photo, this one shows a patient's three-visit plan card: a progress bar, per-visit status chips, and an itemized estimate ending in "You pay $184.00", with a no-interest split underneath.
2. **The calm menu.** A panel of pill checkboxes (headphones, weighted blanket, numbing gel first, no small talk) that patients pick before arriving, with a live count of comforts picked for the first visit.
3. **Breathing forms.** Pebble-shaped `border-radius` blobs for the hero orbs, icons, avatars and value marks. The apricot orb and the "Breathe in for 4, out for 6" chip scale on a slow 10-second cycle; reduced motion stops them.
4. **Time made visible.** A minute-stamped first-visit line (0', 10', 20', 45', 60') on the homepage, a plain-language price list with member prices on the pricing page, and a dotted studio timeline on the about page.

## Page anatomy

Each page is one `<main>` of sections, in this order:

- **index**: `.hero`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`
- **pricing**: `.page-hero`, `.section`, `.section`, `.section`, `.section`, `.section`
- **about**: `.page-hero`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`
- **contact**: `.page-hero`, `.section` (the visit request form beside hours and a toothache note), `.section.band-tide` (what happens next)
- **blog**: `.page-hero`, `.section` (one `.post-card` per post, six to a page, then the `.pagination` newer and older pills)
- **blog-post**: `article.post` (`.page-hero.post-head` with the description and the meta line, the post's cover as the `.post-lead` image, one `.post-body` of prose ending on the writer's name, the back link), then the closing `.cta`

Shared across pages: the header (skip link, logo, nav, one primary button to the contact page) and the footer (logo, link columns, copyright, the theme credit).

## Motion

Keyframes: `breathe`, `breathe-dot`. Every animation stops under `prefers-reduced-motion: reduce`.

## Rules

- One `h1` per page, headings in order, every image with meaningful `alt`.
- Text contrast at least 4.5:1 on every ground.
- No horizontal scroll from 360px to 1440px wide.
- No em dashes anywhere. Use a comma, a colon, parentheses or a new sentence.
- Behavior lives in `assets/js/main.js`, never inline in HTML or SVG.
- New sections reuse the existing tokens and class patterns before adding any.

## References

- [Tend](https://www.hellotend.com/): "look forward to going to the dentist" framing, judgment-free copy, and amenities (headphones, screens) sold as part of the product.
- Sweet Magnolia Dentistry (via [Studio 8E8's best dental websites roundup](https://s8e8.com/articles/best-dental-websites)): a muted, calming palette with warm charm instead of clinical blue.
- Dentologie and El Segundo Pediatric Dentistry (same roundup): friendly, playful organic shapes kept professional, reinterpreted here as the pebble blobs.
