# Core Web Vitals — A Beginner's Guide

## What Are Core Web Vitals?

Google measures 3 things to decide if your website feels fast to users:

| Metric                              | What it measures                               | Good    | Needs Work | Poor    |
| ----------------------------------- | ---------------------------------------------- | ------- | ---------- | ------- |
| **LCP** (Largest Contentful Paint)  | How fast the biggest visible element loads     | < 2.5s  | 2.5–4s     | > 4s    |
| **CLS** (Cumulative Layout Shift)   | How much the page jumps around while loading   | < 0.1   | 0.1–0.25   | > 0.25  |
| **INP** (Interaction to Next Paint) | How fast the page responds when you click/type | < 200ms | 200–500ms  | > 500ms |

These directly affect **Google search ranking** and **user experience**.

---

## LCP — The One We Fixed

**LCP = the time it takes for the largest visible element to appear on screen.**

The browser looks at your page and asks: _"What is the biggest thing the user can see?"_ That could be:

- A large block of text (`<p>`, `<h1>`)
- An image (`<img>`)
- A large container (`<div>` with background)

In our project, the LCP element was:

- **Public pages:** `p.MuiTypography-root` (the hero text)
- **Investor dashboard:** `div.MuiBox-root` (the stat cards container)

**Important:** LCP keeps updating. If a small text paints at 0.5s, then a huge card container paints at 3s — the LCP is **3s**, not 0.5s. The browser always picks the **largest** element's paint time.

---

## Why Was Our LCP So Bad? (7.1s → 3.5s range)

Think of it like a **chain of dominoes** — each one must fall before the next:

```
Browser loads HTML
    ↓
Downloads JavaScript (one 4,541 KB file!)
    ↓
5 render-blocking scripts (FontAwesome, Google Fonts, etc.)
    ↓
React boots up
    ↓
Auth0 initializes + fetches token (~500ms)
    ↓
Fetches user profile from API (~500ms)
    ↓
Sets up routes
    ↓
Downloads dashboard chunk
    ↓
Dashboard fetches its data from API (~500ms)
    ↓
Finally renders the stat cards ← THIS is LCP
```

Every step **waits** for the previous one. This is called a **waterfall**.

---

## The 7 Ways to Fix LCP (General Knowledge)

### 1. Reduce JavaScript bundle size (Code Splitting)

Instead of shipping ALL code in one file, split it into smaller pieces and only load what's needed.

```
Before: one file = 4,541 KB (everything)
After:  vendor-react = 228 KB, vendor-mui = 915 KB, dashboard = 51 KB, etc.
```

Pages you haven't visited yet don't download until you navigate to them.

### 2. Remove render-blocking resources

Scripts/CSS that block the browser from painting anything until they finish loading:

```html
<!-- BLOCKING: browser stops everything to load this -->
<script src="fontawesome.js"></script>

<!-- NON-BLOCKING: browser continues while this loads -->
<script src="fontawesome.js" async></script>
```

### 3. Lazy loading

Don't load components until they're needed:

```tsx
// BAD: imported even if user never visits this page
import InvestorDashboard from "./InvestorDashboard";

// GOOD: only downloads when user navigates here
const InvestorDashboard = React.lazy(() => import("./InvestorDashboard"));
```

### 4. Don't block render on unrelated work

If Route A doesn't need auth, don't wait for auth before showing it.

### 5. Cache data (Stale-While-Revalidate)

Show cached data instantly, refresh in background:

```
First visit:  skeleton → API call → real data (slow)
Second visit: cached data instantly → background refresh (fast!)
```

### 6. Preload/prefetch resources

Start downloading things you'll need soon, in parallel:

```html
<link rel="preconnect" href="https://cdn.example.com" />
<link rel="preload" href="/fonts/DMSans.woff2" as="font" />
```

### 7. Defer non-critical work

Analytics, tracking, version checks — do them after the page is visible:

```tsx
// BAD: runs immediately, blocking render
posthog.init(config);

// GOOD: runs when browser is idle
requestIdleCallback(() => posthog.init(config));
```

---

## What We Actually Did In This Project

Here's every fix mapped to the technique above:

### Fix 1 — Code Splitting (Technique #1)

**File:** `vite.config.ts`

```
Before: 1 JavaScript file = 4,541 KB
After:  8 vendor chunks + per-page chunks
```

We told Vite to split dependencies into separate files using `manualChunks`:

- `vendor-react` (228 KB) — React core
- `vendor-mui` (915 KB) — Material UI
- `vendor-auth` (69 KB) — Auth0
- `vendor-heavy` (1,001 KB) — charts, PDF, Excel (only loads when needed!)

And we used `modulePreload.resolveDependencies` to only preload the essential chunks.

### Fix 2 — Remove Render-Blocking Scripts (Technique #2)

**File:** `index.html`

- Added `async` to 3 blocking scripts (leegalityv7.js, FontAwesome, Cashfree)
- Removed duplicate Google Fonts CSS (fonts were already loaded locally)
- Added `<link rel="preconnect">` for CDN domains
- Added `<link rel="preload">` for critical font files

### Fix 3 — Lazy Load 42+ Route Components (Technique #3)

**Files:** `src/constants/investorRoutes.tsx`, `src/constants/startupRoutes.tsx`, `src/constants/commonRoutes.tsx`

Every page component changed from static import to `React.lazy()`:

```tsx
// Before
import Dashboard from "../app/startup/Dashboard/components/Dashboard";

// After
const Dashboard = React.lazy(() =>
  import("../app/startup/Dashboard/components/Dashboard").then((m) => ({
    default: m.Dashboard,
  })),
);
```

### Fix 4 — Public Routes Bypass Auth Gate (Technique #4)

**File:** `src/routes/Routes.tsx`

```
Before: ALL routes waited for auth to load (even /intro/startup)
After:  Public routes render immediately, only dashboard waits for auth
```

This was the biggest single LCP win for public pages: **7.1s → 2.6s**.

We also added a guard so authenticated users are redirected away from public-only routes (`/join`, `/intro/*`) to `/dashboard`.

### Fix 5 — Stale-While-Revalidate Dashboard Cache (Technique #5)

**Files:** `src/app/investor/dashboard-investor/components/InvestorDashboard.tsx`, `src/app/startup/Dashboard/components/Dashboard.tsx`

```tsx
// On first load: fetch from API, save to sessionStorage
sessionStorage.setItem("lvx_investor_dashboard_data", JSON.stringify(data));

// On next load: read from sessionStorage instantly, skip skeleton
const cached = getCachedDashboard();
const [loading, setLoading] = useState(!hasCachedData); // false if cached!

// Still refresh in background so data stays fresh
getDashboardData(/* isBackgroundRefresh */ true);
```

Cache expires after 5 minutes. Data always refreshes silently in the background.

### Fix 6 — Prefetch Layout Chunks During Auth (Technique #6)

**File:** `src/routes/Routes.tsx`

While auth is loading (~2s doing nothing visual), we start downloading the layout chunks in parallel:

```tsx
useEffect(() => {
  if (isAuthLoading) {
    import("../app/layout/components/SidebarLayout");
    import("../app/layout/components/FullLayout");
  }
}, [isAuthLoading]);
```

### Fix 7 — Defer Analytics & Tracking (Technique #7)

**Files:** `src/contexts/analytics/PostHogContext.tsx`, `src/contexts/auth/AuthUserProvider.tsx`, `src/hooks/useAppUpdate.ts`

```tsx
// PostHog init deferred until browser is idle
requestIdleCallback(
  () => {
    posthog.init(apiKey, options);
  },
  { timeout: 3000 },
);

// API tracking setup deferred
requestIdleCallback(
  () => {
    setupAPITracking(axios);
  },
  { timeout: 5000 },
);

// Version check delayed by 2 seconds
setTimeout(() => checkForUpdates(), 2000);
```

### Bonus Fixes

- **Memoized manager classes** with `useRef` — stopped `new Manager()` on every re-render
- **Cached static lookups** (sectors/locations) at module level
- **Fixed React Rules of Hooks violation** in `MainLayout.tsx`
- **Inlined PrivateRoute** statically instead of lazy-loading a 22-line file
- **Lazy-loaded carousel** — `react-multi-carousel` only loads when banners exist

---

## Results Summary

| Page                              | Before | After | Key Technique                     |
| --------------------------------- | ------ | ----- | --------------------------------- |
| `/intro/investor`                 | 7.1s   | 2.6s  | Code splitting + bypass auth gate |
| Investor dashboard (first visit)  | 3.5s   | 3.3s  | Manager memoization, skeleton     |
| Investor dashboard (repeat visit) | 3.5s   | ~1-2s | sessionStorage cache              |
| Startup dashboard (repeat visit)  | 3.2s   | ~1-2s | sessionStorage cache              |

All pages: **CLS = 0**, **INP < 32ms** (both excellent).

---

## How to Measure LCP Yourself

1. Open Chrome DevTools → **Performance** tab → click **"Live metrics"** (top-right)
2. Or: **Lighthouse** tab → run an audit
3. Or: press `Ctrl+Shift+P` → type "Web Vitals" → see real-time metrics

The LCP element is highlighted — that's the specific DOM node the browser considers "largest".

---

## Files Modified (Reference)

| File                                                                          | What changed                                             |
| ----------------------------------------------------------------------------- | -------------------------------------------------------- |
| `index.html`                                                                  | Removed blocking scripts, preconnects, font preloads     |
| `vite.config.ts`                                                              | manualChunks code splitting, selective modulePreload     |
| `src/routes/Routes.tsx`                                                       | Public route bypass, auth redirect guard, chunk prefetch |
| `src/routes/privateRoute.tsx`                                                 | Inlined statically                                       |
| `src/constants/investorRoutes.tsx`                                            | 16 components → React.lazy()                             |
| `src/constants/startupRoutes.tsx`                                             | 22 components → React.lazy()                             |
| `src/constants/commonRoutes.tsx`                                              | 4 components → React.lazy()                              |
| `src/contexts/analytics/PostHogContext.tsx`                                   | Deferred init via requestIdleCallback                    |
| `src/contexts/auth/AuthUserProvider.tsx`                                      | Deferred API tracking                                    |
| `src/hooks/useAppUpdate.ts`                                                   | Deferred version check                                   |
| `src/app/investor/dashboard-investor/components/InvestorDashboard.tsx`        | useRef manager, sessionStorage cache, lazy carousel      |
| `src/app/investor/dashboard-investor/skeletons/InvestorDashboardSkeleton.tsx` | Added Typography labels, 6 stat cards                    |
| `src/app/startup/Dashboard/components/Dashboard.tsx`                          | useRef managers, sessionStorage cache, cached lookups    |
| `src/app/startup/Dashboard/skeletons/StartupDashboardSkeleton.tsx`            | Created with Typography labels                           |
| `src/app/layout/components/SidebarLayout.tsx`                                 | useRef manager                                           |
| `src/app/layout/components/MainLayout.tsx`                                    | Fixed conditional hook call                              |
| `src/app/startup/introduction/components/introduction.tsx`                    | Image dimensions + lazy loading                          |
| `src/app/investor/introduction/components/IntroductionInvestor.tsx`           | Image dimensions + fetchPriority                         |
| `src/ui-components/navs/public-navbar/PublicNavbar.tsx`                       | Logo dimensions + fetchPriority                          |
