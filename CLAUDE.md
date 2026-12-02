# CLAUDE.md – Vyavahar

Read this first in every session. Then read PLAN.md and continue from the next open item. BRIEF.md is riyaz's original brief (decisions here win). DATA-DESIGN.md is the Phase 2 draft.
Last updated: 2026-12-02 23:10 IST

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
| AI jobs | Claude cloud scheduled tasks on riyaz's plan | Read bill photos into drafts, write the weekly summary |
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

## 6. Folder layout (draft, to be finalised in Phase 2)
```
app/                     Streamlit code (storage.py, data.py, core.py, screens, words.py)
prompts/                 read_bill.md, weekly_summary.md  (do not edit unless asked)
tools/                   make_test_store.py, build_excel.py
tests/
stores/<store-id>/
  items.csv
  batches.csv
  purchases.csv
  writeoffs.csv
  suppliers.csv
  supplier_ledger.csv
  sales/<YYYY-MM>.csv
  bills/<date>-<supplier>-bill.jpg|pdf
  bills/<date>-<supplier>-draft.json
  bills/<date>-<supplier>-status.json
  summaries/<date>-weekly.md
```
**File-name rule:** lowercase, hyphens, no spaces. Dated files start with the date (YYYY-MM-DD).

## 7. Data columns
To be designed in Phase 2. Every row has at least: `id`, `created_at` (IST), `entered_by`, and `reverses_id` for corrections.

## 8. Calculation rules (draft, to be finalised in Phase 2)
- Revenue = sum of (quantity × selling price) on sales rows, minus reversals.
- Cost of goods sold = sum of (quantity × buying price of the batch it came from).
- Gross profit = revenue − cost of goods sold.
- Loss from write-offs = sum of (quantity × batch buying price) for write-offs.
- Net = gross profit − write-off loss.
- Days of stock left = current quantity ÷ average daily sales over the last 30 days.
- Fast and slow sellers: to be defined in Phase 2.
- Supplier balance = purchases on credit − payments − returns.
- Due soon means due within 7 days. Overdue means past the due date with balance > 0.

## 9. Screens (draft, mockup in Phase 4)
Today · Sell · Stock · Suppliers · Reports.
Rules: big buttons, few words, one hand. Keep a free band at the bottom (Streamlit's own buttons sit there). Every screen opens at the top. Money is shown as ₹ with Indian grouping (₹1,25,000). Include a Refresh button and a quiet automatic check every few minutes.

## 10. How to change the app
To be filled in Phase 5 (which file to edit for words, rules, screens).

## 11. Testing
Phase 6 plan: a pretend store from `tools/make_test_store.py`, pytest for every rule, Playwright screenshots at phone width, journey tests, and a real-phone checklist for riyaz. Tests never touch the real data.

## 12. Scheduled tasks
| Name | Time (IST) | Does | Notify | ID |
|---|---|---|---|---|
| read-bills | nightly, odd minute (TBD) | Bill photos → draft JSON | – | – |
| read-bills-catch-up | later the same night | Re-runs if the first one missed | – | – |
| weekly-summary | Monday morning (TBD) | Writes the summary .md | – | – |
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
  - By default it pushes to a `claude/…` branch, so the prompt must name the branch.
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

## 16. Open questions
- When to switch the repo to private (must be before real data)
- Store id: `store-01` for now (real store name to add later)
- First working version: target early January 2027
- Owner's OK to keep store data in riyaz's GitHub: riyaz asks before any real data goes in
- Exact times for the scheduled tasks

## 17. Working rules
- riyaz works from an iPad and is not a Python or GitHub user. Explain one step at a time and wait when a step needs them.
- Ask at most 5 questions at a time, each with a default.
- Show a plan before any big change and wait for an OK.
- Build on a branch. Merge to main only after riyaz approves. Keep a rollback branch.
- At the end of every session, give updated PLAN.md, CHANGELOG.md (and CLAUDE.md if decisions changed).
