# CLAUDE.md – Vyavahar

Read this first in every session. Then read PLAN.md and continue from the next open item. BRIEF.md is riyaz's original brief (decisions here win). DATA-DESIGN.md is the approved Phase 2 data design; it is now folded into sections 6–8 below, and this file wins if they differ.
Last updated: 2026-12-03 11:10 IST

## 1. What the app is
Vyavahar is a simple app for a local kirana store. It tracks stock (by batch and expiry date), sales, write-offs, profit, and what the store owes each supplier.
- **Problem it solves:** owners keep stock, expiry dates and supplier dues in their heads or in notebooks, so goods expire without anyone noticing and payments are missed.
- **Pilot:** one store. More stores may be added later, and each store's data is kept apart.

## 2. Who uses it
| Person | Uses | How |
|---|---|---|
| Store owner | Everything | Android phone, home-screen web app |
| One helper (optional) | Sell, add stock | Second Android phone |
| riyaz (builder) | Setup, testing, fixes | iPad, Claude Code (claude.ai/code) |

The owner and the helper share one store password. Each person taps their own name when they start, and that name is saved on every row they enter.
The owner never chats with Claude. They only use the app.

## 3. Hard conditions (never break)
1. ₹0 cost beyond riyaz's Claude subscription. No Claude API key, no paid hosting, no paid database.
2. Money and stock numbers are always calculated by Python rules in the app, never by AI. AI only reads bills into **drafts** and writes **summaries**.
3. AI never changes stock or ledger files. The owner confirms every bill draft in the app.
4. One store's data is never shown to anyone else.
5. A sale or payment is never saved twice (double tap) or half-saved. Several files are saved in **one commit**, so either everything saves or nothing does.
6. Nothing is edited silently. Every row has an ID, a date-time and who entered it. A correction is a new reversal row.
7. No passwords, tokens or keys in the repo, ever. They go only in Streamlit Secrets.
8. The app and Claude never talk directly. They exchange files only through the repo.
9. Never change files in `prompts/` unless riyaz asks.

## 4. Architecture
| Part | Choice | Notes |
|---|---|---|
| App | Python + Streamlit | Hosted on Streamlit Community Cloud (free) |
| Storage | GitHub repo `Shankaraling-B/Vyavahar`, plain CSV files | No separate database. Currently PUBLIC (riyaz's choice, 2026-12-02); must be made PRIVATE before any real store data |
| App ↔ repo | GitHub REST API, fine-grained token (this repo only, Contents read/write) | Token kept in Streamlit Secrets |
| AI jobs | Claude cloud scheduled tasks on riyaz's plan | Read bill photos into drafts, write the weekly summary. Recipes: `prompts/read_bill.md`, `prompts/weekly_summary.md` |
| Excel copies | Built from the CSVs by a script | Never edited by hand |

## 5. Decisions (Phase 0, 2026-12-02)
| Question | Decision |
|---|---|
| Sales entry | Each customer's purchase is a cart bill: add several items, press Save once (one commit) |
| Store size (planning figure) | About 500 items, about 150 bills a day. Design must stay fast at 2,000 items and 400 bills a day |
| People and phones | Owner plus 1 helper, 2 Android phones, which may save at the same moment |
| Customer udhaar book | Not in v1 (later) |
| GST bills | Not in v1 |
| Barcode scanning | Not in v1. Search items by name (Kannada or English) |
| Expiry alert windows | Already expired · within 7 days · within 30 days |
| Dead stock | Has stock and no sale in the last 30 days |
| Weekly summary day | Monday morning (IST) |
| Language | Kannada and English shown side by side |
| Stock order for sales | First Expiry, First Out: a sale takes from the batch that expires first |
| New buying price on a bill (Phase 2) | The app asks with one tap whether to update the item's default buy price |
| Loose items (Phase 2) | Sold and stocked in kg, g, L or ml with decimals, e.g. 0.5 kg |
| Opening stock (Phase 2) | A quick opening-stock screen for day one; expiry is optional there |
| Weekly summary numbers (Phase 3) | `tools/weekly_facts.py` (uses `core.py`) makes the numbers file. Claude only writes words around those numbers and never calculates |
| Bill draft totals (Phase 3) | Claude copies the total and line amounts as printed. The app adds up the lines itself and compares |
| Where AI jobs push (Phase 3) | Straight to `main`, because the app reads `main`. Each job commits only its own draft or summary files, one commit each |

## 6. Folder layout (final, approved 2026-12-02)
```
vyavahar/                          (GitHub repo Shankaraling-B/Vyavahar)
├── CLAUDE.md  PLAN.md  CHANGELOG.md  BRIEF.md  DATA-DESIGN.md  HANDOFF.md
├── requirements.txt               (Streamlit version locked)
├── app/
│   ├── main.py                    starts the app, password, top bar
│   ├── storage.py                 talks to GitHub only
│   ├── data.py                    reads/writes CSVs, builds tables
│   ├── core.py                    ALL money and stock rules
│   ├── words.py                   English + Kannada texts
│   └── screens/ today.py sell.py stock.py suppliers.py reports.py
├── prompts/                       read_bill.md, weekly_summary.md (do not edit unless asked)
├── tools/                         make_test_store.py, build_excel.py, weekly_facts.py
├── tests/
└── stores/
    └── store-01/
        ├── store.csv              name, people, settings
        ├── items.csv
        ├── suppliers.csv
        ├── batches.csv            stock arrivals (one row per batch)
        ├── purchases.csv          supplier bills (one row per bill)
        ├── supplier-ledger.csv    purchase / payment / return money lines
        ├── writeoffs.csv
        ├── sales/2026-12.csv      one file per month
        ├── bills/2026-12-05-ramesh-traders-bill.jpg
        ├── bills/2026-12-05-ramesh-traders-status.json
        ├── bills/2026-12-05-ramesh-traders-draft.json
        └── summaries/2026-12-07-weekly.md
```
**File-name rule:** lowercase, hyphens, no spaces. Dated files start with `YYYY-MM-DD`. If one supplier has two bills on the same day, add `-2`.
**Size check:** about 450 sale lines a day is about 13,500 a month, about 1.1 MB. That is at the 1 MB comfort size, so the app reads big files the raw way (works up to 100 MB). If the store gets busier, switch to one sales file per week.

## 7. Data columns
**The idea:** everything is plain CSV that opens in Numbers or Google Sheets. Rows are only ever added, never changed or deleted. A mistake is fixed by adding a reversal row, then a correct row. Current stock and supplier balances are not stored; the app calculates them every time. The master lists (`items.csv`, `suppliers.csv`, `store.csv`) also only get new rows: the newest row for the same `item_id` / `supplier_id` / `key` wins.

**Common columns (every data row):**
| Column | Example | Meaning |
|---|---|---|
| `id` | `s-20261205-1432-7f3a` | Unique id: type letter + date + time + random. Also stops double saves |
| `created_at` | `2026-12-05T14:32:10+05:30` | When it was saved (IST) |
| `entered_by` | `owner` / `helper` | Who tapped Save |
| `reverses_id` | blank or an id | If filled, this row cancels that row |
| `note` | free text | Optional |

**Files (each also has the common columns):**
| File | Columns | Notes |
|---|---|---|
| `store.csv` | `key, value, created_at, entered_by` | Keys: `store_name`, `people`, `expiry_soon_days` (7), `expiry_later_days` (30), `dead_stock_days` (30), `due_soon_days` (7), `low_stock_days` (7) |
| `items.csv` | `item_id, name_en, name_kn, unit, buy_price, sell_price, supplier_id, has_expiry, reorder_level, active` | `unit`: pcs / kg / g / L / ml / pack. Prices are defaults; a sale saves the price actually used. `has_expiry`: yes/no. `reorder_level` optional (blank = use days of stock left). `active` = no hides it from Sell, history kept |
| `suppliers.csv` | `supplier_id, name, phone, credit_days, active` | `credit_days` fills the due date, e.g. 15 |
| `batches.csv` | `batch_id, item_id, purchase_id, qty, buy_price, expiry_date, received_date` | `purchase_id` is blank for opening stock. `expiry_date` is blank if the item has no expiry, or for opening stock where it is not typed |
| `purchases.csv` | `purchase_id, supplier_id, bill_no, bill_date, total_amount, paid_now, due_date, bill_file` | `paid_now` is paid on the spot (0 if all on credit). `due_date` = bill_date + credit_days unless changed |
| `supplier-ledger.csv` | `entry_id, supplier_id, type, amount, entry_date, purchase_id, due_date, mode` | `type`: `purchase` (+) · `payment` (−) · `return` (−) · `opening` (+ or −). `mode` (payments only): cash / UPI / bank |
| `writeoffs.csv` | `writeoff_id, batch_id, item_id, qty, reason` | `reason`: expired / damaged / other |
| `sales/YYYY-MM.csv` | `line_id, bill_id, item_id, batch_id, qty, sell_price, buy_price` | One row per item line; one bill = several rows with the same `bill_id`. The app picks `batch_id` by First Expiry, First Out; a line needing 2 batches becomes 2 rows. `buy_price` is copied from the batch so past profit never changes |

**Quantities** may have decimals (for example 0.5 kg of rice). Loose items are entered in kg, g, L or ml.

**bills/<date>-<supplier>-status.json** (the contract between the app and Claude):
```json
{ "bill_file": "2026-12-05-ramesh-traders-bill.jpg",
  "status": "uploaded",
  "uploaded_at": "...", "uploaded_by": "owner",
  "draft_at": null, "decided_at": null, "decided_by": null,
  "purchase_id": null, "problem": null }
```
- Status order: `uploaded` → `draft_ready` → `confirmed` or `rejected`. Or `unreadable` if Claude cannot read the bill.
- The app writes `uploaded`, `confirmed`, `rejected`. Claude writes only `draft_ready` / `unreadable` and the `-draft.json` file. Claude never touches the CSVs.

**bills/<date>-<supplier>-draft.json:** supplier name as read, bill no, date, and lines of (name as read, matched `item_id` or null, qty, unit, price, expiry if printed), plus the total as printed on the bill. The app adds up the lines itself and compares. The owner checks the draft on screen, fixes anything, and confirms. Only then does the app write the purchase rows. The exact draft format is in `prompts/read_bill.md` (numbers are written as text, exactly as printed; unclear fields are `null` and listed in `unclear`).

**Opening stock (day one):** a quick screen to type current stock fast. It writes batch rows with a blank `purchase_id`. Expiry is optional here.

**Buying price changes:** when a confirmed bill has a different buying price for an item, the app asks with one tap whether to update the item's default buy price (a new `items.csv` row).

### Saving rules (built into the app)
1. **One commit per action.** A sale bill, a purchase with its batches and ledger rows, or a confirmed draft is one GitHub commit: all or nothing.
2. **No double save.** The `id` is made when the screen opens, not when Save is tapped. Before saving, the app checks if that id exists and skips if so.
3. **Two phones at once.** Save only if the file has not changed since it was read. If it has, re-read, add the rows again and retry up to 3 times. Never overwrite.
4. **Selling more than the stock:** the app warns and blocks saving unless the owner taps "Stock count was wrong", which records a stock correction row (file and columns still to be decided, see section 16).
5. Uploads must be jpg, png or pdf, at most 5 MB. Photos are shrunk before saving.

## 8. Calculation rules (final, approved 2026-12-02; all live in `core.py`)
"Live" rows are rows that are not reversals and have not been reversed. A batch with no expiry date is never expired or expiring.
| Number | Rule |
|---|---|
| Batch stock left | batch qty − live sold qty from that batch − live write-off qty from that batch |
| Item stock | sum of its batches' stock left |
| Stock value | Σ batch stock left × batch buy_price |
| Revenue (period) | Σ qty × sell_price on live sale lines in the period |
| Cost of goods sold | Σ qty × buy_price on those same lines |
| Gross profit | Revenue − cost of goods sold |
| Write-off loss | Σ qty × batch buy_price on live write-offs in the period |
| Net profit | Gross profit − write-off loss |
| Expired | batch stock left > 0 and expiry_date < today |
| Expiring soon | 0 ≤ days to expiry ≤ 7 (red); 8–30 (amber) |
| Value at risk | Σ stock left × buy_price for those batches |
| Avg daily sales | qty sold in the last 30 days ÷ 30 (or ÷ days since the item was added, if fewer) |
| Days of stock left | item stock ÷ avg daily sales (blank if no sales) |
| Running low – reorder | stock ≤ reorder_level, or days of stock left ≤ 7 |
| Fast sellers | top 20 items by qty sold in the last 30 days that had a sale at least every other day |
| Slow sellers | has stock, sold in the last 30 days, but days of stock left > 60 |
| Dead stock | has stock and no sale in the last 30 days (only items older than 30 days) |
| Supplier balance | Σ purchase + opening − payment − return (live ledger rows) |
| Due amount per bill | Oldest first: payments and returns knock off the oldest unpaid purchases first |
| Due soon | an unpaid bill with due_date within 7 days |
| Overdue | an unpaid bill with due_date before today |

**Worked example (becomes a test):** Batch A: 10 Parle-G at ₹8, expiring 10 Dec. Batch B: 20 at ₹8.50, expiring 20 Jan. On 5 Dec, sell 12 at ₹10. The app takes 10 from A and 2 from B. Revenue = ₹120. COGS = 10×8 + 2×8.50 = ₹97. Gross profit = ₹23. Stock left = 18, all from batch B.

## 9. Screens (draft, mockup in Phase 4)
Today · Sell · Stock · Suppliers · Reports. Stock also holds the day-one opening-stock entry.
Rules: big buttons, few words, one hand. Keep a free band at the bottom (Streamlit's own buttons sit there). Every screen opens at the top. Money is shown as ₹ with Indian grouping (₹1,25,000). Include a Refresh button and a quiet automatic check every few minutes.

## 10. How to change the app
To be filled in Phase 5 (which file to edit for words, rules, screens).

## 11. Testing
Phase 6 plan: a pretend store from `tools/make_test_store.py`, pytest for every rule, Playwright screenshots at phone width, journey tests, and a real-phone checklist for riyaz. Tests never touch the real data.

## 12. Scheduled tasks
| Name | Time (IST) | Does | Notify | ID |
|---|---|---|---|---|
| read-bills | nightly, odd minute (TBD) | Bill photos → draft JSON (`prompts/read_bill.md`) | – | – |
| read-bills-catch-up | later the same night | Re-runs if the first one missed | – | – |
| weekly-summary | Monday morning (TBD) | Runs `tools/weekly_facts.py`, then writes the summary .md (`prompts/weekly_summary.md`) | – | – |
| check-jobs | after the catch-up run | Tells riyaz "All done" or what failed | yes | – |

## 13. Secrets (Streamlit Secrets only)
- `GITHUB_TOKEN`: fine-grained, this repo only, Contents read/write, with an expiry date
- `GITHUB_REPO`
- `STORE_PASSWORD_<store-id>`
- (more if needed)

## 14. Known limits (checked 2026-12-02)
- **Streamlit Community Cloud:** about 2.7 GB memory. Sleeps after 12 h without visits, and waking up takes some time.
- **GitHub API:** 5,000 requests per hour, at most 80 saves per minute and 500 per hour. Each file is best kept ≤ 1 MB, which is why sales are split by month.
- **Saving:** each save takes about 1–2 s, so the app saves once per cart.
- **Claude scheduled tasks:**
  - Runs at most once an hour and uses subscription usage.
  - A run that hits the usage limit does NOT retry by itself.
  - By default it pushes to a `claude/…` branch, so the prompt must name the branch (our prompts name `main`).
  - Times exactly on the hour can start late, so use odd minutes.

## 15. Risks
- **Repo is public for now.** Make it private (GitHub → Settings → Danger Zone → Change visibility) BEFORE any real store data, bill photo or summary is committed. Never commit secrets, real names or phone numbers while public.
- The GitHub token expires: note the expiry date here and renew before it.
- The free app sleeps: the first open of the day can be slow.
- The repo grows from bill photos: shrink photos before saving and watch the size.
- Plan usage limits can skip a nightly run, so there is a catch-up run plus a check.
- AI may misread a bill, so the owner confirms every draft.
- Only riyaz can fix things.
- The GitHub account is Shankaraling-B, not riyaz's own (RiyazNadaf): that account's owner must stay available for tokens and Streamlit.
- The store owner must agree to their data being kept in riyaz's GitHub.
- The weekly summary job depends on `tools/weekly_facts.py`. Until it is built, the job stops and reports a failure rather than guessing numbers.

## 16. Open questions
- When to switch the repo to private (must be before real data)
- Store id: `store-01` for now (real store name to add later)
- First working version: target early January 2027
- Owner's OK to keep store data in riyaz's GitHub: riyaz asks before any real data goes in
- Exact times for the scheduled tasks
- Stock correction row ("Stock count was wrong"): which file and columns. Not yet defined in the data design. Decide in Phase 4/5
- Kannada wording in `prompts/weekly_summary.md`: riyaz to read it and say if anything sounds wrong

## 17. Working rules
- riyaz works from an iPad and is not a Python or GitHub user. Explain one step at a time and wait when a step needs them.
- Ask at most 5 questions at a time, each with a default.
- Show a plan before any big change and wait for an OK.
- Build on a branch. Merge to main only after riyaz approves. Keep a rollback branch.
- At the end of every session, give updated PLAN.md, CHANGELOG.md (and CLAUDE.md if decisions changed).
