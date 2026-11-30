# Nhort KonJruk (ញាត់កូនជ្រូក) — Reusable Figma Components & 4-Page Build Plan

> **⚠️ v2 supersedes parts of this document (2026-11-29).** The Figma file is now the source of truth: https://www.figma.com/design/fpGO2hP63ZibX1iUkNUr16
> - **Palette:** Teal & Coral (PDF theme 5, fintech) used as *solid blocks*: primary `#008080`, pop `#FF6F61` (ink text only), gold `#FFC857`, deep block `#1D4040`, surface `#EAF4F3`, canvas `#FFFFFF`, ink `#0A2525`, coral text `#B83A2E`. Cobalt/Tangerine values below are retired.
> - **Type:** one font per language. ខ្មែរ = **Kantumruy Pro**, English = **Fredoka**. `Type/*` styles bind family/size/line-height to the Figma *Language* variable collection (modes ខ្មែរ / English).
> - **Language rule:** a screen shows *only* Khmer or *only* English — no `ខ្មែរ • English` lockups. Every string is a `str/*` variable mirrored in `copy-dictionary.json`. Language is changed from Profile → Change language (full page), not a floating pill.
> - **Mascot:** Kon Jruk v2 — bold flat digital art, deep-marine outlines (3/2.6/2px), cel-shade, teal krama headscarf.
> - **Icons:** single flattened solid vectors (24px grid) — scale without breaking apart.
> - **Footer:** white 28px-radius bar + scroll fade, filled icons, raised center teal "+ ញាត់" coin FAB; inactive labels `#5E7A79`.


> **Architecture Goal:** A production-ready, zero-ambiguity Figma component library and 4-page file structure engineered with Figma Variables, Auto Layout v5, Boolean SVG operations, and strict interactive state matrices (`Default`, `Hover`, `Pressed`, `Active/Focused`, `Disabled`).

---

## 1. Master Component Interactive State Matrix

Every interactive component in **Nhort KonJruk** implements a standardized 5-state variant property (`State = Default | Hover | Pressed | Active | Disabled`) so prototypes behave consistently across touch and pointer devices.

| Component Family | `Default` State | `Hover` State (Pointer / Desktop Preview) | `Pressed` State (Touch Down) | `Active / Focused` State | `Disabled` State |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Button (Cobalt)** | Fill `#1E40AF`, Text `#FFFFFF`, Border `none`, Shadow `0 2px 0 #0F172A` | Fill `#1D4ED8`, Text `#FFFFFF`, Shadow `0 3px 0 #0F172A` | Fill `#1E3A8A`, Text `#FFFFFF`, Y-offset `+2px`, Shadow `none` | Fill `#1E40AF`, Outer Ring `2px solid #0F172A` (`2px` offset) | Fill `#E2E8F0`, Text `#94A3B8`, Shadow `none` |
| **Secondary Pop Button (Tangerine)** | Fill `#FF6B35`, Text `#0F172A`, Border `2px solid #0F172A`, Shadow `0 2px 0 #0F172A` | Fill `#FB923C`, Text `#0F172A`, Border `2px solid #0F172A` | Fill `#EA580C`, Text `#0F172A`, Y-offset `+2px`, Shadow `none` | Fill `#FF6B35`, Outer Ring `2px solid #1E40AF` | Fill `#E2E8F0`, Text `#94A3B8`, Border `1px solid #CBD5E1` |
| **Soft Surface Button / Card (`#F0F4FF`)** | Fill `#F0F4FF`, Text `#0F172A`, Border `1px solid #CBD5E1` | Fill `#E0E7FF`, Text `#0F172A`, Border `1px solid #1E40AF` | Fill `#DBEAFE`, Text `#0F172A`, Scale `98%` | Fill `#F0F4FF`, Border `2px solid #1E40AF`, Check badge `#1E40AF` | Fill `#F8FAFC`, Text `#94A3B8`, Border `1px dashed #CBD5E1` |
| **Dark Utility Button / Key (`#1E293B`)** | Fill `#1E293B`, Icon/Text `#FFFFFF`, Radius `14px` | Fill `#334155`, Icon/Text `#FFFFFF` | Fill `#0F172A`, Icon/Text `#FFFFFF`, Scale `97%` | Fill `#1E293B`, Border `2px solid #FF6B35` | Fill `#CBD5E1`, Icon/Text `#94A3B8` |
| **Form Input / Selector Field** | Fill `#F0F4FF`, Border `1px solid #CBD5E1`, Text `#0F172A` (Placeholder `#475569`) | Fill `#F0F4FF`, Border `1px solid #1E40AF` | Fill `#E0E7FF`, Border `2px solid #1E40AF` | Fill `#FFFFFF`, Border `2px solid #1E40AF`, Caret `#1E40AF` | Fill `#F8FAFC`, Border `1px solid #E2E8F0`, Text `#94A3B8` |
| **Filter / Category Chip** | Fill `#F0F4FF`, Text `#0F172A`, Border `1px solid #CBD5E1`, Radius `9999px` | Fill `#E0E7FF`, Text `#1E40AF` | Fill `#DBEAFE`, Text `#1E40AF` | Fill `#1E40AF`, Text `#FFFFFF` *(or `#FF6B35` + `#0F172A` for Spend)* | Fill `#F8FAFC`, Text `#94A3B8` |

---

## 2. Detailed Component Specifications

### 2.1 Component: `Button / CTA`
Used for primary screen submissions, quick-tuck triggers, and hero actions.

- **Figma Variant Properties:**
  - `Hierarchy`: `Primary-Cobalt` | `Secondary-Tangerine` | `Surface-SoftIce` | `Dark-Utility` | `Destructive-Outline`
  - `Size`: `Large (56px)` | `Medium (48px)` | `Compact-Pill (40px height with 48px hit box)`
  - `State`: `Default` | `Hover` | `Pressed` | `Active` | `Disabled`
  - `Icon`: `None` | `Leading (20×20px)` | `Trailing (20×20px)`
- **Auto-Layout Blueprint (`Size=Large`):**
  - Direction: `Horizontal`, Alignment: `Center / Center`, Width: `Fill Container (358px)` or `Hug Contents`
  - Height: `56px` (guarantees generous vertical clearance for stacked Khmer vowel/subscript glyphs + English sub-label)
  - Padding: `Left/Right: 20px`, `Top/Bottom: 12px`, Item Spacing: `10px`
  - Corner Radius: `14px` (`radius.control.md`) or `9999px` (`radius.pill.full` for docked Hero action pill)
  - Label Typography: `type.cta.button` — Single-line bilingual lockup (`បន្តទៅមុខ • Continue`) or two-line stacked lockup (`+ ញាត់ប្រាក់` `14px Bold` over `+ Nhort (Save)` `11px Medium`).

### 2.2 Component: `Input / Text, Currency & Dropdown Selector`
Inspired by the clean rounded selector fields and comment card in the reference app (`photo_3`, `photo_7`, `photo_11`), elevated with Soft Ice `#F0F4FF` surfaces and `2px` `#0F172A` iconography.

- **Figma Variant Properties:**
  - `Type`: `Currency-Amount` | `Dropdown-Picker` | `Date-Time-Trigger` | `Multiline-Comment` | `Read-Only-Profile`
  - `State`: `Default` | `Hover` | `Pressed` | `Active` | `Error` | `Disabled`
- **Auto-Layout Blueprint:**
  - Outer Wrapper: `Vertical`, Item Spacing `6px`, Width `Fill Container`
  - Top Label Row: Khmer label (`14px SemiBold #0F172A`) + English label (`12.5px Medium #475569`), Line-Height `21px`.
  - Field Box (`Dropdown-Picker` / `Date-Time-Trigger`):
    - Height: `52px` (`min 48dp` touch target), Width: `Fill Container`
    - Fill: `#F0F4FF`, Border: `1px solid #CBD5E1` (`2px solid #1E40AF` when `Active`; `2px solid #FF6B35` when `Error`)
    - Corner Radius: `14px`, Padding: `Horizontal 14px, Vertical 10px`, Item Spacing: `10px`
    - Leading Icon: `24×24px` (`2px` `#1E40AF` or `#0F172A` stroke — e.g., Category Jar, Calendar, Clock)
    - Value Stack: `Fill Container`, Khmer + English value (`ជ្រើសរើសប្រភេទ / Select Category`)
    - Trailing Affordance: `20×20px` chevron down (`⌄`) in `2px` `#0F172A` stroke.
  - Multiline Comment Card (`Screen 10`):
    - Outer Container: `#F0F4FF`, Radius `16px`, Padding `16px`, Item Spacing `12px`.
    - Inner Text Well: `#F8FAFC` (or `#FFFFFF` when focused), Radius `12px`, Height `104px`, Padding `12px`, `1px solid #CBD5E1` border, placeholder in `#475569`.

### 2.3 Component: `Sheet / Bottom Sheet Container & Pickers`
Directly translates and elevates the reference bottom sheets (`photo_3`, `photo_4`, `photo_5`, `photo_6`, `photo_13`) into a modular overlay system.

- **Figma Variant Properties:**
  - `SheetType`: `Quick-Tuck-Expense (Screen 5)` | `Category-Topic-List (Screen 10)` | `Photo-Attachment-Picker (Screen 10)` | `Date-Calendar-Modal` | `Time-Clock-Modal`
- **Auto-Layout Blueprint:**
  - Backdrop Scrim: Full viewport `390×844px`, Fill `rgba(15, 23, 42, 0.48)` (`color.bg.scrim`).
  - Sheet Surface:
    - Anchored to bottom (`X: 0, Bottom: 0`), Width `390px`
    - Fill: `#F8FAFC` root sheet canvas with `#F0F4FF` grouped surface blocks (or `#F0F4FF` sheet body with `#FFFFFF` elevated cards)
    - Top Corner Radius: **`24px 24px 0px 0px`** (`radius.sheet.top`)
    - Top Drag Handle Bar: Centered `40×5px` pill (`#CBD5E1`, Radius `9999px`) inside a `20px` top grab zone
    - Sheet Header Row: `Horizontal`, Padding `8px 16px 16px 16px`, `Space Between` — Bilingual Title stack on left (`type.h2.topBar`), optional Pill Action or Close button (`48×48px`) on right (e.g., `រួចរាល់ / Done` pill in `#1E40AF`).
  - **Date & Time Picker Modals (Elevated from `photo_4` & `photo_5`):**
    - Floating centered card (`342px` width, Radius `24px`, Fill `#F8FAFC`, Border `1px solid #CBD5E1`, Shadow `shadow.sheet.modal`).
    - **Calendar Picker:** Bilingual header (`ជ្រើសរើសកាលបរិច្ឆេទ / Select Date`), Active Date Display (`អាទិត្យ 29 វិច្ឆិកា / Sun, Nov 29` in `22px Bold #0F172A` with edit pencil icon), Month/Year selector (`វិច្ឆិកា 2026 / Nov 2026`), 7-column weekday grid (`អ ច អ ព ព្រ ស ស`), `44×44px` day cells (`48×48px` hit target) with selected day encircled in **`#1E40AF` Cobalt** (white text) and today's date ringed in `2px #FF6B35`. Bottom action row: `បោះបង់ / Cancel` (`#475569`) and `យល់ព្រម / OK` (`#1E40AF Bold`).
    - **Time Picker:** Digital 2-box header (`08` : `30` with active box filled `#1E40AF` white text and inactive box `#F0F4FF` `#0F172A` text + `AM / PM` toggle pill) above a `240×240px` `#F0F4FF` circular 12/24-hour clock dial with a `2px` `#1E40AF` hand and `#FF6B35` center pin. Includes bottom-left keyboard toggle icon (`⌨`) and bottom-right `បោះបង់ / Cancel` + `យល់ព្រម / OK` buttons.

### 2.4 Component: `Card / Scalloped Ticket & Milestone Reward`
Inspired by the tactile coupon/reward cards in reference `photo_15`, `photo_16`, `photo_17`, and `photo_18`, re-architected for **Nhort KonJruk** savings challenges and streak milestones.

```
+-----------------------------------------------------------------------+
|  #F0F4FF Outer Ticket Card (Radius: 16px, Padding: 16px, Gap: 12px)   |
|  +---------------+  +----------------------+                          |
|  |  #FF6B35      |  | #DBEAFE Micro-Badge  |  (+500 ពិន្ទុ / +500 XP)   |
|  |  +---------+  |  +----------------------+                          |
|  |  |  :      |  |  សន្សំជាប់គ្នា ៧ ថ្ងៃ • 7-Day Nhort Streak            |
|  | (   :  🔥   ) |  ញាត់ប្រាក់យ៉ាងតិច 5,000៛ ជារៀងរាល់ថ្ងៃ                |
|  |  |  :      |  |  Tuck at least 5,000៛ ($1.25) every day            |
|  |  +---------+  |                                                    |
|  +---------------+                                                    |
| - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - |
|  +-----------------------------------------------------------------+  |
|  | #F8FAFC Inner Status Bar (Radius: 12px, Padding: 10px 12px)     |  |
|  |  [ #FFEDD5: 5 / 7 ថ្ងៃ • 5/7 Days ]   នៅសល់ 2 ថ្ងៃទៀត! (2 days) |  |
|  +-----------------------------------------------------------------+  |
+-----------------------------------------------------------------------+
```

- **SVG Boolean Geometry for the Scalloped Ticket Stub (`56×56px`):**
  1. **Outer Stub Badge:** `56×56px` square, Corner Radius `12px`, Fill `#FF6B35` (Tangerine) for active streaks or `#1E40AF` (Cobalt) for unlocked milestones.
  2. **Inner Ticket Silhouette (`44×32px` centered):**
     - Base rectangle `44×32px`, Corner Radius `4px`, Fill `#0F172A` (or `#F0F4FF` with `2px solid #0F172A` stroke).
     - **Boolean Subtract (Left & Right Scallop Notches):** Subtract two `10×10px` circles (`R = 5px`) centered vertically on the left edge (`X: 0, Y: 16`) and right edge (`X: 44, Y: 16`) of the `44×32px` ticket shape.
     - **Perforation Line:** Vertical `2px dashed` line at `X: 13px` inside the ticket stub.
     - **Center Icon:** `16×16px` vector icon (`🔥` flame, `🐷` coin, or `⭐` star) centered in the right `31×32px` chamber.
- **Outer Card Structure (`358px` width):**
  - Container Fill: `#F0F4FF` (`color.surface.card`), Border: `1px solid #CBD5E1` (`2px solid #1E40AF` when claimable), Corner Radius: `16px`, Padding: `16px`, Vertical Gap: `12px`.
  - **Top Section (`Horizontal`, Gap `12px`):**
    - Left: `56×56px` Scalloped Ticket Stub Icon.
    - Right (`Vertical`, Gap `4px`, `Fill Container`):
      - Micro-Badge Pill (`Radius: 6px`, Padding `2px 8px`, Fill `#DBEAFE` or `#FFEDD5`, Text `11px SemiBold #1E40AF` or `#0F172A`, e.g., `រង្វាន់វិន័យ • Streak Milestone`).
      - Bilingual Challenge Title (`type.body.primary` `#0F172A`).
      - Bilingual Subtitle (`type.caption.sub` `#475569`).
  - **Horizontal Perforation Divider:** `1px dashed #CBD5E1` spanning full inner width (`326px`).
  - **Bottom Status / CTA Strip (`Radius: 12px`, Fill `#F8FAFC`, Padding `10px 12px`):**
    - Houses a leading micro-badge (`#FFEDD5` or `#E0E7FF`, Radius `6px`, Padding `4px 8px`, e.g., `5/7 ថ្ងៃ • 5/7 Days`) + trailing status text or `ទទួលរង្វាន់ / Claim Badge` action.

### 2.5 Component: `Keypad / 4-Digit PIN & Numeric Grid`
Elevated from reference `photo_8`, maintaining the clean 4-box PIN indicator layout and 3-column bottom keypad with a high-contrast `#1E293B` backspace utility key.

- **4-Digit PIN Indicator Row (`Component: PIN-Cells`):**
  - Layout: `Horizontal`, Width `358px`, Item Spacing `12px`, Alignment `Center`.
  - 4 Individual Cells: Each **`78 × 64 px`** (or `68 × 64 px` centered), Corner Radius **`14px`**.
  - **Cell Variants (`CellState`):**
    - `Empty`: Fill `#F0F4FF`, Border `1px solid #CBD5E1`, Center Placeholder Dash `-` (`#64748B`, `color.ink.placeholder`).
    - `Focused (Next Digit)`: Fill `#FFFFFF`, Border `2px solid #1E40AF`, subtle pulsing `#DBEAFE` outer halo (`4px`).
    - `Filled`: Fill `#F0F4FF`, Border `2px solid #0F172A`, Center `14×14px` solid circle in `#1E40AF` Cobalt.
    - `Error (Wrong PIN)`: Fill `#FFEDD5`, Border `2px solid #FF6B35`, horizontal shake animation.
- **Numeric Keypad Grid (`Component: PIN-Keypad`):**
  - Layout: `Vertical`, Width `358px`, Row Gap `10px`.
  - **Rows 1–3 (`1–2–3`, `4–5–6`, `7–8–9`):** 3 equal columns (`Fill Container`, `~112.6px` width × **`60px` height** each, Column Gap `10px`).
    - Key Styling: Fill `#F0F4FF`, Border `1px solid #CBD5E1`, Radius `14px`, Shadow `0 2px 0 #CBD5E1`, Digit Typography `26px Bold #0F172A` (`type.display.keypad`).
    - `Pressed` State: Fill `#DBEAFE`, Border `2px solid #1E40AF`, Shadow `0px`.
  - **Row 4 (Biometric + `0` + `#1E293B` Backspace):**
    - *Variant A (With Biometric Quick Key — Default on Screen 2):*
      - Col 1 (`112.6 × 60px`): Fill `#E0E7FF`, Border `1px solid #CBD5E1`, Radius `14px`, `24×24px` FaceID/Fingerprint icon in `#1E40AF` + micro caption `ស្កេន / Bio`.
      - Col 2 (`112.6 × 60px`): Digit `0` in `#F0F4FF`.
      - Col 3 (`112.6 × 60px`): **Dark Secondary Accent (`#1E293B`)** fill, Radius `14px`, centered white backspace tag icon (`⌫`, `24×20px`, `#FFFFFF` fill with `#1E293B` `×` cutout).
    - *Variant B (2-Span Zero Key — Reference `photo_8` parity option):*
      - Col 1–2 Span (`235px × 60px`): Digit `0` in `#F0F4FF` (`Radius: 14px`), with Biometric button placed directly above keypad.
      - Col 3 (`113px × 60px`): `#1E293B` Backspace key (`⌫`).

### 2.6 Component: `Navigation / 4-Tab Bottom Bar`
Elevated from reference `photo_19`, `photo_20`, `photo_23`, `photo_24` into a crisp 4-tab financial navigation bar.

- **Figma Variant Property:** `ActiveTab = 1-Home | 2-Jars | 3-Activity | 4-Profile`
- **Auto-Layout Blueprint:**
  - Width: `390px`, Height: `68px` content bar + `20px` bottom OS safe area (`88px` total)
  - Fill: `#F8FAFC` with top border `1px solid #CBD5E1` and subtle upward elevation `0 -4px 16px rgba(15, 23, 42, 0.05)`
  - 4 Equal Tab Columns (`Width: Fill Container ~97.5px`, `Height: 68px`, Hit target `>48×48dp`, `Vertical` stack, Alignment `Center / Center`, Gap `4px`):
    1. **Home (ទំព័រដើម):** Piggy-house / coin-home icon (`24×24px`, `2px` stroke) + bilingual label `ទំព័រដើម • Home` (`11px SemiBold`).
    2. **Jars (ពាងសន្សំ):** Clay savings-jar icon (`24×24px`, `2px` stroke) + `ពាង • Jars`.
    3. **Activity (ប្រតិបត្តិការ):** Receipt / ledger clock icon (`24×24px`, `2px` stroke) + `ប្រវត្តិ • Activity`.
    4. **Profile (គណនី):** User / gear badge icon (`24×24px`, `2px` stroke) + `គណនី • Profile`.
  - **Active vs. Inactive Styling:**
    - `Active`: Top pill indicator (`24×3px`, Radius `9999px`, Fill `#1E40AF`), Icon filled with `#DBEAFE` + `2px` `#1E40AF` stroke, Label `#1E40AF` Bold.
    - `Inactive`: Icon `2px` `#475569` stroke (no fill), Label `#475569` Medium.

### 2.7 Component: `Mascot / Kon Jruk (កូនជ្រូក)`
- **Figma Component Set Properties:**
  - `Pose`: `1-Hero-Tucking` | `2-Cheering-Milestone` | `3-Calm-Neutral` | `4A-Sweaty-Empty` | `4B-Sweaty-BudgetAlert`
  - `Size`: `Hero (180px)` | `Medium (120px)` | `Mini (48px)`
  - `Backdrop`: `SoftIce-Circle (#F0F4FF)` | `Cobalt-Glow (#DBEAFE)` | `Tangerine-Burst (#FFEDD5)` | `None`
- **Vector Construction Rules:**
  - Flattened boolean-clean paths with uniform **`2px` `#0F172A` stroke**, `Round Cap`, `Round Join`, and `Scale Stroke` locked to preserve `2px` weight across layout resizing.
  - Build each size as its own drawn master (not a scaled instance) so the stroke stays exactly `2px` at 48, 120 and 180px.
- **Interactive State Variants (`State` property)** — used where Kon Jruk is tappable (onboarding hero, jar header "pat to cheer", empty-state illustration, streak header):

| `State` | Visual Treatment | Motion | When |
| :--- | :--- | :--- | :--- |
| `Default` | Pose as specified, backdrop circle `#F0F4FF` | 2s idle breathe (scale 1.00 → 1.02) | Resting |
| `Hover` | Backdrop shifts to `#E0E7FF`; ears perk 4° | 150ms ease-out | Pointer preview / desktop prototype |
| `Pressed` | Squash: scale X 1.06 / Y 0.94, eyes close to `^ ^` | 120ms ease-in | Touch down |
| `Active` | Swaps to `Pose=2-Cheering` for 1.2s, 6 `#FF6B35` sparkle particles (ink-outlined) | 400ms spring, then returns to Default | Tap released / deposit confirmed |
| `Disabled` | 40% opacity, greyscale fill, `2px #94A3B8` outline, eyes closed (sleeping `z`) | None | Feature locked, offline, or Reduce-Motion static frame |

- Hit area for a tappable mascot is its backdrop circle (≥ `120×120px`); it never overlaps a CTA.

### 2.8 Compound Components Used Across Screens

| Component | Key Properties | Spec Summary |
| :--- | :--- | :--- |
| `Card / Hero Balance` | `Currency=USD-Primary / KHR-Primary`, `Visibility=Shown / Masked` | `#F0F4FF` fill, `2px #0F172A` outline, radius 20, padding 20, gap 12. Bilingual label → `type.display.balance` amount in `#0F172A` → `≈` secondary-currency caption + `#E0E7FF` rate pill → docked 2-button row (`+ Nhort` Cobalt primary, `− Spend` Dark Utility `#1E293B`), each 48px tall, fill width, gap 8. Eye toggle 48×48 top-right masks figures as `••••`. |
| `Card / Goal Jar Bento` | `Size=1x1 / 2x1`, `Progress=Empty / Steady / Near / Done` | `#F0F4FF`, radius 16, padding 14, `shadow.card.tactile`. 32px jar icon (2px stroke) → title (`type.body.primary`, max 2 lines) → saved `$`/`៛` → 6px Cobalt rail on `#DBEAFE` track → `%` micro-badge. `Done` adds a `#FFEDD5` "Full!" stub with ink outline. |
| `Control / Segmented Toggle` | `Options=2 / 3`, `Selected=1..3` | 52px track `#E2E8F0` radius 12, thumb `#FFFFFF` with `2px #0F172A`; the Spend thumb adds a 4px ink-outlined Tangerine underline. Bilingual labels. |
| `Chip / Filter & Category` | `State`, `Icon=On/Off`, `Tone=Cobalt / Tangerine` | 40px visual / 48px hit, pill radius, 20px 2px-stroke icon + bilingual label (`ខ្មែរ • EN`). |
| `Badge / Micro` | `Tone=CobaltSoft / TangerineSoft / IndigoSoft / Ink` | Radius 6–8, padding 2×8, `type.micro.badge`; text colour per contrast table. |
| `List / Transaction Row` | `Type=Nhort / Spend`, `Divider=On/Off` | 64px min height, 40px icon tile (`#DBEAFE` Nhort / `#FFEDD5` Spend), title + jar/category caption, trailing amount (`+$` in `#1E40AF`, `−៛` in `#C2410C`) above time caption. Sign and icon carry meaning, not colour alone. |
| `Row / Settings` | `Trailing=Chevron / Switch / Value / Segmented`, `Tone=Default / Destructive` | 56px min height, 24px leading icon, bilingual stacked label, 48×48 trailing control. Destructive uses `#B91C1C` text + outlined icon. |
| `Input / Star Rating` | `Value=0..5` | Five 40px stars in 48px hit boxes. Empty: `2px #0F172A` outline; filled: `#FF6B35` fill + ink outline. Caption below changes with value. |
| `Input / Photo Slot` | `State=Empty / Filled / Uploading / Error` | 96×96, radius 12. Empty: dashed `2px #CBD5E1` with camera-plus icon. Filled: thumbnail + 24px ink `×` badge inside a 48px hit area. |
| `Feedback / Toast` | `Tone=Success / Warning / Info`, `Mascot=On/Off` | `#0F172A` bar, radius 16, white text, Mini Kon Jruk left, 4s auto-dismiss, `Undo` text button in `#DBEAFE`. |

---

## 3. 4-Page Figma File Organization & Build Plan

To keep the design file clean for product designers, translators, and mobile engineers (Flutter / React Native / Swift / Kotlin), the Figma file (`Nhort-KonJruk-v1.0.fig`) is structured into **4 dedicated pages**:

```
📁 Nhort KonJruk (ញាត់កូនជ្រូក) — Mobile Design System & UI
 ├── 📄 Page 1: 01_Foundations & Tokens (60-30-10, Khmer/EN Type, Grid, Kon Jruk Sheet)
 ├── 📄 Page 2: 02_Component Library (Atomic Controls, Bento Cards, Scalloped Tickets, Sheets)
 ├── 📄 Page 3: 03_Core Product Screens (Screens 1–10 Master Artboards + Bilingual Variants)
 └── 📄 Page 4: 04_Interactive Flows & Dev Handoff (Prototype Noodles, Redlines, JSON Copy)
```

### Page-by-Page Structure & Build Sequence

| Page # & Name | Canvas Frames & Sections | Figma Workflow & Variable Bindings |
| :--- | :--- | :--- |
| **Page 1:**<br>`01_Foundations & Tokens` | **Section 1.1:** Cover & Brand Manifesto<br>**Section 1.2:** 5-Role Color Variables & 60-30-10 Visual Meter<br>**Section 1.3:** WCAG AA Contrast Audit Cards<br>**Section 1.4:** Khmer (`Kantumruy Pro`) + English (`Plus Jakarta Sans`) Type Styles<br>**Section 1.5:** Spacing (`8pt`), Corner Radii (`6px–24px`), & `2px` `#0F172A` Icon Grid<br>**Section 1.6:** **Kon Jruk (កូនជ្រូក)** Master Character turnaround & 4-Pose Turnkey Sheet | 1. Create Figma Variable Collection `01_Color_Tokens` with the 5 semantic roles (`bg`, `surface`, `accent`, `badge`, `ink`).<br>2. Create Variable Collection `02_Spatial_Radii` (`radius-badge-6` through `radius-sheet-24`).<br>3. Define Text Styles with `1.45x–1.50x` line height and bind paragraph spacing.<br>4. Draw Kon Jruk vector master poses with `2px` `#0F172A` outline styles attached. |
| **Page 2:**<br>`02_Component Library` | **Section 2.1:** Buttons, Segmented Toggles & Micro-Badges (`#DBEAFE`, `#FFEDD5`, `#E0E7FF`)<br>**Section 2.2:** Form Inputs, Currency Entry, Dropdowns, Star Rating & Photo Slots<br>**Section 2.3:** PIN Indicator Cells & 3×4 Numeric Keypad (`#F0F4FF` + `#1E293B`)<br>**Section 2.4:** Hero Balance Card (with cut-out CTA dock) & Goal Jar Bento Cards<br>**Section 2.5:** Scalloped Ticket & Milestone Cards (SVG boolean notches + dashed divider)<br>**Section 2.6:** Bottom Sheets (`24px` top radius), Calendar Modal & Clock Dial Modal<br>**Section 2.7:** Top App Bars & 4-Tab Bottom Navigation Bar | 1. Build atomic components first (`Micro-Badge`, `Icon-2px`, `Button`).<br>2. Assemble compound cards (`Bento-Jar-Card`, `Scalloped-Ticket-Card`) using nested instances and Auto Layout `Fill Container`.<br>3. Configure Component Properties (Boolean visibility toggles for badges, Instance Swap for icons and Kon Jruk poses, Text properties for Khmer/English strings). |
| **Page 3:**<br>`03_Core Product Screens` | **Row A (Onboarding & Security):**<br>• `Screen 01` — Welcome & Onboarding<br>• `Screen 02` — 4-Digit PIN & Biometric Lock<br>**Row B (Core Savings & Jars):**<br>• `Screen 03` — Home Dashboard (Bento Grid)<br>• `Screen 04` — Goal Jar Detail<br>• `Screen 05` — Quick-Tuck / Expense Bottom Sheet (+ Calendar/Clock sub-modals)<br>**Row C (History, Gamification & Empty State):**<br>• `Screen 06` — Activity & Filter Screen<br>• `Screen 07` — Streaks & Milestone Rewards<br>• `Screen 08` — Empty / Zero State<br>**Row D (Settings & Feedback):**<br>• `Screen 09` — Settings & Preferences<br>• `Screen 10` — Feedback & Rating Sheet (+ Photo Picker sub-sheet) | 1. Instantiate `390×844px` root frames (`Fill: #F8FAFC`, `Clip Content: True`).<br>2. Apply vertical Auto Layout to scrollable body containers with `16px` horizontal padding and `16px` section spacing.<br>3. Verify the **60-30-10 color balance** on every artboard (`60%` `#F8FAFC` canvas, `30%` `#F0F4FF` cards/sheets, `10%` `#1E40AF` / `#FF6B35` / pastel badges).<br>4. Audit Khmer glyph clipping across all headers, pills, and buttons. |
| **Page 4:**<br>`04_Interactive Flows & Dev Handoff` | **Section 4.1:** End-to-End Prototype Flow (Onboarding → PIN → Home → Quick-Tuck → Jar Detail → Streaks)<br>**Section 4.2:** Edge-Case Flow (New Jar / Empty State → First Nhort Deposit)<br>**Section 4.3:** Settings & Feedback Flow (Profile → Settings → Feedback → Date/Time/Photo Sheets)<br>**Section 4.4:** Redline Specs, Accessibility Touch-Target Overlay (`48×48dp` boxes) & `copy-dictionary.json` String Key Mapping | 1. Wire Smart Animate transitions (`300ms Ease Out` for bottom sheets sliding up from `Y: 844` to `Y: 120`; `200ms Dissolve` for tab switches).<br>2. Attach `copy-dictionary.json` key annotations (e.g., `screens.home.cta_nhort`) to every text layer for automated localization export. |
