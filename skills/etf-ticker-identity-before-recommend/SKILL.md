---
name: etf-ticker-identity-before-recommend
description: Identify a listed ETF from holdings, issuer, and maturity before recommending it, and separate same-prefix listings from different funds. Use when the user asks whether a ticker is recommended, whether an issuer has the same product, or which broker search result to buy, and the name or yield looks like a short bond, a cash sleeve, or a near-ticker of the fund they already hold. Do not use for price-return versus total-return math, for which account can buy a known ticker, or for matching a book title to a sleeve.
metadata:
  cometline:
    origin: self-improvement
---

# ETF ticker identity before recommend

Recommend only after the holdings prove the sleeve. A monthly yield, a large AUM, and a similar ticker are not identity.

## Steps

1. State the sleeve the user already asked for (short government bond, long credit, full equity index) and do not answer from the marketing name.
2. Search the ticker plus issuer, index name, maturity or remaining term, and risk class. Then fetch a page that prints **top holdings with maturity dates**, not only AUM and distribution yield.
3. If the issuer site returns HTTP 403, do not retry that host. Use a data page that still prints the index name and the top holdings (MoneyDJ basic-data `basic0004`, etfinfo holdings). Treat issuer HTML as optional once those two facts agree.
4. Classify from the holdings line, not the fund nickname:
   - `US TREASURY` or equivalent government bills, maturing inside about a year: short government sleeve.
   - Bank or corporate names with maturities a decade or more out: long credit, even if the nickname says "investment grade" or the yield looks like a deposit.
   - A sibling ticker from the same issuer (00687B-style 20-year government) is a different sleeve. Name it and exclude it.
5. When the user asks "does this issuer have the same thing", search the issuer plus the **sleeve words** (short treasury, 1–3 year), not the rejected ticker. Confirm the new ticker the same way: index name plus treasury holdings and near-term maturities. Compare AUM and fee only after identity matches.
6. When a broker search returns several symbols, split them before recommending:
   - Same ticker, different venue suffix (`ETF_ARCA` vs `ETF_MEXI`): same fund, different listing. Prefer the USD primary listing (ARCA). Reject the local-currency secondary listing for liquidity and an extra FX leg.
   - One-letter variants (`VOOG`, `VOOV`): different funds (growth or value slice), not another way to buy the parent index.
7. Answer with the ticker that matches the sleeve, one reason it is shorter or broader than the alternative, and the exact broker row (currency USD, venue ARCA). Say not to substitute the rejected ticker.

## Pitfalls

- A high trailing distribution yield on a new fund is not evidence it behaves like a short government bond. Long bank credit widens in a bank-stress year the fund may not have lived through.
- MoneyDJ pages are mostly site chrome. Read the basic-data block (index, fee, AUM date) and ignore the hot-ranking sidebar. If NAV on two sites differs by a day, quote the date on each figure; do not average them.
- "Same ticker, other exchange" is not "same order". Check currency and venue on the order ticket.