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
- **LEGO Insiders value** — each offer and the wizard's plan show the LEGO Insiders value the purchase earns, in
  kronor, beside the price; it never lowers a price or changes the plan.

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
| Tradera | marketplace: fixed-price listings of new, unopened sets; each listing ships separately |

## Discovery

How each source is read — official API, the JSON the site's own pages load, plain HTML, or Playwright, in that
order of preference — is settled in that source's discovery issue, by these rules:

- The source's terms of use are read and quoted first. A clause that bars the app's requests or its committed
  fixtures on every reading stops the probing and files a question on the issue; a clause that reads both ways,
  an AI-use clause among them, is quoted with both readings and the probing goes on.
- A terms page that cannot be read — disallowed by robots.txt, challenged or failing — files a question, and no
  search or product request is sent until it is ruled. A delivery-terms page that robots.txt disallows or that
  fails files a question, and the probing goes on; one that is challenged ends the probing, as below.
- A bot challenge (a response carrying `cf-mitigated: challenge`) is never run, solved, waited out or repeated, and
  no other user agent is tried: the first one ends the probing and files a question.
- An official API that needs a key or an account the environment does not hold stops the probing at that route
  and files a question; the API is passed over for want of a key only on that ruling.
- The findings list every delivery to the buyer's address with its fee, free-shipping threshold and any order total
  it is limited to; the shop's shipping rule is derived from them.
- A value the app needs — a regular price during a sale, stock, the delivery rule — that a response read in full
  does not carry files a question. A value left unread because the probing stopped on a question of its own is
  named as unread, and waits for that ruling.
- When no set the source sells is on sale on the day of discovery, the findings say so and the user is told to
  check by hand; the sale part is deferred to an issue of its own for that source, created then, and the adapter
  is built without it until that issue is done.

## Rules

- A product counts only when its page shows the LEGO set number.
- The price is the ordinary price anyone sees without logging in. Member prices, discount codes and multi-buy
  campaigns are not counted.
- Prices are SEK including VAT.
- Shipping per shop is a hand-kept rule — fee and free-shipping threshold for the cheapest delivery to the
  buyer's address — with the date it was checked. Pickup points, parcel lockers and store pickup are not
  compared yet. Tradera uses each listing's own shipping.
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

1. **Search** — project skeleton, lego.com discovery, Rebrickable and Brickset discovery, the shared fetch
   layer, catalogue search and the search page.
2. **Prices from every adapter** — discovery and an adapter per source, the offer pipeline, the set page,
   shipping rules.
3. **Basket and wizard** — basket, planner and wizard, LEGO Insiders value, database migrations, screenshots.

## Getting started

Not runnable yet. The skeleton issue in the first milestone adds setup and commands here.

## Disclaimer

Personal, non-commercial project. Not affiliated with, sponsored or endorsed by the LEGO Group. LEGO is a
trademark of the LEGO Group.
