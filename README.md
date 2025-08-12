# ListLift AI — MVP

AI-powered SaaS that optimizes e‑commerce product listings (titles, descriptions, keywords) and helps you A/B test copy.

## Quickstart (Local)

```bash
npm i
cp .env.example .env.local
# Fill in keys (optional in dev; optimize API will mock without keys)
npm run dev
```

## Deploy (Vercel)

1. Create a new project on Vercel → Import this repo.
2. Set ENV VARS in Vercel Project Settings:
   - `OPENAI_API_KEY`
   - `STRIPE_SECRET_KEY`
   - `STRIPE_WEBHOOK_SECRET` (optional for MVP)
   - `NEXT_PUBLIC_STRIPE_PRICE_ID_STARTER`, `NEXT_PUBLIC_STRIPE_PRICE_ID_GROWTH`, `NEXT_PUBLIC_STRIPE_PRICE_ID_PRO`
   - `NEXT_PUBLIC_SITE_URL` (your Vercel URL)
   - Optional analytics: `NEXT_PUBLIC_GA_ID`, `NEXT_PUBLIC_META_PIXEL_ID`
3. Deploy. Pricing page uses Stripe Checkout; Webhook route is `/api/webhook`.

## Stripe Setup

- Create three Prices in Stripe (Starter, Growth, Pro).
- Paste their `price_...` IDs into the env vars.
- Optionally set up a webhook endpoint to your deployed `/api/webhook`.
- In test mode, use Stripe test cards like 4242 4242 4242 4242.

## Roadmap

- Shopify/Woo/Amazon integrations
- Image enhancements
- Auth & team seats
- Persistent DB via Prisma + Neon/Postgres

## Marketing & Ads (MVP Checklist)

- Landing copy: clear value proposition + demo CTA.
- Add GA and Meta Pixel IDs to env for tracking.
- Start with Google Search Ads (e.g., "optimize Amazon listing", "Shopify SEO product titles").
- Retarget site visitors with Meta; use UTM tags on all campaigns.
- Create 3 short demo videos (before/after listing copy).

## Security & Notes

- This MVP mocks OpenAI output if `OPENAI_API_KEY` is missing so you can demo instantly.
- Do not expose secret keys to the client. Keep them in server environment variables.


## New in this build
- **Auth (NextAuth.js Credentials)** with auto-provisioned personal team.
- **Team plans & seats** with monthly usage metering for optimizations and image enhancement.
- **Integrations stubs**: Shopify, WooCommerce, Amazon (SP-API) token storage.
- **Image enhancement** (Sharp-based normalize/resize) + UI: `/dashboard/image`.
- **A/B testing** models, APIs, UI at `/experiments`.

### Migrations
- Ensure your `DATABASE_URL` is set, then run:
```bash
npx prisma migrate dev --name init
```

### Notes
- Integration routes store credentials; actual data sync logic should be added to background jobs.
- Image background removal can be plugged into Cloudinary/Remove.bg later; current build does basic enhancement.
- Usage quotas are enforced per Team plan with simple monthly counters.


## Shopify End-to-End (wired)
- Set `SHOPIFY_API_KEY`, `SHOPIFY_API_SECRET`, `SHOPIFY_APP_URL`, and `SHOPIFY_SCOPES` in env.
- Go to `/integrations` → Connect → enter shop domain → OAuth flow will store access token.
- Webhook: `/api/webhooks/shopify` (products/update) will upsert products.
- Manual sync: GET `/api/cron/sync` pulls latest products.
- In Vercel, add a Scheduled Job (CRON) hitting `/api/cron/sync` (e.g., every 2 hours).

## Woo + Amazon (stubs)
- Woo: store domain + keys, then call `/api/woocommerce/sync` to import products.
- Amazon: LWA install/callback are included as stubs. Complete app registration to exchange real refresh tokens and call SP-API.

## Background Removal
- If `REMOVEBG_API_KEY` is set, `/api/image/enhance` will remove background via remove.bg. Otherwise it uses Sharp normalize/resize.

## A/B Routing & Metrics
- Serve endpoint `/api/ab/serve?exp=<experimentId>` assigns a variant and bumps `impressions`.
- POST `/api/ab/click` and `/api/ab/convert` with `{ variantId }` to track metrics.
- Bucketing is sticky per-user cookie `ll_uid`.

## Seats & Billing
- Invites: POST `/api/invites/create` with `{ email, role }` to generate a token; share token with invitee.
- Accept: POST `/api/invites/accept` with `{ token }` to join team.
- If `stripeSubscriptionId` is on the team, invite creation updates item quantity to current member count + 1.

## Vercel CRON example
Create a scheduled job:
- Path: `/api/cron/sync`
- Schedule: `0 */2 * * *` (every 2 hours)


## One‑Click Deploy (Netlify)

> **Before you click:** push this project to your own GitHub repo and replace `YOUR_GITHUB_ACCOUNT` in the button link below.

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https%3A%2F%2Fgithub.com%2FYOUR_GITHUB_ACCOUNT%2Flistlift-ai&env=OPENAI_API_KEY,NEXTAUTH_URL,NEXTAUTH_SECRET,DATABASE_URL,STRIPE_SECRET_KEY,STRIPE_WEBHOOK_SECRET,STRIPE_PRICE_STARTER,STRIPE_PRICE_GROWTH,STRIPE_PRICE_PRO,NEXT_PUBLIC_STRIPE_PRICE_ID_STARTER,NEXT_PUBLIC_STRIPE_PRICE_ID_GROWTH,NEXT_PUBLIC_STRIPE_PRICE_ID_PRO,NEXT_PUBLIC_SITE_URL,NEXT_PUBLIC_GA_ID,NEXT_PUBLIC_META_PIXEL_ID,SHOPIFY_API_KEY,SHOPIFY_API_SECRET,SHOPIFY_SCOPES,SHOPIFY_APP_URL,WOO_CONSUMER_KEY,WOO_CONSUMER_SECRET,AMZ_CLIENT_ID,AMZ_CLIENT_SECRET,AMZ_REFRESH_REDIRECT_URI,AWS_ACCESS_KEY_ID,AWS_SECRET_ACCESS_KEY,AWS_REGION,SPAPI_REGION,CLOUDINARY_CLOUD_NAME,CLOUDINARY_API_KEY,CLOUDINARY_API_SECRET,CLOUDINARY_USE_BG_REMOVAL,REMOVEBG_API_KEY)

After clicking, Netlify will:
- Clone your repo
- Detect Next.js and apply **@netlify/plugin-nextjs**
- Prompt you for the required **Environment Variables**

