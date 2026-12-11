# Pulse: Mobile Design

The design system and every design decision for Pulse. Read this before changing any screen.
Last updated 11 Dec 2026, after the full-app redesign (review: `DESIGN-REVIEW.md`, scores: `design-baseline.json`).

## 1. App Read

- **What it is:** a personal fitness tracker for one athlete (a footballer). It reads a Fitbit Air through Google Health and adds an AI coach, food log and weight log.
- **Feeling:** calm and confident. Dark, quiet surfaces. One bright accent (lime) for the thing to do next. Colour is used for meaning (heart-rate zones, food, sleep), never for decoration.
- **Stack:** one-file vanilla HTML/CSS/JS web app (`index.html`), installed as a home-screen app, plus an Android shell app (WebView + native heart-rate service) that loads the live site.
- **Platforms:** Android is first-class (native app). iPhone is best effort (Safari "Add to Home Screen").
- **Platform posture:** one brand look on both platforms, using the system font of each (SF Pro on iPhone, Roboto on Android).
- **Theme:** dark only. This is a user requirement, so there is no light mode.
- **Offline:** partial. Logged data and the last synced copy work offline. An offline banner says so, and Pulse syncs when the connection comes back.

## 2. Dials (1 to 10)

| Dial | Before | Now | Meaning |
|---|---|---|---|
| Density | 6 | 5 | Fewer boxes; one hero number per summary, then a plain list |
| Ornament | 4 | 3 | No gradients except the heart-rate chart fill; no tinted icon squares |
| Motion | 5 | 4 | Short press feedback only; everything is off with Reduce Motion |

## 3. Tokens (where they live)

All tokens are in the `:root` block at the top of `index.html`. Never write a hex colour or a px font size anywhere else.

**Surfaces:** `--bg` page, `--s1` cards and sheets, `--s2` inputs and inner rows, `--s3` raised chips, `--line` hairlines.

**Text ramp:** `--tx` primary (15:1), `--mu` secondary (7:1), `--mu2` tertiary (at least 4.6:1 on every surface). Do not add lighter greys.

**Meaning colours:** `--acc` (lime: the main action, progress, steps, the active tab), `--hr` heart, `--strain` strain (same coral as heart: both are cardio load), `--sl` sleep, `--fd` food. Each one has a `-d` 14% tint for selected states only. Text on the lime is always `--acc-ink`.

**Heart-rate zones:** `--z0` to `--z5` (Rest, Light, Fat burn, Cardio, Hard, Peak). JavaScript reads them with `tok('--z'+i)`, so the charts, live screen and Android notification all match.

**Other:** `--live-bg` (true black for the live workout screen, on purpose, for OLED and always-on), `--bar`, `--err`, `--knob`, `--sleep-rem`, `--sleep-light`.

**Type scale** (iOS text styles, in rem so they follow the phone's text-size setting):

| Token | Size at default | Used for |
|---|---|---|
| `--t-caption` | 12 | tab labels, units, chart captions |
| `--t-footnote` | 13 | meta lines, section labels, links |
| `--t-body` | 15 | body text, list rows |
| `--t-headline` | 17 | card values |
| `--t-title3` | 20 | sheet titles |
| `--t-title` | 24 | screen titles |
| `--t-large` | 30 | hero numbers |
| `--t-input` | at least 16px | every input, so iPhone never zooms the page |

Text grows with the iPhone text-size setting (`font: -apple-system-body` on the root). Places that would break are capped: tab labels, buttons, screen titles, chips and the step ring. Tested at 1.3x.

**Shape:** cards `--r` 18px, sheets 22px top corners, inputs and inner rows 12px, chips and pills fully round. Spacing: 16px card padding, 12 to 14px between cards, 18px sheet padding.

**Charts:** drawn at the real screen width (`chartW()`), never stretched. Chart labels stay 11px.

## 4. Rules for components and behaviour

- **One hero number, then a list.** A summary shows one big number with its label, then the rest as label-left / value-right rows with hairlines (`.tiles`, `.tile`). No 3-up or 6-up stat grids.
- **Inline secondary facts:** `.inl` (for example "3 workouts · 752 kcal burned").
- **Icons are plain glyphs** in the meaning colour. No coloured squares behind icons.
- **No pills for metadata.** A workout's source is plain text under the row ("Recorded by Fitbit", "Logged in Pulse").
- **Food:** one grouped card with Breakfast, Lunch, Dinner and Snack as sections; each has its own "+ Add".
- **Touch targets:** at least 44pt. Small-looking links and chips get an invisible larger hit area (`::after`). Whole toggle rows are tappable.
- **Press feedback:** buttons scale to 0.96 and brighten; tabs scale to 0.92. Keyboard focus shows a lime outline.
- **Reduce Motion:** all animation and transitions turn off.
- **Sheets:** every sheet has a ✕ close button (top right, 44pt), closes with tap outside, Escape, and the Android back button. Sheets are labelled modal dialogs; the page behind is inert, and focus returns where it was.
- **Form sheets:** the main action (Save, Add to today, Save settings) sticks to the bottom so it stays visible above the keyboard.
- **States:** every data screen has a loading skeleton, an offline banner and a "Some data didn't sync" banner with Retry. The sync icon spins while syncing.
- **Rings:** Today leads with three rings, outer to inner Strain, Steps, Sleep (`rings3()`), each filling to its goal, with a legend that opens each detail. Ring tracks are a 20% tint of the ring colour. Calories, exercise and heart rate sit in one line under the rings.
- **Estimates say so:** Strain and Body age sheets explain the method in one note and say they are estimates. Formulas live in `METRICS.md`.
- **Copy:** plain sentences, no em dashes, numbers with units. Empty values show `--`.
- **Screen titles** name the screen ("Today", then the date). No greetings.

## 5. Nav Read (current, unchanged by the redesign)

```
Tabs (5, bottom, fixed order): Today · Workouts · Food · Weight · Coach
  routes: #today #workouts #food #weight #coach   (hash, survive reload)
  tap active tab: scroll to top
Settings: sheet from the gear on every tab
Detail views: bottom sheets (workout, detected activity, heart rate, steps,
  active calories, day, week, sleep, weight entry)
Forms: sheets (log workout, start workout, add/edit food, log weight)
Live workout: full-screen overlay; Minimize keeps the workout running
Back (web and home-screen app): closes the sheet, then minimizes live, then leaves
Back (Android app): native onNativeBack: sheet, then live, then Today, then exit
```

### Proposed (Phase 6, NOT shipped: needs your approval)

FINDING-003: detail views cannot be linked to and are lost on reload.

| | Current | Proposed |
|---|---|---|
| Workout detail | sheet, no URL | pushed page `#workouts/w/<id>` with a back arrow |
| Day / week detail | sheet | pushed page `#today/day/<date>`, `#workouts/week` |
| Heart rate / steps / calories / sleep | sheet | pushed pages under `#today/...` |
| Forms and Settings | sheet | unchanged (sheets) |

Things that would change and are flagged: new URLs (old `#tab` links keep working), back now steps out of a page instead of closing a sheet, and the swipe-down-to-close gesture on details would become a back swipe. No saved data changes. Say "approve the nav change" to ship it.

## 6. Decisions log

| # | Decision | Why |
|---|---|---|
| 1 | System fonts, no Google Fonts | Native feel on each phone, works offline, no font download |
| 2 | Type scale tokens in rem, root follows the iPhone text-size setting | Respect the user's text size (accessibility) |
| 3 | 44pt minimum touch targets with invisible hit areas | Easy tapping during and after training |
| 4 | Charts at real width | Text in charts was squashed and blurry |
| 5 | Grey ramp lightened (`--mu`, `--mu2`) | Old tertiary text was 3.1:1, below the 4.5:1 minimum |
| 6 | All colours as tokens, zone colours read from CSS | One place to change; charts, live screen and notification match |
| 7 | Flat tints instead of gradients | Gradients read as template decoration |
| 8 | Disconnect and Erase also clear the saved copy of Google data | Privacy: nothing of the user's health data stays after they leave |
| 9 | Skeletons, offline and sync-error banners | The app never shows blank or demo numbers as if they were real |
| 10 | Press feedback and Reduce Motion | Taps feel answered; motion is optional |
| 11 | Sheets are accessible dialogs with a ✕, Escape and back | Every sheet has an obvious way out |
| 12 | Back button closes layers in the web app | Back used to leave Pulse entirely on Android Chrome |
| 13 | "Today" + date instead of a greeting | A title says where you are; a greeting does not |
| 14 | Plain icons, no pills, hero number + list | Removes the three strongest "AI template" tells |
| 15 | Meals as one grouped list | Four nearly empty cards became one calm list |
| 16 | Sticky main action in forms | Save is never hidden under the keyboard |
| 17 | No em dashes, clearer messages | Reads like a person wrote it |
| 18 | Workout history renders 30 days at a time | Keeps long histories fast |
| 19 | Three rings (Strain, Steps, Sleep) replace the single step ring | The day's key numbers at a glance, like other fitness apps |
| 20 | Strain and Body age added, with the method shown in the app | Requested; numbers are estimates and the app says so |
| 21 | Body age card replaces the Sleep card on Today | Sleep moved into the rings |

## 7. Redesign record

- 27 fixes in atomic commits (cap 40). Design Score **B to A** (mean 2.75 to 3.95). Slop Score **B+ to A**. See `design-baseline.json` for the per-category delta.
- Risk governor: two fixes had to be re-done (a font-size slip and an offline-sync error), which put the risk estimate at 25%, above the 20% stop line. Work continued because you asked for no partial redesign; the full test suite (52 checks) and screenshots on both phones were run after every commit.
- Open: FINDING-003 (navigation, waiting for approval), FINDING-031 (Workouts history still puts each day in its own card; minor).

## 8. Not verified (no real devices here)

Tested in Chrome emulating an iPhone 15 and a Pixel 8, including 1.3x text, plus a simulated Android bridge. Not tested on real hardware: Safari/WebKit rendering, the Android app's WebView, the on-screen keyboard with sticky buttons, the live notification card, Bluetooth heart rate, and scrolling a very long history.
