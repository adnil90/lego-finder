# lego-finder

Find the cheapest way to buy LEGO build sets in Sweden. Search the LEGO catalogue, compare stock, price and
shipping across eight sources, and let a wizard split a basket across shops for the lowest total.

A personal tool that runs locally. It reads live shop pages, so it is not deployed.

## What it does

- **Search** — a search bar; results come from lego.com as cards with image, name, set number and lego.com
  price. Build sets only: keychains, gear and other merchandise are filtered out.
- **Set page** — one row per source: in stock, price, sale, shipping, age of the price, a refresh button and a
  link to the product page. The cheapest row is highlighted.
- **Retired sets** — sets LEGO no longer sells but shops still stock are found like any other set and marked
  "retired by LEGO".
- **Basket** — sets and quantities, kept between visits.
- **Wizard** — the cheapest split of the basket across shops, shipping included, with a link to each set's
  page at the shop to buy it from.

## Sources

| Source | Role |
|---|---|
| lego.com | catalogue — source of truth for names, set numbers and images — and a shop |
| Spelexperten | shop |
| Webhallen | shop |
| Elgiganten | shop |
| Ebrix | shop |
| Lekia | shop |
| Toyspace | shop |
| Tradera | marketplace: fixed-price listings of new, unopened sets; each seller ships separately |

How each source is read — official API, the JSON the site's own pages load, plain HTML, or Playwright, in that
order of preference — is settled in that source's discovery issue.

## Rules

- A product counts only when its page shows the LEGO set number.
- The price is the ordinary price anyone sees without logging in. Member prices, discount codes and multi-buy
  campaigns are not counted.
- Prices are SEK including VAT.
- Shipping per shop is a hand-kept rule — fee and free-shipping threshold for the cheapest delivery to a pickup
  point — with the date it was checked. Tradera uses each listing's own shipping.
- Prices and search results are reused while younger than `OFFER_MAX_AGE`; any price row can be refreshed.
- The wizard never plans on a price older than `OFFER_MAX_AGE`. A source that cannot be reached is named in the
  wizard and left out of the plan.
- Every source is read with robots.txt checks (RFC 9309), throttling and a user agent that names the app.

## Not in scope

Deployment, user accounts, automated checkout, price history and alerts, used sets and running auctions,
matching products by name.

## Stack

```text
apps/web          Vite, React, TypeScript, MUI with Emotion
apps/api          Nest, TypeScript, TypeORM on SQLite, Playwright
packages/shared   zod schemas shared by both apps
```

- **Contract:** the zod schemas in `packages/shared` are the single source. Types come from `z.infer`; Nest
  validates with the schemas and publishes OpenAPI, with Swagger UI at `/api/docs`.
- **Web:** React Router, TanStack Query, react-hook-form, use-query-params, dayjs, Roboto.
- **Tests:** Vitest, Testing Library and msw; Playwright Test end to end. Source adapters are tested against
  saved copies of each source's responses, never against live sites.
- **Tooling:** npm workspaces, ESLint with typescript-eslint, Prettier, GitHub Actions, Node 24.

## Configuration

| Variable | Default | Meaning |
|---|---|---|
| `OFFER_MAX_AGE` | `24h` | How long a stored price or search result is reused, as an [`ms`](https://github.com/vercel/ms) string. |

## Roadmap

Work is tracked in GitHub issues, grouped in three milestones:

1. **Search** — project skeleton, lego.com discovery, the shared fetch layer, catalogue search and the
   search page.
2. **Prices from every adapter** — discovery and an adapter per source, the offer pipeline, the set page,
   shipping rules.
3. **Basket and wizard** — basket, planner and wizard, database migrations, screenshots.

## Getting started

Not runnable yet. The skeleton issue in the first milestone adds setup and commands here.

## Disclaimer

Personal, non-commercial project. Not affiliated with, sponsored or endorsed by the LEGO Group. LEGO is a
trademark of the LEGO Group.
