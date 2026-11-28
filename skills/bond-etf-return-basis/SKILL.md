---
name: bond-etf-return-basis
description: >-
  Compare listed bond or equity ETFs without treating price return, total return, and coupon yield as the same number. Use when the user asks how a bond ETF performed, whether the distribution is a locked coupon like a government bond held to maturity, or whether a short-duration bond sleeve hedges an equity index. Do not use for which broker account can buy the ticker, for a fund page that is only site chrome, or for wiring cash to a foreign broker.
tags:
  - finance
  - research
metadata:
  cometline:
    origin: self-improvement
---

# Bond ETF return basis

A listed bond ETF is a rolling basket, not one bond held to maturity. Answer the mechanism first, then quote only numbers whose basis you can name.

## 1. Separate the product from a held-to-maturity bond

1. State that the coupon on one Treasury is locked until that bond matures, and the face amount is repaid then. A bond ETF keeps replacing bonds that leave the target maturity band, so the holder never reaches a redemption date for the basket.
2. Distributions change with coupons, prices, and the fund's payout rule. They are not extra return: the NAV drops on the ex-date by about the distribution. Do not call the trailing distribution yield a fixed rate.
3. Price moves with yields. Longer duration falls more when yields rise. Selling before a component matures is a market sale, not "held to par."
4. A locally quoted fund of foreign bonds still has the foreign-currency move in the local-currency NAV. Local quotation is not a currency hedge.

## 2. Quote total return, and name the as-of date

1. `web_search` the ticker plus the issuer name and 績效 or performance. Prefer the issuer performance URL over a roundup.
2. `web_fetch` the issuer performance page. On Taiwan issuers, the performance path often embeds the ticker (`Performance.aspx?stkId=` or the issuer's product performance route). The basic-info URL can be in maintenance while the performance URL still prints the table.
3. Read the row labels and the footnote. Cumulative return over 1 / 3 / 5 years is not an annualized rate. Annualized figures must say 年化. A page that says 依淨值計算 and never says 含息 is price return; do not use it as the fund's result when the fund distributes.
4. If the issuer table is missing, fetch a data site that states the basis in the footnote (含息, total return, original currency). Keep that site's as-of date. Do not mix it with another site's date in one comparison sentence.
5. Discard aggregator headlines that print one annualized percent in the title. Open the issuer or the footnoteed table instead.

Tool calls that work: `web_search` `"<ticker> <issuer> 績效"`, then `web_fetch` the issuer performance URL with `max_chars` high enough to pass the nav and reach the 基金報酬率 table. A second ticker on the same issuer is the same path with `stkId` changed, not a new search family.

## 3. Do not treat low overlap as a hedge

1. Zero shared holdings only means the baskets differ. It does not mean the bond ETF rises when the equity ETF falls.
2. For "does this damp equity drawdowns," compare volatility and max drawdown on the same window, and say whether the series is price-only. A short Treasury sleeve mostly reduces how far the mix falls; it rarely offsets the equity loss. Intermediate and long Treasuries can rise in a growth scare and can also fall hard when yields rise.
3. Scale the claim: equity weight times equity drop, plus bond weight times bond drop. Do not say the bond sleeve "covers" the equity drop unless that window shows a gain large enough to do so.
4. If the user maps the mix onto a published three-fund portfolio, name the missing sleeve (broad market vs large-cap, ex-home vs one country, aggregate bond vs a 1–3 year Treasury). Do not treat the three tickers as equivalent because each slot has one fund.

## 4. Size the cash path before a monthly split

1. `search_memories` for the user's existing venue split, wire threshold, and cash that must not fund the plan. Keep a later correction over an older mix-up.
2. Do not recommend a monthly international wire for a slice smaller than the user's known wire fee. Accumulate locally to the threshold they already use, then buy the foreign sleeve in one ticket.
3. A share price larger than the monthly foreign slice means fractional shares or a delayed lump buy. Say which. Do not invent a whole-share DCA the cash cannot fill.
4. Label any split as a structure that fits the pipes, not a recommended allocation. Employee stock plans and a named cash reserve stay outside the monthly amount.

## Pitfalls

- Reading a portal "年化報酬率" next to an issuer cumulative table as the same series. One is annualized price return; the other is cumulative and may include distributions. Mixing them makes a distributing fund look like it lost the coupon.
- Stopping at the issuer basic-info URL when it says the site is under maintenance. The performance route on the same host can still have the dated return table.
- Using a comparison page whose title names the right pair but whose holdings count for the bond ETF is 0. That page can still have a usable price-volatility panel; it cannot prove holdings, fees, or a total-return identity with the issuer table.
- Calling a 1–3 year Treasury ETF the bond leg of a total-bond portfolio. Duration is the hedge. Short Treasuries are a cash-like sleeve, not an offset to an equity crash.