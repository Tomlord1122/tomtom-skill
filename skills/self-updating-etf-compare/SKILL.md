---
name: self-updating-etf-compare
description: >-
  Build a small self-updating ETF and stock compare repo when the user asks to init git and implement a yearly-rebalance comparison that refreshes its own history via CI. Use when they want to pick tickers, set weights, and see the difference, and public chart data already returns adjusted prices plus dividends. Also use when one mix must become several saved mixes on one chart, when a headless browser is missing or the page port is already taken, and when adding or removing catalog symbols whose Yahoo suffix is not obvious. Also use when mix controls sit under a long picker, the first-visit default mix must change, or a hardcoded monthly amount must become a per-mix input. Also use when a short mix looks cut off on the right, the user wants custom dates, a benchmark, drawdown, rolling return, rebalance frequency, correlation, or a month heatmap, or they ask whether daily CI growth will make the page slow. Also use when a known year return is wildly negative and Yahoo's adjusted close has stamped a later split onto an earlier month. Also use when the picker stretches the page, the chart is too short, a weekday cron should become a daily refresh, an exchange walk times out, or a chart helper that returns a Map is called like an array. Also use when the gray benchmark is missing from the rolling or drawdown chart because that mode filters it out. Also use when a calculator page writes localStorage inside render but a number field does not fire input on commit, so a reload loses the last value. Also use when the x-axis has no years, year labels overlap, the benchmark amount must be its own lump sum or dollar-cost average, or form settings must survive a reload. Also use when a domestic contribution amount is mixed with foreign tickers and the user asks whether the number is already in local currency, when a long mix name breaks a table column, or when a month-return square row is unused. Also use when the weight box must become a drag slider, checked weights must not sum past 100, a chart legend click must load that mix for an in-place save, or a second action button is unstyled because its rule only names the first id. Also use when the slider must show its number and step by one, or when max drawdown is near -90% because a Yahoo month or FX print is broken. Also use when a daily CI refresh would overwrite a month that was already repaired, or a failed symbol would vanish from the stored series. Do not use for naming the gap versus a published lazy portfolio, price-return versus coupon yield, or which broker can buy a ticker.
metadata:
  cometline:
    origin: self-improvement
---

# Self-updating ETF compare

The product is a catalog, a stored month-end series, and one rebalance rule. Do not rebuild a multi-market marketing site. Ship a script CI can run, a static page that reads the committed series, and tests for the formula.

## 1. Init outside the current workspace root

1. If the workspace root is a parent of several repos, create a new directory and `git init -b main` there. Do not init inside an existing checkout.
2. Identity may live in a profile file, not the default config. `git config --global user.name` can fail while the profile is set.

```bash
git config --show-origin --get-regexp 'user\.(name|email)'
```

3. Set `user.name` and `user.email` on the new repo before any commit, then confirm both print. Commit later with `git commit -s -m "type(component): message"`.

## 2. Fetch public adjusted history, then store it

1. Confirm the chart endpoint with one known ticker before writing the catalog. Yahoo chart with `interval=1mo`, `range=max`, and `events=div|split` returns split-adjusted closes and cash dividends for Taiwan ETFs (`.TW` / `.TWO`) and US tickers. Send a descriptive `User-Agent`. A bare request can be rejected.
2. Keep a `data/catalog.json` of `{symbol, name, market, kind}`. The refresh script reads that list. Adding a ticker is an edit plus a refresh, not a code change.
3. Probe each new symbol on the chart host before writing it into the catalog. A search title that says `00865B.TW` is a candidate, not the suffix to copy from siblings. Taiwan bond ETFs already in the catalog can use `.TWO` while a new one is listed as `.TW`: `00865B.TWO` returned HTTP 404 and `00865B.TW` returned months. US names need no suffix. A short series is still a valid add. Record the start month so a later empty fetch is not mistaken for a new listing.
4. Store month-end rows in `data/history.parquet` with `symbol`, `month`, `close`, `adj_close`, `dividend`. Write `data/meta.json` with `updated_at` and per-symbol status. The page does not call Yahoo.
5. A symbol that fails the fetch must not delete the stored series. If the parquet exists, append the saved rows for every symbol whose status is not ok, then concat. If every symbol fails and there is no saved file, exit. A partial refresh that only writes the successes drops the failed ticker from the chart until the next good day.
6. Do not overwrite a month that is already stored. Section 22.

## 3. One formula, tested

Yearly rebalance: start at 1, each month apply weighted total return (`adj_close` change plus dividend over previous close), and on the first month of a new year reset notionals to target weights. Lump sum and monthly contribution are the same weights on a different cash path.

Put the formula in a module tests import. Do not assert against a broker statement. Assert a two-month hand example and that a failed symbol does not shrink the stored frame.

## 4. Static page, no build step

`web/index.html`, `web/app.js`, `web/styles.css`, and `web/history.json` are the site. `scripts/build_site_data.py` writes the JSON from the parquet. The page reads the JSON. Do not add a bundler for a catalog and a chart.

Serve with `python -m http.server` from `web/` when checking layout. If the port is taken, pick another. Do not require a headless browser to prove the formula. `node --check web/app.js` is the syntax gate.

## 5. CI refreshes, the page stays static

`.github/workflows/update-history.yml` checks out, installs, runs pytest, runs `scripts/update_history.py`, rebuilds `web/history.json`, and commits only when `data/history.parquet`, `data/meta.json`, or `web/history.json` changed. `contents: write`. A daily cron is enough. A weekday cron misses weekend month-ends and still runs on days with no new month.

The refresh must keep saved months (section 22). A workflow that replaces the parquet with today's fetch will put a known-bad Yahoo month back on the next run.

## 6. Several mixes, one chart

Saved mixes live in `localStorage`, not in the repo. One chart draws every mix. The first visit with no key gets the default mix. Do not bump the storage key unless the old payload cannot be read. A bump drops every saved mix. Say that before doing it.

## 7. Catalog suffix is a probe, not a sibling copy

See section 2 step 3. When the user adds or removes a ticker, edit `data/catalog.json`, probe the chart host, refresh, rebuild, and commit catalog plus parquet plus JSON together.

## 8. Controls must not sit under a long picker

Put mix controls (amount, DCA, window, rebalance, chart mode) above the picker or in a column that does not grow with the catalog. A control under a 20-row picker is off screen on a laptop.

## 9. Default mix is the first visit, not a rewrite of saved mixes

Change the hardcoded default only for an empty storage key. An old visitor keeps their mixes.

## 10. Monthly amount is per mix

1. A hardcoded monthly amount makes every mix the same contribution. Store `monthly` on the mix.
2. The stats ending-value cell must not call `curveOf` after a mode switch. Value mode and percent mode do not share that helper. Use the mix's own curve or the compounded rows, or the table throws and the chart looks empty.
3. `node --check web/app.js` before commit.

## 11. Align curves on calendar months

1. Do not plot each mix on its own index. A mix that starts later would look like it started in month one.
2. Build one union of months. Each mix is a `Map` from month to value. Draw with the map, not with `curve[i]`.
3. Draw a mix only for months it has. A later start is a gap on the left. The last shared month lands on the same x. Do not connect across a missing month by indexing into another mix's array.
4. Hover maps x back to a month index, then picks the nearest month in the union. A mix with no value that month shows an em dash. Guard `scales().months.length` before indexing `.at(-1)` on an array.
5. Keep each mix's own start and end in the stats table. The shared axis does not mean the shorter mix existed in the earlier months.
6. `node --check web/app.js`, then commit the page script when HTML and CSS did not change.

## 12. Add the diagnostic views on the same page

When the user asks for the usual visual-portfolio layer (custom range, a benchmark, drawdown, rolling return, rebalance frequency, correlation, month heatmap), add them to the existing page. Do not start an efficient-frontier or Monte Carlo product.

1. Range presets stay on `#window` as `data-years` of `0`, `5`, `10`, and `custom`. Custom shows `<input type="month">` for from and to. `selectedRange()` returns `[start, end]`. Presets count back from the chosen end, or from the latest stored month when end is empty. `overlap` keeps months with `month >= start && (!end || month <= end)`.
2. Rebalance is a `<select id="rebalance">` of `year`, `quarter`, `month`, `none`. `shouldReset` compares the previous month's year or calendar quarter. Monthly resets every row. None resets only on the first row. Changing the select rebuilds mixes. Persist it with the other form settings in section 15, not inside each saved mix, unless the user asks for a per-mix cadence.
3. A benchmark is a synthetic mix, not a sixth saved mix. `ensureBenchmark` strips any previous benchmark, then pushes one gray mix after user mixes are rebuilt. Color it `#9ca3af` so it does not consume `colors[mixes.length]`. Do not persist it. Do not give it a remove button. Call `ensureBenchmark` from both the first-load path and `rebuildMixes`, or a window change deletes it. Align its months to the lead mix. Its own amount and DCA flag come from section 14, not from the lead mix.
4. Chart mode is another segmented group, `data-mode` of `value`, `drawdown`, `rolling`. Value uses `curveOf`. Drawdown compounds growth and plots `growth / peak - 1`. Rolling CAGR uses a 60-month window and emits a point only once 60 months exist. It is the annualized return of that window of monthly returns, not a five-year IRR of the DCA account, and not "only the latest five years." A window that starts later has no point until 60 months exist. `shownMixes()` returns every mix, including the gray benchmark, in value, drawdown, and rolling. Filtering `!mix.benchmark` on rolling drops the 0050 line from the chart the user is looking at. The same filter on every non-value mode drops it from drawdown too. Rolling still uses `lineSeries(mix.rows, "rolling")` for the benchmark, the same monthly-return window as the saved mixes, not `curveOf`. Hover text is money plus gain in value mode and `pct` otherwise. Map hover rows with `shownMixes()`, not a different filter, or the tooltip reads the wrong curve.
5. The stats table still renders in every chart mode. Its ending-value cell must not call `curveOf` (section 10). A mode switch that throws there looks like the chart is empty.
6. Correlation and the month heatmap read the same overlap rows. They are tables, not a second chart library.

## 13. Years on the x-axis, without a pile of labels

Label January of each year, or every other year when the span is long. Overlapping year text means the step is 1 on a 20-year axis. Skip labels when the previous label's pixel x is still inside the text width.

## 14. Benchmark amount is its own input

The gray line is not the lead mix's monthly amount. Give it `#bench-amount` and `#bench-dca`. Persist those with the form settings. A lump-sum benchmark next to a DCA mix is a different question. Do not copy the lead mix's amount into the benchmark on every rebuild.

## 15. Form settings survive a reload

Persist window, custom dates, rebalance, chart mode, benchmark amount, and benchmark DCA in one `localStorage` key separate from the mixes. Read it before the first `rebuildMixes`. Do not store the benchmark mix itself.

A number input does not always fire `input` when the user commits with a spinner, blur, or Enter. Listening only to `input` writes the previous value, and a reload looks like storage is missing. On a calculator form, call the same save from both `input` and `change`. Save the display value (the percent the field shows), and convert back to a rate only when computing. Saving `field / 100` and restoring `saved * 100` drifts if one path forgets the scale. A missing key on an older blob needs a default (`horizon ?? 10`), not a blank field. `render()` that writes storage must run after the restore, or the first paint overwrites the blob with the HTML defaults.

## 16. A local contribution next to a foreign ticker is not already in dollars

A 10000 input next to a US sleeve is local currency. Percent returns from raw USD closes ignore the exchange rate, so a weaker local currency never shows up and a stronger one never reduces the result. Mixing `0050.TW` and `VOO` in one curve without FX compares two currencies as if they were one.

1. Probe the FX series before editing the refresh script. Yahoo `USDTWD=X` with the same month-end helper is the dollar-to-TWD rate. Confirm the first month, the last month, and the latest rate. The series starts later than many US tickers (about 2004-03). Do not invent earlier rates.
2. Fetch FX in `update_history.py` after the catalog refresh, not as a catalog symbol. Keep `FX_SYMBOL = "USDTWD=X"`. Take `month_ends(fetch_chart(FX_SYMBOL))[["month", "adj_close"]]`, rename `adj_close` to `usd_twd`, and `merge(..., on="month", how="left")`.
3. A missing rate and an impossible rate are both holes. USD/TWD lives roughly between 20 and 45. After the merge, set values outside that band to `pd.NA`, then fill per symbol:

```python
history.loc[~history["usd_twd"].between(20, 45), "usd_twd"] = pd.NA
history["usd_twd"] = history.groupby("symbol")["usd_twd"].transform(
    lambda col: col.ffill().bfill()
)
```

Do not leave the hole. A null rate drops that month in `build_site_data.py`, and the next real print looks like a crash. Do not keep a print of 3.67 either. Filling before the range check copies the bad rate into the neighbors.

4. Convert in `build_site_data.py`, not in the browser. For a symbol that does not end with `.TW` or `.TWO`, multiply `adj_close` by that month's `usd_twd` when the column exists. Skip rows where the product is null, so months before the FX series start drop out of that symbol instead of becoming a fake price. Taiwan symbols stay in TWD. Do not convert them again.
5. Rebuild both files, then print one US month and one Taiwan month from `web/history.json`. A converted VOO month-end is on the order of price times ~30, not the raw dollar print. `0050.TW` stays near its TWD print. If VOO is still a few hundred, the multiply did not run.
6. Run pytest, then commit the scripts, parquet, meta, and `web/history.json` together. The page formula does not change. Returns are still `price / prev - 1` on the stored series, which is now a TWD series for US names.
7. Say the limit: percentages are comparable, ending value is the entered TWD amount grown by the FX-adjusted return, and months before the FX start are absent. Do not claim the page models broker spreads, withholding tax, or the hour the user converted cash.

## 17. Cap long mix names so the table columns hold

`width: 100%` on the table lets a long saved-mix name or year header widen the column until the numbers wrap or the table overflows. A max-width on the wrong cell does nothing: year headers are `#year-head th`, and the stats name is the first `td` of `#stats`.

1. In CSS, set `max-width: 140px`, `overflow: hidden`, `text-overflow: ellipsis`, and `white-space: nowrap` on `#year-head th:not(:first-child)` and `#stats td:first-child`. Leave the year label and the numeric cells alone. Ellipsis without `nowrap` still wraps. `max-width` without `overflow: hidden` does not clip.
2. Put `title="${mix.name}"` on those header and name cells when rendering. The clipped text is still readable on hover. Escape nothing extra if names are already plain text from the saved mix. Do not add a second column for the full name.
3. `node --check web/app.js`, then commit CSS and the page script together.

## 18. Remove an unused month-return heat row completely

A row of colored squares under the annual table is a second view of the same monthly returns. When the user says it has no use, delete the feature. Do not restyle it.

1. Delete the heading and `#heat` from `index.html`, the `#heat` and `h2` rules from `styles.css`, and the render function plus its call from `app.js`. A hidden row still runs and still confuses the next edit.
2. `node --check web/app.js`, then commit the three files together.

## 19. Weight is a slider that cannot sum past 100

The number beside a ticker is a share of the mix, not money. Money stays on the monthly and benchmark amount fields. `normalize` already turns 30 and 70, or 1 and 3, into weights. The page still needs a drag control, a one-step nudge, a hard cap, and a way to change a saved mix without appending another one.

1. Copy a visual reference from the user's other site before inventing a radius or border. Search the component that actually renders the asset, not every rounded class. Match that treatment on the header image. A favicon link does not round the bitmap. `border-radius` on the `img` does.
2. Wrap the range so the row is minus, slider, number, plus. A bare range hides the value, and a drag cannot land on one unit.

```html
<span class="slider">
  <button type="button" class="step" data-step="-1" disabled>-</button>
  <input class="weight" type="range" min="0" max="100" value="0" disabled>
  <output>0</output>
  <button type="button" class="step" data-step="1" disabled>+</button>
</span>
```

3. Widen `.pick` to about `148px` for that group. The inner grid is `18px 1fr 24px 18px`. Give `.step` an 18px box, `padding: 0`, and `line-height: 18px`. Do not add a 1px border on the step buttons. The border makes the glyph sit off the slider's center line. A range ignores the old text-field border and right-align rules, so drop those rather than fighting them.
4. One `setWeight` writes the clamped value, the `<output>` text, and then `checkWeights`. Call it from the checkbox, the range `input`, and both step clicks. Writing `weight.value` alone leaves the number stale. `loadMix` must write the same output and enable `.step` when the restored value is above 0, or a loaded mix shows 0 next to a slider at 40.
5. On check, enable the slider and both step buttons. If the value is still `0`, `setWeight(50)`. On uncheck, disable the slider and the buttons. Listen to `input` on the slider, not only `change`, or the error appears only after the drag ends.
6. A step click checks the box, enables the controls, then adds `dataset.step` (`-1` or `1`) through `setWeight`. Clamp with `Math.min(100, Math.max(0, value))`. Do not let the button submit the page: `type="button"`.
7. `checkWeights` sums `selectedWeights()` and shows `#weight-error` when the total is over 100. Equal to 100 is allowed. Write the current total into the message so the user sees how far over they are. A static sentence does not. Block `#add` and `#save` when it fails. Call the same check at the start of `addMix` for non-benchmark mixes, or a caller that skips the button handler still inserts an illegal mix. Do not re-normalize a total over 100 into a quiet success. The user asked for an error, not a hidden rescale.
8. Clicking a legend row loads that mix. Give each `#legend span` a `data-index`. Ignore the click when the target is `.remove`, or a delete also loads the mix. `loadMix` skips `mix.benchmark`. For each picker row, `Math.round((mix.weights[symbol] || 0) * 100)`, check the box only when that is above 0, and write the rounded value onto the slider and the output. Restore `#dca` and `#amount` from `mix.dca` and `mix.monthly`. Show `#save`, store the index on `dataset.index`, and say which mix is being edited.
9. Save must replace, not append. `addMix` pushes, so splice the old mix out, call `addMix`, `pop` the new object, and `splice` it back at the non-benchmark place recorded before the splice. Without that, the edited mix jumps to the end and the gray benchmark slot shifts. Hide `#save` after a successful save. Do not persist the edit index.
10. A second full-width button is not styled by a rule that only names `#add`. Share the rule (`#add, #save`). `hidden` on the save button still needs `#save[hidden] { display: none; }` if a later rule sets `display` on `button`.
11. `node --check web/app.js`, then commit HTML, CSS, and the page script together. Push when the user asked to ship, and say the live URL after the push.

## 20. A near-total drawdown is a bad print, not the market

Drawdown is `growth / peak - 1` along the compounded path. On a broad index, a figure near -90% means one stored month is wrong. Do not change the formula. Find the month, then repair the series.

1. Print the worst month-over-month change from the parquet, not from the page. FX holes and price holes look the same after `build_site_data.py` multiplies them.

```bash
.venv/bin/python - << 'PY'
import pandas as pd
h = pd.read_parquet("data/history.parquet")
voo = h[h.symbol == "VOO"].sort_values("month").set_index("month")
print(voo.adj_close.pct_change().nsmallest(8).round(3))
print(voo.loc[voo.adj_close.pct_change().nsmallest(3).index, ["close", "adj_close", "usd_twd"]])
PY
```

2. Separate the two sources. A `usd_twd` of about 3.7 next to neighbors near 30 is a bad FX print (section 16). An `adj_close` that halves while `usd_twd` is fine, as VOO did from 308 to 160 in 2013-10, is a bad price. Fixing only FX leaves the price crash in the curve.
3. Do not drop the bad price month. The next month then falls the same amount against the last good month, so the worst change only moves forward one row. Do not copy `close` into `adj_close`. Unadjusted close reintroduces the split and can print a -98% month. Do not hold the last good price across every later month that is still below it. That flattens a real decline for years and then dumps the whole gap into the month that finally recovers.
4. Repair only the months whose change is worse than -35%. Interpolate each one between its neighbors, using the original next price so a run of bad months does not feed on itself:

```python
def reject_split_shift(frame: pd.DataFrame) -> pd.DataFrame:
    changes = frame["adj_close"].pct_change()
    broken = changes < -0.35
    if broken.any():
        prices = frame["adj_close"].tolist()
        for index, bad in enumerate(broken.tolist()):
            if not bad or index == 0:
                continue
            nxt = prices[index + 1] if index + 1 < len(prices) else prices[index - 1]
            prices[index] = (prices[index - 1] + nxt) / 2
        frame["adj_close"] = prices
    return frame
```

Assign the return value. A function that mutates and returns `None` leaves the caller holding `None` and the next step crashes. A threshold of -60% misses a -48% hole. A threshold that also treats a flat print as broken will freeze a real quiet month.

5. Rebuild, then print the worst month of the page JSON for VOO, VTI, BND, NVDA, and `0050.TW`. A broad equity ETF should no longer show a single month near -50% or worse. A single-name stock can still fall 30% in a real month. If the worst month only moved to the next row, the repair deleted the hole instead of bridging it. If NVDA or TSLA suddenly falls 98%, the repair wrote raw `close` over `adj_close`.
6. Run pytest. Commit the script, parquet, meta, and `web/history.json` together. Tell the user the remaining worst month is the seam of the repair, not a -90% crash, and that drawdown is the fall from the peak.
7. The next CI run will fetch the bad month again. Section 21 must already be in the refresh, or the repair lasts one day.

## 21. Keep saved months when CI refreshes

A daily refresh that writes today's fetch over the parquet puts the bad Yahoo month back. The repair in section 20 then has to be redone by hand, and a symbol that fails the fetch disappears. Keep every stored month. Append only months the file does not already have. Keep the whole saved series when that symbol fails.

1. Print the repaired month before the refresh. After the run, the same cell must still match. Do not treat a green script exit as proof.

```bash
.venv/bin/python - << 'PY'
import pandas as pd
voo = pd.read_parquet("data/history.parquet")
voo = voo[voo.symbol == "VOO"].set_index("month")
print("before", round(voo.loc["2013-10"].adj_close, 2))
PY
```

2. Inside the per-symbol success path, after `reject_split_shift` and after inserting the symbol column, prefer the saved rows. New months are the ones whose `month` is not already in that symbol's saved frame.

```python
frame.insert(0, "symbol", symbol)
if HISTORY_PATH.exists():
    saved = pd.read_parquet(HISTORY_PATH)
    saved = saved[saved["symbol"] == symbol]
    fresh = frame[~frame["month"].isin(saved["month"])]
    frame = (
        pd.concat([saved, fresh], ignore_index=True)
        .drop_duplicates(["symbol", "month"])
        .sort_values("month")
    )
frames.append(frame)
```

Put saved rows first. `drop_duplicates` keeps the first row, so a later concat cannot let the fresh fetch win the same month. Do not update an existing month from the new fetch. A revised split on Yahoo is rarer than a one-day bad print, and the user asked to keep the corrected month. A new listing has no saved rows, so the fresh frame is the whole series.

3. A failed symbol must not vanish. After the loop, if the parquet exists, append the saved rows for every symbol whose status is not ok. An empty `frames` after that append still means every symbol failed and there is no file. Exit only then.

```python
if HISTORY_PATH.exists():
    saved = pd.read_parquet(HISTORY_PATH)
    failed = {item["symbol"] for item in statuses if not item["ok"]}
    frames.append(saved[saved["symbol"].isin(failed)])
```

Do not append failed symbols before the success path has already kept their good months. Appending the whole saved file for a symbol that also succeeded duplicates every month.

4. The saved parquet already has `usd_twd`. The FX merge adds another `usd_twd`. Pandas then suffixes the columns and `history["usd_twd"]` raises `KeyError`. Drop the stored FX column before the merge, then fill as in section 16.

```python
history = history.drop(columns=["usd_twd"], errors="ignore")
fx = month_ends(fetch_chart(FX_SYMBOL))[["month", "adj_close"]].rename(
    columns={"adj_close": "usd_twd"}
)
history = history.merge(fx, on="month", how="left")
```

`errors="ignore"` covers the first run, when the column does not exist yet. Do not merge on `month` while both frames still have `usd_twd`.

5. Run the refresh, then print the same repaired month and its FX. The price must match the before value. FX should be in the 20–45 band, not missing.

```bash
.venv/bin/python scripts/update_history.py
.venv/bin/python - << 'PY'
import pandas as pd
voo = pd.read_parquet("data/history.parquet")
voo = voo[voo.symbol == "VOO"].set_index("month")
print("kept", round(voo.loc["2013-10"].adj_close, 2), "fx", round(voo.loc["2013-10"].usd_twd, 2))
PY
```

If the script dies on `KeyError: 'usd_twd'`, step 4 was skipped. If the repaired month moved back to the raw Yahoo print, step 2 put the fresh frame first. If a symbol that failed today is absent from the parquet, step 3 did not append it.

6. Rebuild site data, run pytest, and commit `scripts/update_history.py`, the workflow if it changed, `data/history.parquet`, `data/meta.json`, and `web/history.json` together. A script-only commit leaves the page on the old series until the next CI run.

7. After `git push` in the workflow, fetch `origin main` and exit 1 if `HEAD` is not `origin/main`. A push that does not land still looks green if the step only checks the local commit. Do not cancel an in-progress refresh (`cancel-in-progress: false`), or two scheduled runs can each write a partial parquet.

8. Tell the user the rule in one sentence: a month already in the file stays, only new months are appended, and a symbol that fails today keeps yesterday's rows. Quote the repaired month before and after. Do not say the vendor feed is now correct.