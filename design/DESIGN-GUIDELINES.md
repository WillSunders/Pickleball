# Pickleball tournaments: design guidelines

Version 0.2, 17 Dec 2026. **Chosen palette: F (Green, Sunset & Ice), see §4.** Applies to the mobile-first tournament site (entry, draws, live courts, results) and later the native app.

## 1. Design direction in one line

**A clean, data-first sports tool, not a marketing site.** Think of a well-made timing board or scores app: calm neutrals, very clear numbers, one confident accent colour, and nothing decorative that does not carry information. The tournament data (names, draws, courts, scores) *is* the design.

Why this direction: players open the site to answer one question fast ("When and where am I playing? Did I win?"). Organisers need to move hundreds of matches through a day. Both are served by density, clarity and speed, not by hero sections and gradients.

## 2. What makes a site look professional (the checklist)

Tick every box before a screen ships.

### Layout and spacing
- [ ] Use one spacing scale only: 4, 8, 12, 16, 24, 32, 48, 64 px. No ad-hoc values.
- [ ] Every screen has one obvious primary thing and at most one primary button.
- [ ] Align everything to a single left edge per column. Centre text only for short empty states.
- [ ] Group with space first, then a 1 px divider, and only then a container. Most lists are rows, not cards.
- [ ] Cards are for things you can tap as one unit (a tournament, a match). Never put cards inside cards.
- [ ] Content max width about 720 px on mobile-first pages, about 1200 px for organiser desktop screens.
- [ ] Tap targets at least 44 x 44 px; at least 8 px between adjacent targets.

### Typography
- [ ] One type family for the UI (recommended: **Archivo** or **Barlow**, both free, sporty, with tabular figures). An optional second family only for numbers on the scoreboard.
- [ ] A fixed type scale with 4 to 5 sizes: 12 / 14 / 16 / 20 / 28 (32 on desktop). Body 16 px on mobile so iOS does not zoom.
- [ ] Two weights in everyday use (400 and 600), plus 700 for scores only.
- [ ] Always `font-variant-numeric: tabular-nums` on scores, times, seeds, rankings and tables, so digits line up and do not jiggle when live scores change.
- [ ] Line height 1.5 for body, 1.2 for headings. Line length under about 70 characters.
- [ ] Sentence case everywhere ("Mixed doubles 4.0", not "MIXED DOUBLES 4.0"). No all-caps eyebrow labels above headings.

### Colour
- [ ] 60-30-10: about 60 % neutral background, 30 % surfaces and text, 10 % or less accent.
- [ ] A 10-step neutral scale with a slight tint (cool or warm); never pure #000 on pure #FFF.
- [ ] One brand accent, used for the primary action, the selected state and "live". Never as a large background.
- [ ] Semantic colours with fixed meanings: success = won/confirmed, warning = waitlist/pending, danger = withdrawn/error, info = neutral notices. Never reuse a semantic colour as decoration.
- [ ] Contrast: body text at least 4.5:1, large text and UI borders at least 3:1 (WCAG 2.2 AA). Secondary grey text is the usual failure; check it.
- [ ] Never rely on colour alone: a win also gets a bold name or a check, "Live" also gets a label.
- [ ] Dark mode later: build a separate dark neutral scale (dark grey, not black). Do not just invert.

### Components and states
- [ ] Every interactive element has default, hover, pressed, focus (visible 2 px ring) and disabled states.
- [ ] Every list has a designed empty state, loading state (skeleton rows, not spinners) and error state.
- [ ] Buttons say what they do: "Enter tournament", "Publish draw", "Save score". Never "Submit" or "Get started".
- [ ] Border radius: 6 px for inputs and buttons, 10 px for tappable cards, full round only for avatars and status dots. Pick these and never mix others in.
- [ ] One shadow level, used only for things that float (sheets, menus). Flat everywhere else, separated by borders.
- [ ] Icons from one set only (Lucide or Phosphor), 20 px, 1.5 px stroke. No emoji as icons.

### Content and data
- [ ] Real names, real-looking data in designs. No lorem ipsum, no invented stats.
- [ ] Times shown in local time with day ("Sat 10:40"), and relative when close ("in 15 min").
- [ ] Player names: "First Last", with club or rating secondary in grey. Doubles teams as two lines, not "A / B".
- [ ] Scores: winner first per game, bold winner, games separated by a thin gap: `11-7  9-11  11-5`.
- [ ] Every number that can change live must update in place without layout shift.

### Motion
- [ ] Only animate in response to an action or a live change: a score ticking over, a sheet opening, a row being added.
- [ ] 150 to 200 ms, ease-out. No bounce, no parallax, no fade-in-on-scroll, no count-up numbers.
- [ ] Respect `prefers-reduced-motion`.

### Performance and polish (these read as "professional" as much as visuals do)
- [ ] First load under 2 s on 4G; the draw page usable offline once loaded (PWA).
- [ ] No layout shift when fonts or data load (reserve space; use `font-display: swap` with a metric-matched fallback).
- [ ] Favicon, app icon, page titles and social preview image all set before launch.
- [ ] Consistent wording: pick "event" vs "division", "entry" vs "registration" once and use it everywhere.

## 3. What makes a site look AI-generated (avoid list)

Compiled from current design-critique writing on "AI slop" (sources at the bottom). If you see these, remove them.

| Tell | Do this instead |
|---|---|
| Purple/indigo-to-blue gradients, gradient headline text | Flat colours with named roles (see palettes). No gradient text, ever. |
| Green and purple (the Wimbledon look), or tennis-club cream and gold | One of the three palettes below. |
| Centred hero + pill badge + two buttons + three feature cards | Open on the actual content: upcoming tournaments or "your next match". |
| Everything in identical rounded cards with soft shadows | Rows and tables for lists; cards only for tappable items. |
| Glassmorphism, blurred blobs, glows | Solid surfaces and 1 px borders. |
| Fade-and-slide animation on every section | Motion only on user action or live updates. |
| Emoji as icons (🏆 🎾) | One icon set, consistently sized. |
| One coloured or italic "accent word" in a headline | Hierarchy through size and weight only. |
| Tracked all-caps eyebrow labels, "01 / 02 / 03" numbering | Plain sentence-case headings. |
| Inter/Roboto by default with no type scale | Chosen family, fixed scale, tabular numbers. |
| Generic CTAs and invented numbers ("10,000+ players!") | Specific verbs and only real data. |
| Default dark mode with one neon accent | Light by default; dark as a properly designed option later. |
| Stock photos of smiling people holding paddles | Real photos from the advisor's events, or none. |

## 4. Chosen palette: F, Green, Sunset & Ice

Chosen by Will on 17 Dec 2026. Use these tokens; the other options below are kept for reference only.

| Token | Hex | Use | Contrast |
|---|---|---|---|
| `bg` | `#EEF5FA` | page background (ice tint) | |
| `surface` | `#FFFFFF` | rows, cards, bars | |
| `border` | `#D9E1E6` | dividers, card borders (neutral slate) | |
| `ice` | `#CFE6F3` | selected filters, progress tracks, secondary score boxes | green text on it 8.4:1 |
| `tint` | `#E2EFF8` | subtle fills (meta strips) | |
| `text` | `#0C221C` | body text | 15.1:1 on bg |
| `muted` | `#545E66` | secondary text (neutral slate) | 6.0:1 on bg |
| `green` (primary) | `#14453A` | header, main buttons, tabs, winner marks, serving score | white on it 10.8:1 |
| `sunset` (accent) | `#FF6F4B` | **only** live matches and the single main call to action on a screen | dark text only (6.1:1) |

Rules specific to F:
- Orange means "live" or "the main thing to press here". Nothing else is orange: not tabs, not winners, not decorations.
- No orange text or icons on green, and no white text on orange.
- Serving is shown by a ring marker next to the team name plus the green score box, so it does not rely on colour.
- Status colours are kept clearly apart from the brand: success `#14453A` on `#E1EEE8` (brand-tinted, 9.1:1), warning `#8A5A00` on `#FFF1C2` (yellower than the sunset, 5.3:1), error `#B42318` on `#FDECEC` (deeper red, 5.8:1).
- Never show win/loss by green versus orange alone (green and orange can look alike to people with colour blindness); winners are also bold.

## 4b. Other colour options considered

None of the options use purple, and F uses only a deep pine green (no Wimbledon green-and-purple pairing). All text pairs below were checked against WCAG AA. Interactive mockups of each are in `mockups/index.html` (switch palette with the buttons at the top).

### Option A: Navy & Ball Yellow (original recommendation)
Confident and sporty without being loud. Navy carries authority (like a timing board); the yellow references the ball itself and is used sparingly for "live", winners and highlights.

| Role | Hex | Notes |
|---|---|---|
| Background | `#F5F6F8` | cool off-white |
| Surface | `#FFFFFF` | |
| Border | `#E1E4EA` | |
| Text | `#0B1626` | 16.8:1 on background |
| Muted text | `#5B6577` | 5.4:1 on background |
| Primary (buttons, links) | `#13294B` | white text 14.5:1 |
| Accent (live, highlight) | `#F4E04D` | always with navy text (10.8:1), never as text colour |
| Danger / live dot | `#D7263D` | white text 5.0:1 |

### Option B: Slate & Clay Orange
Warm and energetic, feels like a court surface. Near-black slate buttons keep it serious; burnt orange is the single accent.

| Role | Hex | Notes |
|---|---|---|
| Background | `#F7F5F2` | warm off-white |
| Surface | `#FFFFFF` | |
| Border | `#E7E2DA` | |
| Text | `#1C2127` | 14.9:1 |
| Muted text | `#5F6670` | 5.3:1 |
| Primary (buttons) | `#1C2127` | white text 16.2:1 |
| Accent (links, live, selected) | `#C2410C` | 5.2:1 on white, usable as text |
| Accent dark (pressed) | `#9A3412` | |

### Option C: Cobalt & Coral
Crisp, modern and most "app-like". Cobalt does all the interactive work; coral is reserved for live play.

| Role | Hex | Notes |
|---|---|---|
| Background | `#F4F6FA` | |
| Surface | `#FFFFFF` | |
| Border | `#DEE3EC` | |
| Text | `#0A0F1C` | 17.7:1 |
| Muted text | `#566074` | 5.8:1 |
| Primary (buttons, links) | `#1E4ED8` | white text 6.7:1 |
| Live accent | `#FF7A59` | dark text only (7.5:1); white on coral fails |
| Danger | `#B42318` | |

### Option D: Navy, Orange & Ice (added at Will's request)
Three-colour scheme. Navy is the structure (header, main buttons, text), bright orange is the energy (the main sign-up button, live matches, winners, active tab) and ice blue is the calm (page background, selected filters, progress tracks).

| Role | Hex | Notes |
|---|---|---|
| Background | `#EEF5FA` | ice tint |
| Surface | `#FFFFFF` | |
| Border | `#D3E2EE` | |
| Ice (selected, tracks) | `#CFE6F3` | navy text on it 10.9:1 |
| Text | `#0B1A30` | 15.8:1 on background |
| Muted text | `#4E6178` | 5.8:1 on background |
| Navy (buttons, header) | `#142B4F` | white text 14.1:1 |
| Orange (CTA, live, winners) | `#F76B1C` | **navy text only** (5.9:1); white on this orange fails. If orange text is ever needed, use `#C4410A` (4.6:1 on ice). |

Keep orange to under about 10% of any screen: one orange button per screen at most, plus live and winner markers.

### Option E: Navy, Sunset & Ice
Same as D, with a warmer, slightly pinker sunset orange `#FF6F4B` in place of `#F76B1C`. Navy text on it is 6.3:1; white on it fails (2.8:1), so the same navy-text-only rule applies. Orange text, if needed: `#B83A1E` (5.2:1 on ice).

### Option F: Green, Sunset & Ice
Same as E, with a deep pine green `#14453A` in place of navy (header, main buttons; white text on it 10.8:1). Body text `#0C221C` (near-black with a green cast, 15.1:1 on ice). Sunset orange `#FF6F4B` and ice `#CFE6F3` / `#EEF5FA` unchanged. Orange still takes dark text only; never put orange text or icons directly on the green (3.9:1). The green is deep and slightly blue so it reads as modern rather than tennis-club green, and there is no purple anywhere.

### Shared semantic colours (options A to E)
Success `#157F3B` on `#E8F5EC`, Warning `#9A6700` on `#FFF6DB`, Danger as per palette on `#FDECEC`, Info uses the primary. Success green is used only for small "Won/Confirmed" badges, never as a brand colour.

## 5. Next steps
1. ~~Pick a palette.~~ Done: F.
2. Turn the chosen palette and scale into CSS variables / Tailwind tokens as the first frontend task.
3. Build the component set (button, input, row, match card, bracket node, badge, sheet) before any pages.

## Sources
- [How to Fix AI Slop in Web Design, Tell by Tell](https://capitalandcompute.net/blog/fix-ai-slop-design/)
- [Refero: anti AI-slop reference](https://raw.githubusercontent.com/referodesign/refero_skill/f78b4eccf112d7a179b92afeafdd7e8684560ac2/references/anti-ai-slop.md) and [colour reference](https://raw.githubusercontent.com/referodesign/refero_skill/f78b4eccf112d7a179b92afeafdd7e8684560ac2/references/color.md)
- [What makes a website feel expensive (DEV)](https://dev.to/xandertaylor/what-makes-a-website-feel-expensive-20n2)
- [Design critique: Sofascore iOS app](https://ixd.prattsi.org/2026/09/design-critique-sofascore-ios-app/)
- [The 60-30-10 colour rule for UI design](https://bootcamp.uxdesign.cc/the-60-30-10-color-rule-for-ui-design-32695d04a7c2)
- [Vision Australia: accessible palettes and 60-30-10](https://visionaustralia.org/business-consulting/digital-access/Creating-accessible-digital-colour-palettes-60-30-10-design-rule)
- WCAG 2.2 contrast minimums (1.4.3, 1.4.11)
