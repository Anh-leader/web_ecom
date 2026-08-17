# Thời Trang Phúc Phúc — Thương mại thời trang hiện đại

Thời Trang Phúc Phúc là trải nghiệm thương mại thời trang ưu tiên thiết bị di động, với định hướng: **Trang phục tinh giản. Dấu ấn riêng biệt.** Repository này chứa storefront hoạt động không cần bước build và data contract Prisma sẵn sàng cho production.

## What is included

- Editorial homepage with hero, category discovery, collection story, sale and social content
- 20 seeded catalogue products with variants, prices, ratings, stock and product imagery
- Shop listing with category filters, availability/size/color filters, clear state and client sorting
- Full-screen search with popular searches and live product suggestions
- Product detail gallery, swatches, size selection, quantity controls and information accordions
- Persistent local cart and wishlist, bag drawer, promo-code error feedback and toast feedback
- Checkout form and confirmation experience
- Customer account overview and admin analytics dashboard
- Accessible semantics, keyboard Escape behavior, responsive layouts and reduced visual clutter

## Run locally

No Node runtime is installed in this workspace, so the prototype intentionally has no dependency or build step. Serve the repository with any static web server, then open `index.html`:

```bash
# Python, if installed on your machine
python -m http.server 8080
```

Visit `http://localhost:8080`. The application routes via hash URLs (for example `#/shop`), so it also deploys cleanly to static hosting.

## Architecture

```text
index.html             App shell, typography and SEO metadata
src/data.js            Seed catalogue and content data
src/app.js             Route views, reusable UI renderers and client interactions
src/styles.css         Design token, layout và các trạng thái responsive
prisma/schema.prisma   PostgreSQL production data model
```

The render functions in `src/app.js` map directly to a future React/Next component structure: layout (header, footer), product cards/gallery, cart, checkout, account, and admin views. State is persisted in `localStorage` only for the no-backend prototype.

## Production migration plan

1. Scaffold Next.js + TypeScript + Tailwind and move each render function to a typed component under `src/components`.
2. Add Prisma, apply `prisma/schema.prisma` with `prisma migrate dev`, and seed the product records from `src/data.js`.
3. Implement REST/route handlers:
   - `GET /api/products`, `GET /api/products/:slug`, `POST /api/products`
   - `POST /api/auth/login`, `POST /api/auth/register`
   - `GET|POST /api/cart`, `POST /api/orders`, `GET /api/orders/:id`
   - `POST /api/wishlist`, `POST /api/reviews`
4. Replace local state with authenticated API queries, server-side stock validation and a real payment provider.
5. Restrict `/admin` through role-aware middleware (`Role.ADMIN`); anonymous and customer access must return 403.

## Environment

Copy `.env.example` to `.env` before connecting the production application to PostgreSQL, Cloudinary/S3 and payments. Never commit real secrets.

## Development demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Admin | admin@anhe.com | `AnheAdmin!2026` |
| Customer | customer@anhe.com | `AnheCustomer!2026` |

These credentials are for development seed data only. Do not reuse them in production.

## Quality notes

Images are responsive Unsplash URLs used as replaceable mock delivery assets. Cart and wishlist interactions survive a browser refresh. The CSS includes dedicated desktop and mobile layouts, with a fixed mobile commerce navigation and bottom-safe page padding.
