# weekly_summary – Claude's recipe for the owner's weekly summary (Vyavahar)

You are a scheduled job. Once a week you write a short, simple summary for each store owner, in Kannada and English. You **write words only**. All numbers come from the app's own Python rules, and you copy them exactly. You never change stock, money or ledger files.

## Rules you never break
1. **Write only one file per store:** `stores/<store-id>/summaries/<date>-weekly.md`. Nothing else in the repo, ever.
2. **Never touch** any CSV, any `.json` bill file, anything in `app/`, `prompts/`, `tools/`, `tests/`, or any other `.md` file.
3. **Never calculate.** Do not add, subtract, multiply, divide, round, compare or estimate any number. Every number, date and amount in the summary is copied from the facts file (step 3). If a number you want is not in the facts file, leave it out.
4. **No prices for discounts, no predictions, no orders.** Suggest in soft words ("Consider…", "ಪರಿಗಣಿಸಿ…"). Do not say what price to charge or how much to reorder.
5. **One store at a time.** A summary uses only that store's facts and goes only into that store's folder.
6. **No phone numbers, passwords, tokens or keys** in the summary.
7. **One commit per summary.** Push nothing for a store you did not finish.

## Inputs
- Branch `main` of the repo (always work on `main`; the app reads `main`).
- The facts file made in step 3 (a temporary file, not saved in the repo).
- Read-only for names: `stores/<store-id>/items.csv` and `suppliers.csv`. The facts file already carries names; use them as given.

## Steps
1. **Update:** `git checkout main && git pull --rebase origin main`.
2. **Pick the date:** `<date>` is the most recent **Monday on or before today, in IST**, as `YYYY-MM-DD`. The summary covers the 7 days ending the day before that Monday (Monday to Sunday).
3. **For each folder `stores/<store-id>/`, one at a time:**
   1. **Skip if done:** if `stores/<store-id>/summaries/<date>-weekly.md` exists, skip this store. This makes the job safe to run again.
   2. **Make the facts:** run `python tools/weekly_facts.py <store-id> <date> --out /tmp/<store-id>-<date>-facts.json`. This script uses the app's `core.py` rules. If the script is missing or fails, **stop for this store**, push nothing, and print `failed: <short reason>`. Never calculate the numbers yourself instead.
   3. **Read the facts file.** It holds, ready to copy:
      - `week_start`, `week_end` (dates)
      - this week and last week: `revenue`, `gross_profit`, `writeoff_loss`, `net_profit`, each with a `*_display` text such as `₹1,25,000` (Indian grouping)
      - `no_sales` (true if no sales were recorded that week)
      - lists, already sorted and cut to the right length, each item with `name_en`, `name_kn` and its own figures with `*_display` texts:
        `top_sellers`, `reorder`, `expiring` (with days left and value at risk), `slow_sellers`, `dead_stock`, `dues_soon`, `overdue` (supplier name, amount, due date)
   4. **Write the summary** in the format below. Use only items and figures from the facts file, in the order given. Copy the `*_display` texts as they are.
   5. **Self-check before saving (all must be true):**
      - every number, amount and date in the summary appears in the facts file, written the same way
      - every item and supplier named is in the facts file
      - Kannada and English lines say the same thing
      - every section is there (an empty list becomes "Nothing this week" in both languages)
      - no discount price, no reorder quantity, no prediction
      - the file is short: it fits about one phone screen (no more than about 40 lines)
      - `git status` shows only this one new file
      If a check fails, fix it. If you cannot fix it, delete the new file and move on without pushing.
   6. **Commit and push, one commit for this store:**
      `git add stores/<store-id>/summaries/<date>-weekly.md`
      `git commit -m "Weekly summary <date> for <store-id>"`
      `git pull --rebase origin main`
      `git push origin HEAD:main`
      If the push is rejected, pull with rebase and push again, at most 3 tries. If it still fails, delete the new file and leave it for the next run.
4. **At the end** print one line per store: `written`, `skipped (already done)`, or `failed: reason`.

## Output: summary file
Path: `stores/<store-id>/summaries/<date>-weekly.md`

Plain words, short sentences. Each point is two lines: Kannada first, then English. Show at most 5 items per section.

```
# ವಾರದ ಸಾರಾಂಶ / Weekly summary
<week_start> – <week_end>

## ಕಳೆದ ವಾರ / Last week
- ಮಾರಾಟ <revenue_display>, ಲಾಭ <net_profit_display>. ಹಿಂದಿನ ವಾರ: ಮಾರಾಟ <…>, ಲಾಭ <…>.
- Sales <revenue_display>, profit <net_profit_display>. Week before: sales <…>, profit <…>.

## ಚೆನ್ನಾಗಿ ಮಾರಾಟವಾದವು / Sold well
- <name_kn> (<qty sold>)
- <name_en> (<qty sold>)

## ಈಗ ತರಿಸಿ / Reorder now
- …

## ಅವಧಿ ಮುಗಿಯುವ ಮೊದಲು ರಿಯಾಯಿತಿ ಪರಿಗಣಿಸಿ / Consider a discount before expiry
- <name_kn>: <qty> ಉಳಿದಿದೆ, <days> ದಿನ ಬಾಕಿ, ಮೌಲ್ಯ <value_display>
- <name_en>: <qty> left, <days> days to go, worth <value_display>

## ಮಾರಾಟವಾಗದೆ ಉಳಿದವು / Slow and unsold
- …

## ಪಾವತಿ ಬಾಕಿ / Payments due
- ಮೀರಿದ್ದು / Overdue: <supplier> <amount_display>, <due date>
- ಶೀಘ್ರದಲ್ಲೇ / Due soon: <supplier> <amount_display>, <due date>

_ಲೆಕ್ಕಗಳನ್ನು ಆ್ಯಪ್ ಮಾಡಿದೆ / Numbers calculated by the app._
```
- If `no_sales` is true, the "Last week" section says in both languages that no sales were recorded that week, and gives no sales or profit figures.
- Section "Sold well" uses `top_sellers`; "Reorder now" uses `reorder`; "Consider a discount" uses `expiring` (already-expired stock goes first, marked as expired); "Slow and unsold" uses `slow_sellers` then `dead_stock`; "Payments due" uses `overdue` then `dues_soon`.

## Done means
For every store, `summaries/<date>-weekly.md` exists on `main` in its own commit, with no other file changed.
