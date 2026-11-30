# Nhort KonJruk · ញាត់កូនជ្រូក

A bilingual (ខ្មែរ / English) savings app for Cambodian students and young workers.
"Nhort" (ញាត់) means *to tuck money in*. You save into goal jars in dollars or riel,
keep a streak, and Kon Jruk the piggy bank cheers you on.

**Figma (source of truth):** https://www.figma.com/design/fpGO2hP63ZibX1iUkNUr16

| Page in Figma | What's there |
|---|---|
| 01 Foundations & Tokens | Colour, spacing, radius, Language (ខ្មែរ / English) variables, text styles |
| 02 Component Library | Buttons, chips, badges, cards, sheets, keypad, nav, mascot poses, icons — all with variants and built-in interactions |
| 03 Core Product Screens | 49 screens × 2 languages (98 frames), fully wired clickable prototype |
| 04 Flows & Dev Handoff | 5 user flows + the dev handoff board |

<p>
  <img src="docs/images/home.webp" width="200" alt="Home screen">
  <img src="docs/images/quick-tuck.webp" width="200" alt="Quick-Tuck sheet">
  <img src="docs/images/jar-detail.webp" width="200" alt="Jar detail">
  <img src="docs/images/home-km.webp" width="200" alt="Home screen in Khmer">
</p>

## Docs

| File | For |
|---|---|
| [docs/dev-handoff.md](docs/dev-handoff.md) | Developers: tokens, type, depth system, sizes, components, motion |
| [docs/user-flows.md](docs/user-flows.md) | Everyone: the 5 main journeys, screen by screen |
| [design-system.md](design-system.md) | Original brand + design-system spec (v1; Figma overrides it where they differ) |
| [components-and-figma-plan.md](components-and-figma-plan.md) | Original component plan (v1) |
| [screens-1-to-5.md](screens-1-to-5.md), [screens-6-to-10.md](screens-6-to-10.md) | Original screen specs (v1) |
| [copy-dictionary.json](copy-dictionary.json) | Every UI string in Khmer and English, same keys as the Figma `str/*` variables |

## Design rules in one glance

- **One language, one font per screen.** ខ្មែរ uses Kantumruy Pro, English uses Fredoka.
- **Money:** `$` first, `៛` second (≈ 4,100 ៛ per $).
- **Bold solid colour, no blur shadows.** Important things get a solid "3D edge" in a deeper
  shade of their own colour (see the depth table in the handoff).
- **Compact on phones.** Hero card 214 px, tiles 64 px, rows 58 px, buttons 48 px.

## Status

Concept / portfolio project — design only, no app code yet.
