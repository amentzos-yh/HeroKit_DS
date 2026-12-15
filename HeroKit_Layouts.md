# HeroKit — Layouts

> **Version:** 1.6
> **Last updated:** 15 December 2026
> **Source:** `🌈 DS . HeroKit` → page `3. Layouts`. Figma is the source of truth when this doc and Figma disagree.
> **Naming:** colours and text styles use their Figma names. Single components are documented in `HeroKit_Components.md`.

---

## Table of Contents

1. [Bottom Nav Bars (Apps)](#1-bottom-nav-bars-apps)
2. [Footer](#2-footer)
3. [Header & Menu — Customer (Web)](#3-header--menu--customer-web)
4. [Header & Menu — Pro (Web)](#4-header--menu--pro-web)
5. [Loaders](#5-loaders)
6. [Modal, Dialog & Drawer](#6-modal-dialog--drawer)
7. [Modal _ CCF](#7-modal-_-ccf)
8. [Pro App _ Side Menu](#8-pro-app-_-side-menu)
9. [Top Bars (Apps)](#9-top-bars-apps)

---

## 1. Bottom Nav Bars (Apps)

### 1.1 Customer App _ Bottom Nav Bar

White bar with four tabs: Home, Chat, Jobs, Profile. Built like the Pro App bar.

| Component | Node | Properties |
|-----------|------|------------|
| `Customer App _ Bottom Nav Bar` | `8402:7992` | `Variation`: `Default` · 360 × 72px |
| `Customer App _ Bottom Nav Bar _ Tab` | `8402:7933` | `Link`: `Home` · `Chat` · `Jobs` · `Profile` · `State`: `Default` · `Active` · `Notification` (boolean) · 70 × 60px |

| Tab | EN label | GR label |
|-----|----------|----------|
| Home | Explore | — |
| Chat | Douleutaras chat | Douleutaras Συνομιλία |
| Jobs | My jobs | — |
| Profile | Profile | — |

- `Notification` shows the number indicator on Chat and Jobs only. It reuses `Pro App _ Bottom Nav Bar _ Number Indicator`.
- There is no Ideas tab anymore.

### 1.2 Pro App _ Bottom Nav Bar

| Component | Node | Properties |
|-----------|------|------------|
| `Pro App _ Bottom Nav Bar` | `4528:50846` | `Variation`: `Default` · 360 × 72px |
| `Pro App _ Bottom Nav Bar _ Tab` | `4528:50591` | `Link`: `Jobs` · `Chat` · `Notifications` · `Stat Center` · `Wallet` · `Reviews` · `State`: `Default` · `Active` · `Notification` (boolean) |
| `Pro App _ Bottom Nav Bar _ Number Indicator` | `1698:39390` | `Digits`: `1 digit` · `2 digits` · `99+ digits` · 18px high |

Tab label: 10px, Regular, `Shades/70`.

### 1.3 Behaviour

Bottom navigation behaves differently per platform (Material Design guidance):

1. **Android** — selecting a new item opens that destination's top-level screen. Scroll position, tab selection and in-line search are reset.
2. **iOS** — the destination shows the user's prior state. If they visited that section before, they return to the last screen viewed; otherwise the top-level screen.

---

## 2. Footer

Web footer: link groups, newsletter, app badges, language, social links on `Purple/40`; logo, legal text and partner logos on white below.

### 2.1 Components

| Component | Node | Properties |
|-----------|------|------------|
| `Footer` | `2884:93124` | `Breakpoint`: `Mobile` · `768` · `1024` · `1280` · `1440` · `1920` · `State`: `Default` · `Open Category` (Mobile) |
| `Footer _ App Badges` | `8669:23880` | Google Play + App Store badges (Greek artwork), 32px high, 16px apart · 220 × 32px. Used in every variant |
| `Footer _ Logos` | `2884:93125` | `Logo`: `Anytime` · `Elpedison (Archived)` · `IKEA` · `Skroutz` · `Psifiakos 1` · `Leroy merlin` · `Enerwave` |

Nested HeroKit components: `Accordion _ Item _ Flush` (Mobile), `Input _ Text` (newsletter), `Drop Down` (language), `Logo`.

`State=Open Dropdown` was removed (14 Dec 2026). The open language menu is shown as an example next to the set (a `Footer` instance + `Drop Down _ Menu Flyout`), see 2.6.

| Breakpoint | Size |
|------------|------|
| Mobile | 360 × 847px (1031px with `Open Category`) |
| 768 | 768 × 864px |
| 1024 / 1280 | 1024 / 1280 × 602px |
| 1440 / 1920 | 1440 / 1920 × 522px |

### 2.2 Grid

The footer follows the HeroKit layout grid (`1. Styleguide` → Grids). Top and bottom share the same side margins. Gutters 16px.

| Breakpoint | Columns | Side margins | Link groups | Right column (newsletter, app, language, social) |
|------------|---------|--------------|-------------|------------------|
| Mobile | 4 | 16px | Accordions, full width | Full width, under the accordions |
| 768 | 8 | 30px | 2 columns each, one row | 4 columns, on its own row below (32px) |
| 1024 | 12 | 50px | 2 columns each | 4 columns |
| 1280 / 1440 | 12 | 75px | 2 columns each | 4 columns |
| 1920 | 12 × 105px, centred | 242px | 2 columns each | 4 columns |

In Figma the column row is a grid auto-layout (`Frame 1000006552`): link groups span 2 columns, the right column spans 4.

### 2.3 Spacing

| Part | Spec |
|------|------|
| Purple area | Desktop: padding 32px top and bottom. Mobile: padding 24 · 16px, sections 32px apart |
| Right column | Newsletter → app badges → language field → social icons, all 32px apart |
| Social icons | 24px, 16px apart, `Shades/0 (White)` |
| White area (desktop) | Padding 32px + the side margins. Logo + legal on the left, partner logos on the right (Mobile to 1024: logos under the legal text) |
| White area (mobile) | Padding 16px. Logo → legal 16px, legal → partner logos 32px |
| Partner logos | 16px apart, also between rows when they wrap |

### 2.4 Mobile accordions (one-off dark Accordion)

`Accordion _ Item _ Flush`, `Icon=Plus-Minus`, with colour overrides for `Purple/40`. Same sizes as the light Accordion: header 48px min, padding 12 · 0, content gap 12px.

| Part / state | Light Accordion | Footer (dark) |
|--------------|-----------------|---------------|
| Item background | White | None (`Purple/40` shows) |
| Divider | `Shades/30` | `Purple/30` |
| Title | `Body/16 Semibold`, `Shades/95` | `Body/16 Semibold`, `Shades/0 (White)` |
| Icon | `Icon/Add Big` / `Icon/Remove Big`, `Blue/50` | Same icons, `Blue/30` |
| Hover | Title `Blue/50` | Title `Blue/30` |
| Pressed | Title + icon `Blue/70` | Title + icon `Blue/20` |
| Focus (keyboard) | 2px `Blue/50` ring | 2px `Blue/30` ring (`Blue/50` is 2.8:1 on `Purple/40`) |
| Links (content) | — | `Body/16`, `Blue/30`, 12px apart, underline on hover |

1. Desktop link groups: title `Body/16 Semibold` `Shades/0 (White)`, links `Body/14` `Blue/30`, underline on hover.
2. `Open Category` opens `Πελάτες`. Each link is its own text (bound to its variable) inside a `Links` frame in the Content slot.

> ⚠️ The dark look is a set of instance overrides: `Accordion _ Item _ Flush` has no dark variant. If the Accordion changes, check the overrides.

### 2.5 Newsletter

`Input _ Text` (placeholder `Newsletter/Input example`). Same states as Input Field: `Blue/50` border on hover, focus and while typing. The send icon turns `Blue/50` once there is text.

Messages (Field _ Block pattern): 4px under the field, `Body/14`, `Shades/0 (White)` on `Purple/40`. Defined in the Minibook, not drawn in Figma yet.

| # | Case | Field | EN | GR |
|---|------|-------|----|----|
| 1 | Empty, Send pressed | Error (`Coral/50` border) | Enter your email address. | Γράψε το email σου. |
| 2 | Not a valid email | Error, clears as soon as they type | Check your email address, e.g. name@example.com | Έλεγξε το email σου, π.χ. onoma@example.com |
| 3 | Sent (double opt-in) | Success (`Green/30` border, `Icon/Check Big` replaces Send, field locked) | Almost done. Open the email we sent you to confirm. | Σχεδόν έτοιμο. Άνοιξε το email που σου στείλαμε για επιβεβαίωση. |
| 4 | Already subscribed | Success | This email is already subscribed. | Αυτό το email είναι ήδη εγγεγραμμένο. |
| 5 | Couldn't send (server or offline) | Error, keeps the text, Send stays live | We couldn't subscribe you. Try again in a moment. | Δεν ολοκληρώθηκε η εγγραφή. Δοκίμασε ξανά σε λίγο. |

1. No spinner while sending.
2. Browser autofill must not tint the field: keep it `Shades/0 (White)`.

### 2.6 Language

`Drop Down` (Box), value `Language/Selected`. Mobile shows the `Language/Title` label above it; desktop doesn't.

Open menu (example next to the set): `Drop Down _ Menu Flyout` (`Search` and `Scroll` off), 4px under the field, with two `Drop Down _ Item` (`Icon=Yes`) rows:

| Row | Icon | State |
|-----|------|-------|
| Ελληνικά | `Illustration/Countries`, `Country=GR, Size=Small` (16px) | Selected: `Blue/50` + trailing `Icon/Check Big` |
| English | `Illustration/Countries`, `Country=UK, Size=Small` (16px) | Default |

No new component: the flag goes in the item's 16px icon slot. The field itself has no flag (the `Drop Down` has no leading icon).

### 2.7 Legal text and logos

1. Legal text: always 2 lines — copyright (`Footnote/Line 1`), then the links (`Footnote/Terms` · `Footnote/Privacy` · `Footnote/Anti-corruption`). Text style `HelperText  12px | 20px`, `Shades/60`.
2. Partner logos: `Footer _ Logos` at real size from 768 up (47px high, `Psifiakos 1` 48px), at 2/3 on Mobile (31.33px, `Psifiakos 1` 32px). Order: Skroutz, IKEA, Enerwave, Psifiakos 1. `Leroy merlin` and `Anytime` are in the desktop variants but hidden.

> ⚠️ Open: on Mobile the links line doesn't fit 328px at 12px and wraps to a 3rd line (more in Greek).

### 2.8 Copy

All footer texts are bound to the `Footer` variable collection: `Language 1` (Greek) and `Language 2` (English). Groups: `Company/…`, `Customers/…`, `Professionals/…`, `Country_Region/…`, `Newsletter/…`, `Download`, `Language/…`, `Footnote/…`.

> ⚠️ The Mobile variants' background is an unbound `#FFFFFF`, not `Shades/0 (White)` (desktop variants are bound).

---

## 3. Header & Menu — Customer (Web)

| Component | Node | Properties |
|-----------|------|------------|
| `Header _ Customer _ Mobile` | `1090:15915` | `State`: `Burger` · `BurgerNotification` · `Close` · `BSDIR on scroll` · `Home on scroll` · `Language`: `Greek` · `English` · `Brand`: `Douleutaras` · `YourPro` · 360 × 64px |
| `Header _ Customer _ Desktop` | `1090:15691` | `State`: `LoggedIn` · `ProReg` · `Notification` · `BSDIR on Scroll` · `Language` · `Breakpoint`: `768+` · `768-` · `Brand` · 1280 / 768 × 80px |
| `Header _ Customer _ Desktop _ Links` | `1367:30612` | `Kind`: `BecomePartner` · `LogIn` · `AllCategories` · `Chat` · `MyJobs` · `MyAccount` · `Close` · `Language` · `Hover/Active` · `Notification` |
| `Header _ Customer _ Mobile _ Links` | `1376:34887` | `Kind`: `Chat` · `MyJobs` · `SignOut` · `AllCategories` · `BurgerClose` · `Burger` · `LogIn` · `BecomePartner` · `Settings` · `SwitchToPro` · `Language` · `Hover` · `Notification` · `Language` |
| `Header _ Jobs Drop Down` | `1091:76494` | Jobs list under My Jobs |
| `Header _ Jobs Drop Down _ Item` | `3041:48439` | `Variation`: `Default` · `Hover` · 329 × 96px |
| `Menu Drop Down` | `6417:38644` | `Variation`: `Default` · `Slot` · `3rd item` / `4th item` / `Slot Placeholder` (booleans) · 240px wide |
| `Menu Drop Down _ Item` | `6417:38733` | `Label` · `Variation`: `Default` · `Hover` · `Selected` · 40px high |
| `Megamenu _ Icon` | `3150:10323` | `Kind`: `Appliances` · `Cleaning` · `Construction` · `Doors` · `Events` · `MoreServices` · `Removals` · `Renovations` · `Urgent` · 24px |
| `Icon/Web Nav/Typo Avatar` | `7255:38238` | `State`: `Default` · `Hover` · 32px initials avatar |
| `Icon/Web Nav/…` | various | 24px header icons with number badges: Briefcase, User Outline, User Pro Outline, Notifications Outline Num 1–3, Jobs, Jobs Num 1–3, Header Burger, Header Burger Num 1, Header Burger Close, Chat Bubble Stroke, Chat Bubble Stroke Num 1–3 |

**Search header examples** (single components): `Header _ Desktop _ Search` (`1090:16009`), `… _ Search 1 Tag`, `… _ Search Active`, `… _ Search 3 Tags`, and the same three for `Header _ Mobile`.

**Notes**

1. Minimum distance between menu content and the viewport edge is 40px. If less, the scroll bar appears.

> ⚠️ A second component also called `Header / 1280 / Search` (`1090:15860`) is still on the page, to be deleted.

---

## 4. Header & Menu — Pro (Web)

| Component | Node | Properties |
|-----------|------|------------|
| `Pro Menu _ Desktop _ Header` | `6836:37455` | `Breakpoint`: `1440` · `1024` · `Credit Balance` (boolean) · 80px high |
| `Pro Menu _ Desktop _ Primary Links` | `2836:34747` | `Kind`: `Jobs` · `Stat Center` · `Notifications` · `Chat` · `State`: `Default` · `Hover` · `Pressed` |
| `Pro Menu _ Desktop _ Secondary Links` | `6836:37790` | `Dropdown`: `Submenu` · `My Jobs` |
| `Pro Menu _ Desktop _ Avatar` | `6836:37385` | `Hover`: `Off` · `On` |
| `Pro Menu _ Credit Balance` | `6836:37449` | `Hover` · `Language`: `GR` · `En` · 188 × 52px |
| `Pro Menu _ Icon Links` | `6832:33232` | `Kind`: `Chat` · `Notifications` · `Bubble`: `No` · `1 digit` · `2 digit` · `3 digit` |
| `Pro Menu _ Secondary Links` | `6833:35930` | `Kind`: `Invoices` · `Bonus` · `Referral Club` · `Settings` · `Help` · `Change to Pro` · `Logout` · `Language` · `State`: `Off` · `On` |
| `Pro Menu _ Mobile _ Header` | `6825:47366` | `Kind`: `My Jobs` · `Active` · `Completed` · `Cancelled` · `Available` · 360 × 64px |
| `Pro Menu _ Mobile _ Primary Links` | `6833:36059` | `Kind`: `My Jobs` · `Stats` · `Chat` · `Notifications` · `Hover` |
| `Pro Menu _ Mobile _ Job Links` | `2843:36178` | `Link`: `My Jobs` · `Active Jobs` · `Completed Jobs` · `Cancelled Jobs` · `Available Jobs` · `Hover` |

**Notes**

1. The Pro homepage is the Active Jobs page.
2. The main CTA says "My jobs" instead of "Active jobs".

---

## 5. Loaders

| Component | Node | Properties |
|-----------|------|------------|
| `Loader` | `6784:14533` | `Breakpoint`: `Default` (360 × 555) · `Variant2` (1440 × 555) · `Title` · `Text` · `Show Title` |
| `Loader _ USP` | `6800:42` | `State`: `Loaded` · `Loading` · `USP`: `Customer satisfaction` · `Quality of the job` · `Competitive pricing` · `Punctuality` · `Choice percentage` · `Speed` · `Communication` |
| `Loader _ Icon` | `6784:8838` | `USP`: 8 options · 88 × 88px |
| `Loader _ Skeleton Card` | `6784:14401` | `Colour`: `White` · `Grey` · 153 × 185px |
| `Loader _ AI` | `7977:9291` | `Variation`: `Beginning` · `Start` · `Default` · `Text` · 360 × 668px |

**Loader _ USP** — 37px high, padding 8 / 12px, gap 8px, radius 4px, white with 1px `Shades/30` border, `Body/14` `Shades/80`, 16px check icon.

**Loader _ Skeleton Card** — radius 4px, 1px `Shades/30` border, placeholder shapes in `Shades/10`.

### 5.1 Animation

1. Each USP is on screen for 1.3 seconds, from the moment it appears until it disappears.
2. Fade expands over 250ms and collapses over 250ms, `easeOutCubic`.
3. Skeleton cards get a gradient (shimmer) animation.
4. `Loader _ AI` loops the full animation until it fades out.

> ⚠️ Naming to clean up: `Breakpoint=Variant2` on `Loader`.

---

## 6. Modal, Dialog & Drawer

A **Modal** holds a task or information. A **Dialog** asks for a decision. A **Drawer** lists a few actions from the bottom of the screen. All three exist on web (`Modal _ Web`) and in the apps (`Modal _ App`).

### 6.1 Components

| Component | Node | Properties |
|-----------|------|------------|
| `Modal _ Web` | `7062:29751` | `Type`: `Modal` · `Dialog` · `Drawer` · `Modal (LEGACY)` · `Breakpoint`: `Mobile` · `Small` · `Medium` · `Large` · `Mobile (Scrollbar)` · `Not full bleed`: `On` · `Off` · `CTA` (boolean) · `Place content here` (slot) |
| `Modal _ Web _ Header` | `7220:36149` | `Kind`: `Default` · `Back Button` · `Back & Title` · `Title` · `Back` (booleans) · `Text label` · 56px high |
| `Modal _ CTA` | `6875:28582` | `Kind`: `Full width` · `Left` · `Right` · `Center` · `CTAs`: `1` · `2` · `Stroke`: `On` · `Off` |
| `Modal _ App` | `6876:30927` | `Type`: `Modal` · `Dialog` · `Drawer` · `Variation`: `Default (Hug)` · `Fill` (Modal only) · `CTA` (boolean) · `Container Slot` (slot) |
| `Modal _ App _ Header` | `2359:71730` | `Kind`: `Close` · `Back` · `Search` · `Search Active` · `Button` (boolean, Close / Back only) · 59px high (Search: 56px) |
| `Drawer _ Item` | `4493:16471` | `Stroke`: `On` · `Off` · nested `Button` (exposed) · 360 × 66px |

`Not full bleed=Off` (in code: full-bleed content) removes the content padding, for images, maps or lists. `Mobile (Scrollbar)` is kept in Figma only: its grey scrollbar is a macOS mockup (see 6.5).

### 6.2 Sizes (Modal _ Web)

| Breakpoint | Width | Corners | Position |
|------------|-------|---------|----------|
| Mobile | 360px, full width | Top 16px | Bottom of the screen |
| Small | 400px | 16px | Centred |
| Medium | 560px | 16px | Centred |
| Large | 720px | 16px | Centred |

- **Width:** fixed, with a narrow-viewport safety rule of at least 32px per side: `width: min(<fixed>, calc(100vw - 64px));` (e.g. Large at a 768px viewport → 704px).
- **Height:** no fixed height, the modal hugs its content. When the content is taller, only the content area scrolls; header and CTA section stay.

```css
max-height: 85vh;                                /* fallback for older browsers */
max-height: min(85dvh, calc(100dvh - 64px));
```

- `dvh` is the visible screen on phones (without the browser's address bar).
- `min()` keeps 32px above and below on short screens (under ~427px, e.g. a phone held sideways). On normal screens 85% wins.
- **Mobile web:** a long modal stops **16px below the page header** (`Header _ Customer _ Mobile`, 64px). The header stays visible, above the scrim.
- **App:** the modal goes up to 32px from the top of the screen.
- **Multi-step flows:** give the modal a fixed height so it doesn't jump between steps (as the CCF modal, 570px on desktop). Plain modals hug their content.

### 6.3 Parts

| Part | Spec |
|------|------|
| Header (`Modal _ Web _ Header`) | 56px, padding 16px, white, bottom stroke `Shades/30`. Title `Body/16 Semibold`, `Shades/95 (Black)`, one line, ends with "…". Close: Button (Link, Primary, Large), icon only (`Icon/Close Big` 24px) |
| Content | Padding 24 · 24 · 0 · 24 (`Not full bleed=On`), 0 (`Off`). Slot gap 24px. When the content scrolls, 24px at the bottom before the CTA section |
| CTA section (`Modal _ CTA`) | White, padding 16px (Full width) or 16 · 24px (Left / Right / Center), gap 10px. 80px with one Large button (Full width with 2: 138px). Top stroke `Shades/30`, see 6.4 |
| App header (`Modal _ App _ Header`) | Padding 16px, white, top corners 16px, bottom stroke `Shades/30`. See 6.3.1 |
| Drawer row (`Drawer _ Item`) | 360 × 66px, padding 0 · 16px, white. `Stroke=On`: bottom stroke `Shades/30`. Item: Button (Link, Primary, Large) with a left icon; Hover, Pressed and Focused come from the Button |
| Scrim | `#000000` at 50% |
| Scrollbar | Browser default, not styled |

#### 6.3.1 Modal _ App _ Header — Kinds

| Kind | Height | Left | Middle | Right |
|------|--------|------|--------|-------|
| `Close` | 59px | Close: Button (Link, Primary, Large), icon only (`Icon/Close Big` 24px) | — | Optional Button (Pill, Primary, Small) |
| `Back` | 59px | Button (Link, Primary, Large) with `Icon/Circle Arrow Left Outline` + label | — | Optional Button (Pill, Primary, Small) |
| `Search` | 56px | Button (Link, Primary, Large), icon only (`Icon/Circle Arrow Left Outline`) | Placeholder, `Body/16`, `Shades/50`, fills the width | Close (as `Close`) |
| `Search Active` | 56px | as `Search` | Typed text, `Body/16`, `Shades/80` | as `Search` |

- `Close` / `Back`: left and right items are pushed to the edges (space between). The `Button` boolean shows / hides the right button.
- `Search` / `Search Active`: gap 24px, no right button.
- The close is a hot fix (Button Link without text) until there is a proper icon-button look.

### 6.4 CTA section

| Where | `Kind` | Buttons |
|-------|--------|---------|
| Mobile, App, Small | `Full width` | Fill the width, stacked, Primary on top |
| Medium, Large | `Left` · `Right` · `Center` | Hug their labels, one row. `Right` puts the Primary last |

1. Second button: usually Tertiary (not a strict rule).
2. Top stroke: always on, **except in a Dialog whose content doesn't scroll**. As soon as the content scrolls, the stroke comes back.
3. No rule yet for 3 CTAs, or for when to use `Left`, `Right` or `Center`.

### 6.5 Behaviour

| Type | Header | Scrim click | Esc | Drag down (Mobile, App) |
|------|--------|-------------|-----|-------------------------|
| `Modal` | Yes | Closes | Closes | Closes, dragged by the top part |
| `Dialog` | No | Does **not** close | Does **not** close | — |
| `Drawer` | No (no CTA either) | Closes | Closes | — |

1. A Dialog needs an explicit decision: only its buttons close it.
2. **Mobile and App:** the window sits at the bottom, full width. On scroll, the top part stays fixed and the CTA section stays at the bottom.
3. **Desktop:** the modal is centred, and keeps at least 32px from every edge of the screen.
4. **App:** Modal uses `Modal _ App` with its own header; Dialog and Drawer work as on mobile web, without a page header.
5. **Motion:** Mobile and App slide up from the bottom; Small, Medium and Large fade in with a slight scale (96% → 100%). 200–250ms; closing runs in reverse. With reduced motion, no animation.
6. **Scrollbar:** browser default, not styled. On macOS it shows only while scrolling, unless "Show scroll bars: Always" is on.

---

## 7. Modal _ CCF

Job request modal (customer contact form). Separate components for mobile and desktop; legacy variants are kept so existing instances don't break.

### 7.1 Components

| Component | Node | Properties |
|-----------|------|------------|
| `Modal _ CCF _ Mobile` | `7165:35006` | `Variation`: `Default` · `Scroll Bar` · `Avatar` · `Avatar Scroll Bar` · `[Legacy] Default` · `[Legacy] No margins` · `CTA` · `Slot` · 360px wide |
| `Modal _ CCF _ Mobile _ Header` | `7978:41712` | `Data Points`: `Both` · `Pros` · `Price Range` · `None` · `Category` (boolean) · `Category Label` |
| `Modal _ CCF _ Data Points` | `7978:41674` | `Breakpoint`: `Mobile` · `Desktop` · `Variation`: `Pros` · `Price` · `Pros Only` · `Price Only` · `Pros Num` · `Price Range` |
| `Modal _ CCF _ Nav` | `7986:33420` | `State`: `Default` · `No back` · `Progress Bar` (boolean) · 48px high |
| `Modal _ CCF _ Desktop` | `7171:36769` | `Variation`: `Default` · `Scroll` · `[Legacy] Default` · `[Legacy] CTA` · `[Legacy] Scroll` · `Progress Bar` · `CTA` · `Slot` |
| `Modal _ CCF _ Desktop _ Sidebar` | `7987:38928` | `Back` · `Category` · `Pros` · `Prices` (booleans) · `Category Name` · 265 × 570px |
| `Modal _ CCF _ Desktop _ Curve` | `7987:38575` | 45 × 570px, `Purple/40` |

### 7.2 Specs

| Spec | Value |
|------|-------|
| Header / sidebar background | `Purple/40` |
| Nav | Back (`Icon/Circle Arrow Left Outline`) · Progress Bar · Close (`Icon/Close Big`), padding 12 / 16px, gap 24px |
| Data point label | `Body/14`, `Shades/30` |
| Mobile sheet | White, top corners 16px |
| Desktop width | Min 760px (fits a tablet), max 850px. Only the main column changes; the sidebar keeps its width. |
| Desktop height | 570px |
| Desktop radius | 16px |
| Scrollbar | The standard custom scrollbar for HeroKit (all custom scrollbars match this one) |

### 7.3 Data points

1. Grid with 2 columns, 1 : 0.8, gap 4px. Fits the Greek labels ("Διαθέσιμοι επαγγελματίες:") without changes.
2. Values never wrap: a long value (e.g. 20.000-60.000 €) ends with "…". When a value is cut, show a tooltip with the full value on hover.
3. `Variation=Avatar` / `Avatar Scroll Bar` (mobile): the header is set to `Data Points=None`, so the category name and the avatar show together. Avatar + data points isn't a designed combination — don't switch them on together.

### 7.4 What changed (vs. the legacy modal)

1. Back and close buttons are updated.
2. Data points: new layout, same logic.
3. Progress bar sits outside the content, aligned with the buttons.
4. Curve is more compact, so the modal fits the tablet breakpoint.
5. The category is now visible inside the modal too.

> ⚠️ Open: desktop CCF modal to be aligned with the mobile one.

---

## 8. Pro App _ Side Menu

| Component | Node | Properties |
|-----------|------|------------|
| `Pro App _ Side Menu` | `1882:11981` | `Variation`: `Default` · `[Archived]` · `Name` · `Rating` · `Missing Prices` · `Idea` (booleans) · 304 × 618px |
| `Pro App _ Side Menu _ Links` | `2323:103901` | `Link`: `Invoices` · `Bonus` · `Referral Club` · `Settings` · `Help` · `Logout` · `Language` · `Profile` · `Idea` · `Hover` |

1. Opens from the left (slides left to right) and sits on the left of the screen.
2. Dismissed by tapping the scrim or the Close button.
3. Tapping the pro's profile area opens the profile in the in-app browser.
4. Some items are available only for Top Pros.

---

## 9. Top Bars (Apps)

App top bars, 360px wide. One version for iOS and Android: the title is always centred. They replace the `[Legacy]` top bars, now in the `DS _ Archive` file.

### 9.1 Components

| Component | Node | Properties |
|-----------|------|------------|
| `Top Bar Blue` | `8585:898` | `Kind`: `Standard` · `Inner Page` · `Scrolled` · `Actions`: `Search + More` · `Search` · `More` · `None` · `Page title` (text) · `Chevron` (boolean, on) · 9 variants |
| `Top Bar Blue _ Burger` | `8587:877` | `Indicator`: `None` · `Red`. Nested and exposed in `Kind=Standard` |
| `Top Bar Blue _ Curve` | `4319:14571` | 360 × 29px. Under the bar, and on its own as `Kind=Scrolled` |
| `Top Bar White` | `8597:1139` | `Type`: `Main` · `Inner` · `Kind`: `Shadow` · `Stroke` · `Actions` (as above) · `Page title` · `Chevron` · Inner only: `Subtitle`, `Success`, `Warning`, `Slot` (booleans), their labels (text) and `Slot content` (slot) · 16 variants |
| `Top Bar White _ Burger` | `8597:1172` | `Indicator`: `None` · `Red`. Nested and exposed in `Type=Main` |

`Actions` is a variant, not two booleans: in Figma a hidden row keeps its width inside an instance, so booleans couldn't give the title the free space.

### 9.2 Specs

| Part | Top Bar Blue | Top Bar White |
|------|--------------|---------------|
| Background | `Purple/40` | `Shades/0 (White)` |
| Padding | 12 · 16 · 4 · 16px (`Inner Page`: 12 · 16 · 12 · 16px) | 16px (`Inner`: 16 · 16 · 8px, then 8px under the last row) |
| Height | 40px bar + 29px curve (`Inner Page`: 48px bar) | `Main` 56px |
| Kind | — | `Shadow`: `Elevation 1` · `Stroke`: 1px `Shades/30` bottom line, not counted in the height |
| Gap (slots ↔ title) | 12px (`Size/05`) | 12px (`Size/05`) |
| Icons | 24px, `Shades/0 (White)`. Search and More 8px apart | 24px, `Shades/95 (Black)`. Search and More 8px apart |
| Left | Burger (`Standard`) or `Icon/Circle Arrow Left Outline` (`Inner Page`) | Burger (`Main`) or `Icon/Circle Arrow Left Outline` (`Inner`) |
| Title | `Body/16 Semibold`, `Shades/0 (White)` | `Body/16 Semibold`, `Shades/95 (Black)` |
| Indicator dot | 12px `Coral/50`, 3px ring in the bar colour (`Purple/40`) | 12px `Coral/50`, 3px white ring |

**Title**

1. Both side slots are as wide as the wider side (24px, or 56px with Search + More). In Figma each slot holds an invisible mirror of the opposite side, so the title stays centred.
2. The title area is 192px with Search + More and 256px with one action or none.
3. `Icon/Chevron Down` (24px) sits 4px after the text. Text and chevron are centred together.
4. One line, "…" when too long. A long title runs up to the chevron: max 164px (Search + More) / 228px (one or none). With the chevron off, the same limit applies.

**Top Bar White _ Inner rows** (all centred)

| Row | Spec |
|-----|------|
| Subtitle | `Body/16`, `Shades/60`, one line |
| Success / Warning | 20px icon + label, 8px apart. `Green/30` / `Orange/50` |
| Slot | Extra content (tabs, filters), left-aligned, 8px apart, padding 16 · 16 · 8 · 8px. Placeholder: `Coral/15` box with `Coral/50` text |

### 9.3 Behaviour

1. **Scroll down** (Top Bar Blue): the bar folds away under the status bar and only the curve stays (`Kind=Scrolled`). **Scroll up:** it comes back. The bar moves with the scroll, with no easing.
2. **Burger:** opens `Pro App _ Side Menu` (see 8) from the left, over a 60% black scrim.
3. **Indicator:** something inside the menu needs action. The row that needs it carries its own badge (e.g. Profile · 2 SERVICES WITHOUT PRICE in the Pro app).
4. **Chevron:** on by default. Turn it off when the title opens nothing.
