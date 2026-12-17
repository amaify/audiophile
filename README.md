# Audiophile

![Design preview for the Audiophile web app coding challenge](./preview.jpg)

## Overview

An e-commerce store for audio products (headphones, speakers, earphones). Users can:

- Browse products by category and view product details. Content comes from [Hygraph](https://hygraph.com/) (headless CMS).
- Add and remove items in a cart that persists across page reloads.
- Check out with a card ("e-Money", via Stripe) or "Cash on Delivery".
- Receive a confirmation email after checkout. The email differs for card and cash orders.

## Tech stack

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS 4
- Redux Toolkit + redux-persist (cart state)
- TanStack Query (client-side mutations), React Hook Form + Zod (checkout form)
- Stripe (`stripe`, `@stripe/react-stripe-js`) for card payments
- Nodemailer (Gmail) for order emails
- Hygraph GraphQL API for product content; images served from `res.cloudinary.com`

## Prerequisites

- Node.js >= 20.9.0 (required by Next.js 16)
- pnpm 11.20.0 (pinned in `package.json` via `packageManager`)
- A Stripe account (test mode is enough) for card payments
- A Gmail account with an App Password to send order emails

## Getting started

1. **Install**

   ```bash
   git clone <repo-url> audiophile
   cd audiophile
   corepack enable        # uses the pnpm version pinned in package.json
   pnpm install
   ```

2. **Configure environment.** Create a `.env` file in the project root (it is git-ignored) and fill in the
   variables from the table below:

   ```bash
   NODEMAILER_USER=
   NODEMAILER_PASS=
   STRIPE_SECRET_KEY=
   NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
   ```

3. **Run**

   ```bash
   pnpm dev                 # http://localhost:9000
   ```

   Production build:

   ```bash
   pnpm build
   pnpm start               # http://localhost:5454
   ```

Product data loads from a public Hygraph endpoint hardcoded in `helpers/ServiceClient.ts`, so you don't need a CMS key.

## Environment variables

| Name | Purpose | Scope | Where to get it |
| --- | --- | --- | --- |
| `STRIPE_SECRET_KEY` | Creates PaymentIntents in `app/api/stripe-checkout/route.ts` | Server-only | Stripe Dashboard → Developers → API keys (secret key) |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Loads Stripe.js on the checkout page | Public (sent to the browser) | Stripe Dashboard → Developers → API keys (publishable key) |
| `NODEMAILER_USER` | Gmail address used as the sender in `app/api/email-service/route.ts` | Server-only | Your Gmail address |
| `NODEMAILER_PASS` | Password for that Gmail account | Server-only | Google Account → Security → App passwords |

Use the same Stripe mode (test or live) for both Stripe keys.

## Available scripts

| Script | Command | What it does |
| --- | --- | --- |
| `pnpm dev` | `next dev --port 9000` | Dev server on port 9000 |
| `pnpm build` | `next build` | Production build |
| `pnpm start` | `next start --port 5454` | Serves the production build on port 5454 |
| `pnpm lint` | `eslint .` | Lint the project |
| `pnpm check:lint` | `eslint . --fix` | Lint and auto-fix |
| `pnpm check:types` | `tsc` | Type-check |
| `pnpm check:all` | `pnpm check:lint && pnpm check:types` | Lint with auto-fix, then type-check |
| `pnpm analyze` | `cross-env ANALYZE=true next build --webpack` | Build with the bundle analyzer report (sets `ANALYZE=true`, which enables `@next/bundle-analyzer` in `next.config.js`) |
| `pnpm analyze:browser` | `cross-env BUNDLE_ANALYZE=browser next build --webpack` | TODO: confirm. `next.config.js` does not read `BUNDLE_ANALYZE`, so this currently runs a normal webpack build |
| `pnpm analyze:server` | `cross-env BUNDLE_ANALYZE=server next build --webpack` | TODO: confirm. Same as above |

## Project structure

```
app/
  page.tsx                  Home page (hero section from Hygraph)
  layout.tsx                Root layout
  app-provider.tsx          Redux, redux-persist and TanStack Query providers
  [category]/page.tsx       Category listing: /headphones, /speakers, /earphones
  [category]/[slug]/        Product detail page, e.g. /speakers/zx9-speaker
  checkout/                 Checkout page, form, and payment/email hooks
  api/stripe-checkout/      POST: creates a Stripe PaymentIntent
  api/email-service/        POST: sends the order email (card or cash template)
components/                 Shared UI (cart, navigation, layout, buttons, inputs)
helpers/ServiceClient.ts    fetchHygraphData(): POSTs GraphQL to Hygraph, cached for 1 hour
queries/AllQueries.ts       GraphQL queries: hero section, products by category, all products, single product
store/                      Redux store; cart/ holds the cart and product-counter slices
Types/                      Shared TypeScript types
styles/                     Global CSS (Tailwind) and base styles
public/                     Static images and icons
```

The cart is saved to `localStorage` by redux-persist (key `root`). The `productCounter` slice is excluded, so it
isn't saved.

## Payment and email flows

Prices are in GBP. Order totals add a flat £35 shipping fee to the item total.

**Card ("e-Money")**

1. The checkout form POSTs `{ amount }` to `/api/stripe-checkout`.
2. The route creates a Stripe PaymentIntent (`amount × 100`, currency GBP) and returns its `client_secret`.
3. The browser confirms the payment with `stripe.confirmCardPayment` using the card fields.
4. If the PaymentIntent status is `succeeded`, the browser POSTs the cart to `/api/email-service` with
   `paymentMethod: "online"`, and the customer gets a receipt ("Receipt for your purchase on Audiophile").

**Cash on Delivery**

1. Stripe isn't called. The checkout form POSTs directly to `/api/email-service` with `paymentMethod: "cash"`.
2. The customer gets an order confirmation ("Order confirmation for cash payment"), which says a full invoice
   follows after the cash payment.

To test card payments locally, use Stripe test keys and a [Stripe test card](https://docs.stripe.com/testing).

## Live link

- https://tobe-audiophile.vercel.app
