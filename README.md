# Basket — Groceries Discount

A web app that gathers the current weekly grocery discounts from Slovak supermarket chains in one place, with a favorite list and a loyalty-card wallet.

![Next.js](https://img.shields.io/badge/Next.js-16.3-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-06B6D4?logo=tailwindcss&logoColor=white)
![Vitest](https://img.shields.io/badge/tested_with-Vitest-6E9F18?logo=vitest&logoColor=white)

## Overview

Basket collects the weekly flyer offers of **Lidl, Kaufland, Billa and Tesco** and shows them in a single dashboard. You can search and filter the offers by shop and category, sort them by discount, and see at a glance how many days each deal has left. Deals you like go into a favorite list (cart) that totals what you would pay and what you would save.

Loyalty cards live in the app too. Save a QR code or barcode for each shop, from a photo or screenshot of the card, and show it at the checkout from a swipeable carousel.

The app is a Next.js (App Router) and TypeScript project. It does not scrape the shops itself. All offers come from a separate **flyer-parser backend API**, which is the only data source. It currently targets Slovakia.

<br />

## Screenshots

### Dashboard

<table>
  <tr>
    <td align="center">
      <img src="docs/ui/feed_filled.jpg" alt="Dashboard with offers and a filled cart" />
      <br />
      <sub><b>Dashboard.</b> Shops on the left with category filters and counts, then the offer grid with the flyer image, old and new price, discount badge and a validity ring showing the days left. The cart panel on the right holds the favorite list.</sub>
    </td>
  </tr>
</table>

<br />

### Home page and loyalty cards

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="docs/ui/homepage.png" alt="Home page" />
      <br />
      <sub><b>Home page.</b> Landing page with a feature carousel (this slide shows the supported shops) and a <i>Get started</i> button.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="docs/ui/qr_preview.png" alt="Loyalty card dialog" />
      <br />
      <sub><b>Loyalty cards.</b> A saved card shown as a QR code, with a toggle to switch to the barcode view, edit and delete buttons, and a carousel counter. The <i>+</i> button adds a new card.</sub>
    </td>
  </tr>
</table>

<br />

## Key Features

| Area | What you can do |
| --- | --- |
| **Discounts** | Browse current offers from Lidl, Kaufland, Billa and Tesco in one dashboard |
| **Filtering** | Search by product name, filter by category (an offer can belong to several), sort by default order, discount percent or discount amount |
| **Offer cards** | See each offer cropped from its flyer page, with a toggle to hide images and a full-size preview |
| **Validity** | A ring on every card counts down the days an offer has left |
| **Shop status** | Shops are `available`, `outdated` (flyer expired or missing) or `restricted` (not provided by the backend). Unavailable shops stay in the list with a message explaining why |
| **Favorite list** | Add deals to a cart and open a receipt-style overlay with per-shop subtotals and savings |
| **Loyalty cards** | Save QR codes and barcodes per shop from an uploaded image (the code is decoded and the image can be cropped) |
| **Responsive** | Sidebar and cart panel on desktop, drawers on mobile (breakpoint at 1024px) |
| **Caching** | Offers are cached in localStorage for 12 hours, with a manual refresh button |

<br />

## Technology Stack

| Layer | Technology |
| --- | --- |
| Framework | [Next.js](https://nextjs.org) 16.3 (App Router, Turbopack), React 19.2, TypeScript 5 (strict) |
| Styling | Tailwind CSS 4, [shadcn/ui](https://ui.shadcn.com) with [Base UI](https://base-ui.com), `class-variance-authority`, `tw-animate-css` |
| State | [Zustand](https://zustand.docs.pmnd.rs) 5 with `persist` (localStorage) |
| UI libraries | `@tanstack/react-virtual` (virtualized grid), `embla-carousel-react`, `animejs`, `lucide-react` |
| QR and barcodes | `zxing-wasm` (decode), `qrcode.react`, `react-barcode`, `react-image-crop` |
| SVG | `@svgr/webpack` (SVGs imported as React components) |
| Testing | Vitest 5, jsdom, Testing Library |
| Linting | ESLint 9 (`eslint-config-next`: core-web-vitals and TypeScript) |

> **Heads-up:** this Next.js version has breaking changes compared to older releases. Check the bundled docs in `node_modules/next/dist/docs/` before changing framework-level code (see [AGENTS.md](AGENTS.md)).

<br />

## Architecture

The app has two client-rendered routes: `/` (home page) and `/dashboard` (stores, categories, offer grid, cart, receipt and loyalty cards).

```mermaid
flowchart LR
    User(["👤 User"])

    subgraph FE["⚛️ Next.js frontend"]
        direction TB
        Routes["<b>App Router</b><br/>/ · /dashboard"]
        Hooks["<b>Hooks</b><br/>useShops · useShopOffers"]
        Cache["<b>cachedFetch</b><br/>localStorage · 12h TTL"]
        Norm["<b>normalizeOffer</b><br/>OfferDto → ApiOffer"]
        Display["<b>toDisplayOffer</b><br/>ApiOffer → DisplayOffer<br/>on every render"]
        Stores["<b>Zustand stores</b><br/>cart · qr-cards · dashboard-ui"]

        Routes --> Hooks
        Hooks --> Cache
        Cache --> Norm
        Norm --> Display
        Display --> Routes
        Routes --> Stores
    end

    subgraph BE["🛠️ Flyer-parser backend"]
        direction TB
        Shops["<b>GET /shops</b><br/>shop and flyer status"]
        Offers["<b>GET /shops/:shop/offers</b><br/>only for available shops"]
    end

    User --> Routes
    Hooks -->|"HTTP"| Shops
    Cache -->|"HTTP"| Offers

    classDef user fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef fe fill:#0c4a6e,stroke:#38bdf8,color:#e0f2fe
    classDef state fill:#4c1d95,stroke:#a78bfa,color:#ede9fe
    classDef net fill:#134e4a,stroke:#2dd4bf,color:#ccfbf1
    classDef be fill:#7f1d1d,stroke:#f87171,color:#fee2e2

    class User user
    class Routes,Hooks fe
    class Stores state
    class Cache,Norm,Display net
    class Shops,Offers be

    style FE fill:#0b1220,stroke:#38bdf8,stroke-width:2px,color:#e0f2fe
    style BE fill:#1a0b0b,stroke:#f87171,stroke-width:2px,color:#fee2e2
```

- **DTOs** (`lib/api/dto.ts`) mirror the backend `openapi.json` exactly. Keep them in sync.
- **Normalization** (`lib/api/normalize.ts`) defaults nulls (`category` falls back to `['other']`), sorts by `position` and prefixes relative image URLs.
- **Shop status:** `getShopStatus` (`lib/shops.ts`) derives `available`, `outdated` or `restricted` from `GET /shops`. Offers are requested only for available shops.
- **Display transform** (`lib/display.ts`) computes `displayDiscount`, `daysLeft` and `ringPercent` on every render, so they never go stale in the cache.
- **Client state** lives in Zustand stores (`lib/stores/`), persisted to localStorage: `cart-store` (favorite list), `qr-cards-store` (loyalty cards) and `dashboard-ui-store` (selected store, search, sort and panel visibility, where only the image toggle is persisted).
- **Configuration:** shop and category keys live in `lib/config/shops.ts` and `lib/config/categories.ts`. The UI shop order follows `shopKeys`.

<br />

## Getting Started

### Prerequisites

- Node.js 20 or newer and npm
- A running instance of the flyer-parser backend API

### Installation

All commands run from this directory (`groceries-discount/groceries-discount`), not from its parent. The parent folder only holds design specs and integration notes.

```bash
npm install
```

### Configuration

Copy `.env.example` to `.env.local` and set the backend URL:

```bash
cp .env.example .env.local
```

```env
NEXT_PUBLIC_API_URL=http://localhost:3001   # your flyer-parser backend
```

`NEXT_PUBLIC_API_URL` is required. Without it every shop request fails, and the dashboard shows "Couldn't load shops" with a retry button. `.env.example` also lists `GEOAPIFY_API_KEY`, which the code does not use at the moment.

### Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm test` | Run the Vitest suite once |
| `npx tsc --noEmit` | Type-check the project |

<br />

## Project Structure

```
groceries-discount/
├── app/                  # Routes: home (/) and dashboard (/dashboard), layout, global CSS
├── components/
│   ├── dashboard/        # Offer grid/cards, sidebar, filters, cart, receipt, QR cards
│   ├── home/             # Home page: headline, feature carousel, brand logo
│   ├── layout/           # App header, Ko-fi button
│   └── ui/               # shadcn/ui (Base UI) primitives (button, dialog, drawer, ...)
├── hooks/                # useShops, useShopOffers, useMediaQuery, useIsDesktop, ...
├── lib/
│   ├── api/              # DTOs, API client, normalization
│   ├── cache/            # localStorage fetch cache (12h TTL)
│   ├── config/           # Shop, category and image configuration
│   ├── qr/               # QR/barcode decoding and cropping
│   ├── stores/           # Zustand stores
│   └── test-utils/       # Fixtures and matchMedia helper
├── public/               # Logos and store images
├── docs/ui/              # README screenshots
├── vitest.config.ts      # Test configuration (jsdom, globals, "@" alias)
└── vitest.setup.ts       # jsdom stubs (ResizeObserver, layout metrics, desktop viewport)
```

The `@/` alias maps to the project root. Design history is documented in `../specs/design spec.md` and `../BACKEND_INTEGRATION.md`.

<br />

## Development Workflow

- Work happens on feature branches (for example `backend-integration`, `qr-feature`, `home-page`) that are merged into `master`.
- Commits follow a conventional style (`feat:`, `fix:`, `docs:`).
- Before pushing, run `npm run lint`, `npx tsc --noEmit` and `npm test`.
- **Cache versioning:** whenever the offer or dashboard data shape changes, bump `STORAGE_PREFIX` in `lib/cache/fetchCache.ts` (currently `v4`). Otherwise stale data is served for up to 12 hours.

<br />

## Coding Standards

- TypeScript in strict mode. Use the `@/` path alias.
- Components live in `components/<area>/`, named in PascalCase, with tests beside the source.
- Keep the layers separate: raw DTO, then `ApiOffer`, then `DisplayOffer`. Time-dependent values (`daysLeft`, `ringPercent`) are computed at display time and never cached.
- Offer IDs are stable across API calls, so cart entries key on `id`.
- Offer images use a plain `<img>` or a CSS background crop, not `next/image`.
- SVGs are imported as components (`import Logo from "@/public/x.svg"`).

<br />

## Testing

Tests use [Vitest](https://vitest.dev) with jsdom and Testing Library. Test files sit next to the code as `*.test.ts(x)`.

```bash
npm test                                                 # full run
npx vitest run components/dashboard/OfferCard.test.tsx   # one file
npx vitest run -t "name fragment"                        # by test name
```

`vitest.setup.ts` handles jsdom's gaps: it stubs `ResizeObserver` and `IntersectionObserver`, fakes `offsetHeight` and `offsetWidth` (800px) so `@tanstack/react-virtual` renders rows, and sets a desktop viewport.

<br />

## Troubleshooting

| Issue | Cause | Fix |
| --- | --- | --- |
| "Couldn't load shops" | `NEXT_PUBLIC_API_URL` is not set, or the backend is unreachable | Check `.env.local` and that the backend is running |
| Offers stay stale for hours | The cache version was not bumped after a data-shape change | Bump `STORAGE_PREFIX` in `lib/cache/fetchCache.ts`, or use the refresh button |
| Offer images are broken | Relative image URLs were not prefixed with the API base | Check `lib/api/normalize.ts` |
| Virtualized grid renders nothing in tests | Layout metrics are missing in jsdom | Check that `vitest.setup.ts` is unchanged |

<br />

## Contributing

1. Create a branch from `master`.
2. Follow the layering and conventions above. Existing components such as `OfferCard` and `ValidityRing`, and the stores in `lib/stores/`, are good examples, each with a test beside it.
3. Add or update tests for any behavior you change.
4. Make sure `npm run lint`, `npx tsc --noEmit` and `npm test` all pass.
5. Open a pull request with a conventional-style title.

<br />

## License

No license file is included.

---

Built by [H K / dev.](https://ko-fi.com/F5W729A98H). Support is welcome on Ko-fi.
