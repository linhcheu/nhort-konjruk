# Dev handoff — Nhort KonJruk

**Figma:** https://www.figma.com/design/fpGO2hP63ZibX1iUkNUr16 → page **04 Flows & Dev Handoff**
(the board there has live swatches and component samples). Inspect any layer in Figma to see
the token name bound to it.

![Handoff board](images/handoff-board.webp)

## Cheat sheet

| Thing | Value |
|---|---|
| Frame | 390 × 844, 16 px side gutters, iPhone 18 Pro status bar (Apple iOS 27 kit) |
| Languages | `ខ្មែរ` → Kantumruy Pro · `English` → Fredoka. One per screen, never mixed |
| Money | `$` primary, `៛` secondary, ≈ 4,100 ៛ / $. Numbers stay Latin digits |
| Shadows | None with blur. Solid "3D edge" only (table below) |
| Motion | Taps: Smart Animate 350 ms ease-in-out · Tabs: dissolve 250 ms · Sheets: slide up over 55% scrim |
| Touch target | 48 px minimum |

## Colour tokens (collection `Nhort Color`)

| Token | Hex | Use |
|---|---|---|
| `bg/canvas` | `#FFFFFF` | Screen background |
| `surface/card` | `#EAF4F3` | Tinted cards, flow backgrounds |
| `surface/pressed` | `#D3E8E6` | Pressed rows, rail track |
| `border/subtle` | `#A3C9C5` | 1 px hairlines on white |
| `accent/primary` | `#00706B` | Brand teal: hero card, primary buttons, active tab |
| `accent/primary-pressed` | `#005753` | Pressed teal |
| `accent/pop` | `#FF6F61` | Coral: Nhort action, streak tile |
| `accent/pop-pressed` | `#F2574A` | Pressed coral |
| `accent/pop-text` / `ink/destructive` | `#B83A2E` | Coral/red text (accessible on white) |
| `accent/gold` | `#FFC857` | Budget tile, target badges, coins |
| `accent/gold-soft` | `#FFF4D6` | Riel pill |
| `block/deep` | `#0F3F3D` | Tier card |
| `block/teal-light` | `#2E918B` | Mascot scarf, accents |
| `ink/primary` | `#0A2525` | Main text |
| `ink/dark-accent` | `#1D4040` | Dark buttons |
| `ink/muted` | `#3E5C5B` | Secondary text |
| `ink/placeholder` | `#5E7A79` | Placeholders, inactive tab labels |
| `ink/disabled` | `#9DB3B1` | Disabled text |
| `ink/on-accent` | `#FFFFFF` | Text on teal/coral |
| `bg/scrim` | `#0A2525` @ 55% | Behind sheets and dialogs |

Mascot colours live under `mascot/*` (body `#FF9EB0`, snout `#F2668A`, coin `#FFC857`, …).

## Depth system — solid 3D edge

Drop shadow with **x 0, blur 0, spread 0**, colour = a deeper shade of the item's own fill.
Pressed, disabled, ghost and text-only states are flat, so a tap reads as "pressed down".

| Element | Edge | Colour |
|---|---|---|
| Hero / bold colour cards (balance, profile, tier, stat tiles, summary) | 4 px | teal `#00524E` · coral `#E0493C` · gold `#D6A032` · deep `#06292A` |
| Primary / Pop / Dark buttons | 3 px | teal `#00524E` · coral `#E0493C` · dark `#0F2A2A` |
| White buttons, icon buttons, goal-jar cards, reward tickets | 2 px | `#C7DEDB` |
| Destructive buttons (red text + red outline) | 2 px | `#F2B5AE` — matches the red |
| Solid badges, selected chips, Nhort nav tile | 2 px | deeper shade of the fill |

CSS example:

```css
.btn-primary { background: #00706b; box-shadow: 0 3px 0 #00524e; }
.btn-primary:active { box-shadow: none; transform: translateY(3px); }
.btn-pop { background: #ff6f61; box-shadow: 0 3px 0 #e0493c; }
.btn-destructive { background: #fff; color: #b83a2e; border: 1.5px solid #b83a2e; box-shadow: 0 2px 0 #f2b5ae; }
```

## Type (`Type/*` styles, bound to the Language collection)

| Style | Size / weight |
|---|---|
| Hero | 32 / SemiBold |
| Display | 28 / SemiBold |
| H1 | 22 / SemiBold |
| H2 | 18 / SemiBold |
| H3 | 15 / SemiBold |
| Body Strong | 14 / Medium |
| Body | 13 / Regular |
| Button | 15 / SemiBold |
| Caption | 12 / Regular |
| Micro / Micro Strong | 11 / Medium · SemiBold |
| Number XL | 30 / SemiBold |
| Keypad | 24 / Medium |

Family, size and line height switch with the language mode, so Khmer gets its taller line height automatically.

## Spacing, radius

- Space: `4 · 8 · 12 · 16 · 20 · 24 · 32`
- Radius: badge `6/8` · control `12/14` · card `16/20` · sheet `24` · pill `9999`
- Ink stroke `2`, touch min `48`

## Key sizes (compact pass, 30 Nov 2026)

| Block | Size | Before |
|---|---|---|
| Home balance card | 358 × 214 (amount 30 px, buttons 44 px, mascot 100) | 358 × 268 |
| Stat tiles (streak / budget) | 64 tall | 84 |
| Goal jar card (small) | ~127 tall, amounts wrap | 149 |
| Transaction row | 58 | 64 |
| Buttons | 48 (hero 44) | up to 56 |
| Segmented control | 44 | 52 |
| Amount pad | 151 | 164 |
| Jar detail / Withdraw header | 172 | 204 / 250 |
| Streaks header | 144 | 172 |
| Success heroes | 226–234 | 290–300 |

## Components (page 02)

| Component | Variants / props | Notes |
|---|---|---|
| Button | Hierarchy: Primary, Pop, Secondary, Dark, Destructive, Text × State: Default, Hover, Pressed, Focused, Disabled | Icon slot, label text prop |
| Icon Button | Primary, Surface, Ghost, Pop | 48 × 48 |
| Chip | Default, Selected, Selected Pop, Disabled | Tap toggles |
| Badge | Teal, Coral, Indigo (soft) · Solid Teal, Solid Gold, Ink | |
| Card / Piggy Balance | Visible true/false | Eye toggle hides amounts |
| Card / Goal Jar | Small, Wide, Add | Jar art level 0–100 |
| Card / Scalloped Ticket | In progress, Claimable, Claimed | Notches sit on the perforation |
| Nav Item, **Nav Item / Nhort** | Active true/false | Nhort = teal coin tile, opens Quick-Tuck, never "active" |
| Bottom Navigation | ActiveTab 1–5 (Home, Jars, Activity, Profile) | Fixed, last child |
| Segmented Control, Switch, Radio row, Settings row, Accordion, Rating, Steppers, Keypad, PIN dot, OTP cell, Input, Search field, Month switch, Toast, Dialog / Confirm, Sheet header, Top bar, Receipt, Activity summary | | All with interactive variants |

## Behaviour notes

- Bottom nav and sheet action bars are fixed; content scrolls under them with a fade.
- Carousels (goal jars, jar picker) scroll horizontally with snap.
- Date and time fields open overlay pickers.
- Destructive actions always go through **Dialog / Confirm**.
- All strings come from `copy-dictionary.json` (same keys as Figma `str/*` variables).
