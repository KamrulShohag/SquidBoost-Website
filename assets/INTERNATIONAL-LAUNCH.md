# SquidBoost international website — launch notes (SQB-WEB-I18N-002)

## What the website does now

- Languages: English (UK) en-GB (default/fallback) and English (US)
  en-US only (shared English strings with lightweight US spelling
  overrides; date/number formatting via `Intl`), German, French,
  Spanish, Italian, Dutch. Legacy en-CA preferences/URLs fall back to
  en-US; legacy en-AU/en-NZ/en-IE fall back to en-GB.
- Launch currencies (SB-WEB-003): GBP (£), USD ($) and EUR (€) only,
  selectable independently of language from the header, the mobile menu
  and a compact dropdown on the pricing page. GBP is active; USD/EUR are
  shown disabled as Coming soon until approved prices are supplied by
  the application team and billing is validated.
- Detection: browser language preferences plus device time zone as an
  approximate country signal. No GPS, no compulsory redirect. The
  detected language/variant and currency are suggested in a banner
  (United Kingdom GBP, Eurozone EUR, United States and other
  international regions USD), with USD/EUR labelled Coming soon.
  A manually chosen language or currency is remembered on the device
  (`localStorage` keys `sqb-locale`, `sqb-currency`) and wins over
  detection on later visits, which covers VPN/travel. No forced
  switch or redirect; unsupported language falls back to British
  English and GBP remains the active billed currency.
- Prices remain the approved GBP prices, clearly labelled GBP, until
  approved USD/EUR prices exist. No price, exchange rate or conversion
  is invented, and no AI credit top-up price is displayed until
  approved. Applicable taxes are confirmed at checkout; whether prices
  include or exclude tax will follow the approved billing policy
  (pending — do not claim either until approved).
- The dashboard-English notice (dashboard in English, AI content
  multilingual) appears on the homepage, pricing page, registration
  form, FAQ and footer.
- Legal pages remain in English with a translated
  prevailing-language notice; legal links work in every language and
  the "last updated" date is formatted per region.

## International SEO readiness

- Dedicated language URLs: `/de/`, `/fr/`, `/es/`, `/it/`, `/nl/` and
  English (US) `/en-us/` (English (UK) at the root), each with the same route
  structure (`/de/pricing`, `/en-us/faq`, …). In this preview artifact
  the same routes work as `#/de/pricing` etc.
- Localised `<title>`, meta description, Open Graph/Twitter metadata
  and `og:locale` per language/variant; correct `<html lang>`.
- `hreflang` alternates for en-GB, en-US, de, fr, es, it, nl plus
  `x-default` (English (UK) root), updated
  per route; canonical points at the current locale URL.
- Multilingual XML sitemap (`assets/sitemap.xml`, 133 URLs =
  7 locales × 19 routes, each with full hreflang alternates) and
  `robots.txt` referencing `https://squidboost.com/sitemap.xml`.
- Structured data (Organization) carries the full `inLanguage` list
  and a localised description/URL.
- No IP-based redirects; regional pages differ genuinely (spelling,
  date/number formats, suggested currency) rather than duplicating.

## Outstanding production hosting requirements (Render)

The page is a single static `index.html` plus `assets/`. On Render
(Static Site) configure rewrites so clean URLs serve the page and the
SEO files sit at the root:

| Source | Destination | Type |
|---|---|---|
| `/sitemap.xml` | `/assets/sitemap.xml` | Rewrite |
| `/robots.txt` | `/assets/robots.txt` | Rewrite |
| `/de/*`, `/fr/*`, `/es/*`, `/it/*`, `/nl/*` | `/index.html` | Rewrite |
| `/en-us/*` | `/index.html` | Rewrite |
| `/en-ca/*`, `/en-au/*`, `/en-nz/*`, `/en-ie/*` (legacy fallback only; not in sitemap/hreflang) | `/index.html` | Rewrite |
| `/pricing`, `/faq`, `/get-started`, `/privacy`, `/terms`, `/data-deletion`, `/services/*` | `/index.html` | Rewrite |

Notes:

- Keep `/assets/*` served as-is (images, video, sitemap, robots).
- Do not add geo/IP redirect rules; language is suggested, never forced.
- For search engines to index translated content without executing
  JavaScript, prerender or server-render each locale URL at deploy
  time (the translations are in the page, but applied client-side).
  Until then, hreflang/canonical/sitemap are correct but indexing of
  non-English copy depends on JS rendering by the crawler.
- Point the canonical domain (squidboost.com) at the Render service
  and confirm TLS before submitting the sitemap in Search Console.

## Outstanding backend integration requirements (Codex)

Regional pricing, Stripe and Super Admin pricing management are
separate work. Do not modify Stripe products, price IDs or checkout
configuration from the marketing website, and do not create separate
payment logic there. Checkout handover currently passes
`currency=GBP` (with plan and billing) to the SquidBoost application;
the backend must validate the currency and determine the authoritative
price so advertised and charged prices cannot diverge. The website is
prepared to consume approved USD/EUR prices:

1. Serve a public JSON pricing endpoint and set its URL in
   `<meta name="sqb-pricing-endpoint" content="…">` in `index.html`.
2. Payload shape the website validates and stores
   (`window.__sqbRegionalPricing`, event `sqb:regional-pricing`):

   ```json
   {
     "currencies": {
       "EUR": {
         "plans": {
           "Super Booster": { "monthly": 0, "annualMonthlyEquivalent": 0, "annualTotal": 0 }
         }
       }
     }
   }
   ```

   Plan keys match the final package names (Social Booster,
   SEO Booster, Super Booster, Agency, Managed); amounts are approved
   currency-specific prices only (monthly, annual equivalent/total,
   annual savings and AI credit packages). GBP is the active approved
   currency; the approved-price table (`window.__sqbApprovedPrices`)
   holds USD/EUR as empty (`null`) awaiting the application team.
   No price is invented or converted. Promotions are managed through
   Stripe coupons and promotion codes at the approved SaaS checkout,
   never hardcoded on the website.
3. Receiving candidate figures never enables a currency publicly.
   Enabling USD/EUR requires, together: approved prices in the table,
   rendering across package cards, comparison table, savings, credit
   packages and upgrade CTAs, structured data updated to match, and
   validated backend checkout pricing for that currency. Until then
   USD/EUR stay disabled as Coming soon and GBP is handed over.
4. Registration/subscription must keep stating the dashboard is in
   English until the application itself is localised (out of scope).

## Known limitations

- Legal documents are English-only (translated notice) until approved
  legal translations exist.
- No approved USD/EUR plan or AI credit top-up prices yet: GBP is the
  only enabled currency, USD/EUR are disabled as Coming soon, amounts
  stay GBP-labelled, and checkout handover passes `currency=GBP`.
- Tax presentation (include/exclude) is pending the approved billing
  policy; the site states only that applicable taxes are confirmed at
  checkout.
- Detection is approximate (browser language + time zone); VPN/travel
  can suggest the wrong region, which is why it only suggests and a
  manual choice always wins.
- Translated content is applied client-side; see the prerender note
  above for full search-engine accessibility in production.
- English is offered as UK and US only; other English-speaking regions
  use one of those (Canada suggests US; Australia, New Zealand and
  Ireland use UK), with currency suggestion handled separately.
