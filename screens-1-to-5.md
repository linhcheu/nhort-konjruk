# Nhort KonJruk (ញាត់កូនជ្រូក) — Screen Specs 1–5

> **⚠️ v2 supersedes parts of this document (2026-11-29).** The Figma file is now the source of truth: https://www.figma.com/design/fpGO2hP63ZibX1iUkNUr16
> - **Palette:** Teal & Coral (PDF theme 5, fintech) used as *solid blocks*: primary `#008080`, pop `#FF6F61` (ink text only), gold `#FFC857`, deep block `#1D4040`, surface `#EAF4F3`, canvas `#FFFFFF`, ink `#0A2525`, coral text `#B83A2E`. Cobalt/Tangerine values below are retired.
> - **Type:** one font per language. ខ្មែរ = **Kantumruy Pro**, English = **Fredoka**. `Type/*` styles bind family/size/line-height to the Figma *Language* variable collection (modes ខ្មែរ / English).
> - **Language rule:** a screen shows *only* Khmer or *only* English — no `ខ្មែរ • English` lockups. Every string is a `str/*` variable mirrored in `copy-dictionary.json`. Language is changed from Profile → Change language (full page), not a floating pill.
> - **Mascot:** Kon Jruk v2 — bold flat digital art, deep-marine outlines (3/2.6/2px), cel-shade, teal krama headscarf.
> - **Icons:** single flattened solid vectors (24px grid) — scale without breaking apart.
> - **Footer:** white 28px-radius bar + scroll fade, filled icons, raised center teal "+ ញាត់" coin FAB; inactive labels `#5E7A79`.


> Onboarding, security, and the core save/spend loop.
> Tokens, type styles and components are defined in `design-system.md` and `components-and-figma-plan.md`. Every copy key below exists in `copy-dictionary.json`.

**Conventions used on every screen**

| Item | Rule |
| :--- | :--- |
| Frame | `390 × 844`, fill `color.bg.canvas #F8FAFC`, clip content. Status bar 48px, page margin 16px, content width 358px. |
| Auto-layout notation | `▼ V` = vertical stack, `▶ H` = horizontal stack, `gap` = item spacing, `pad` = padding (T R B L, or V H). `fill` = Fill Container, `hug` = Hug Contents. |
| Bilingual lockup | **Stacked** (Khmer `type.body.primary` above English `type.caption.sub` `#475569`) for titles/rows; **inline** (`ខ្មែរ • English`) for buttons, chips and pills. The UI language setting decides which line is primary. In English mode the order flips and Khmer becomes the caption. |
| Numbers | Western digits, `tabular-nums`. `$` prefix with 2 decimals; `៛` suffix after a thin space, no decimals. |
| Touch | Every tappable element has a hit area of at least 48×48. Hit areas are shown as an overlay on Figma page 4. |
| 60-30-10 check | Each screen ends with an accent-area estimate against the ≤ 33,000px² budget (design-system §2.3). |

---

## Screen 1 — Welcome & Onboarding (សូមស្វាគមន៍)

**Job:** Explain the value in 10 seconds, let the user pick a language before reading anything else, and get them to PIN setup.
**Mascot:** `Pose=1-Hero-Tucking`, `Size=Hero 180`, `State=Default` with a tap-to-cheer `Active` state.

### Layout (top → bottom)

```
▼ V  Screen/01-Welcome                         fill 390×844, pad 0 16 34 16
├─ ▶ H  TopRow                                 h 56, space-between, align center
│   ├─ Logo/Wordmark                           "ញាត់កូនជ្រូក" 18 Bold + coin-slot glyph, #0F172A
│   └─ Segmented/LanguagePill (2 options)      h 40 (hit 48), pill, track #F0F4FF, 1px #CBD5E1
│        ├─ Opt "ខ្មែរ"  (Selected: #FFFFFF thumb, 2px #0F172A)
│        └─ Opt "EN"
├─ Spacer 12
├─ ▼ V  HeroStage (Carousel, 3 slides)         fill × 420, radius 20, fill #F0F4FF, 2px #0F172A
│   │                                          pad 24, gap 16, align center
│   ├─ Mascot/KonJruk  Pose=1, 180             centered on 220px #E0E7FF circle
│   ├─ ▼ V  Copy                               gap 8, align center, max-w 310
│   │   ├─ Title  type.h1.screenTitle          onboarding.slide{n}.title
│   │   └─ Body   type.body.regular #475569    onboarding.slide{n}.body
│   └─ ▶ H  PageDots                           gap 8; active 24×8 #1E40AF pill, idle 8×8 #CBD5E1
├─ Spacer fill (flex)
├─ ▼ V  ActionGroup                            gap 12
│   ├─ Button/Primary  Size=Large              onboarding.cta.getStarted
│   └─ Button/Text (#1E40AF, 48 hit)           onboarding.cta.login
└─ Text/Legal  type.micro.badge #475569        onboarding.legal (Terms + Privacy are inline links, 48 hit each)
```

### Slide content and motion

| Slide | Mascot moment | Title / Body keys |
| :--- | :--- | :--- |
| 1 | Kon Jruk lifts a gold ៛/$ coin above its head slot, three Tangerine motion ticks (ink-outlined) | `onboarding.slide1.*` |
| 2 | Same pose; three tiny clay jars (labelled tuition, trip, laptop) appear behind it | `onboarding.slide2.*` |
| 3 | The coin drops into the slot; a Tangerine flame badge pops up beside it | `onboarding.slide3.*` |

- Swipe horizontally between slides; the dots are also tappable. Auto-advance every 5s and pause on touch. Auto-advance is off when Reduce Motion is on.
- Tapping Kon Jruk plays the `Active` cheer (400ms) and a light haptic.

### Interaction flow

1. **Language pill.** Switching language swaps every string instantly (crossfade 150ms) and saves to `settings.language`. This is the first decision on screen because it changes how everything else reads.
2. **Get Started** → Screen 2 in *Create PIN* mode.
3. **Log in** → phone/OTP flow (out of scope) → Screen 2 in *Unlock* mode.
4. **Terms / Privacy links** open an in-app web sheet (24px top radius).

### Copy

| Key | ខ្មែរ | English |
| :--- | :--- | :--- |
| `onboarding.slide1.title` | ញាត់បន្តិចៗ ក្លាយជាច្រើន | Tuck a little, grow a lot |
| `onboarding.slide1.body` | តាមដានប្រាក់សន្សំ ទាំងដុល្លារ និងរៀល នៅកន្លែងតែមួយ។ | Track your savings in dollars and riel, all in one place. |
| `onboarding.slide2.title` | ពាងមួយ សម្រាប់ក្តីស្រមៃមួយ | A jar for every dream |
| `onboarding.slide2.body` | បង្កើតគោលដៅ ដូចជាថ្លៃសិក្សា ដំណើរកម្សាន្ត ឬកុំព្យូទ័រថ្មី។ | Set goals for tuition, a trip, or a new laptop. |
| `onboarding.slide3.title` | សន្សំរាល់ថ្ងៃ ទទួលរង្វាន់ | Save daily, earn rewards |
| `onboarding.slide3.body` | សន្សំជាប់ៗគ្នា ហើយដោះសោស្លាកសញ្ញាពីកូនជ្រូក។ | Keep your streak alive and unlock badges with Kon Jruk. |
| `onboarding.cta.getStarted` | ចាប់ផ្ដើម | Get Started |
| `onboarding.cta.login` | មានគណនីរួចហើយ? ចូលគណនី | Already have an account? Log in |
| `onboarding.legal` | ការបន្ត មានន័យថាអ្នកយល់ព្រមលើ {terms} និង {privacy} | By continuing, you agree to the {terms} and {privacy} |
| `onboarding.languageLabel` | ភាសា | Language |

### States and accessibility

- The language pill is announced as "Language, Khmer selected, 1 of 2".
- The carousel is a labelled region; screen readers navigate slides as pages.
- The Hero stage uses Soft Ice, not Cobalt. That keeps the only accent area to the CTA, the active dot and the language thumb outline.
- **60-30-10:** accent area ≈ CTA 358×56 + dot 24×8 ≈ 20,200px² ✅

---

## Screen 2 — 4-Digit PIN & Biometric Lock (លេខ PIN)

**Job:** Unlock in under 2 seconds and make PIN creation feel safe. There is **no mascot** on this screen; it is a pure utility screen (design-system §6.3).
**Modes:** `Create` → `Confirm` → `Unlock` (plus `Error`, `Lockout` and `Biometric prompt`).

### Layout

```
▼ V  Screen/02-PIN                              fill, pad 0 16 34 16
├─ ▶ H  TopBar                                  h 56; Back (48) only in Create/Confirm
├─ Spacer 24
├─ ▼ V  Header                                  gap 8, align center
│   ├─ Icon/LockCircle                          56×56 #DBEAFE circle, 24px lock, 2px #1E40AF
│   ├─ Title    type.h1.screenTitle             pin.{mode}.title
│   └─ Subtitle type.body.regular #475569       pin.{mode}.subtitle
├─ Spacer 32
├─ ▶ H  PIN-Cells                               gap 12, center; 4 × (68×64, radius 14)
├─ ▼ V  StatusLine                              h 40, align center (error / lockout text, live region)
├─ Spacer fill
├─ ▼ V  PIN-Keypad  Variant=A                   gap 10, w 358
│   ├─ ▶ H  1 2 3                               each fill × 60, gap 10
│   ├─ ▶ H  4 5 6
│   ├─ ▶ H  7 8 9
│   └─ ▶ H  [Biometric #E0E7FF] [0] [⌫ #1E293B]
├─ Spacer 16
└─ Button/Text  pin.forgot.link                    #1E40AF, h 48, center
```

### Behaviour

| Event | Result |
| :--- | :--- |
| Digit tap | The next cell fills (Cobalt dot, 120ms scale-in) with a light haptic. The focused cell moves on. |
| 4th digit | Auto-submits with no confirm button. In `Create` mode it moves to `Confirm`; in `Confirm` mode a mismatch shows `pin.error.mismatch` and resets. |
| Backspace | Clears the last cell. Long-press for 600ms clears all cells. |
| Wrong PIN | Cells switch to `Error` (`#FFEDD5`, 2px ink border, ink-outlined Tangerine ring) with a 300ms horizontal shake and a heavy haptic. `pin.error.wrong` shows the tries left. |
| 5 wrong tries | `Lockout` state: keypad disabled (`State=Disabled`), countdown in `pin.error.lockout`. |
| Biometric key | Opens the OS prompt with `pin.biometric.prompt`. On success it unlocks; on cancel it stays on the PIN screen. Hidden if biometrics are off in Settings. |
| Unlock success | Cells flash Cobalt 150ms → fade to Screen 3 (250ms). |
| Forgot PIN | Opens a bottom sheet with `pin.forgot.sheetTitle` / `pin.forgot.sheetBody` and verifies by OTP to the registered phone. |

### Copy

| Key | ខ្មែរ | English |
| :--- | :--- | :--- |
| `pin.create.title` | បង្កើតលេខ PIN ៤ ខ្ទង់ | Create a 4-digit PIN |
| `pin.create.subtitle` | ប្រើលេខនេះ ដើម្បីបើកកូនជ្រូករបស់អ្នក | You'll use it to open your piggy bank |
| `pin.confirm.title` | បញ្ចូលលេខ PIN ម្ដងទៀត | Re-enter your PIN |
| `pin.confirm.subtitle` | ដើម្បីប្រាកដថាត្រឹមត្រូវ | Just to make sure it matches |
| `pin.unlock.title` | បញ្ចូលលេខ PIN របស់អ្នក | Enter your PIN |
| `pin.unlock.subtitle` | ដើម្បីបើកកូនជ្រូករបស់អ្នក | to unlock your piggy bank |
| `pin.error.wrong` | លេខ PIN មិនត្រឹមត្រូវ។ នៅសល់ {n} ដងទៀត | Incorrect PIN. {n} tries left. |
| `pin.error.mismatch` | លេខ PIN មិនដូចគ្នាទេ។ សូមសាកម្ដងទៀត | PINs don't match. Please try again. |
| `pin.error.lockout` | ព្យាយាមច្រើនដងពេក។ សូមរង់ចាំ {s} វិនាទី | Too many tries. Wait {s} seconds. |
| `pin.biometric.key` | ស្កេន | Scan |
| `pin.biometric.prompt` | ដោះសោដោយស្នាមម្រាមដៃ ឬផ្ទៃមុខ | Unlock with fingerprint or face |
| `pin.forgot.link` | ភ្លេចលេខ PIN? | Forgot PIN? |
| `pin.forgot.sheetTitle` | កំណត់លេខ PIN ឡើងវិញ | Reset your PIN |
| `pin.forgot.sheetBody` | យើងនឹងផ្ញើលេខកូដ ៦ ខ្ទង់ ទៅលេខទូរស័ព្ទរបស់អ្នក។ | We'll send a 6-digit code to your phone number. |
| `pin.forgot.cta` | ផ្ញើលេខកូដ | Send code |
| `pin.a11y.cellsFilled` | បានបញ្ចូល {n} ក្នុងចំណោម ៤ | {n} of 4 digits entered |
| `pin.a11y.backspace` | លុប | Delete |

### Accessibility

- Keys are 112×60 (hit ≥ 48). Digits are 26px Bold `#0F172A` on `#F0F4FF` (16.23:1). The backspace glyph is white on `#1E293B` (14.63:1).
- The status line is a polite live region. Errors are never shown by colour or shake alone.
- PIN cells never show digits. They show a dot plus an announced count (`pin.a11y.cellsFilled`).
- **60-30-10:** accent area ≈ lock circle + filled dots + biometric key ≈ 12,000px² ✅. The keypad's 30% Soft Ice dominates, as intended.

---

## Screen 3 — Home Dashboard (ទំព័រដើម)

**Job:** Answer "how much do I have, can I spend, and how are my goals?" at a glance, with one-tap Save and Spend.
**Mascot:** `Mini 48`, `Pose=3-Calm` in the greeting. It swaps to `Pose=4B-BudgetAlert` when the budget is ≥ 85%.

### Layout

```
▼ V  Screen/03-Home                             fill; ScrollBody + fixed BottomNav
├─ ▼ V  ScrollBody                              pad 8 16 112 16, gap 20
│   ├─ ▶ H  Greeting                            h 56, gap 12, align center
│   │   ├─ Mascot/KonJruk Mini 48 (Pose 3 | 4B)
│   │   ├─ ▼ V  (fill)                          home.greeting / home.greetingSub
│   │   ├─ Chip/Streak                          40h pill #FFEDD5, ink-outlined Tangerine flame + "{n} ថ្ងៃ" #9A3412 → Screen 7
│   │   └─ IconButton/Bell 48                   2px ink; 8px Tangerine dot w/ ink ring when unread
│   │
│   ├─ Card/HeroBalance                         #F0F4FF, 2px #0F172A, r20, pad 20, gap 12
│   │   ├─ ▶ H  LabelRow                        home.balance.label + Eye toggle (48)
│   │   ├─ Amount  type.display.balance         "$1,240.50"
│   │   ├─ ▶ H  SecondaryRow  gap 8             "≈ 5,086,050 ៛" caption + Badge/IndigoSoft home.balance.rate
│   │   └─ ▶ H  ActionDock  gap 8               fill × 48 each
│   │       ├─ Button/Primary  home.cta.nhort    (+ icon)
│   │       └─ Button/DarkUtility home.cta.spend (− icon)
│   │
│   ├─ Card/MonthlyBudget                       #F0F4FF, r16, pad 16, gap 10
│   │   ├─ ▶ H  Title (home.budget.title + month)  ·  Badge home.budget.left
│   │   ├─ ProgressRail                         h 10, r 9999, track #DBEAFE, fill #1E40AF
│   │   │                                        ≥85%: fill #FF6B35 + 2px ink outline on fill
│   │   └─ Caption  home.budget.spentOf         #475569
│   │
│   ├─ ▶ H  SectionHeader                       home.jars.title  ·  Button/Text home.jars.seeAll
│   └─ Grid/BentoJars                           2 cols, gap 12, rows auto
│       ├─ Card/GoalJar  Size=2x1               (largest or pinned jar)
│       ├─ Card/GoalJar  Size=1x1
│       ├─ Card/GoalJar  Size=1x1
│       └─ Card/GoalJar  Variant=AddNew         dashed 2px #CBD5E1, + icon, home.jars.new
└─ Navigation/BottomBar  ActiveTab=1-Home       fixed bottom, 88h
```

**Sample data in Figma** (Cambodia-specific, all fictional):

| Jar | Saved / Target | State |
| :--- | :--- | :--- |
| ថ្លៃសិក្សា ឆមាសទី២ • Semester 2 tuition | $640 / $800 | Near (80%) |
| ដើរលេងកែប • Kep beach trip | 410,000 ៛ / 600,000 ៛ | Steady (68%) |
| ប្រាក់បម្រុងបន្ទាន់ • Emergency fund | $95 / $500 | Steady (19%) |

### Interaction flow

| Trigger | Result |
| :--- | :--- |
| `+ Nhort` | Screen 5 opens with the toggle on Nhort and the amount focused. |
| `− Spend` | Screen 5 opens with the toggle on Spend. |
| Eye toggle | Masks every figure on Home as `••••`. The setting persists, and figures are masked by default in the app switcher snapshot. |
| Tap rate pill | Tooltip `home.balance.rateHint`. The rate is editable in Settings. |
| Budget ≥ 85% | Rail turns Tangerine (ink-outlined), the pill switches to `home.budget.near`, and the mascot becomes Pose 4B with a one-time toast `toast.budgetNear`. |
| Budget > 100% | Pill `home.budget.over` (`#B91C1C` text on `#FFEDD5`, plus a warning icon). |
| Tap jar card | Screen 4. A long press opens quick actions (Tuck in / Edit / Pin to top). |
| No jars | The bento grid is replaced by the Screen 8 variant `Context=NoJars` inline (Medium mascot). |
| Pull to refresh | Kon Jruk Mini does a coin-flip spinner. |

### Copy

| Key | ខ្មែរ | English |
| :--- | :--- | :--- |
| `home.greeting` | សួស្ដី {name}! | Hi, {name}! |
| `home.greetingSub` | ថ្ងៃនេះ ញាត់បានហើយឬនៅ? | Tucked anything in today? |
| `home.streakChip` | {n} ថ្ងៃ | {n}-day streak |
| `home.balance.label` | ប្រាក់សន្សំសរុប | Total savings |
| `home.balance.rate` | $1 ≈ {rate} ៛ | $1 ≈ {rate} ៛ |
| `home.balance.rateHint` | អត្រាប្ដូរប្រាក់ ដែលអ្នកកំណត់ក្នុងការកំណត់ | The exchange rate you set in Settings |
| `home.balance.show` | បង្ហាញចំនួនទឹកប្រាក់ | Show amounts |
| `home.balance.hide` | លាក់ចំនួនទឹកប្រាក់ | Hide amounts |
| `home.cta.nhort` | ញាត់ | Nhort (Save) |
| `home.cta.spend` | ចំណាយ | Spend |
| `home.budget.title` | ថវិកាប្រចាំខែ | Monthly budget |
| `home.budget.spentOf` | បានចាយ {spent} ក្នុងចំណោម {total} | {spent} of {total} spent |
| `home.budget.left` | នៅសល់ {amount} | {amount} left |
| `home.budget.near` | ជិតដល់ថវិកាហើយ | Almost at your limit |
| `home.budget.over` | លើសថវិកា {amount} | Over by {amount} |
| `home.jars.title` | ពាងសន្សំ | Goal Jars |
| `home.jars.seeAll` | មើលទាំងអស់ | See all |
| `home.jars.new` | ពាងថ្មី | New jar |

### Accessibility

- The Hero card reads as a single sentence: "Total savings, 1,240 dollars 50 cents, about 5,086,050 riel".
- Budget status always has a text pill as well as the rail colour.
- Bento cards have at least 48px of tappable height per row. The whole card is one target.
- **60-30-10:** accent area ≈ Nhort CTA 175×48 + budget rail 326×10 + jar rails 3×~150×6 + nav active ≈ 16,500px² ✅. This is why the Hero card is Soft Ice, not Cobalt.

---

## Screen 4 — Goal Jar Detail (ព័ត៌មានលម្អិតពាង)

**Job:** Show progress toward one goal, keep motivation up, and keep a clear deposit/withdrawal history.
**Mascot:** `Medium 120`. Its mood follows progress:

| Progress | Pose | Mood line key |
| :--- | :--- | :--- |
| 0% (no deposits) | `4A-Sweaty-Empty` | `jarDetail.mood.empty` |
| 1–74% | `3-Calm-Neutral` | `jarDetail.mood.steady` |
| 75–99% | `2-Cheering` | `jarDetail.mood.near` |
| 100% | `2-Cheering` + confetti (one-time) | `jarDetail.mood.done` |

### Layout

```
▼ V  Screen/04-JarDetail                        fill; Scroll + fixed ActionBar
├─ ▶ H  TopBar                                  h 56: Back 48 · Title (jar name, 1 line, ellipsis) · Overflow 48
├─ ▼ V  ScrollBody                              pad 8 16 120 16, gap 20
│   ├─ Card/JarHeader                           #F0F4FF, 2px #0F172A, r20, pad 20, gap 14, align center
│   │   ├─ ▶ H  (gap 16, align center)
│   │   │   ├─ Mascot/KonJruk Medium 120 (pose by progress, tappable)
│   │   │   └─ ▼ V  SpeechBubble               #FFFFFF, r16, 2px ink, tail left; jarDetail.mood.*
│   │   ├─ ▼ V  Figures  gap 4, align center
│   │   │   ├─ Saved  type.display.balance     "$640.00"
│   │   │   └─ Caption  jarDetail.ofTarget     "of $800.00 goal"
│   │   ├─ ProgressRail  h 12 + Badge "80%"    Cobalt on #DBEAFE
│   │   └─ ▶ H  StatPills  gap 8, wrap
│   │       ├─ Badge/CobaltSoft  jarDetail.toGo
│   │       ├─ Badge/IndigoSoft  jarDetail.deadline
│   │       └─ Badge/TangerineSoft jarDetail.pace   (only if behind schedule)
│   ├─ Card/Tip  (optional)                     #F0F4FF r16 pad 14, bulb icon, jarDetail.tip
│   ├─ ▶ H  SectionHeader                       jarDetail.history.title · FilterChip (All/In/Out)
│   └─ ▼ V  Group/History  (per month)          #F0F4FF r16, rows divided by 1px #CBD5E1
│       ├─ MonthLabel  type.micro.badge #475569 "វិច្ឆិកា 2026 • Nov 2026"
│       └─ List/TransactionRow × n               Nhort: "+$20.00" #1E40AF · Withdraw: "−$15.00" #C2410C
└─ ▶ H  ActionBar (fixed)                       pad 12 16 34 16, gap 8, #F8FAFC, top 1px #CBD5E1
    ├─ Button/SoftSurface  jarDetail.cta.withdraw   fill × 52
    └─ Button/Primary      jarDetail.cta.tuckIn     fill × 52  (flex 1.6)
```

### Interaction flow

1. **Tuck in** → Screen 5 with the toggle on Nhort and this jar preselected (chip locked with a check).
2. **Withdraw** → Screen 5 in withdraw mode (a Spend-styled toggle labelled `quickTuck.mode.withdraw`). Before saving, a confirm dialog appears: `confirm.withdraw.title` / `confirm.withdraw.body`. Withdrawals never push the saved amount below 0; trying shows `error.withdrawTooMuch`.
3. **Reaching 100%** → full-screen confetti (1.2s, skipped under Reduce Motion), mascot `Active`, and toast `toast.jarFull`. Primary CTA changes to `jarDetail.cta.celebrate` → Screen 7 with the badge preview.
4. **Overflow menu** → Edit jar (name, target, deadline, icon), Pin to Home, Archive, Delete (`confirm.deleteJar.*`, destructive red).
5. **Swipe left on a history row** → Edit / Delete (48px action buttons). Delete offers an undo toast for 5s.

### Copy

| Key | ខ្មែរ | English |
| :--- | :--- | :--- |
| `jarDetail.ofTarget` | ក្នុងចំណោមគោលដៅ {target} | of {target} goal |
| `jarDetail.toGo` | នៅខ្វះ {amount} ទៀត | {amount} to go |
| `jarDetail.deadline` | គោលដៅ៖ {date} | Target: {date} |
| `jarDetail.pace` | ញាត់ {amount} ក្នុងមួយសប្ដាហ៍ ដើម្បីទាន់ពេល | Tuck {amount}/week to stay on time |
| `jarDetail.tip` | ញាត់ចំនួនតូចៗ ជារៀងរាល់ថ្ងៃ ងាយជាងញាត់ច្រើនម្ដង។ | Small daily tucks are easier than one big one. |
| `jarDetail.mood.empty` | ពោះខ្ញុំនៅទទេ... ញាត់កាក់ដំបូងបានទេ? | My tummy's empty... tuck in the first coin? |
| `jarDetail.mood.steady` | ល្អណាស់! យើងកំពុងធំឡើងបន្តិចម្ដងៗ។ | Nice! We're growing bit by bit. |
| `jarDetail.mood.near` | ជិតដល់ហើយ! បន្តិចទៀតប៉ុណ្ណោះ! | So close! Just a little more! |
| `jarDetail.mood.done` | ពាងពេញហើយ! អ្នកពិតជាពូកែមែន! | Jar full! You did it! |
| `jarDetail.history.title` | ប្រវត្តិពាង | Jar history |
| `jarDetail.history.in` | ញាត់ចូល | Tucked in |
| `jarDetail.history.out` | ដកចេញ | Withdrawn |
| `jarDetail.cta.tuckIn` | ញាត់ចូលពាង | Tuck in |
| `jarDetail.cta.withdraw` | ដកចេញ | Withdraw |
| `jarDetail.cta.celebrate` | ទទួលស្លាកសញ្ញា | Claim your badge |
| `jarDetail.menu.edit` | កែសម្រួលពាង | Edit jar |
| `jarDetail.menu.pin` | ខ្ទាស់នៅទំព័រដើម | Pin to Home |
| `jarDetail.menu.archive` | ទុកក្នុងបណ្ណសារ | Archive |
| `jarDetail.menu.delete` | លុបពាង | Delete jar |

### Accessibility

- The speech bubble text is real text, not baked into the illustration, and is read after the jar name.
- The progress rail exposes `progressbar` with value text "80 percent, 160 dollars to go".
- **60-30-10:** accent area ≈ CTA 210×52 + rail 318×12 + 3 badges ≈ 17,800px² ✅.

---

## Screen 5 — Quick-Tuck / Expense Bottom Sheet (ញាត់ / ចំណាយ)

**Job:** Log a save or a spend in about 5 seconds: amount → category or jar → done. Date and time default to now.
**Mascot:** none inside the sheet. On success, the toast shows Mini `Pose=1-Hero-Tucking`, or `4B` if the spend crosses the budget.

### Layout

```
Overlay/Scrim                                   390×844, #0F172A @ 48%, tap = dismiss (with unsaved-check)
▼ V  Sheet/QuickTuck                            w 390, max-h 92%, r 24 24 0 0, fill #F8FAFC,
│                                               shadow.sheet.modal, pad 0 16 34 16, gap 16
├─ Handle                                       40×5 #CBD5E1 in 20px grab zone
├─ ▶ H  SheetHeader                             quickTuck.title · IconButton/Close 48
├─ Control/SegmentedToggle  Options=2           quickTuck.mode.nhort | quickTuck.mode.spend
├─ ▼ V  AmountBlock                             #F0F4FF r20 pad 16, gap 10, align center
│   ├─ ▶ H  CurrencySwitch (pill, 40h / 48 hit) "$" | "៛"
│   ├─ Amount  type.display.keypad 40px         "$5.00" (caret Cobalt; placeholder "0" #64748B)
│   ├─ Caption  "≈ 20,500 ៛"  #475569
│   └─ ▶ H  QuickChips  gap 8, scroll-x        USD: +$1 +$5 +$10 +$20 · KHR: +1,000 +5,000 +10,000 +20,000 ៛
├─ ▼ V  PickerSection                           gap 8
│   ├─ Label  quickTuck.jarLabel (Nhort) | quickTuck.categoryLabel (Spend)
│   └─ ▶ H  ChipRow  wrap, gap 8               Nhort → jar chips · Spend → category chips (categories.*)
├─ ▶ H  DateTimeRow  gap 12                     two Input/DateTimeTrigger, fill × 52 each
│   ├─ quickTuck.dateLabel  → value "ថ្ងៃនេះ, 29 វិច្ឆិកា • Today, Nov 29"
│   └─ quickTuck.timeLabel  → value "8:30 ព្រឹក • 8:30 AM"
├─ Input/Text  quickTuck.noteLabel              h 52, placeholder quickTuck.notePlaceholder
└─ Button/Primary Large                         quickTuck.cta.save{Mode}; Disabled until amount > 0 and a jar/category is chosen
```

**Mode differences**

| | Nhort (ញាត់) | Spend (ចំណាយ) |
| :--- | :--- | :--- |
| Toggle thumb | White, 2px ink, Cobalt underline | White, 2px ink, ink-outlined Tangerine underline |
| Picker | Goal jar chips (+ `quickTuck.newJar`) | Category chips: food, coffee, transport, phone top-up, study, shopping, bills, family, health, fun, other |
| CTA | `quickTuck.cta.saveNhort` — Cobalt | `quickTuck.cta.saveSpend` — Cobalt (the single primary colour stays consistent; mode is shown by the toggle, icon and label) |
| Budget preview | — | Caption under amount: `quickTuck.budgetAfter` turns `#C2410C` when result ≥ 85% |

### Pickers (sub-modals)

- **Date** → `Modal/Calendar` (component §2.3). Today is ringed with an ink-outlined Tangerine ring and the selection is filled Cobalt. Future dates are disabled for Spend. Quick pills above the grid: `picker.today`, `picker.yesterday`.
- **Time** → `Modal/Clock`, with a keyboard toggle for typed entry. 12h or 24h follows the device setting, and AM/PM is labelled `picker.am` / `picker.pm`.

### Interaction flow

1. The sheet slides up 300ms ease-out from Y 844 and the amount field auto-focuses with the OS decimal pad (integer pad for ៛).
2. A quick chip *adds* to the amount, and each tap shows a +1 bounce. Long-pressing a chip sets the amount instead of adding.
3. Switching currency converts the typed value at the saved rate and shows the original in the caption.
4. Save → button shows a 600ms coin-drop spinner → sheet closes → toast (`toast.tucked` or `toast.spent`) with **Undo** (5s) → Home figures count up over 400ms.
5. Dragging down or tapping the scrim when there is unsaved input → `confirm.discard.*` dialog.
6. Errors: amount 0 → CTA stays disabled; offline → saves locally with a "pending sync" badge (`badge.pendingSync`).

### Copy

| Key | ខ្មែរ | English |
| :--- | :--- | :--- |
| `quickTuck.title` | កត់ត្រាថ្មី | New entry |
| `quickTuck.mode.nhort` | ញាត់ | Nhort (Save) |
| `quickTuck.mode.spend` | ចំណាយ | Spend |
| `quickTuck.mode.withdraw` | ដកចេញពីពាង | Withdraw from jar |
| `quickTuck.amountLabel` | ចំនួនទឹកប្រាក់ | Amount |
| `quickTuck.jarLabel` | ញាត់ចូលពាងណា? | Which jar? |
| `quickTuck.categoryLabel` | ចាយលើអ្វី? | What was it for? |
| `quickTuck.newJar` | ពាងថ្មី | New jar |
| `quickTuck.dateLabel` | កាលបរិច្ឆេទ | Date |
| `quickTuck.timeLabel` | ម៉ោង | Time |
| `quickTuck.noteLabel` | កំណត់ចំណាំ (ស្រេចចិត្ត) | Note (optional) |
| `quickTuck.notePlaceholder` | ឧ. កាហ្វេជាមួយមិត្តភក្តិ | e.g. Coffee with friends |
| `quickTuck.budgetAfter` | ក្រោយចំណាយនេះ៖ នៅសល់ {amount} | After this: {amount} left |
| `quickTuck.cta.saveNhort` | ញាត់ចូលពាង | Tuck it in |
| `quickTuck.cta.saveSpend` | រក្សាទុកការចំណាយ | Save expense |
| `quickTuck.cta.saveWithdraw` | ដកប្រាក់ | Withdraw |

Toasts, pickers, categories and confirm dialogs are shared and live under `toast.*`, `picker.*`, `categories.*` and `confirm.*` in the dictionary.

### Accessibility

- The sheet traps focus, Close is first in focus order, and Escape or the system back gesture closes it via the discard check.
- The segmented toggle is a radio group. Chips are toggle buttons with selected state announced.
- Amount text is 40px or larger, and the `≈` conversion is read after the primary amount.
- **60-30-10 (sheet only):** accent area ≈ CTA 358×56 + toggle underline + selected chip ≈ 26,000px² ✅. The dimmed backdrop doesn't count.
