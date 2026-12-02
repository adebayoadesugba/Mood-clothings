# Mood Clothings Storefront (Frontend)

A server-rendered e-commerce storefront and admin console for **Mood Clothings**, a Nigerian fashion brand selling ready-to-wear for men, women and kids. Customers can browse the catalogue, save a wishlist, check out with Paystack, track orders, and submit custom design briefs.

- **Live site:** https://moodclothings.com

> This repository contains the **frontend only**. All data, authentication, payments and order processing are handled by the backend API described under [Architecture](#architecture).

---

## Table of contents

1. [Key features](#key-features)
2. [Architecture](#architecture)
3. [Tech stack](#tech-stack)
4. [Routes](#routes)
5. [Project structure](#project-structure)
6. [Getting started](#getting-started)
7. [Environment variables](#environment-variables)
8. [Scripts](#scripts)
9. [Build and deployment](#build-and-deployment)
10. [Security notes](#security-notes)
11. [SEO and performance](#seo-and-performance)
12. [Known limitations](#known-limitations)
13. [Contact](#contact)

---

## Key features

**Storefront**
- Collection, New Arrivals, and Men / Women / Kids shop pages with subcategory filters (each subcategory is restricted to the genders it applies to).
- Product detail pages with image gallery, colour and size selection, size guide, and WhatsApp enquiry.
- Wishlist and "recently viewed" items, stored per user.
- Cart drawer with a quantity-aware cart that automatically removes products that no longer exist.
- Global search overlay, promo banner, marquee bar, newsletter signup, cookie-consent banner.
- Skeleton loading states so pages render immediately while data loads.

**Accounts**
- Email/password registration and login, plus **Google Sign-In** (credential verified by the backend).
- Forgot / reset password flow using single-use tokenised links.
- "My Orders" page with order status and tracking number.

**Checkout and payments**
- Checkout form with primary and alternative phone numbers.
- Payment through **Paystack's hosted checkout** — card details are entered on Paystack's domain and never touch this application.
- Payment callback page that verifies the transaction with the backend before confirming the order and clearing the cart.

**Custom design ("The Atelier")**
- Signed-in customers can upload up to six reference images and submit a design brief for a bespoke quote.

**Admin console**
- Hidden, `noindex` admin route with tabs for **Overview, Products, Orders, Customers, Users and Custom Designs**.
- Product management (create, edit, delete, tags, sizes, image upload), order status updates, and design-brief review with image download.
- Automatic sign-out after **1 hour of inactivity**.

**Content pages**
- About, Contact (Formspree-backed form with honeypot spam protection), FAQ, Help & Support, Privacy Policy.

---

## Architecture

The frontend is a server-rendered React application. It talks to a separate REST API for all business data and integrates with a handful of third-party services directly from the browser.

![System flow diagram](docs/flow-diagram.png)
<!-- TODO: save the project flow diagram as docs/flow-diagram.png so the image above renders. -->

### High-level overview

```mermaid
flowchart LR
    U[Customer / Admin browser] -->|HTTPS| FE[Frontend<br/>TanStack Start + React SSR]
    FE -->|REST + Bearer token<br/>VITE_API_URL| BE[(Backend API<br/>separate repository)]
    BE --> DB[(MongoDB)]

    FE -->|Google Identity Services| G[Google Sign-In]
    FE -->|Redirect to hosted checkout| P[Paystack]
    P -->|Redirect back with reference| FE
    FE -->|Image / video delivery and uploads| C[Cloudinary]
    FE -->|Contact + newsletter forms| F[Formspree]
    FE -->|Click-to-chat link| W[WhatsApp]
```

### Checkout and payment flow

```mermaid
sequenceDiagram
    participant C as Customer
    participant FE as Frontend
    participant BE as Backend API
    participant PS as Paystack

    C->>FE: Submit checkout form
    FE->>BE: POST /api/payments/initialize (product IDs, size, colour, qty, customer details)
    Note over FE,BE: No prices are sent. The backend looks up prices<br/>in the database and computes the amount.
    BE->>PS: Initialize transaction
    PS-->>BE: authorization_url
    BE-->>FE: authorization_url
    FE->>PS: Redirect customer to hosted payment page
    C->>PS: Pay (card, bank transfer or USSD)
    PS-->>FE: Redirect to /checkout/callback?reference=...
    FE->>BE: GET /api/payments/verify/:reference
    BE->>PS: Verify transaction
    BE-->>FE: success / failure
    FE->>C: Confirmation page and cart cleared
```

### Data and state

- **Product catalogue** is fetched from the backend (`/api/products`) on app start, cached in `localStorage` for 5 minutes for instant repeat loads, and refreshed quietly in the background.
- **Global state** (cart, wishlist, recently viewed, user session, drawer/modal visibility) lives in a single React context provider (`src/lib/store.tsx`). Cart, wishlist and recents are stored per user (keyed by email), with a separate guest profile.
- **Server data fetching** uses TanStack Query; **routing** uses TanStack Router's file-based routes with server-rendered `<head>` metadata.

---

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | [TanStack Start](https://tanstack.com/start) (SSR) with [TanStack Router](https://tanstack.com/router) |
| UI library | React 19 |
| Data fetching | TanStack Query |
| Language | TypeScript (strict mode) |
| Styling | Tailwind CSS 4, `tailwind-merge`, `class-variance-authority`, `tw-animate-css` |
| UI primitives | Radix UI, shadcn/ui (new-york style), Lucide icons |
| Notifications | Sonner |
| Validation | Zod |
| Build tooling | Vite 8, Nitro |
| Linting / formatting | ESLint 9, typescript-eslint, Prettier |
| Package manager | Bun |

**External services:** Paystack (payments), Google Identity Services (sign-in), Cloudinary (media hosting and uploads), Formspree (contact and newsletter forms).

---

## Routes

| Path | Description | Access |
| --- | --- | --- |
| `/` | Home: hero video playlist, featured categories, new arrivals, newsletter | Public |
| `/collection` | Full catalogue with category, type and tag filters and pagination | Public |
| `/new-arrivals` | Latest drops | Public |
| `/shop/$gender` | Men / Women / Kids catalogue | Public |
| `/shop/$gender/$sub` | Subcategory view (validated gender + subcategory pairing) | Public |
| `/product/$id` | Product detail | Public |
| `/wishlist` | Saved items | Signed-in |
| `/checkout` | Checkout form and order summary | Signed-in |
| `/checkout/callback` | Paystack return page and payment verification | Signed-in |
| `/my-orders` | Order history and tracking | Signed-in |
| `/custom-design` | Custom design brief and image upload | Signed-in |
| `/reset-password/$token` | Set a new password from an emailed link | Public (valid token) |
| `/about`, `/contact`, `/faq`, `/help`, `/privacy` | Information pages | Public |
| `/sitemap.xml` | Dynamic sitemap built from live products | Public |
| `/<admin-route>` | Admin console (`noindex`, role-checked) | Admin only |

---

## Project structure

```text
.
├── public/                  # Static assets (icons, images, robots.txt)
├── src/
│   ├── routes/              # File-based routes (pages, sitemap, admin console)
│   ├── components/          # Shared UI (Header, Footer, ProductCard, CartDrawer,
│   │                        #   LoginModal, SearchOverlay, SkeletonProductCard, ...)
│   ├── lib/
│   │   ├── store.tsx        # Global state: auth, cart, wishlist, product registry
│   │   ├── products.ts      # Category / subcategory definitions and product types
│   │   └── utils.ts         # Class-name and slug helpers
│   ├── api/                 # Backend API client (product fetching)
│   ├── server.ts            # SSR entry wrapper with error handling
│   └── styles.css           # Tailwind entry and design tokens
├── components.json          # shadcn/ui configuration
├── eslint.config.js         # ESLint configuration
├── tsconfig.json            # TypeScript configuration (path alias: @/* → src/*)
├── vite.config.ts           # Vite / TanStack Start configuration
├── bunfig.toml              # Bun install settings (24h release-age guard)
└── package.json
```

---

## Getting started

### Prerequisites

- [Bun](https://bun.sh) (the project's package manager)
- A recent Node.js LTS (22 or newer recommended)
- A running instance of the backend API (see the backend repository)

### Installation

```bash
git clone <this-repository-url>
cd <repository-folder>
npm install
```

### Configure the environment

```bash
cp .env.example .env
```

Edit `.env` and set `VITE_API_URL` to your backend API base URL (see [Environment variables](#environment-variables)).

### Run the development server

```bash
npm run dev
```

The app will be available at the address printed in the terminal.

---

## Environment variables

Create a `.env` file in the project root. **Never commit real values** — `.env` is git-ignored, and `.env.example` documents the expected names.

| Variable | Required | Description |
| --- | --- | --- |
| `VITE_API_URL` | Yes | Base URL of the backend API, without a trailing slash (e.g. `https://api.example.com`). Used for auth, products, orders, payments and custom-design requests. |

`.env.example`:

```bash
# Base URL of the Mood Clothings backend API (no trailing slash)
VITE_API_URL=http://localhost:5000
```

> Variables prefixed with `VITE_` are embedded in the client bundle and are therefore **public**. Do not place secrets (API secret keys, database URLs, Paystack secret keys) in this file — those belong only in the backend.

---

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |

---

## Build and deployment

The application is built with Vite and Nitro and is **server-rendered**, so it must be deployed to a host that can run the server output (not as a purely static single-page app).

```bash
npm install
npm run build
```

Deployment details:

- **Hosting platform:** <!-- TODO: state the live hosting platform (e.g. Netlify, Cloudflare, Render) -->
- **Build command:** `npm run build`
- **Environment:** set `VITE_API_URL` in the host's environment settings **before** building, as it is injected at build time.
- **Domain:** `moodclothings.com`
- **Backend:** deployed independently; see the backend repository.

---

## Security notes

- **Payments:** card data is entered only on Paystack's hosted page. The frontend never sends prices; the backend recalculates the amount from the database when a payment is initialised, and verifies every transaction on return.
- **Google Sign-In:** the Google credential is sent to the backend for verification and account lookup. The frontend does not trust or decode it on its own.
- **Authentication:** the backend issues a bearer token that is attached to authenticated API requests. The token is stored in `localStorage`; as with any browser-stored token, this relies on the application being free of cross-site scripting issues.
- **Authorisation:** admin screens are gated in the UI by role, and every admin API request carries the session token. Access control is enforced by the backend API. <!-- CONFIRM: backend enforces admin role on all admin endpoints. -->
- **Admin session:** automatic sign-out after one hour of inactivity. The admin route is excluded from search engines with `noindex, nofollow`.
- **Forms:** the contact form includes a honeypot field to filter automated spam; reset links use single-use tokens issued by the backend.
- **Secrets:** no secret keys are stored in this repository. Only public configuration (such as the API base URL) is used in the client.
- **Dependencies:** `bunfig.toml` enforces a 24-hour minimum release age on installed packages as a supply-chain safeguard.
- **Reporting a vulnerability:** please email **info@moodclothings.com** with details rather than opening a public issue.

---

## SEO and performance

- Per-route `<title>`, description and Open Graph metadata rendered on the server.
- Canonical links and JSON-LD structured data on collection pages.
- Dynamic `/sitemap.xml` generated from live products; `robots.txt` provided.
- Cloudinary delivery with `f_auto,q_auto` for optimised images and video, hero image preloading, and video poster frames.
- Local catalogue caching with background refresh; skeleton loaders to avoid layout shift and blocking spinners.
- Paginated collection listings (36 items per page).

---

## Known limitations

- There is **no automated test suite** yet; quality is currently enforced through TypeScript strict mode, ESLint and Prettier.
- Cart, wishlist and session state are stored in the browser (`localStorage`), so they do not sync across devices.
- Image and video assets are hosted on Cloudinary; uploads from the browser use an unsigned upload preset that should be restricted by file type and size in the Cloudinary dashboard.
- The frontend depends on the backend API being available; the free-tier backend may take a moment to wake after inactivity, which the catalogue cache is designed to mask.

---

## Contact

**Mood Clothings**
48 Ogunlana Drive, Surulere, Lagos 100242, Nigeria
Email: info@moodclothings.com · Sales: sales@moodclothings.com
Phone / WhatsApp: +234 906 562 3779

---

© Mood Clothings. All rights reserved. <!-- TODO: replace with a LICENSE file if the code is to be shared under specific terms. -->
