# User flows

Five journeys cover every screen. Screen codes match the frame names in Figma
(page **03 Core Product Screens**; the same rows live on page **04 Flows & Dev Handoff**).

```mermaid
flowchart LR
  A01[Splash] --> A02[Onboarding x3] --> A05[Language] --> A06[Phone] --> A07[OTP] --> A08[Create PIN] --> A10[Face ID] --> A11[Profile setup] --> A12[All set] --> C01[Home]
  A09[Unlock PIN] --> C01
  C01 -->|Nhort| C04[Quick-Tuck sheet] --> D08[Tuck success] --> C03[Jar detail]
  C01 -->|Spend| C05[Spend sheet] --> C09[Activity]
  C03 -->|Withdraw| D07[Withdraw sheet]
  C09 --> D06[Filter sheet] --> D04[Filtered list] --> D02[Transaction detail] --> D03[Delete confirm]
  C09 --> D10[Search]
  C01 --> C02[Jars] --> C08[Create jar]
  C01 --> C10[Streaks & rewards] --> D09[Reward claimed]
  C01 -->|Bell| D01[Notifications]
  C01 --> C12[Profile] --> E01[Edit profile] & E02[Notifications] & E03[Currency] & E04[Budget] & E05[Change PIN] & C13[Language] & E10[FAQ] & C14[Feedback] & E09[Log out]
```

## 1 · First launch & sign-up
Splash → onboarding (swipe) → language → phone + OTP → PIN → Face ID → profile → done.
Returning users land on **A09 Unlock PIN** instead.

![First launch flow](images/flow-1-signup.webp)

## 2 · Tuck money in (Nhort)
The core loop. The centre **Nhort** tab (or the coral button on the balance card) opens the
Quick-Tuck sheet: pick an amount and a jar → success → jar detail. Withdraw lives on the jar.

![Nhort flow](images/flow-2-nhort.webp)

## 3 · Track spending
Log a spend, then find it again: activity → filter → filtered list → detail → delete confirm.
Search is in the Activity header.

![Track spending flow](images/flow-3-track.webp)

## 4 · Goals & rewards
Create a goal jar, keep the daily streak, claim rewards from scalloped tickets.

![Goals flow](images/flow-4-goals.webp)

## 5 · Profile & settings
Everything under the Profile tab, plus the inbox from the bell and the offline state.

![Settings flow](images/flow-5-settings.webp)
