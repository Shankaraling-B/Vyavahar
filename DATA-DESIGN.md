# Vyavahar – Data design (Phase 2 draft for riyaz's OK)
Drafted 2026-12-02 IST. Once you approve it, this moves into CLAUDE.md sections 6–8.

## 1. Simple idea
- Everything is plain CSV files that open in Numbers or Google Sheets.
- **Rows are only ever added, never changed or deleted.** A mistake is fixed by adding a "reversal" row that cancels the wrong one, and then a correct row. That is how every change stays traceable.
- Current stock and supplier balances are not stored. The app **calculates** them from the rows each time, so the numbers can never drift.
- The only exception is the "master" lists (items, suppliers). A change there, such as a new price, is also a new row with the same `item_id` and a later time. The newest row wins.

## 2. Folder tree
```
vyavahar/                          (private GitHub repo)
├── CLAUDE.md  PLAN.md  CHANGELOG.md
├── requirements.txt
├── app/
│   ├── main.py                    starts the app, password, top bar
│   ├── storage.py                 talks to GitHub only
│   ├── data.py                    reads/writes CSVs, builds tables
│   ├── core.py                    ALL money & stock rules
│   ├── words.py                   English + Kannada texts
│   └── screens/ today.py sell.py stock.py suppliers.py reports.py
├── prompts/
│   ├── read_bill.md
│   └── weekly_summary.md
├── tools/  make_test_store.py  build_excel.py
├── tests/
└── stores/
    └── store-01/
        ├── store.csv                  name, people, settings
        ├── items.csv
        ├── suppliers.csv
        ├── batches.csv                 stock arrivals (one row per batch)
        ├── purchases.csv               supplier bills (header rows)
        ├── supplier-ledger.csv         purchases / payments / returns money lines
        ├── writeoffs.csv
        ├── sales/2026-12.csv           one file per month
        ├── sales/2027-01.csv
        ├── bills/2026-12-05-ramesh-traders-bill.jpg
        ├── bills/2026-12-05-ramesh-traders-status.json
        ├── bills/2026-12-05-ramesh-traders-draft.json
        └── summaries/2026-12-07-weekly.md
```
**File-name rule:** lowercase, hyphens, no spaces. Dated files start with `YYYY-MM-DD`. If one supplier has two bills on the same day, add `-2`.

**Size check:**
- 150 bills a day × ~3 lines ≈ 450 sale lines a day, about 13,500 a month.
- At ~80 bytes per line, that is ≈ 1.1 MB per month. This is right at the 1 MB comfort size, so the app reads big files the "raw" way, which works up to 100 MB. That's fine.
- If the shop is busier, we switch to one sales file per week. That is a small change.

## 3. Common columns (on every data row)
| Column | Example | Meaning |
|---|---|---|
| `id` | `s-20261205-1432-7f3a` | Unique id: type letter + date + time + random. Also used to stop double saves |
| `created_at` | `2026-12-05T14:32:10+05:30` | When it was saved (IST) |
| `entered_by` | `owner` / `helper` | Who tapped Save |
| `reverses_id` | (blank) or an id | If filled, this row cancels that row |
| `note` | free text | Optional |

## 4. Files and their columns

**store.csv** (settings, newest row wins per key)
`key, value, created_at, entered_by`
Example keys:
- `store_name`
- `people` (owner|helper)
- `expiry_soon_days` (7)
- `expiry_later_days` (30)
- `dead_stock_days` (30)
- `due_soon_days` (7)
- `low_stock_days` (7)

**items.csv**
`item_id, name_en, name_kn, unit, buy_price, sell_price, supplier_id, has_expiry, reorder_level, active` + common columns
- `unit`: pcs / kg / g / L / ml / pack
- `buy_price` and `sell_price` are the current defaults. A sale saves the price actually used.
- `has_expiry`: yes/no (soap = no, milk = yes)
- `reorder_level`: optional fixed number. If blank, the app uses "days of stock left".
- `active`: no = hidden from Sell, history kept.

**suppliers.csv**
`supplier_id, name, phone, credit_days, active` + common columns
- `credit_days`: usual days to pay, such as 15. Used to fill the due date.

**batches.csv** (goods arriving)
`batch_id, item_id, purchase_id, qty, buy_price, expiry_date, received_date` + common columns
- `purchase_id` links to the supplier bill and may be blank for opening stock.
- `expiry_date` is blank if the item has no expiry.

**purchases.csv** (one row per supplier bill)
`purchase_id, supplier_id, bill_no, bill_date, total_amount, paid_now, due_date, bill_file` + common columns
- `paid_now`: the amount paid on the spot (0 if fully on credit).
- `due_date` = bill_date + supplier credit_days unless changed.
- `bill_file`: the photo name in bills/ if there is one.

**supplier-ledger.csv** (every money movement with a supplier)
`entry_id, supplier_id, type, amount, entry_date, purchase_id, due_date, mode` + common columns
- `type`: `purchase` (+, we owe more) · `payment` (−) · `return` (−) · `opening` (+ or −)
- `mode`: cash / UPI / bank (payments only)
- Saving a purchase writes 1 purchase row, its batch rows and its ledger rows **in one commit**.

**writeoffs.csv**
`writeoff_id, batch_id, item_id, qty, reason` + common columns
- `reason`: expired / damaged / other

**sales/YYYY-MM.csv** (one row per item line; one bill = several rows sharing `bill_id`)
`line_id, bill_id, item_id, batch_id, qty, sell_price, buy_price` + common columns
- The app picks `batch_id` by First Expiry, First Out.
- If one line needs 2 batches, it is split into 2 rows.
- `buy_price` is copied from the batch, so profit never changes later.

**bills/<date>-<supplier>-status.json** (the contract between the app and Claude)
```json
{ "bill_file": "2026-12-05-ramesh-traders-bill.jpg",
  "status": "uploaded",            // uploaded → draft_ready → confirmed | rejected
                                   // (or "unreadable" if Claude can't read it)
  "uploaded_at": "...", "uploaded_by": "owner",
  "draft_at": null, "decided_at": null, "decided_by": null,
  "purchase_id": null, "problem": null }
```
- The app writes `uploaded`, `confirmed` and `rejected`.
- Claude writes **only** `draft_ready`/`unreadable` and the `-draft.json` file. It never touches CSVs.

**bills/<date>-<supplier>-draft.json**
Supplier name as read, bill no, date, and lines of (name as read, matched `item_id` or null, qty, unit, price, expiry if printed). It also has the total as printed and the total of the lines. The owner checks it on screen, fixes anything, and confirms. Only then does the app write the purchase rows.

## 5. Formulas (all in core.py)
"Live" rows means rows that are not reversals and have not been reversed.

| Number | Rule |
|---|---|
| Batch stock left | batch qty − live sold qty from that batch − live write-off qty from that batch |
| Item stock | sum of its batches' stock left |
| Stock value | Σ batch stock left × batch buy_price |
| Revenue (period) | Σ qty × sell_price on live sale lines in the period |
| Cost of goods sold | Σ qty × buy_price on those same lines |
| Gross profit | Revenue − COGS |
| Write-off loss | Σ qty × batch buy_price on live write-offs in the period |
| Net profit | Gross profit − write-off loss |
| Expired | batch stock left > 0 and expiry_date < today |
| Expiring soon | 0 ≤ days to expiry ≤ 7 (red); 8–30 (amber) |
| Value at risk | Σ stock left × buy_price for those batches |
| Avg daily sales | qty sold in the last 30 days ÷ 30 (or ÷ days since the item was added, if fewer) |
| Days of stock left | item stock ÷ avg daily sales (blank if no sales) |
| Running low – reorder | stock ≤ reorder_level, or days of stock left ≤ 7 |
| Fast sellers | top 20 items by qty sold in the last 30 days, that have at least 1 sale every other day |
| Slow sellers | have stock, have sold in the last 30 days, but days of stock left > 60 |
| Dead stock | has stock and no sale in the last 30 days (only items older than 30 days) |
| Supplier balance | Σ purchase + opening − payment − return (live ledger rows) |
| Due amount per bill | Bills are paid oldest first: payments and returns knock off the oldest unpaid purchases first |
| Due soon | an unpaid bill with due_date within 7 days |
| Overdue | an unpaid bill with due_date before today |

**Worked example (will become a test):**
- Batch A: 10 Parle-G at ₹8, expiring 10 Dec. Batch B: 20 at ₹8.50, expiring 20 Jan.
- On 5 Dec, sell 12 at ₹10. The app takes 10 from A and 2 from B.
- Revenue = ₹120.
- COGS = 10×8 + 2×8.50 = ₹97.
- Gross profit = ₹23.
- Stock left = 18, all from batch B.

## 6. Safety rules built into saving
1. **One commit per action.** A sale bill, a purchase with its batches and ledger rows, or a confirmed draft is saved in one GitHub commit, so it is all-or-nothing.
2. **No double save.** The `id` is made when the screen opens, not when Save is tapped. Before saving, the app checks whether that id already exists, and if it does, it skips the save.
3. **Two phones at once.** The save says "only if the file hasn't changed since I read it". If it has changed, the app re-reads the file, adds its rows again and retries up to 3 times. It never overwrites.
4. **Sell more than in stock:** the app warns, and saving is blocked unless the owner taps "Stock count was wrong", which records a stock correction row.
5. Uploads must be jpg/png/pdf, ≤ 5 MB, and photos are shrunk before saving.

## 7. Questions for you (defaults in bold)
1. Prices change often. When the buying price on a new bill is different, should the app also update the item's default price? **Yes, it asks with one tap.**
2. Loose items sold by weight (rice, dal): do we enter them in kg with decimals, e.g. 0.5 kg? **Yes.**
3. On the first day, do you want a quick "opening stock" screen to type current stock fast, without expiry dates? **Yes, expiry is optional for opening stock.**
