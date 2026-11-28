---
name: book-sleeve-ticker-match
description: >-
  Match a misspelled book or author recommendation to a named ETF by sleeve, not by ticker. Use when the user asks whether a fund is the bond, stock, or cash product from a personal-finance book, and the title is misspelled or translated. Do not use for return-basis math, broker shelf eligibility, or wiring cash.
tags:
  - finance
  - research
metadata:
  cometline:
    origin: self-improvement
---

# Book sleeve to ticker

A book recommends a sleeve (short government bond index, total stock market). A ticker is a local implementation. Say which constraints match and which do not. Do not say the book named the ticker.

## 1. Resolve the title before the product

1. `web_search` the user's spelling plus one distinctive word (bond, teacher, millionaire). A one-letter misspelling of a well-known title is the book, not a different work. Confirm author and edition from the publisher or the author's own site.
2. Do not download or quote the book. Search the author's later posts and interviews for the rule they still stand by: maturity band, issuer type (government vs aggregate), currency of the holder's spending, and whether they wanted an index or a named fund.
3. If the author's own post says they wrote "short-term bond index" in the first edition and repeated it later, that is the sleeve. A roundup that names a different ETF is not the book.

## 2. Fetch the issuer rules, not a holdings reprint

1. `web_search` `"<ticker> <issuer> 指數介紹"` or the English equivalent, plus currency-hedge terms. Prefer the issuer index-intro and profile URLs over a data site that reprints holdings.
2. `web_fetch` the index-intro page. Read the eligibility rules in the body: issuer, coupon type, remaining maturity, minimum outstanding, weighting, and rebalance date. A page that says 每月調整 and 剩餘年期 1–3 年 is a rolling band, not a bond held to maturity.
3. `web_fetch` the profile page for quote currency, fees, risk grade, distribution frequency, and the broker list for regular investment. Those fields are often in the profile body even when the holdings table never renders.
4. Hedge status is a labeled field, not an inference from the quote currency. If sibling products on the same issuer are labeled 匯率避險 and this one is not, say it is unhedged. Do not claim a hedge because the ETF is quoted in the local currency.

Tool calls that work: `web_search` `"<ticker> 指數介紹 匯率避險 site:<issuer>"`, then `web_fetch` `IndexIntro.aspx?stkId=<ticker>` and `Profile.aspx?stkId=<ticker>`. Raise `max_chars` enough to pass the nav and reach 指數編製規則. A 403 on an exchange product page is not the rules; the issuer index page is.

## 3. Answer as a partial match

1. State the sleeve in one sentence, then the ticker's rules in the next. Match only constraints you fetched: maturity band, government-only, rolling rebalance, quote currency, hedge.
2. Name the miss explicitly. A short government index quoted in a foreign currency fails the author's "price it in the currency you spend" constraint even when duration matches. Say the local market may have no clean local-currency substitute; do not invent one.
3. Do not say the book recommended this ticker, this issuer, or this distribution schedule. "Same sleeve, different implementation" is the claim.
4. If the profile lists regular-investment brokers and the user's broker is absent, say the plan screen must be checked. Absence from the issuer's broker list is not proof the broker cannot trade the ETF on the ordinary ticket.

## Pitfalls

- Treating a translated or misspelled title as unknown and answering from the ticker alone. Resolve the book first, or the sleeve comparison has no source.
- Quoting a book PDF or reconstructing a chapter to prove the rule. The author's own later statement of the rule is enough; the book text is not.
- Calling quote currency a hedge. Local NAV of an unhedged foreign-bond ETF still moves with the foreign currency.
- Using a sibling product's hedge label for this ticker. Only the label on this product, or its absence next to labeled siblings, counts.