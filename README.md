# CLAUDE.md — doob web app

Guidance for working in this repo. doob is a sports super-app demo: book grounds, follow tournaments, a social feed (DoobGram), and a store (e-commerce). This is a **learning demo** — the goal is to practice a full modern React stack, including Module Federation, not to ship fast.

## Current state vs. target

- **Now:** a single Vite + React 19 monolith. All features live in `src/pages/*` and are routed from `src/App.tsx`.
- **Target:** a Module-Federated micro-frontend system — a shell (host) that loads each feature as an independently-built remote.
- **Migration order matters:** build/refine features in the monolith first, wire the data layer, then federate last. Federating a working app is a clean refactor; building federated from scratch while learning the rest is not. See "Build phases."

## Commands

```bash
npm run dev      # Vite dev server
npm run build    # tsc -b && vite build
npm run lint     # eslint .
npm run preview  # preview production build
```

Platform is Windows / PowerShell. Use PowerShell syntax in this environment (`$env:VAR`, `$null`, backtick line-continuation).

## Feature areas (and routes)

| Area       | Routes                                                            | Notes                                                                            |
| ---------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Home       | `/`                                                               | Landing                                                                          |
| Play       | `/play`                                                           | Sport selection                                                                  |
| Grounds    | `/grounds`, `/grounds/:id`, `/grounds/:id/book`                   | Listing → detail → booking                                                       |
| DoobGram   | `/doobgram`                                                       | Instagram clone: Feed, Reels, Profile, Messages, Explore (`src/pages/doobgram/`) |
| Tournament | `/tournament`, `/tournament/{live,schedule,sport,match/:matchId}` | Nested under `TournamentLayout`                                                  |
| Store      | `/store`, `/store/:productId`, `/store/cart`, `/store/checkout`   | E-commerce: sells sports products (gear, kits, accessories)                      |

## Tech stack — what each library is for

### UI / styling

- **Tailwind CSS** — all styling, utility classes inline in JSX.
- **shadcn/ui** — component primitives (Button, Dialog, Sheet, Tabs, Form, etc.). The design-system layer, built on Tailwind + Radix.
- **lucide-react** (installed) + **react-icons** — icons. lucide for line icons, react-icons for brand/sport glyphs.
- **Embla Carousel** — sliders (ground galleries, multi-image posts, highlights).
- **Swiper.js** — vertical full-screen scrolling **only in Reels**.
- **Motion** (framer-motion) — animations (page transitions, like pop, modal enter/exit).

### Data & state — ownership rules (important)

- **Axios** — single configured instance with interceptors (auth token, base URL, errors). The only place HTTP happens.
- **TanStack Query** — **server state**: fetching, caching, pagination, infinite scroll. Posts, matches, grounds live here. Do NOT mirror server data into Redux.
- **Redux Toolkit (RTK)** — **client/UI state**: auth user, language, theme, transient selections. Lives in the shell so all remotes share it. ("Storage" = this store + `localStorage`/`sessionStorage` persistence for token/language/likes.)
- **Zod** — runtime validation. `.parse()` every API response before it enters Query, and validate every form. Pairs with `@hookform/resolvers`.
- **Socket.io** — real-time: live tournament scores, DoobGram chat, notifications. Socket pushes write into the Query cache via `setQueryData`.

> Mental model: **TanStack Query owns server data, RTK owns app data, Zod guards the boundary.** Zod and Socket.io are not alternatives — we use both.

### Forms

- **react-hook-form** + **Zod resolver** — booking, login, profile edit, post caption.
- **react-dropzone** — file upload UI (post/reel upload, avatar).

### Data display

- **AG Grid** — heavy tables: tournament points table, player stats.
- **Recharts** — charts (run-rate, performance, booking stats). Chosen over echarts-for-react for simplicity in this demo; revisit if a chart needs ECharts power.

### Utilities

- **date-fns** — all date/time formatting ("3h ago", match times, booking slots).
- **react-i18next** — i18n. Lives in the shell, shared by all remotes.
- **react-leaflet** (Leaflet) — maps on ground detail / "near me".
- **Sonner** — toast notifications (success/error feedback).

### Reels stack (three-part combo)

- **Swiper.js** — swipe between full-screen videos.
- **Intersection Observer API** (browser built-in, no install) — auto-play the on-screen reel, pause the rest.
- **TanStack Virtual** — virtualize the feed so only near-viewport reels render.
- Cooperation: Virtual decides which reels exist → Swiper handles swiping → Intersection Observer plays/pauses based on visibility.

## Module Federation

Vite has no native MF — use a **third-party plugin** (`@module-federation/vite`, official). Shell = host owning Navbar, Footer, Router, RTK store, Query client, i18n. Each feature area becomes a remote that **exposes** its entry component; the shell **lazy-loads** it on navigation. Declare `react`, `react-dom`, store, query client, i18n as **shared singletons** so React doesn't load twice.

Target monorepo layout (pnpm workspaces / Turborepo):

```
apps/   shell · doobgram · tournament · grounds · play · store
packages/  ui (shadcn) · api (axios+zod) · store (rtk) · utils (date-fns)
```

## Folder structure (federation-ready)

Organize **by feature, not by file-type**. Two rules make the future federation move mechanical instead of a rewrite:

1. `src/shared/` = everything reused across features → later becomes `packages/`.
2. `src/features/<name>/` = one self-contained feature → later becomes `apps/<name>/` (a remote).

**Golden rule:** a feature may import from `shared/` only — **never** from another feature's internals. No feature → feature imports. That single discipline is what lets a feature be lifted out into a remote cleanly.

```
src/
├── app/                      → becomes the SHELL (host) later
│   ├── App.tsx               # Router + layout; mounts each feature's <XRoutes>
│   ├── providers/
│   │   ├── index.tsx         # Composes all providers (Query + Store + I18n + Router)
│   │   ├── QueryProvider.tsx # <QueryClientProvider>
│   │   ├── StoreProvider.tsx # Redux <Provider>
│   │   └── I18nProvider.tsx  # react-i18next provider
│   ├── routes/
│   │   └── routes.tsx        # Central route list → feature route modules
│   └── layout/
│       ├── AppLayout.tsx     # <Navbar/> {children} <Footer/>
│       ├── Navbar.tsx
│       └── Footer.tsx
│
├── features/                 → each folder becomes a REMOTE later
│   └── <name>/               # same internal shape for every feature
│       ├── index.ts          # PUBLIC API — the ONLY thing outside code may import
│       │                     #   (this IS the federation "expose" boundary)
│       ├── routes.tsx        # <Route> definitions for this feature
│       ├── pages/            # route-level screens
│       ├── components/       # UI used ONLY inside this feature
│       ├── hooks/            # feature hooks (useQuery/useMutation, etc.)
│       ├── api/              # axios calls for this feature
│       ├── model/            # types.ts, schemas.ts (Zod), optional <name>Slice.ts
│       └── data/             # mock data (deleted once api/ talks to a real backend)
│
├── shared/                   → becomes packages/ later
│   ├── ui/                   # → packages/ui — shadcn components, Embla wrapper, icons.ts
│   ├── api/                  # → packages/api — axios.ts (the instance), socket.ts
│   ├── store/                # → packages/store — store.ts, hooks.ts, slices/ (auth, ui)
│   ├── lib/                  # → packages/utils — queryClient.ts, date.ts, cn.ts
│   ├── i18n/                 # config.ts, locales/{en,hi}.json
│   └── types/                # global.d.ts
│
├── main.tsx                  # <Providers><App/></Providers> — keep tiny
└── index.css
```

### Feature internal shape (template — every feature mirrors this)

| File | Contents / why |
| ---- | -------------- |
| `index.ts` | Public API. Exports e.g. `{ DoobgramRoutes }`. Shell imports only this; everything else is private. Becomes the remote's `exposes` entry. |
| `routes.tsx` | Self-contained `<Route>` tree so the shell just drops it in. |
| `pages/*` | Route screens (existing `src/pages/*` move here). |
| `components/*` | Pieces too specific to be shared (e.g. `PostCard`, `PointsTable`). |
| `hooks/*` | `useFeed` (`useQuery`), `useLikePost` (mutation), `useLiveScores` (Socket.io → cache), `useReelVisibility` (Intersection Observer). Server data lives here, not in Redux. |
| `api/<name>.api.ts` | Functions (`getFeed()`, `likePost(id)`) that call the shared axios instance. |
| `model/schemas.ts` | Zod schemas; hooks `.parse()` responses before returning. |
| `model/types.ts` | Types, often `z.infer<typeof Schema>`. |
| `model/<name>Slice.ts` | Only if the feature needs its own client state. |

### Feature → folder mapping

- `doobgram/` — pages: Feed, Reels, Profile, Messages, Explore · components: PostCard, StoryBar, CommentsModal, ReelPlayer
- `tournament/` — pages: Home, Live, Schedule, SportPage, MatchDetail · components: PointsTable (AG Grid), RunRateChart (Recharts), ScoreCard · hooks: useLiveScores (Socket.io)
- `grounds/` — pages: Grounds, GroundDetail, Booking · components: GroundCard, GroundMap (Leaflet), BookingForm (RHF + Zod)
- `play/` — pages: Play · components: SportSelector
- `store/` — pages: StoreHome (catalog), ProductDetail, Cart, Checkout · components: ProductCard, ProductGallery (Embla), CartDrawer (shadcn Sheet), CheckoutForm (RHF + Zod) · hooks: useProducts, useProduct, useCart (mutations) · model: `cartSlice.ts` (cart is client state → RTK), `schemas.ts` (Product, CartItem, Order)

> Naming note: the e-commerce feature is `features/store/` (→ `apps/store/`). It is unrelated to the shared **Redux** store in `shared/store/` (→ `packages/store/`). One is a feature that sells products; the other is the RTK state container.

### The federation upgrade — what literally changes

| Monolith (now) | Federation (later) |
| -------------- | ------------------ |
| `src/shared/ui/` | `packages/ui/` |
| `src/shared/api`, `store`, `lib` | `packages/api`, `packages/store`, `packages/utils` |
| `src/app/` | `apps/shell/` |
| `src/features/<name>/` | `apps/<name>/src/` |
| `features/<name>/index.ts` | the remote's `exposes` entry in `vite.config.ts` |
| `import { DoobgramRoutes } from "@features/doobgram"` | `lazy(() => import("doobgram/Routes"))` |

Feature code barely changes — you move folders and swap the shell's import lines.

### Path aliases (set up on day one)

Add to `vite.config.ts` (`resolve.alias`) and `tsconfig.app.json` (`compilerOptions.paths`):

```
"@"         → /src
"@shared"   → /src/shared
"@features" → /src/features
```

Then import via `@shared/ui/button`. When `@shared` becomes a real package, the alias changes in one place — not across every import.

## Conventions (observed in the codebase — follow these)

- **TypeScript** everywhere; `.tsx` for components.
- **Default exports** for page/component modules; `export default function Name()`.
- **Functional components + hooks**; local UI state via `useState`.
- **Tailwind classes inline** in JSX. Green is the brand accent (`green-500`, gradient `from-green-400 to-green-600`).
- **lucide-react** for icons, imported by name.
- **Mock data** lives in `src/*Data.ts` (`data.ts`, `doobgramData.ts`, `tournamentData.ts`) and is imported directly by pages. When wiring real data, replace these imports with TanStack Query hooks — keep the same shape and validate it with Zod.
- Pages in `src/pages/`, shared components in `src/components/`.

## Build phases (recommended order)

1. **Foundation** — Tailwind + shadcn/ui + icons (largely done).
2. **Data plumbing** — Axios instance + TanStack Query + Zod + RTK store; one fetch working end-to-end.
3. **Forms & feedback** — react-hook-form + Zod resolver + Sonner on the booking form.
4. **Rich UI** — Embla, Motion, AG Grid (points table), Recharts, Leaflet, date-fns per feature.
5. **Reels** — Swiper + Intersection Observer + TanStack Virtual.
6. **Real-time** — Socket.io for live scores + chat.
7. **i18n** — react-i18next once UI is stable.
8. **Module Federation** — split the working monolith into shell + remotes.

Don't wire all libraries at once — get each layer working before adding the next.
