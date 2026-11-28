---
name: financial-group-product-channel
description: >-
  Say which account can buy each product when the user asks if one securities firm or financial-group brand can buy a mixed list. Use when they name a broker and ask whether local bond or stock ETFs, dollar-cost averaging, bank deposits, non-ETF funds, and foreign-listed ETFs are all on that ticket. Also use when the issuer's regular-investment broker list omits the user's broker. Do not use for wiring cash to a foreign broker, reconciling SaaS prices, or a fetch that is only site chrome.
tags:
  - finance
  - broker
metadata:
  cometline:
    origin: self-improvement
---

# Financial-group product channel

A group brand is not one account. Answer by venue, then by whether that broker's own shelf includes the ticker.

## 1. Split the brand before answering

1. Treat the securities company, the group's bank, and the group's asset manager as different firms with different domains.
2. Search the securities firm's own site for the order ticket, dollar-cost-averaging page, sub-brokerage, and fund shelf. Do not answer from the asset manager's product page.
3. A 403, login wall, or nav-only page on a sibling site is not a no. It only means that site did not answer the securities question.

## 2. Classify each named product

Re-read the previous answer if it mixed deposits, local ETFs, mutual funds, and foreign listings. Classify each line:

- Local listed or OTC ETF, including bond ETFs whose code marks them as bond ETFs: ordinary securities order at a member broker. OTC does not mean a second account or a subscription at the issuer. Sell on the same ticket.
- Dollar-cost averaging: same securities account only if that broker's plan lists the ticker. Fetch the exchange or OTC investor rule and the broker's own plan page. The rule usually lets the broker choose eligible stocks and ETFs and excludes leveraged and inverse products. If neither page names the code, tell the user to search it in the plan screen. Do not assert inclusion.
- Bank time deposits and savings: the bank that holds the settlement account, not the securities order screen, even when the bank and broker share a brand.
- Non-ETF mutual fund: a fund-shelf mention on the broker's tool page is not a listing of every fund house. If the menu is gated or empty, say check the fund menu or the fund house.
- Foreign-listed ETF of the same underlying: sub-brokerage or a separate market permission. A local ETF that already holds those bonds is not that order ticket.

## 3. Evidence order

1. Broker trading-tool page and dollar-cost-averaging FAQ on the securities domain. These establish the account, the minimum, and how to apply.
2. Exchange or OTC investor page for what brokers may offer and what they must choose themselves.
3. Issuer profile page for a regular-investment broker list (定期定額券商). That list is who the issuer says offers a plan, not who can trade the ETF. If the user's broker is missing, say the plan may be unavailable there and they should search the plan screen or buy odd lots. Do not say the broker cannot hold the ETF.
4. Blogs and roundups only to find those official URLs. Do not use them to claim a ticker is on the shelf.

Tool calls that work: `web_search` for the securities domain plus the product type (order ticket, dollar-cost averaging, sub-brokerage, fund shelf), then `web_fetch` the broker page and the exchange or OTC rule page. For a named local ETF, `web_fetch` the issuer profile (`Profile.aspx?stkId=` or the issuer's product page) and read 定期定額券商 in the body. Skip association PDFs that return a `%PDF` binary stream; they do not answer the channel question.

## Pitfalls

- Saying yes because the group issues some of the ETFs. The issuer and the broker are different companies, so issuance does not put the deposit, the fund, and the foreign listing on one ticket.
- Treating a plan page that says "ETF" as proof every bond ETF is eligible. The exchange rule that the broker selects the list is why a missing code stays "search in the app."
- Treating an issuer broker list that omits the user's broker as proof the ETF cannot be bought there. The list is the plan shelf. The ordinary order ticket at a member broker is a different channel.
- Treating OTC as a different broker or a fund redemption. At a member broker, an OTC ETF uses the same securities account and settlement account as a listed stock.
- Reading a sibling company's blocked page as a negative. HTTP 403 on the asset manager does not mean the securities firm cannot trade the local ETF.