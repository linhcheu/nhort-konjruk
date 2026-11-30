# Nhort KonJruk (ញាត់កូនជ្រូក) — Design System & Brand Specification

> **⚠️ v2 supersedes parts of this document (2026-11-29).** The Figma file is now the source of truth: https://www.figma.com/design/fpGO2hP63ZibX1iUkNUr16
> - **Palette:** Teal & Coral (PDF theme 5, fintech) used as *solid blocks*: primary `#008080`, pop `#FF6F61` (ink text only), gold `#FFC857`, deep block `#1D4040`, surface `#EAF4F3`, canvas `#FFFFFF`, ink `#0A2525`, coral text `#B83A2E`. Cobalt/Tangerine values below are retired.
> - **Type:** one font per language. ខ្មែរ = **Kantumruy Pro**, English = **Fredoka**. `Type/*` styles bind family/size/line-height to the Figma *Language* variable collection (modes ខ្មែរ / English).
> - **Language rule:** a screen shows *only* Khmer or *only* English — no `ខ្មែរ • English` lockups. Every string is a `str/*` variable mirrored in `copy-dictionary.json`. Language is changed from Profile → Change language (full page), not a floating pill.
> - **Mascot:** Kon Jruk v2 — bold flat digital art, deep-marine outlines (3/2.6/2px), cel-shade, teal krama headscarf.
> - **Icons:** single flattened solid vectors (24px grid) — scale without breaking apart.
> - **Footer:** white 28px-radius bar + scroll fade, filled icons, raised center teal "+ ញាត់" coin FAB; inactive labels `#5E7A79`.


> **Product Identity:** **Nhort KonJruk** (*ញាត់កូនជ្រូក* — "Tucking/stuffing money into a piggy bank")  
> **Target Audience:** University students, young professionals, freelancers, and everyday savers across Cambodia managing dual-currency daily cashflow in **US Dollars (USD / $)** and **Khmer Riel (KHR / ៛)**.  
> **Design Philosophy:** Warm, tactile, and approachable personal finance. Inspired by the friendly mascot storytelling, soft-surface card grouping, bento grids, scalloped reward tickets, and bottom-sheet pickers observed in Cambodian consumer mobile apps, elevated with strict typographic clarity, a Cobalt-and-Tangerine 60-30-10 color architecture, WCAG AA accessibility, and original **Kon Jruk (កូនជ្រូក)** character craft.

---

## 1. Anti-Copy & Creative Elevation Charter

To ensure complete originality while honoring the functional UX strengths of the reference material:

1. **Zero Visual or Brand Overlap:**
   - We strictly reject the reference app's fast-food red/cream/yellow palette, square-helmeted monkey/chick characters, burger iconography, and promotional fast-food copy.
   - Instead, **Nhort KonJruk** uses a crisp financial **Cobalt (`#1E40AF`)**, energetic **Tangerine (`#FF6B35`)**, airy **Soft Ice (`#F0F4FF`)** surfaces, and **Deep Ink (`#0F172A`)** 2px linework.
2. **UX Pattern Translation & Elevation:**
   - **Bento Wallet & Action Blocks** (seen in reference home/wallet cards) are re-architected into a dual-currency (`$` / `៛`) Total Savings Hero Card with a carved cut-out quick-action dock (`+ ញាត់ប្រាក់ / + Nhort` and `- ចំណាយ / - Spend`) and a 2-column Goal Jars Bento Grid.
   - **Scalloped Ticket Cards** (seen in reference reward lists) are re-engineered with precise SVG boolean notch geometry (`8px` cutout radius, `2px` `#0F172A` stroke, dashed perforation divider) for savings streak challenges and milestone badges.
   - **Tactile Numeric PIN Keypad & Bottom Sheets** (seen in reference PIN lock, branch selector, and date/time pickers) are standardized onto an `8pt` spatial grid with `24px` top sheet radii, `#1E293B` utility keys, and high-legibility Khmer + English dual labels.
   - **Expressive Mascot Storytelling** (seen in reference onboarding, celebration, and sweaty back-turned empty state) is elevated through **Kon Jruk (កូនជ្រូក)**—an original chubby ceramic-inspired piggy bank character with four distinct emotional states tailored to saving habits in Cambodia.

---

## 2. Color System: 60-30-10 Spatial Ratio & 5 Color Roles

Nhort KonJruk enforces a strict **60% / 30% / 10% spatial distribution** across every viewport so utility screens remain calm and scannable while milestones and primary actions pop with unmistakable clarity.

### 2.1 Spatial Allocation Rules

| Spatial Share | Role | Hex Code | Token Name | Where It Appears (Viewport Budget) |
| :--- | :--- | :--- | :--- | :--- |
| **60% Canvas** | Primary App Background & Breathing Room | `#F8FAFC` | `color.bg.canvas` | Root screen background, scrollable list backdrop, inner text-input wells inside `#F0F4FF` cards, and negative space around mascot illustrations. |
| **30% Surface** | Tactile Cards, Containers & Sheets | `#F0F4FF` | `color.surface.card` | Goal Jar bento cards, transaction group containers, settings row cards, numeric keypad keys (`0–9`), PIN indicator boxes, and bottom sheet bodies. |
| **10% Accent Budget** | **60% of Accent (6% total): Primary Brand Cobalt** | `#1E40AF` | `color.accent.primary` | Primary CTAs (`+ ញាត់ប្រាក់ / + Nhort`), active bottom-nav tab indicator, primary goal progress bars, Hero Balance Card amount figures, `+ Nhort` dock CTA and 4px budget rail (the card body itself is `#F0F4FF` surface — see §2.3), and active radio/toggle states. |
| *(Split 60 / 30 / 10)* | **30% of Accent (3% total): Secondary Pop Tangerine** | `#FF6B35` | `color.accent.secondary` | Active savings streak flame badge, quick-tuck highlight pills, milestone celebration accents, scalloped ticket stub fills, and budget-limit warning bars. |
| | **10% of Accent (1% total): Micro-Badge Pastels** | `#DBEAFE`<br>`#FFEDD5`<br>`#E0E7FF` | `color.badge.cobaltSoft`<br>`color.badge.tangerineSoft`<br>`color.badge.indigoSoft` | Compact category chips, currency/exchange rate pills (`$1 = 4,100៛`), streak multiplier tags, and transaction status micro-badges. |

### 2.2 Complete 5-Role Color Token Table

| Role # | Semantic Role | Figma Variable / Token | Hex Value | RGB | Usage Specification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Role 1** | **Canvas Background (60%)** | `color.bg.canvas` | `#F8FAFC` | `248, 250, 252` | Root viewport background on all 10 screens; inner text-area well on `#F0F4FF` cards. |
| | Elevated Modal Surface | `color.bg.elevated` | `#FFFFFF` | `255, 255, 255` | Floating calendar/clock dialogs, inner ticket callout strip, and active segmented toggle thumb. |
| | Dimmed Backdrop Scrim | `color.bg.scrim` | `#0F172A` @ `48%` | `rgba(15,23,42,0.48)` | Modal overlay behind Bottom Sheets (Screens 5 & 10) and date/time pickers. |
| **Role 2** | **Card & Sheet Surface (30%)** | `color.surface.card` | `#F0F4FF` | `240, 244, 255` | Soft Ice tinted neutral for cards, bento blocks, settings rows, numeric keys, and bottom sheets. |
| | Pressed / Hover Surface | `color.surface.cardPressed` | `#E2E8F0` | `226, 232, 240` | Tactile pressed state for `#F0F4FF` cards, numeric keypad buttons, and list items. |
| | Subtle Hairline Border | `color.border.subtle` | `#CBD5E1` | `203, 213, 225` | `1px` structural dividers inside grouped cards, inactive input borders, and dashed ticket lines. |
| **Role 3** | **Primary Brand Accent (60% of 10%)** | `color.accent.primary` | `#1E40AF` | `30, 64, 175` | Primary CTA buttons, `+ Nhort` action, active navigation state, primary savings progress bars. |
| | Primary Accent Pressed | `color.accent.primaryPressed` | `#1E3A8A` | `30, 58, 138` | Pressed/active state for `#1E40AF` buttons and interactive headers. |
| **Role 4** | **Secondary Pop Accent (30% of 10%)** | `color.accent.secondary` | `#FF6B35` | `255, 107, 53` | Streak flame badges, quick-tuck chips, scalloped ticket stubs, star rating fills, `- Spend` toggle active indicator. |
| | Secondary Accent Pressed | `color.accent.secondaryPressed` | `#EA580C` | `234, 88, 12` | Pressed state for Tangerine interactive pills and secondary highlight actions. |
| **Role 5** | **Micro-Badge Accents (10% of 10%)** | `color.badge.cobaltSoft` | `#DBEAFE` | `219, 234, 254` | Savings deposit tag, goal percentage pill, category chip background (paired with `#1E40AF` or `#0F172A` text). |
| | | `color.badge.tangerineSoft` | `#FFEDD5` | `255, 237, 213` | Streak day pill, expense category tag, budget alert micro-badge (paired with `#9A3412` or `#0F172A` text). |
| | | `color.badge.indigoSoft` | `#E0E7FF` | `224, 231, 255` | Dual-currency rate badge (`$1 ≈ 4,100៛`), milestone tier pill, date/time chip (paired with `#1E40AF` or `#0F172A` text). |
| **Ink & Dark** | **Deep Ink (Primary Text & Outlines)** | `color.ink.primary` | `#0F172A` | `15, 23, 42` | All primary Khmer & English headings, currency amounts, `2px` icon strokes, and `2px` Kon Jruk vector outlines. **Never use raw `#000000`.** |
| | **Dark Secondary Accent** | `color.ink.secondaryDark` | `#1E293B` | `30, 41, 59` | PIN keypad backspace key (`⌫`), biometric key, secondary dark utility buttons, and high-emphasis dark badges. |
| | Muted Slate Text | `color.ink.muted` | `#475569` | `71, 85, 105` | Secondary English subtitles, timestamps, helper hints, and inactive bottom-nav labels. |
| | Placeholder Ink | `color.ink.placeholder` | `#64748B` | `100, 116, 139` | Input placeholder text and empty PIN-cell dashes (`4.55:1` on canvas — passes AA). |
| | Disabled Ink | `color.ink.disabled` | `#94A3B8` | `148, 163, 184` | Disabled button labels only (paired with `#E2E8F0` disabled surface; inactive UI is exempt from WCAG 1.4.3 but must also carry a non-color cue such as a lock icon). **Never use for placeholder text.** |
| | Tangerine Text-Safe | `color.accent.secondaryText` | `#C2410C` | `194, 65, 12` | The only Tangerine-family value allowed as **text or thin icons on light surfaces** (`4.95:1` on canvas, `4.71:1` on Soft Ice). |
| | Tangerine Badge Text | `color.badge.tangerineInk` | `#9A3412` | `154, 52, 18` | Text inside `#FFEDD5` pills (`6.38:1`). |
| | Destructive Ink | `color.ink.destructive` | `#B91C1C` | `185, 28, 28` | Log out, delete jar, error text (`6.18:1` canvas / `5.88:1` Soft Ice). Always paired with an icon. |
| **Mascot Fill** | Kon Jruk Body Coral-Pink | `color.mascot.body` | `#FDA4AF` | `253, 164, 175` | Warm ceramic piggy-bank fill inside `2px` `#0F172A` outlines (restricted strictly to Kon Jruk illustrations). |
| | Kon Jruk Snout & Ear Inner | `color.mascot.snout` | `#FB7185` | `251, 113, 133` | Snout oval, rosy cheek blush, and inner ear shading on Kon Jruk. |
| | Kon Jruk Gold Coin Accent | `color.mascot.coin` | `#FBBF24` | `251, 191, 36` | Riel/Dollar coin illustration held or tucked by Kon Jruk (`2px` `#0F172A` outline). |

### 2.3 Accent Budget Guardrails (how the 10% stays 10%)

1. **Large blocks are never accent-filled.** Any container larger than `358 × 64px` (hero card, jar detail header, streak header) uses `#F0F4FF` surface with a `2px #0F172A` outline; Cobalt appears only in its figures, progress rail and one CTA. A full-Cobalt hero card would consume ~20% of the Home viewport and break the ratio.
2. **One Cobalt CTA per viewport.** Secondary actions use the Soft Surface or Dark Utility button.
3. **Tangerine is an ink-outlined pop, not a text color.** Tangerine fills (streak flame, ticket stub, Spend thumb, over-budget rail) always carry a `2px #0F172A` stroke or an adjacent `#0F172A` label. Tangerine-family *text* uses `#C2410C`.
4. **Budget rail never relies on color alone.** Rail colour shifts Cobalt → Tangerine at 85%, *and* a pill (`នៅសល់ 12% • 12% left` / `លើសថវិកា • Over budget`) plus Kon Jruk Pose 4B appear.
5. **Audit method:** in Figma, select all accent-filled layers per frame and sum their area; target ≤ `33,000px²` on a `390×844` frame (≈10%).

---

## 3. WCAG AA Accessibility & Contrast Verification Matrix

Every text-on-background combination is verified against **WCAG 2.1 Level AA** requirements (`≥ 4.5:1` for normal body text `< 18pt` / `< 14pt bold`, and `≥ 3.0:1` for large display text, UI components, and `2px` graphical strokes).

| Foreground Token | Background Token | Contrast Ratio | WCAG Rating | Approved Usage |
| :--- | :--- | :--- | :--- | :--- |
| `color.ink.primary` (`#0F172A`) | `color.bg.canvas` (`#F8FAFC`) | **17.06 : 1** | **AAA** (Pass) | Primary Khmer & English body copy, headings, currency figures, and `2px` outlines on canvas. |
| `color.ink.primary` (`#0F172A`) | `color.surface.card` (`#F0F4FF`) | **16.23 : 1** | **AAA** (Pass) | Card titles, transaction rows, keypad digits (`0–9`), and bottom sheet forms. |
| `color.ink.muted` (`#475569`) | `color.bg.canvas` (`#F8FAFC`) | **7.24 : 1** | **AAA** (Pass) | Bilingual secondary sub-labels, timestamps, and helper captions on canvas. |
| `color.ink.muted` (`#475569`) | `color.surface.card` (`#F0F4FF`) | **6.89 : 1** | **AA / AAA** (Pass) | Secondary bilingual text and metadata inside `#F0F4FF` cards and sheets. |
| `#FFFFFF` (Pure White) | `color.accent.primary` (`#1E40AF`) | **8.72 : 1** | **AAA** (Pass) | White Khmer + English labels on Primary Cobalt CTA buttons, active filter chips and the selected calendar day. |
| `#FFFFFF` (Pure White) | `color.ink.secondaryDark` (`#1E293B`) | **14.63 : 1** | **AAA** (Pass) | White backspace icon (`⌫`) on `#1E293B` keypad utility key and secondary dark buttons. |
| `color.accent.primary` (`#1E40AF`) | `color.surface.card` (`#F0F4FF`) | **7.93 : 1** | **AAA** (Pass) | Active link text, Cobalt icon strokes, and percentage indicators on `#F0F4FF` cards. |
| `color.accent.primary` (`#1E40AF`) | `color.badge.cobaltSoft` (`#DBEAFE`) | **7.15 : 1** | **AAA** (Pass) | Micro-badge text inside `#DBEAFE` category/status pills. |
| `color.ink.primary` (`#0F172A`) | `color.badge.tangerineSoft` (`#FFEDD5`) | **15.58 : 1** | **AAA** (Pass) | Micro-badge text inside `#FFEDD5` streak/alert pills. |
| `color.ink.primary` (`#0F172A`) | `color.badge.indigoSoft` (`#E0E7FF`) | **14.49 : 1** | **AAA** (Pass) | Micro-badge text inside `#E0E7FF` exchange-rate and milestone pills. |
| `color.ink.primary` (`#0F172A`) | `color.accent.secondary` (`#FF6B35`) | **6.30 : 1** | **AA** (Pass) | High-contrast Deep Ink text and `2px` outlines directly on Tangerine (`#FF6B35`) badges, ticket stubs, and streak pills. *(Note: For small body text on `#FF6B35`, always use `#0F172A` ink (`6.30:1`); white `#FFFFFF` on `#FF6B35` is `2.84:1` and is restricted strictly to large graphical icons backed by a `2px` `#0F172A` outline).* |
| `color.accent.secondary` (`#FF6B35`) | `color.bg.canvas` (`#F8FAFC`) | **2.71 : 1** | ❌ **Fails** (text & 3:1 UI) | **Never** use bare Tangerine as text, a thin icon, or an un-outlined bar on light surfaces. Tangerine fills must be bordered by `2px #0F172A` or sit beside an ink label (see §2.3). |
| `color.accent.secondaryText` (`#C2410C`) | `color.bg.canvas` (`#F8FAFC`) | **4.95 : 1** | **AA** (Pass) | Tangerine-family text: streak counts, over-budget captions, Spend amounts in lists. |
| `color.badge.tangerineInk` (`#9A3412`) | `color.badge.tangerineSoft` (`#FFEDD5`) | **6.38 : 1** | **AA** (Pass) | Text in streak / alert micro-pills. |
| `color.ink.placeholder` (`#64748B`) | `color.bg.canvas` (`#F8FAFC`) | **4.55 : 1** | **AA** (Pass) | Placeholder copy in inputs and comment wells. |
| `color.ink.destructive` (`#B91C1C`) | `color.bg.canvas` (`#F8FAFC`) | **6.18 : 1** | **AA** (Pass) | Log out / delete labels, inline error text. |
| `color.ink.primary` (`#0F172A`) | `color.mascot.body` (`#FDA4AF`) | **9.44 : 1** | **AAA** (Pass) | Kon Jruk 2px outline against its own body fill. |

### Touch Target & Interactive Accessibility Rules
- **Minimum Hit Area:** Every interactive control (keypad buttons, category chips, star rating icons, back arrows, eye visibility toggle, language switcher pills, photo delete badges) must have a minimum bounding box of **`48×48dp`** (`48×48px` at 1x scale).
- **Dual-Sensory Feedback:** Progress bars and budget warnings never rely on color alone—they pair color shifts (`#1E40AF` Cobalt vs. `#FF6B35` Tangerine) with explicit bilingual status pills (e.g., `នៅសល់ 25% / 25% Left`) and Kon Jruk facial expression changes.

---

## 4. Bilingual Typography Scale (Khmer ខ្មែរ + English)

Khmer script (*អក្សរខ្មែរ*) features tall above-base vowels (*ស្រៈលើ* such as ិ ី ឹ ឺ ំ) and deep below-base consonant subscripts (*ជើងអក្សរ* such as ្ក ្រ ្ល ្ម), often stacking two levels below the baseline. Standard Latin line heights (`1.1x–1.2x`) clip Khmer glyphs severely.

### 4.1 Font Families & Optical Scale Rule
- **Khmer Font Family:** **Kantumruy Pro** (Variable: Regular `400`, Medium `500`, SemiBold `600`, Bold `700`) — rounded, modern, loopless/semi-looped Khmer UI typeface with open counters. *(Fallback: Noto Sans Khmer)*.
- **English & Numeric Font Family:** **Plus Jakarta Sans** (Regular `400`, Medium `500`, SemiBold `600`, Bold `700`, ExtraBold `800`) with `font-variant-numeric: tabular-nums` enforced on all `$` and `៛` currency displays, PIN digits, and date/time pickers.
- **Optical Size Balance (~0.9x Khmer vs. Latin Body Scale):** Because Khmer base characters plus vertical stacks occupy greater visual mass than Latin x-height, when Khmer and English appear side-by-side or stacked in a bilingual lockup, Khmer body/label sizes are optically tuned (`~0.9x–0.95x` base glyph scale with `1.45x–1.55x` line-height) and padded with **at least `6px` top/bottom vertical breathing room** so diacritics never touch container borders.

### 4.2 Bilingual Type Scale Tokens

| Token Name | Role / Usage | Khmer Size / Line-Height (`1.45x–1.5x`) | English / Numeric Size / Line-Height | Weight (KH / EN) | Letter Spacing | Vertical Safe Padding |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `type.display.balance` | Hero Total Balance (`$1,240.50` / `5,086,000 ៛`) | `28px` / `40px` (`1.43x`) | `32px` / `40px` (`1.25x`) | Bold `700` / ExtraBold `800` | `-0.02em` (Tabular) | `Top/Bottom: 6px` |
| `type.display.keypad` | PIN Keypad Digits (`0–9`) & Quick-Tuck Amount Input | `24px` / `36px` (`1.50x`) | `26px` / `34px` (`1.30x`) | Bold `700` / Bold `700` | `0em` (Tabular) | `Top/Bottom: 6px` |
| `type.h1.screenTitle` | Onboarding Hero Title, Empty State Headline, Celebration Header | `22px` / `32px` (`1.45x`) | `24px` / `32px` (`1.33x`) | Bold `700` / Bold `700` | `-0.01em` | `Top/Bottom: 6px` |
| `type.h2.topBar` | Top App Bar Title & Bottom Sheet Header Title | `18px` / `26px` (`1.44x`) | `20px` / `26px` (`1.30x`) | Bold `700` / Bold `700` | `-0.01em` | `Top/Bottom: 4px` |
| `type.h3.section` | Section Headers (e.g., *ពាងសន្សំ / Goal Jars*, *ថ្ងៃនេះ / Today*) | `16px` / `24px` (`1.50x`) | `17px` / `24px` (`1.41x`) | SemiBold `600` / Bold `700` | `0em` | `Top/Bottom: 4px` |
| `type.body.primary` | Card Titles, Transaction Names, Settings Row Labels | `14px` / `21px` (`1.50x`) | `15px` / `21px` (`1.40x`) | SemiBold `600` / SemiBold `600` | `0em` | `Top/Bottom: 4px` |
| `type.body.regular` | Onboarding Description, Empty State Body, Feedback Prompt | `13px` / `20px` (`1.54x`) | `14px` / `20px` (`1.43x`) | Regular `400` / Regular `400` | `0em` | `Top/Bottom: 4px` |
| `type.cta.button` | Primary & Secondary CTA Buttons (`+ ញាត់ប្រាក់ • + Nhort`) | `14px` / `21px` (`1.50x`) | `15px` / `21px` (`1.40x`) | Bold `700` / Bold `700` | `+0.01em` | `Top/Bottom: 8px` |
| `type.caption.sub` | Bilingual English Subtitle under Khmer Primary Label | `12px` / `18px` (`1.50x`) | `12.5px` / `18px` (`1.44x`) | Medium `500` / Medium `500` | `+0.01em` | `Top/Bottom: 2px` |
| `type.micro.badge` | Micro-Badge Pills, Bottom Nav Labels, Ticket Stub Tags | `11px` / `16px` (`1.45x`) | `12px` / `16px` (`1.33x`) | SemiBold `600` / SemiBold `600` | `+0.02em` | `Top/Bottom: 4px` |

### 4.3 Dual-Currency Formatting Conventions (`$` & `៛`)
- **US Dollar (`$`):** Prefix symbol (`$12.50`, `$1,240.00`). Show 2 decimal places when cents are present, or `.00` on main balance displays.
- **Khmer Riel (`៛`):** Suffix symbol with a non-breaking thin space (`50,000 ៛`, `4,100 ៛`), never decimals. The Riel sign (`៛`, U+17DB) is rendered in **Kantumruy Pro Bold** at `#0F172A` (or `#FFFFFF` on Cobalt cards).
- **Dual-Currency Lockup:** Primary currency is displayed in `type.display.balance` or `type.body.primary`, with the converted secondary currency immediately below or beside in `type.caption.sub` prefixed with `≈` (e.g., `50,000 ៛` primary with `≈ $12.20` secondary, using a configurable default reference rate of `$1 = 4,100 ៛`).

---

## 5. Spatial Grid, Corner Radii, Strokes & Elevation Tokens

All layout measurements adhere to a strict **`8pt` base grid** (with `4pt` half-steps permitted inside compact micro-badges and bilingual text stacks).

### 5.1 Viewport & Safe Area Frame Specification
- **Reference Device Frame:** `390 × 844 px` (iPhone 14/15/16 standard viewport; responsive auto-layout scales cleanly from `360px` Android compact to `430px` Pro Max).
- **Status Bar Safe Area:** `48px` top height (`03:52` clock, signal, Wi-Fi, battery).
- **Top App Bar:** `56px` height, `16px` horizontal padding, `48×48px` leading back button hit area.
- **Page Horizontal Margin:** `16px` outer left/right padding on all screens (`358px` content width on a `390px` frame).
- **Bottom Navigation & Home Indicator:** `68px` nav bar height + `20px` bottom OS home-indicator safe zone (`88px` total bottom fixed dock).

### 5.2 Corner Radius Tokens

| Token Name | Value | Target Components |
| :--- | :--- | :--- |
| `radius.sheet.top` | **`24px 24px 0px 0px`** | Bottom Sheets (Quick-Tuck / Expense Sheet on Screen 5, Feedback & Photo Picker Sheets on Screen 10, Date/Time modal cards). |
| `radius.card.lg` | **`20px`** | Hero Total Balance Card (Screen 3), Onboarding Hero Mascot Stage (Screen 1), Streak Header Card (Screen 7), and Goal Jar Detail Hero Card (Screen 4). |
| `radius.card.md` | **`16px`** | Goal Jar Bento Cards (Screen 3), Activity Day-Group Containers (Screen 6), Scalloped Ticket Outer Cards (Screen 7), Settings Row Cards (Screen 9), and Feedback Form Card (Screen 10). |
| `radius.control.md` | **`14px`** | Primary/Secondary Rectangular CTAs, Text Inputs, Dropdown Selectors, PIN Indicator Boxes (`64×64px`), and Numeric Keypad Keys (`0–9` and `#1E293B` backspace). |
| `radius.control.sm` | **`12px`** | Segmented Toggle Container, Photo Attachment Thumbnails (`96×96px`), and Inner Ticket Callout Strip. |
| `radius.badge.micro` | **`8px`** (or **`6px`** compact) | Inner Micro-Badges (`#DBEAFE`, `#FFEDD5`, `#E0E7FF`), Category Status Tags, and Ticket Icon Container (`56×56px` with `8px` side notches). |
| `radius.pill.full` | **`9999px`** | Language Switcher Pill (`ខ្មែរ / EN`), Filter Chips (Screen 6), Quick-Amount Chips (`+5,000៛`, `+$5`), and Bottom Sheet Drag Handle (`40×5px`). |

### 5.3 Stroke, Outline & Shadow Tokens

| Token Name | Value | Specification |
| :--- | :--- | :--- |
| `stroke.ink.vector` | **`2px solid #0F172A`** | Uniform `2px` stroke width with **` stroke-linecap: round`** and **`stroke-linejoin: round`** on all UI icons, mascot illustrations (**Kon Jruk**), active card focus rings, and scalloped ticket badges. |
| `stroke.border.subtle` | **`1px solid #CBD5E1`** | Hairline divider between transaction rows, inactive input field borders, and subtle card outlines. |
| `stroke.perforation` | **`2px dashed #0F172A`** (or `#CBD5E1` on outer card) | Vertical perforation line inside the `56×56px` scalloped ticket stub and horizontal divider inside reward ticket cards. |
| `shadow.sheet.modal` | `0px -8px 24px rgba(15, 23, 42, 0.12)` | Upward elevation cast by `24px`-radius bottom sheets over the dimmed backdrop scrim. |
| `shadow.card.tactile` | `0px 2px 0px #CBD5E1` (or `0px 4px 12px rgba(30, 64, 175, 0.06)`) | Subtle tactile bottom lip on interactive `#F0F4FF` bento cards and keypad keys; collapses to `0px` on `Pressed` state. |

---

## 6. "Kon Jruk" (កូនជ្រូក) Mascot Design & Pose Sheet Specification

**Kon Jruk (កូនជ្រូក)** is Nhort KonJruk's signature character—a round, chubby, ceramic-inspired Cambodian piggy bank brought to life. Unlike the reference app's blocky red fast-food mascot, Kon Jruk features organic, squeezable curves, a signature coin slot on top of its head, perky folded ears, a stubby curly tail, and expressive eyes.

### 6.1 Core Construction & Visual Rules
1. **Proportions:** `1 : 1.15` head-to-body integrated chubby silhouette (the head and belly form a continuous pear-like ceramic curve so Kon Jruk reads immediately as a tabletop piggy bank that came alive).
2. **Uniform Linework:** Every outer contour, ear crease, snout oval, coin slot, and prop uses a **`2px` `#0F172A` (Deep Ink)** stroke with **round caps and round joins**. Inner micro-details (nostril dots, sweat droplet highlight, eyebrow ticks) use `2px` `#0F172A`.
3. **Color Palette:**
   - Primary Ceramic Body: Warm Coral-Pink (`#FDA4AF`) with a subtle crescent belly highlight (`#FFF1F2`).
   - Snout, Inner Ears & Rosy Cheeks: Rose (`#FB7185`).
   - Coin Slot on Crown: Pill-shaped slot (`24×6px` at `160px` scale) filled with `#0F172A` Deep Ink.
   - Props: Gold Coin (`#FBBF24` with `៛` or `$` stamped in `#0F172A`), Cobalt Ribbon/Scarf (`#1E40AF`), and Tangerine Sparkles/Flame (`#FF6B35`).
4. **Scale Variants in Figma:**
   - `Size=Hero (180×180px)`: Screen 1 (Onboarding), Screen 8 (Empty/Zero State).
   - `Size=Medium (120×120px)`: Screen 4 (Goal Jar Detail Header), Screen 7 (Streaks & Milestone Rewards Header).
   - `Size=Mini Avatar (48×48px)`: Screen 3 (Home Greeting / Budget Nudges) and Toast notifications.

### 6.2 The 4 Canonical Kon Jruk Poses & Expressions

```
+-----------------------------------+-----------------------------------+
| POSE 1: HERO / ONBOARDING         | POSE 2: CHEERING / MILESTONE      |
| (Tucking a Coin with Excitement)  | (Celebrating Savings or Streaks)  |
|                                   |                                   |
|        \  [ $ / ៛ ]  /            |        *    \ (៛) /    *          |
|         .--[=====]--.             |       +   .--[===]--.   +         |
|       /   ^       ^   \           |      \  /   >     <   \  /        |
|      |  ( o )   ( o )  |          |       \/  * (  O  ) *  \/         |
|      |    (  o o  )    | <-Snout  |        |     \___/     |          |
|       \     \___/     /           |        |   (       )   |          |
|        '--._______|--'            |         '--._______|--'           |
|           (_)   (_)               |            /       \              |
+-----------------------------------+-----------------------------------+
| POSE 3: CALM / NEUTRAL            | POSE 4: SWEATY / SURPRISED        |
| (Everyday Tracking & Jar Views)   | (Empty State or Budget Limit)     |
|                                   |                                   |
|         .--[=====]--.             |         .--[=====]--.  (💧)       |
|       /   -       -   \           |       /   /       \   \           |
|      |  ( • )   ( • )  |          |      |  ( o )   ( o )  |          |
|      |    (  o o  )    |          |      |    (  o o  )    |          |
|      |      '---'      |          |       \     .---.     /           |
|       \   (       )   /           |        '--._______|--'  ~ (💨)    |
|        '--._______|--'            |           (_)   (_)               |
+-----------------------------------+-----------------------------------+
```

| Pose ID | Figma Variant Name | Emotional State & Visual Specification | Where Used |
| :--- | :--- | :--- | :--- |
| **Pose 1** | `Pose=1-Hero-Tucking` | **Hero / Onboarding (Tucking a Coin with Excitement):** Kon Jruk stands at a dynamic 3/4 angle on a `#F0F4FF` soft circular pedestal (`radius: 9999px`). One chubby trotter reaches upward holding a gleaming `#FBBF24` coin stamped with `៛ / $` poised right above the `#0F172A` head slot. Wide sparkling eyes (`#0F172A` pupils with white catchlights), open happy mouth, rosy `#FB7185` cheeks, and three `#FF6B35` Tangerine motion lines radiating from the coin slot. | **Screen 1** (Welcome & Onboarding Hero), **Screen 5** (Quick-Tuck confirmation toast). |
| **Pose 2** | `Pose=2-Cheering-Milestone` | **Cheering / Milestone / Deposit (Celebrating Savings or Streaks):** Kon Jruk leaps mid-air with both front trotters raised in a victory cheer (`V` posture), eyes curved into joyful happy arcs (`^ ^`), wearing a small `#1E40AF` Cobalt headband, surrounded by floating `#FF6B35` Tangerine streak stars, `#DBEAFE` confetti dots, and a `#FBBF24` Riel coin. | **Screen 7** (Streaks & Milestone Rewards Header), **Screen 4** (Goal Jar Detail when progress `≥ 75%` or `100%` complete). |
| **Pose 3** | `Pose=3-Calm-Neutral` | **Calm / Neutral (Everyday Tracking & Jar Views):** Kon Jruk sits contentedly upright with a warm gentle smile, relaxed ears, and one trotter resting on a small `#1E40AF` Cobalt abacus/ledger badge or hugging a glass savings jar. Reassuring, steady, and focused. | **Screen 3** (Home Dashboard header avatar & normal budget state), **Screen 4** (Goal Jar Detail during steady `1%–74%` saving progress). |
| **Pose 4** | `Pose=4-Sweaty-Surprised` | **Sweaty / Surprised (Empty/Zero States or Spending Limit Alert):** Playful and gentle—never harsh, scolding, or guilt-inducing. Two sub-variants:<br>• **4A (`SubPose=Empty-Pocket`):** Inspired by the humble warmth of the reference empty wallet illustration, Kon Jruk stands slightly sheepishly patting an empty tummy (or peering upside-down at its empty coin slot) with a single `#DBEAFE` sweat drop (`2px` `#0F172A` outline) on its temple and a tiny puff of air (`💨`) by the coin slot.<br>• **4B (`SubPose=Budget-Alert`):** Wide surprised eyes (`o o`), wavy mouth, and a single sweat drop as Kon Jruk holds up a gentle `#FFEDD5` caution flag when a monthly spending budget crosses `85%–100%`. | **Screen 8** (Empty / Zero State for Jars or Activity), **Screen 3** (Monthly Budget Bar when approaching/hitting limit), **Screen 4** (New Jar with `$0 / 0 ៛` balance). |

### 6.3 Kon Jruk Origin Story & Usage Rules

**Story (original, Cambodia-rooted):** Kon Jruk began life as a clay piggy bank from a pottery stall in Kampong Chhnang — the province famous for its earthenware. A student bought it for one bright Riel coin before moving to Phnom Penh for university. Every coin tucked inside (*ញាត់*) made it a little rounder and a little more awake, until one day it blinked. Now it lives on your phone, cheering every tuck, wincing (gently) when spending runs hot, and dreaming of the trips, laptops and Khmer New Year gifts your savings will become.

| Rule | Do | Don't |
| :--- | :--- | :--- |
| Placement | Onboarding, jar headers, streaks, empty/error states, toasts | Inside dense lists, keypads, settings rows, or next to legal copy |
| Frequency | Max **one** Kon Jruk per viewport | Stack mascots or use it as a list icon |
| Tone | Encouraging, sheepish, curious | Crying, angry, shaming, or "broke" jokes about the user |
| Size | Hero 180 / Medium 120 / Mini 48 only | Free-scaled sizes (breaks 2px stroke consistency) |
| Colour | Coral-pink body, Rose snout, Gold coin, brand props | Red/cream/yellow fast-food palettes, food props, helmets/boxy heads |
| Motion | 400ms squash-and-stretch on coin drop; 2s idle breathe loop; respects OS *Reduce Motion* (static frame) | Endless bouncing on utility screens |
| Accessibility | Decorative instances hidden from screen readers; informative poses get alt text from `copy-dictionary.json → mascot.alt.*` | Convey status *only* through expression |

