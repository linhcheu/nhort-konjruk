# Nhort KonJruk (ញាត់កូនជ្រូក) — Screen Specs 6–10

> **⚠️ v2 supersedes parts of this document (2026-11-29).** The Figma file is now the source of truth: https://www.figma.com/design/fpGO2hP63ZibX1iUkNUr16
> - **Palette:** Teal & Coral (PDF theme 5, fintech) used as *solid blocks*: primary `#008080`, pop `#FF6F61` (ink text only), gold `#FFC857`, deep block `#1D4040`, surface `#EAF4F3`, canvas `#FFFFFF`, ink `#0A2525`, coral text `#B83A2E`. Cobalt/Tangerine values below are retired.
> - **Type:** one font per language. ខ្មែរ = **Kantumruy Pro**, English = **Fredoka**. `Type/*` styles bind family/size/line-height to the Figma *Language* variable collection (modes ខ្មែរ / English).
> - **Language rule:** a screen shows *only* Khmer or *only* English — no `ខ្មែរ • English` lockups. Every string is a `str/*` variable mirrored in `copy-dictionary.json`. Language is changed from Profile → Change language (full page), not a floating pill.
> - **Mascot:** Kon Jruk v2 — bold flat digital art, deep-marine outlines (3/2.6/2px), cel-shade, teal krama headscarf.
> - **Icons:** single flattened solid vectors (24px grid) — scale without breaking apart.
> - **Footer:** white 28px-radius bar + scroll fade, filled icons, raised center teal "+ ញាត់" coin FAB; inactive labels `#5E7A79`.


> History, rewards, recovery, preferences and feedback.
> Same conventions as `screens-1-to-5.md` (frame 390×844, 16px margins, `▼ V` / `▶ H` auto-layout notation, stacked or inline bilingual lockups, 48×48 hit areas, ≤ 33,000px² accent budget per frame).

---

## Screen 6 — Activity & Filter (ប្រវត្តិ)

**Job:** Find any save or spend quickly, see where the money went this week, and fix mistakes.
**Mascot:** none in the list. The empty and no-results states use Screen 8's component inline.

### Layout

```
▼ V  Screen/06-Activity                         fill; sticky header + list + BottomNav
├─ ▶ H  TopBar                                  h 56: Title activity.title · IconButton/Search 48 · IconButton/Calendar 48
├─ ▼ V  StickyFilters  (pins on scroll)         #F8FAFC, pad 0 16 12 16, gap 12
│   ├─ ▶ H  SummaryStrip                        #F0F4FF r16 pad 12 16, space-between
│   │   ├─ ▼ V  activity.summary.in   "+$86.00" #1E40AF
│   │   ├─ Divider 1×32 #CBD5E1
│   │   └─ ▼ V  activity.summary.out  "−$54.25" #C2410C
│   └─ ▶ H  FilterPills  scroll-x, gap 8        Chip/Filter × 5 (48 hit)
│        All · Nhort · Spend · Jar ▾ · Category ▾
├─ ▼ V  List  (sectioned)                       pad 0 16 112 16, gap 16
│   ├─ SectionHeader  "ថ្ងៃនេះ • Today"          type.h3.section + day total right-aligned (#475569)
│   ├─ Group/DayCard  #F0F4FF r16               rows separated by 1px #CBD5E1, inset 64
│   │   └─ List/TransactionRow × n
│   │        Icon tile 40 (#DBEAFE / #FFEDD5) · Title + caption · Micro-badge · Amount + time
│   ├─ SectionHeader  "ម្សិលមិញ • Yesterday"
│   ├─ Group/DayCard …
│   ├─ SectionHeader  "មុននេះ • Earlier"         sub-grouped by date label "អង្គារ 24 វិច្ឆិកា • Tue, Nov 24"
│   └─ Loader/InfiniteScroll                    coin spinner, 48h
└─ Navigation/BottomBar  ActiveTab=3-Activity
```

**Row micro-badges (≤ 1 per row, 10% accent use):**

| Badge | Tone | Key |
| :--- | :--- | :--- |
| Jar name (on Nhort rows) | `CobaltSoft` | dynamic |
| Category (on Spend rows) | `TangerineSoft` | `categories.*` |
| Streak day logged | `TangerineSoft` with flame | `badge.streakDay` |
| Currency converted | `IndigoSoft` | `badge.converted` |
| Waiting to sync | `Ink` outline | `badge.pendingSync` |

### Interaction flow

| Trigger | Result |
| :--- | :--- |
| Filter pill | Filters in place (150ms list crossfade) and updates the summary strip. Active pill is Cobalt fill with white text. |
| `Jar ▾` / `Category ▾` | A bottom sheet with a multi-select checklist and `common.apply` / `common.clear`. The pill label shows the count, e.g. "ប្រភេទ (2) • Category (2)". |
| Calendar icon | Date-range sheet with presets `activity.range.*`. |
| Search | The top bar becomes a search field (note, amount, jar). Results are highlighted. |
| Tap row | Opens Screen 5 in edit mode with the fields filled and a destructive `common.delete` link at the bottom. |
| Swipe left | Edit / Delete, with an undo toast. |
| No transactions at all | Screen 8 `Context=NoActivity`. |
| Filters match nothing | Inline mini empty state: `activity.noResults` + `common.clearFilters`. |

### Copy

| Key | ខ្មែរ | English |
| :--- | :--- | :--- |
| `activity.title` | ប្រវត្តិ | Activity |
| `activity.summary.in` | ញាត់ចូល | Tucked in |
| `activity.summary.out` | ចំណាយ | Spent |
| `activity.filter.all` | ទាំងអស់ | All |
| `activity.filter.nhort` | ញាត់ | Nhort |
| `activity.filter.spend` | ចំណាយ | Spend |
| `activity.filter.jar` | ពាង | Jar |
| `activity.filter.category` | ប្រភេទ | Category |
| `activity.group.today` | ថ្ងៃនេះ | Today |
| `activity.group.yesterday` | ម្សិលមិញ | Yesterday |
| `activity.group.earlier` | មុននេះ | Earlier |
| `activity.range.week` | សប្ដាហ៍នេះ | This week |
| `activity.range.month` | ខែនេះ | This month |
| `activity.range.lastMonth` | ខែមុន | Last month |
| `activity.range.custom` | ជ្រើសរើសខ្លួនឯង | Custom range |
| `activity.searchPlaceholder` | ស្វែងរកកំណត់ចំណាំ ឬចំនួនទឹកប្រាក់ | Search notes or amounts |
| `activity.noResults` | រកមិនឃើញទេ។ សាកប្ដូរតម្រងមើល។ | Nothing found. Try changing the filters. |

### Accessibility

- Section headers are real headings, so screen-reader users can jump between days.
- Amounts carry a sign and an icon tile, so direction never depends on colour alone. A row reads as "Spent, Coffee, 2 dollars 50 cents, 8:10 AM".
- **60-30-10:** accent area ≈ active pill + Cobalt amounts + ~6 micro-badges ≈ 9,500px² ✅.

---

## Screen 7 — Streaks & Milestone Rewards (ស្លាកសញ្ញា និងរង្វាន់)

**Job:** Make saving every day feel rewarding without dark patterns. There is no punishment for breaking a streak, only a gentle restart.
**Mascot:** `Medium 120`, `Pose=2-Cheering` in the streak header (`Pose=3-Calm` if no streak is active).

### Layout

```
▼ V  Screen/07-Streaks                          fill; scroll
├─ ▶ H  TopBar                                  Back 48 · streaks.title · Info 48 (how streaks work)
├─ ▼ V  ScrollBody                              pad 8 16 40 16, gap 20
│   ├─ Card/StreakHeader                        #F0F4FF, 2px #0F172A, r20, pad 20, gap 12
│   │   ├─ ▶ H (gap 16)
│   │   │   ├─ Mascot/KonJruk Medium 120 Pose=2 (tap = Active cheer)
│   │   │   └─ ▼ V
│   │   │       ├─ ▶ H  Flame (32, #FF6B35 + 2px ink) · Count type.display.balance "12"
│   │   │       ├─ streaks.current  "ថ្ងៃជាប់គ្នា • days in a row"
│   │   │       └─ Badge/IndigoSoft  streaks.best
│   │   └─ ▶ H  WeekStrip  7 × (40×52)          day initials (picker.weekdays) above dots:
│   │                                            done = Cobalt dot + check · today = 2px ink ring · missed = empty #CBD5E1 (never red)
│   │
│   ├─ Card/MilestoneProgress                   #F0F4FF r16 pad 16 gap 10
│   │   ├─ ▶ H  streaks.nextMilestone · Badge "12 / 30"
│   │   ├─ ProgressRail  h 12, Cobalt, with tick marks at 7 / 14 / 30 (ticket glyphs on ticks)
│   │   └─ Caption  streaks.daysToGo
│   │
│   ├─ ▶ H  Segmented/Tabs  (2)                 streaks.tab.challenges | streaks.tab.badges
│   │
│   ├─ ▼ V  ChallengesList  gap 12              Card/ScallopedTicket × n (component §2.4)
│   │   ├─ Ticket: 7-day streak                 Stub Tangerine · Badge "+50 XP" · status "5/7 ថ្ងៃ"
│   │   ├─ Ticket: No-coffee week                Stub Tangerine · progress "3/7"
│   │   ├─ Ticket: First $100                    Stub Cobalt (unlocked) · border 2px #1E40AF · CTA common.claim
│   │   └─ Ticket: Khmer New Year fund           Seasonal; Stub Cobalt; Badge "Limited" IndigoSoft
│   │
│   └─ Grid/Badges (tab 2)                      3 cols, gap 12; unlocked = full colour + ink outline,
│                                               locked = Disabled (40% + lock), label under each
└─ (no bottom nav; pushed from Home streak chip / Profile)
```

**Ticket card states:** `InProgress` (Tangerine stub, status strip with `X/Y`), `Claimable` (Cobalt 2px border + `common.claim` Primary-compact button in the strip), `Claimed` (stub turns `#DBEAFE`, check icon, strip reads `streaks.claimed`), `Expired` (Disabled style, strip `streaks.expired`).

### Interaction flow

1. **Claim** → the ticket "tears" along the perforation (300ms, stub drops 8px) → a full-screen celebration overlay with Kon Jruk Hero `Pose=2` and badge art → `streaks.celebrate.title` + `common.share` / `common.done`.
2. **Streak rule:** at least one Nhort entry of any amount in a calendar day (device time zone) counts. One "rest day" per week is allowed automatically (`streaks.restDay`), so a single missed day does not break a streak.
3. **Streak broken** → no alarm. The next app open shows a gentle toast: `toast.streakReset` with Kon Jruk `Pose=4A`.
4. **Info button** → a bottom sheet explaining the rules (`streaks.info.*`).
5. **Notifications** (if enabled) → 7:30 PM nudge `notify.streakReminder` only on days with no entry yet.

### Copy

| Key | ខ្មែរ | English |
| :--- | :--- | :--- |
| `streaks.title` | ស្លាកសញ្ញា និងរង្វាន់ | Streaks & Rewards |
| `streaks.current` | ថ្ងៃសន្សំជាប់គ្នា | days in a row |
| `streaks.best` | កំណត់ត្រាល្អបំផុត៖ {n} ថ្ងៃ | Best: {n} days |
| `streaks.nextMilestone` | គោលដៅបន្ទាប់ | Next milestone |
| `streaks.daysToGo` | នៅ {n} ថ្ងៃទៀត ដើម្បីបានស្លាកសញ្ញា “{badge}” | {n} more days to earn “{badge}” |
| `streaks.tab.challenges` | បេសកកម្ម | Challenges |
| `streaks.tab.badges` | ស្លាកសញ្ញា | Badges |
| `streaks.challenge.streak7.title` | សន្សំជាប់គ្នា ៧ ថ្ងៃ | 7-day Nhort streak |
| `streaks.challenge.streak7.body` | ញាត់យ៉ាងតិច 1,000 ៛ ជារៀងរាល់ថ្ងៃ | Tuck at least 1,000 ៛ every day |
| `streaks.challenge.noCoffee.title` | មួយសប្ដាហ៍ គ្មានកាហ្វេទិញក្រៅ | No-takeaway-coffee week |
| `streaks.challenge.noCoffee.body` | ញាត់លុយកាហ្វេចូលពាងវិញ | Tuck your coffee money into a jar instead |
| `streaks.challenge.first100.title` | ញាត់បាន $100 ដំបូង | Your first $100 |
| `streaks.challenge.first100.body` | ប្រាក់សន្សំសរុបដល់ $100 | Reach $100 in total savings |
| `streaks.challenge.newYear.title` | ពាងចូលឆ្នាំខ្មែរ | Khmer New Year jar |
| `streaks.challenge.newYear.body` | សន្សំសម្រាប់ចូលឆ្នាំ មុនខែមេសា | Save for New Year before April |
| `streaks.progress` | {done}/{total} ថ្ងៃ | {done}/{total} days |
| `streaks.claimed` | បានទទួលហើយ | Claimed |
| `streaks.expired` | ផុតកំណត់ | Expired |
| `streaks.restDay` | ថ្ងៃសម្រាក ១ ថ្ងៃក្នុងមួយសប្ដាហ៍ មិនបាត់ការសន្សំជាប់គ្នាទេ | 1 rest day a week won't break your streak |
| `streaks.celebrate.title` | អបអរសាទរ! អ្នកទទួលបានស្លាកសញ្ញាថ្មី | Woohoo! You earned a new badge |
| `streaks.info.title` | ការសន្សំជាប់គ្នា ដំណើរការយ៉ាងដូចម្ដេច? | How do streaks work? |
| `streaks.info.body` | ញាត់ចំនួនណាក៏បាន យ៉ាងហោចណាស់ម្ដងក្នុងមួយថ្ងៃ។ យើងអនុញ្ញាតឱ្យសម្រាក ១ ថ្ងៃក្នុងមួយសប្ដាហ៍។ | Tuck any amount at least once a day. You get 1 rest day each week. |
| `streaks.badge.locked` | មិនទាន់ដោះសោ | Locked |

### Accessibility

- Week strip dots carry a check or ring as well as colour, and each is announced ("Monday, saved").
- The celebration overlay can be dismissed at once and respects Reduce Motion (static badge + haptic).
- Rewards are badges and XP only. There are no loss-framing countdowns or paid "streak freezes".
- **60-30-10:** accent area ≈ flame + week dots + rail + 3 ticket stubs (56²) + 1 claim button ≈ 24,000px² ✅. The header is Soft Ice so the stubs stand out.

---

## Screen 8 — Empty / Zero State (មិនទាន់មានអ្វីទេ)

**Job:** Turn "nothing here" into a single clear next step. The tone is warm and a little sheepish, never guilt-inducing.
**Mascot:** `Hero 180`, `Pose=4A-Sweaty-Empty` (Kon Jruk peeks into its own empty coin slot, one sweat drop, a tiny puff of air).

One component (`Pattern/EmptyState`) with a `Context` property drives every empty or error screen:

| `Context` | Where it appears | Title / Body / CTA keys | CTA action |
| :--- | :--- | :--- | :--- |
| `NoJars` *(hero example)* | Jars tab, Home bento area | `empty.noJars.*` | Create-jar sheet |
| `NoActivity` | Activity tab | `empty.noActivity.*` | Screen 5 (Nhort) |
| `ZeroBalance` | Jar Detail with $0 / 0 ៛ | `empty.zeroJar.*` | Screen 5 with the jar preselected |
| `BudgetHit` | Home, when spend ≥ 100% (uses `Pose=4B`) | `empty.budgetHit.*` | Activity filtered to this month |
| `Offline` | Any screen when a fetch fails | `empty.offline.*` | Retry |
| `Error` | Unexpected failure | `empty.error.*` | Retry |

### Layout (`Context=NoJars`, full screen in the Jars tab)

```
▼ V  Screen/08-Empty                            fill, align center; BottomNav ActiveTab=2-Jars
├─ ▶ H  TopBar                                  Title nav.jars (left), no actions
├─ Spacer fill (min 40)
├─ ▼ V  EmptyState  w 326, gap 16, align center
│   ├─ ▼ V  MascotStage                         220×220 circle #F0F4FF, 2px #CBD5E1 dashed ring
│   │   └─ Mascot/KonJruk Hero 180 Pose=4A (tap = wiggle + sweat drop falls)
│   ├─ Title  type.h1.screenTitle, center       empty.noJars.title
│   ├─ Body   type.body.regular #475569, center empty.noJars.body  (max 3 lines KH)
│   └─ Button/Primary Large, w fill            empty.noJars.cta   ← the single recovery action
├─ ▼ V  Suggestions (optional, NoJars only)     gap 8, pad-top 8
│   ├─ Caption  empty.noJars.ideas  #475569
│   └─ ▶ H  ChipRow wrap                        3 idea chips (Chip/Filter Tone=Cobalt, outline): tuition · trip · emergency
│                                               (tapping prefills the create-jar sheet)
└─ Spacer fill (min 112)                        clears bottom nav
```

### Copy

| Key | ខ្មែរ | English |
| :--- | :--- | :--- |
| `empty.noJars.title` | អូ៎! ខ្ញុំមិនទាន់មានពាងសោះ | Oops! No jars yet |
| `empty.noJars.body` | បង្កើតពាងដំបូងរបស់អ្នក សម្រាប់ក្តីស្រមៃមួយ ហើយយើងនឹងសន្សំជាមួយគ្នា។ | Create your first jar for one dream, and we'll save toward it together. |
| `empty.noJars.cta` | បង្កើតពាងដំបូង | Create my first jar |
| `empty.noJars.ideas` | គំនិតល្អៗ៖ | Need ideas? |
| `empty.idea.tuition` | ថ្លៃសិក្សា | Tuition |
| `empty.idea.trip` | ដើរលេងខេត្ត | Province trip |
| `empty.idea.emergency` | ប្រាក់បម្រុង | Emergency fund |
| `empty.noActivity.title` | មិនទាន់មានប្រវត្តិនៅឡើយ | No activity yet |
| `empty.noActivity.body` | ការញាត់ និងការចំណាយរបស់អ្នក នឹងបង្ហាញនៅទីនេះ។ | Your tucks and spends will show up here. |
| `empty.noActivity.cta` | ញាត់លើកដំបូង | Make your first tuck |
| `empty.zeroJar.title` | ពោះខ្ញុំនៅទទេ... | My tummy's still empty... |
| `empty.zeroJar.body` | សូម្បីតែ 500 ៛ ក៏ជាការចាប់ផ្ដើមដ៏ល្អដែរ។ | Even 500 ៛ is a great start. |
| `empty.zeroJar.cta` | ញាត់កាក់ដំបូង | Tuck in the first coin |
| `empty.budgetHit.title` | អូយ! ថវិកាខែនេះអស់ហើយ | Whoa! This month's budget is used up |
| `empty.budgetHit.body` | មិនអីទេ។ មកមើលថាលុយទៅណាខ្លះ ហើយកែតម្រូវសម្រាប់ខែក្រោយ។ | It's okay. Let's see where it went and adjust for next month. |
| `empty.budgetHit.cta` | មើលការចំណាយ | Review spending |
| `empty.offline.title` | គ្មានអ៊ីនធឺណិត | You're offline |
| `empty.offline.body` | ការញាត់របស់អ្នកត្រូវបានរក្សាទុកក្នុងទូរស័ព្ទ ហើយនឹងធ្វើសមកាលកម្មពេលភ្ជាប់វិញ។ | Your tucks are saved on this phone and will sync when you're back online. |
| `empty.offline.cta` | ព្យាយាមម្ដងទៀត | Try again |
| `empty.error.title` | មានបញ្ហាបន្តិចហើយ | Something went wrong |
| `empty.error.body` | កូនជ្រូកកំពុងរៀបចំឡើងវិញ។ សូមសាកម្ដងទៀតបន្តិចទៀត។ | Kon Jruk is tidying up. Please try again in a moment. |
| `empty.error.cta` | ព្យាយាមម្ដងទៀត | Try again |

### Rules

- **Exactly one** primary button. Idea chips are optional helpers, not competing CTAs.
- The copy says what happened, why it's fine, and what to do, all within 3 lines of Khmer.
- Never blame the user ("you spent too much") and never use red or alarm icons. `BudgetHit` uses Pose 4B with a caution flag and `#FFEDD5`.
- **60-30-10:** accent area ≈ CTA 326×56 ≈ 18,300px² ✅.

---

## Screen 9 — Settings & Preferences (ការកំណត់)

**Job:** Change currency, language and security in two taps. The layout is a clean, scannable grouped list with no mascot except the profile card avatar (Mini 48).

### Layout

```
▼ V  Screen/09-Settings                         fill; scroll; BottomNav ActiveTab=4-Profile
├─ ▶ H  TopBar                                  settings.title
├─ ▼ V  ScrollBody                              pad 8 16 112 16, gap 20
│   ├─ Card/Profile                             #F0F4FF r20 pad 16, ▶ H gap 12
│   │   Avatar (Mini Kon Jruk or photo 56) · ▼ V name + masked phone "+855 ●● ●●● 123" · Chevron
│   │
│   ├─ Group "settings.group.money"             SectionLabel type.micro.badge #475569 + Card r16
│   │   ├─ Row  Trailing=Segmented  settings.currency     [ $ USD | ៛ KHR ]   (sets primary display currency)
│   │   ├─ Row  Trailing=Value      settings.rate         "4,100 ៛"  → edit sheet (numeric)
│   │   └─ Row  Trailing=Value      settings.budget       "$300 / month" → edit sheet
│   │
│   ├─ Group "settings.group.app"
│   │   ├─ Row  Trailing=Segmented  settings.language     [ ខ្មែរ | EN ]
│   │   └─ Row  Trailing=Switch     settings.notifications  (+ sub-caption settings.notificationsHint)
│   │
│   ├─ Group "settings.group.security"
│   │   ├─ Row  Trailing=Switch     settings.biometric
│   │   ├─ Row  Trailing=Chevron    settings.changePin    → Screen 2 (Verify → Create → Confirm)
│   │   └─ Row  Trailing=Switch     settings.hideBalance
│   │
│   ├─ Group "settings.group.support"
│   │   ├─ Row  Chevron  settings.feedback   → Screen 10
│   │   ├─ Row  Chevron  settings.faq
│   │   ├─ Row  Chevron  settings.terms
│   │   └─ Row  Chevron  settings.privacy
│   │
│   ├─ Button/DestructiveOutline  settings.logout     fill × 52, #B91C1C text + logout icon
│   └─ Caption center #475569  settings.version "v1.0.0"
└─ Navigation/BottomBar ActiveTab=4-Profile
```

Row anatomy: 56px min height, `pad 12 16`, 24px 2px-stroke icon in a 40px `#DBEAFE` tile, stacked bilingual label, trailing control in a 48×48 hit area. Rows are divided by 1px `#CBD5E1` inset 68px.

### Interaction flow

| Control | Behaviour |
| :--- | :--- |
| Currency segmented | Swaps primary and secondary currencies on every screen immediately and shows the toast `toast.currencyChanged`. Stored amounts are unchanged; only the display changes. |
| Exchange rate | Bottom sheet with a numeric field and the `settings.rateHint` helper. Validates 3,000–6,000; out of range shows `error.rateRange`. |
| Language segmented | Same behaviour as Screen 1. Layout reflows; tested for Khmer line wrap on every row. |
| Biometric switch | Turning it on prompts the OS biometric check first. If the device has no biometrics, the row is disabled with the caption `settings.biometricUnavailable`. |
| Change PIN | Current PIN → new PIN → confirm, then the toast `toast.pinChanged`. |
| Notifications | Turning it on triggers the OS permission prompt. If the OS denies it, the row shows `settings.notificationsDenied` with an "Open settings" link. |
| Log out | Opens the dialog `confirm.logout.*`; the destructive button is on the right in red text. |

### Copy

| Key | ខ្មែរ | English |
| :--- | :--- | :--- |
| `settings.title` | ការកំណត់ | Settings |
| `settings.group.money` | លុយ និងរូបិយប័ណ្ណ | Money & currency |
| `settings.group.app` | កម្មវិធី | App |
| `settings.group.security` | សុវត្ថិភាព | Security |
| `settings.group.support` | ជំនួយ និងព័ត៌មាន | Help & info |
| `settings.currency` | រូបិយប័ណ្ណចម្បង | Main currency |
| `settings.rate` | អត្រាប្ដូរប្រាក់ | Exchange rate |
| `settings.rateHint` | $1 ស្មើនឹងប៉ុន្មានរៀល? យើងប្រើតម្លៃនេះ ដើម្បីបង្ហាញចំនួនប្រហាក់ប្រហែល។ | How many riel is $1? We use this to show approximate amounts. |
| `settings.budget` | ថវិកាប្រចាំខែ | Monthly budget |
| `settings.perMonth` | {amount} / ខែ | {amount} / month |
| `settings.language` | ភាសា | Language |
| `settings.notifications` | ការជូនដំណឹង | Notifications |
| `settings.notificationsHint` | រំលឹកឱ្យញាត់ និងព័ត៌មានថវិកា | Tuck reminders and budget alerts |
| `settings.notificationsDenied` | ការជូនដំណឹងត្រូវបានបិទក្នុងការកំណត់ទូរស័ព្ទ | Notifications are off in your phone settings |
| `settings.openPhoneSettings` | បើកការកំណត់ទូរស័ព្ទ | Open phone settings |
| `settings.biometric` | ដោះសោដោយស្នាមម្រាមដៃ / ផ្ទៃមុខ | Fingerprint / Face unlock |
| `settings.biometricUnavailable` | ទូរស័ព្ទនេះមិនគាំទ្រមុខងារនេះទេ | Not available on this phone |
| `settings.changePin` | ប្ដូរលេខ PIN | Change PIN |
| `settings.hideBalance` | លាក់ចំនួនទឹកប្រាក់ ពេលបើកកម្មវិធី | Hide amounts when opening the app |
| `settings.feedback` | ផ្ញើមតិកែលម្អ | Send feedback |
| `settings.faq` | សំណួរដែលសួរញឹកញាប់ | FAQ |
| `settings.terms` | លក្ខខណ្ឌប្រើប្រាស់ | Terms of Use |
| `settings.privacy` | គោលការណ៍ឯកជនភាព | Privacy Policy |
| `settings.logout` | ចាកចេញ | Log out |
| `settings.version` | កំណែ {version} | Version {version} |

### Accessibility

- Every switch announces its label and state ("Fingerprint / Face unlock, switch, on"). Segmented controls are radio groups.
- Destructive red `#B91C1C` reaches 6.18:1 and always has an icon.
- **60-30-10:** accent area ≈ active segment thumbs (outline only) + switch tracks (Cobalt on) + `#DBEAFE` icon tiles ≈ 21,000px² ✅. The icon tiles are counted as micro-badge accent.

---

## Screen 10 — Feedback & Rating Sheet (មតិកែលម្អ)

**Job:** Collect structured feedback (topic, when, rating, comment, screenshots) in a calm form that never feels like a chore.
**Presentation:** a full-height bottom sheet (`r 24 24 0 0`, 92% height) over a dimmed Settings screen. A Mini Kon Jruk peeks over the sheet edge (Pose 3), and switches to Pose 2 after submit.

### Layout

```
Overlay/Scrim  #0F172A @ 48%
▼ V  Sheet/Feedback                             w 390, h 92%, r 24 24 0 0, #F8FAFC, pad 0 16 34 16
├─ Handle 40×5 · Mascot Mini 48 Pose 3 overlapping the top edge (-24px, decorative)
├─ ▶ H  SheetHeader                             feedback.title (+ subtitle) · Close 48
├─ ▼ V  ScrollBody  gap 16
│   ├─ Input/Dropdown  feedback.topicLabel      → Sheet/CategoryTopicList (radio list, 56px rows)
│   ├─ ▶ H  gap 12                               Input/DateTimeTrigger × 2 (fill × 52)
│   │   ├─ feedback.dateLabel   (defaults today)
│   │   └─ feedback.timeLabel   (defaults now)
│   ├─ Card/Rating                              #F0F4FF r16 pad 16 gap 12, align center
│   │   ├─ Prompt  type.body.primary             feedback.ratingPrompt
│   │   ├─ Input/StarRating  Value=0..5          5 × 40px stars in 48 hit
│   │   └─ Caption (live)                        feedback.rating.{1..5}
│   ├─ Card/Comment                             #F0F4FF r16 pad 16 gap 8
│   │   ├─ Label  feedback.commentLabel
│   │   ├─ TextArea  h 120, #F8FAFC, r12, 1px #CBD5E1, placeholder feedback.commentPlaceholder (#64748B)
│   │   └─ Counter right  "0 / 500"
│   └─ ▼ V  Attachments  gap 8
│       ├─ ▶ H  feedback.photosLabel · Caption feedback.photosLimit
│       └─ ▶ H  gap 12                           Input/PhotoSlot × 3 (96×96)
└─ ▼ V  Footer (sticky)                         pad-top 12, top 1px #CBD5E1
    └─ Button/Primary Large  feedback.cta.submit   Disabled until topic chosen AND (rating > 0 OR comment ≥ 10 chars)
```

**Topic list (`feedback.topic.*`):** bug / something's broken · idea / feature request · money & numbers look wrong · Khmer text or translation · design & ease of use · other.

### Interaction flow

1. **Topic field** → a sub-sheet with a radio list. The selection closes it and fills the field with the chosen label.
2. **Date / Time** → the shared Calendar / Clock modals (same as Screen 5). They answer "when did this happen?", and future dates are disabled.
3. **Stars** → tap or drag across. The caption updates live (`feedback.rating.{n}`). Choosing 1–2 stars reveals a gentle helper line `feedback.lowRatingHelper` above the comment box.
4. **Photo slot** → an action sheet: `feedback.photo.camera` / `feedback.photo.gallery` / `common.cancel`. Max 3 images, 5 MB each, auto-compressed. Slots fill left to right. `×` removes a photo with an undo toast. Over the limit shows `error.photoLimit`; a file that is too big shows `error.photoSize`.
5. **Submit** → button spinner → the sheet body becomes a success state (Kon Jruk Medium `Pose=2`, `feedback.success.title` / `feedback.success.body`, `common.done`). Failure keeps the input and shows `error.network` with Retry.
6. Closing with unsaved input → `confirm.discard.*`.

### Copy

| Key | ខ្មែរ | English |
| :--- | :--- | :--- |
| `feedback.title` | ផ្ញើមតិកែលម្អ | Send feedback |
| `feedback.subtitle` | ជួយកូនជ្រូកឱ្យកាន់តែប្រសើរ | Help make Kon Jruk better |
| `feedback.topicLabel` | ប្រធានបទ | Topic |
| `feedback.topicPlaceholder` | ជ្រើសរើសប្រធានបទ | Choose a topic |
| `feedback.topic.bug` | មានអ្វីមួយខូច | Something's broken |
| `feedback.topic.idea` | គំនិត ឬមុខងារថ្មី | Idea or new feature |
| `feedback.topic.numbers` | លេខ ឬចំនួនទឹកប្រាក់មិនត្រូវ | Numbers look wrong |
| `feedback.topic.language` | អក្សរខ្មែរ ឬការបកប្រែ | Khmer text or translation |
| `feedback.topic.design` | ការរចនា និងភាពងាយស្រួល | Design & ease of use |
| `feedback.topic.other` | ផ្សេងៗ | Other |
| `feedback.dateLabel` | កើតឡើងថ្ងៃណា? | When did it happen? |
| `feedback.timeLabel` | ម៉ោងប្រហែល | Around what time? |
| `feedback.ratingPrompt` | តើអ្នកពេញចិត្តនឹងញាត់កូនជ្រូកប៉ុណ្ណា? | How do you like Nhort KonJruk? |
| `feedback.rating.1` | មិនពេញចិត្តសោះ | Not for me |
| `feedback.rating.2` | គួរកែលម្អ | Needs work |
| `feedback.rating.3` | មធ្យម | It's okay |
| `feedback.rating.4` | ល្អ | Good |
| `feedback.rating.5` | ពេញចិត្តខ្លាំង! | Love it! |
| `feedback.lowRatingHelper` | សុំទោសដែលវាមិនល្អ។ ប្រាប់យើងបន្តិចបានទេ? | Sorry it wasn't great. Mind telling us a bit more? |
| `feedback.commentLabel` | មតិរបស់អ្នក | Your comments |
| `feedback.commentPlaceholder` | សរសេរនៅទីនេះ... | Write here... |
| `feedback.photosLabel` | ភ្ជាប់រូបភាព | Attach photos |
| `feedback.photosLimit` | អតិបរមា ៣ រូប | Up to 3 photos |
| `feedback.photo.add` | បន្ថែមរូបភាព | Add photo |
| `feedback.photo.remove` | ដករូបភាពចេញ | Remove photo |
| `feedback.photo.camera` | ថតរូប | Take photo |
| `feedback.photo.gallery` | ជ្រើសពីវិចិត្រសាល | Choose from gallery |
| `feedback.cta.submit` | ផ្ញើមតិ | Submit feedback |
| `feedback.success.title` | អរគុណច្រើន! | Thank you so much! |
| `feedback.success.body` | កូនជ្រូកបានទទួលមតិរបស់អ្នកហើយ។ យើងអានរាល់សារ។ | Kon Jruk got your feedback. We read every message. |

### Accessibility

- The star rating is a slider ("Rating, 4 of 5, Good") with left/right adjustment. Each star still has a 48px target.
- Photo slots announce "Photo 1 of 3, empty, add photo" and their remove buttons announce "Remove photo 1".
- The counter warns via live region at 480/500.
- **60-30-10 (sheet):** accent area ≈ CTA + filled stars (5 × 40² outlined) + focused input ring ≈ 28,500px² ✅.
