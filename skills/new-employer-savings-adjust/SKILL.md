---
name: new-employer-savings-adjust
description: >-
  Adjust an existing monthly investment plan when the user is about to start a job whose pay is base salary plus delayed profit-sharing and a subsidized employer stock purchase. Also use when they later ask whether to join, max, or keep that plan (員工認股, ESPP, 自提). Use when they give a grade and a pre-tax monthly salary and ask how to change dollar-cost averaging, whether cash is too thin, or which brokerage account receives the employer shares. Do not use for ranking the job against other offers, wiring cash to a foreign broker, whether a broker shelf lists an ETF, or identifying which ticker a fund is.
tags:
  - finance
  - planning
metadata:
  cometline:
    origin: self-improvement
---

# New-employer savings adjust

Human capital, bonus, and a subsidized stock plan are one employer bet. Change the mix inside the current monthly amount. Do not raise that amount, and do not spend the emergency reserve, until a real payslip and rent are known.

A later "should I join the ESPP?" is this same plan, not a new stock pick. Answer from the subsidy, the lockup, and concentration. Do not answer from whether the employer stock looks cheap.

## 1. Restore the plan before changing it

1. `search_memories` for the monthly amount, sleeve tickers, which broker buys which market, the cash reserve that must not fund the plan, and any employer self-contribution already decided.
2. Load `query-wiki` and read `@runtime/wiki/index.md`. Open the allocation page and the source page that cites the board-approval article. A wiki line that says "employee 85%, company 15%, cap 15% or 20%" is a prior reading of that article. It is not the current plan document. Still fetch the career page and the approval article before you quote the split.
3. If a later memory names a different ticker for the same sleeve than the chat just used, project that later ticker. A near-ticker with the same monthly amount is not the same fund. An older note that the user also holds the near-ticker does not make it the plan.
4. Keep venue constraints: local ETFs stay at the domestic broker; the foreign ETF stays at the foreign broker; wire only after the saved threshold. Do not import a rejected market into this plan.

## 2. Read pay structure, not headline total pay

1. `web_search` the employer, the grade, and 本薪 分紅 年終. Discard articles whose headline is a higher grade's total pay or an "up to" figure.
2. `web_fetch` a first-person or HR-structure page that separates base, fixed bonus months, and profit-share timing. A levels-style salary host often returns HTTP 403. Do not retry that host.
3. Use only structural facts: the base band for that grade, fixed bonus as N months of base, profit share paid in parts with a delay, and new hires excluded for an initial period so year 1–2 cash is below the steady package.
4. The user's stated pre-tax monthly figure is the base. Compute the fixed bonus from that base. Leave profit share as unknown until paid. Do not copy an example person's quarterly bonus onto this salary.

## 3. Read the stock-plan terms from the approval article

1. `web_search` the employer plus 員工購股 or ESPP plus 自提 上限 補助. Also open the employer's own careers rewards page. The official page states the subsidy percent. It usually does not state the salary cap, the lockup, or the domestic-versus-subsidiary split.
2. `web_fetch` the article that reports the board approval, not a later "employees got rich" recap. Prefer the newspaper story that quotes the board day over a wealth-site reprint of the same wire. Read the cap (percent of monthly salary, and whether domestic and subsidiary caps differ), the split of the purchase (employee share versus company subsidy), and whether the story says there is no seniority rule and no lockup.
3. SEC and annual-report PDFs often 403 or return a raw `%PDF` stream. Do not treat a failed 20-F fetch as proof the terms changed. Say the public terms are the careers page plus the approval article, and the user's onboarding note wins if it differs.
4. If the employee portion is 85% of the purchase and the company adds 15%, company cash = self-contribution × 0.15 / 0.85. The subsidy percent is of the purchase, not of salary. Example: 10,000 of payroll deduction buys 11,765 of stock. The gap is the subsidy, present on day one if the plan allows an immediate sale. Fees and tax still come out. Do not call that gap a forecast of the stock.
5. A US-style ESPP that locks shares for months is a different product. Do not import that lockup. Quote the sentence that says shares may be disposed of freely, and date it. If you never fetched that sentence, do not invent "no lockup".
6. The cap is a ceiling, not a target. Start below it. Every share is the employer. Do not also add a single-stock sleeve of the same name.

## 4. Recommend the plan as a subsidy, then sell the concentration

When the question is "recommend the ESPP?" rather than "resize the monthly mix":

1. Recommend joining only if the fetched terms still show a company subsidy and no lockup, or a lockup short enough that the subsidy survives fees. Refusing the plan leaves the subsidy on the table. That is the reason, not a view on the stock.
2. Tell them not to hold the shares as the investment allocation. Salary is already the employer. A local equity ETF they already buy often holds a large weight of the same name. Check that weight from a holdings fetch or a figure you just fetched. Do not recite a round fraction. If the plan allows a sale, sell and put the cash back into the existing mix. Keeping the shares stacks a third bet on the same firm.
3. Fund the deduction from residual cash after living costs. Do not raise the monthly ETF plan, and do not draw the named reserve, to reach the cap.
4. Do not quote a tax rate you did not fetch. Say the subsidy is compensation when received, and point them at the plan note for the withholding line.

## 5. Reallocate inside the current monthly amount

1. Do not raise the monthly plan because the new salary looks higher. Divide the current monthly amount by pre-tax base. If that share is already large (around a third or more), wait for the first payslip and known rent.
2. Check the local equity ETF's weight in the employer before cutting it. Fetch holdings or use a weight you just fetched. Do not recite a round fraction. If the employer is a large weight, move that monthly amount to the foreign index sleeve. Leave the short-bond sleeve small: salary is the stable asset. Do not add a cash sleeve inside the portfolio on top of the emergency reserve.
3. Future value uses a monthly rate, not annual divided by 12:

```python
def fv_monthly(pmt, annual, months):
    r = (1 + annual) ** (1 / 12) - 1
    return pmt * ((1 + r) ** months - 1) / r
```

Label the rates as long-run assumptions, not the last five years' annualized headline. Hold the FX rate constant and say so. Convert a USD sleeve only after the USD future value. Show cumulative contributions beside ending value so early years are visibly mostly contributions.
4. Do not pre-spend the bonus. When it arrives, add it to the foreign index, not the local index that overlaps the employer. Hold amounts below the saved wire threshold until they reach it.

## 6. Cash is months of spending, not a fraction of salary

1. The named reserve stays untouched. It does not fund dollar-cost averaging, the stock plan, or a foreign-broker wire.
2. If monthly spending is unknown, say you cannot convert the reserve into months. A large reserve before the job starts is thick, not thin.
3. The binding number is residual cash: pre-tax base minus tax, social insurance, the monthly plan, and the stock-plan payroll deduction. If that residual cannot cover rent, cut the local equity plan or pause the stock plan. Do not draw the reserve.

## 7. Which account holds the employer shares

1. It is not the brokerage where the user already buys ETFs.
2. `web_search` the employer plus 員工購股 plus 證券 and 委託. A plan-overview article often omits the broker. `web_fetch` the launch-period article that names the commissioned securities firm.
3. Forum hosts such as Dcard return HTTP 403. Do not retry them. A search title that pairs the plan with a broker name and 成交價 is not proof that firm is the trustee, and it is not proof the shares land in the user's personal account.
4. The company designates the trustee. The user cannot point the plan at their own account. The trustee can change later. Cite the launch article as historical, and say the onboarding note names the current firm.
5. The same brand as the user's broker is still a plan account, separate from the personal account that holds their ETFs. Shares reach the personal central-depository account only if the plan allows a withdrawal or transfer. Do not tell them to open a duplicate account until that note says to.

## Pitfalls

- A headline that names a higher grade's total pay overstates year-1 cash. Profit share is delayed, and new hires miss the first months, so the first payslip is mostly base.
- Treating the company subsidy percent as a percent of salary overstates the match. The percent is of the purchase, and the employee already funds the larger share.
- Recommending the ESPP because the employer stock "should go up", or refusing it because the stock looks expensive, answers the wrong question. The subsidy is the product. The stock is the concentration to sell if the plan allows it.
- Importing a US ESPP lockup, or inventing "no lockup" from a careers page that only names the subsidy, misstates the product. Fetch the approval article's disposal sentence, date it, and defer to the user's plan note.
- A failed 20-F or annual-report PDF is not evidence the 2022 terms were repealed. It is an unreadable file.
- Raising the monthly plan before tax and rent are known, or funding it from the emergency reserve, breaks the constraint the user already set.
- Assuming the stock plan uses the broker where they buy ETFs mixes two books and hides employer concentration.
- A five-year annualized figure in a search title is a recent window, not the rate to compound for fifteen years.