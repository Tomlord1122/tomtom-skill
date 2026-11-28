---
name: named-lazy-portfolio-local-gap
description: Compare a named lazy portfolio with a local ETF implementation when no official product exists. Use when the user asks whether a country has a Couch Potato, three-fund, or similar named mix, and how the performance gap looks. Also use when they then ask for a local-language backtest tool or whether to pay for the clone. Do not use for price-return versus total-return math on one ticker, matching a book title to a sleeve, or which broker can buy a known ticker.
metadata:
  cometline:
    origin: self-improvement
---

# Named lazy portfolio, local gap

A named portfolio is an allocation plus a rebalance rule, not a local product name. Say there is no official local version before quoting any gap.

## 1. Lock the canonical mix

1. `web_search` the portfolio name plus author and "ETF allocation". Prefer a page that names both sleeves and the rebalance rule (yearly, quarterly).
2. `web_fetch` that page. Record stock sleeve, bond sleeve, weights, currency, and whether returns are total return with dividends reinvested.
3. If the page is a JS shell ("Loading data", empty simulation), do not treat the shell as the backtest. Fetch a second backtest host that prints CAGR, max drawdown, and the as-of date in HTML.
4. Note which bond the current version uses (TIPS, aggregate, short Treasury). Do not swap that for a long bond because a local blog calls both "the bond half."

## 2. Search the local name, then stop inventing an official product

1. `web_search` the translated name (沙發馬鈴薯, 懶人) plus the local equity ticker. A blog that explains the US mix is not a local product.
2. If no issuer, exchange, or regulator lists a product under that name, say so in the first sentence. Local 50/50 recipes are implementations, not the portfolio.
3. Do not retry a host that returned HTTP 403. A second search of the same Medium URL will not unlock the post.

## 3. Pick proxies by sleeve, not by popularity

1. Equity: local large-cap (0050-style) is not a US total market. A local S&P 500 listing is closer to the original stock half and still is not the total market.
2. Bond: match duration and issuer. A 20-year Treasury ETF is an interest-rate bet. A 1–3 year government ETF is the low-drawdown pad. Do not use the long bond as the Couch Potato bond half.
3. `web_search` `"<ticker> 指數介紹"` or the issuer basic-info URL and `web_fetch` it. Confirm index name and inception date before using the ticker in a comparison.

## 4. Get dated total returns, then label the blend

1. `web_search` `"<ticker> 績效"` and `web_fetch` a page whose footnote says 含息 or total return. MoneyDJ `Basic0008.xdjhtm?etfid=<ticker>.TW` prints cumulative 1/3/5/10-year and since-inception figures with an as-of date. Cumulative percent is not annualized.
2. Annualize only when the page says 年化, or from a cumulative total you convert yourself: `(1 + r) ^ (1 / years) - 1`. Name that as your conversion.
3. A static-weight blend is `(1 + equity) * w + (1 + bond) * (1 - w) - 1` on the **same window and same as-of date**. Label it 粗算. It ignores rebalancing, fees, and taxes. Do not call it the portfolio backtest.
4. If one sleeve's inception is inside the window, say the mix has no full-period history. Do not borrow the other sleeve's 10-year number.
5. For the stress year, fetch each sleeve's calendar return (2022-style) and apply the same weights. A long bond that fell with equities means the mix did not get the "half the drawdown" property.

## 5. State the gap as implementation, not as the same strategy

1. Put canonical CAGR and max drawdown next to the local blend, with both as-of dates. A higher local number on a shorter window is not outperformance.
2. Name the mismatches in one sentence: equity universe, bond duration, rebalance ignored, fees ignored.
3. Do not recommend replacing the short local bond with a long bond to "close the gap." That changes the risk the portfolio was built to hold.

## 6. Local-language tool, then whether to pay

1. The original backtest host often has no local UI and cannot take local tickers (0050, 00679B). `web_search` the English tool name plus 繁體中文 替代, then a second query for local ETF backtest tools.
2. `web_fetch` of the clone tool URL is often an empty shell. Do not refetch it. Fetch the author's static post. Record only named behavior: markets, rebalance day, dividend reinvestment, metrics, and an example mix as evidence those tickers work.
3. An issuer calculator introduction page may print weights, period, rebalance frequency, and Sharpe in HTML. Note the universe limit (own funds only) beside the feature list.
4. If the user asks whether to subscribe, a subscribe SPA with no prices is not a quote. Use a dated membership post and any second product host. Map each fee to retirement Monte Carlo, saved plans, or a one-off report. Do not recommend the paid tier when the asked job is a one-off allocation the free tool already runs.
5. A cash or bank-deposit baseline is not the bond sleeve. If they ask what a plain time deposit usually returns, use `deposit-rate-not-investment-return` and do not substitute that nominal rate for the portfolio gap.

## Pitfalls

- The original author's bond sleeve changes across editions. Quote the edition you fetched, not a blog recap of an older mix.
- Price return on one sleeve and total return on the other makes the blend meaningless. Both numbers need 含息 or an explicit price-only label.
- A local "lazy" article that uses a long government ETF is a different portfolio. Say so before comparing drawdowns.
- Inception mismatch is the usual trap on new local bond ETFs. No 10-year history means no 10-year gap.
- A tool that reuses the English product name is not an official localization. A paid membership on the same brand is not the backtester.