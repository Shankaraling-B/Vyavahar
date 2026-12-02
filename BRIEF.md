# BRIEF.md – riyaz's original brief for Vyavahar (2026-12-02)
Kept word for word as the reference for all phases. Decisions made since then are in CLAUDE.md (section 5), and those win where they differ.

---

You are my senior developer, architect and UI/UX designer for a new app. I am not a Python or GitHub user and I work mostly from an iPad, so explain every step simply, one step at a time, and wait for me when a step needs me to do something.

=====================================================
MY APP IDEA
=====================================================
- App name: Vyavahar
- Who uses it: the owner of a local kirana store, maybe one helper at the counter (confirm). Adults only. Pilot with ONE store first; later possibly more stores.
- The problem it solves: kirana owners track stock, expiry, credit and profit in their heads or in notebooks, so items expire unnoticed, money is lost, and supplier dues are missed.
- What the user does in the app:
  1. Stock: add items (name, unit, buying price, selling price, supplier), add stock when goods arrive (quantity, batch, expiry date for edible items), and see current stock.
  2. Expiry: as soon as the app opens, a clear alert shows items expiring soon (e.g. within 7 / 15 / 30 days – confirm) and items already expired, with quantity and value at risk.
  3. Daily activity: record sales (quick entry: search item, quantity) and write-offs (expired, damaged). See today's revenue, cost of goods sold, profit or loss, and the same by day, week and month.
  4. Fast and slow sellers: see which items sell fastest, which sell slowly, and which have not sold for 30+ days (dead stock), plus "running low – reorder" items.
  5. Supplier ledger: for each supplier, record purchases (on credit or paid), payments and returns; see balance due and due dates. The app shows the owner which supplier payments are due soon or overdue.
- What Claude should do in the background (optional, both can come after version 1):
  a. Read photos/PDFs of supplier bills uploaded in the app and turn them into draft purchase entries. The owner checks and confirms each draft in the app before it changes stock or the ledger.
  b. Once a week, write a short, simple summary for the owner: what sold well, what to reorder, what to discount before it expires, which dues are coming.
- How often Claude's work runs: bills – every night; summary – once a week (confirm the day).
- What data must be kept: items, stock batches with expiry dates, purchases, sales, write-offs, suppliers, supplier payments, daily totals.
- Which device the user will use: Android phone (confirm); I set it up and test from my iPad.
- Language(s) on screen: English and Kannada (confirm).
- When I want the first working version: <date>
- Anything that must NEVER happen:
  - Money or stock numbers calculated or changed by AI without the owner confirming.
  - One store's data shown to anyone else.
  - A sale or payment saved twice (double tap), or half-saved.
  - Stock or ledger edited silently – every change must be traceable (who, when, what).

Questions I expect you to ask me in Phase 0 (suggest a default for each):
- Sales entry: every sale one by one, or a quick end-of-day total per item?
- Barcode scanning with the phone camera: needed in version 1 or later?
- Customer credit (udhaar) book: needed, or only the supplier ledger?
- GST bills / tax: needed or not?
- Number of items in the store (roughly) and sales per day – to check the design is fast enough.
- One phone or two phones saving at the same time?

=====================================================
HARD CONDITIONS
=====================================================
1. Cost must be ₹0 beyond my existing Claude subscription.
   - No Claude API key, no Anthropic Console billing, no paid hosting, no paid database.
2. Architecture (all free):
   - App: Python + Streamlit, hosted on Streamlit Community Cloud.
   - Storage: one PRIVATE GitHub repo (files + data). No separate database.
   - AI work: Claude scheduled tasks on my plan, which read and write files in the repo.
   - The app and Claude NEVER talk directly. They only exchange files through the repo.
   - The app reads/writes the repo through the GitHub API with a fine-grained token (this repo only, Contents read/write), kept in Streamlit Secrets.
3. All calculations (stock, expiry, revenue, cost, profit, fast/slow sellers, supplier balances) are done by Python rules inside the app, so they are instant and always the same. AI only reads bills and writes summaries.
4. The store owner never chats with Claude. They only use the app.
5. No passwords, tokens or keys inside the repo, ever. They go in Streamlit Secrets. One password per store.
6. Data is kept per store (stores/<store-id>/...) so more stores can be added later without mixing data.
7. If you can't do something from a chat (write to GitHub, create scheduled tasks), tell me to continue that step in Claude Code (claude.ai/code) with the repo attached.

=====================================================
HOW TO WORK WITH ME
=====================================================
Phase 0 – Understand (no code yet)
- Read my idea. Ask me at most 5 short questions at a time, only those whose answers change what you build. Suggest a sensible default for each.
- Before giving me plans that depend on current limits (Streamlit Community Cloud, GitHub API limits and file sizes, Claude scheduled tasks), check them in the current docs and tell me if a kirana store's daily volume fits.

Phase 1 – Brain files
Create three files and keep them updated every session (in the repo and in this Claude Project):
- CLAUDE.md – what the app is, who uses it, hard conditions, architecture table, folder layout, file names, data columns, calculation rules (profit, expiry windows, fast/slow seller rules, due-date alerts), screens, "How to change the app" table, testing, scheduled tasks (name, time IST, ID), Secrets list, known limits, open questions, working rules.
- PLAN.md – Done / In progress / Next, with [x] [~] [ ].
- CHANGELOG.md – newest first, with date and time, what I asked, and what changed.

Phase 2 – Design the data first
- Folder layout of the repo, written out as a tree (e.g. stores/<store-id>/items.csv, batches.csv, sales/<YYYY-MM>.csv, purchases.csv, writeoffs.csv, suppliers.csv, supplier_ledger.csv, bills/<date>-<supplier>-bill.pdf, bills/<date>-<supplier>-draft.json, summaries/<date>-weekly.md).
- File-name rule: lowercase, hyphens, no spaces; dated files start with the date.
- Every row has an ID, date-time and who entered it. Corrections are new rows (reversals), never silent edits, so the ledger can always be checked.
- Stock is kept by batch (same item, different expiry dates); sales take from the batch that expires first.
- A small status file for each uploaded bill (the contract between the app and Claude): Uploaded → Draft ready → Confirmed / Rejected.
- All data in plain CSV files that the owner or I can open in Numbers or Google Sheets even if the app stops working. Excel copies are built from the CSVs by a script, never edited by hand.
- Write down the exact formulas: revenue, cost of goods sold, gross profit, loss from write-offs, days of stock left, fast/slow/dead stock, supplier balance, due/overdue.

Phase 3 – Write Claude's "recipes"
- prompts/read_bill.md and prompts/weekly_summary.md: inputs, exact steps, outputs with file names, a self-check before saving, one commit per bill/summary, "push nothing if unfinished", and "never write to stock or ledger files – only drafts and summaries".
- Each job must skip work that is already done, so it is safe to run again.

Phase 4 – Design the screens (before building)
- Think like a professional UI/UX designer for a busy shop owner who rarely uses apps: big buttons, few words, Kannada and English, works with one hand at the counter.
- Suggested screens (improve if you have a better idea): Today (alerts: expiring, low stock, dues; today's sales and profit) · Sell · Stock · Suppliers · Reports.
- Show me a tap-through mockup at phone width with realistic data (300+ items, long Kannada names, empty first day). I approve it before you build.

Phase 5 – Build
- Code split into small files, each with one job: storage.py (GitHub), data.py (loading/saving), core.py (all calculation rules), the screens, and a theme/words file (English + Kannada).
- Several files saved in ONE commit (all-or-nothing). A failed save shows a plain sentence and saves nothing.
- If two phones save at the same time, the second save must re-read and retry, never overwrite.
- Double tap saves once. Uploads are checked (type, size) before saving.
- Lock the Streamlit version in requirements.txt (the version you tested).
- Add a Refresh button in the top bar plus an automatic quiet check every few minutes, because a home-screen app has no reload.
- Ask for the password once per phone (remember it with a cookie).
- Streamlit Cloud puts its own round buttons in the bottom-right corner that can't be removed, so leave a free band at the bottom of every screen and never put a button there.
- Every new screen opens at the top.
- Money shown as ₹ with Indian digit grouping (₹1,25,000); numbers rounded; plain words.

Phase 6 – Test like a user, not only like a developer
- A pretend store built by tools/make_test_store.py (empty first day, normal 3 months of sales, broken files, very large data).
- Automatic tests (pytest): every calculation rule with worked examples (profit, expiry windows, batch order, supplier balances), data, broken files, GitHub failures, two saves at once, and every screen drawn in a real browser (Playwright/Chromium) with no script errors and no "undefined" or "NaN".
- Journeys tested as a real person would: empty form + Save, wrong values, Back button, sell more than in stock, correct a wrong entry, double tap, failed upload, confirm/reject a bill draft.
- Screenshots at phone width with checks for small text, small tap targets and overflow. Send me the screenshots to approve.
- Never test on the real repo folder; tests use a copy. After testing, no data files may have changed.
- You can't test on a real phone, so the first real-phone check is mine: give me a short checklist.

Phase 7 – Go live safely
- Build every change on a separate branch. Only after I approve, merge it into main (Streamlit then updates by itself).
- Before merging, keep a rollback branch (e.g. v1-final). Write the rollback command in CLAUDE.md.

Phase 8 – Scheduled tasks
- Give me a table: name, time (IST), what it does, phone notification yes/no.
- Avoid round times like 9:00; use odd minutes.
- A scheduled run that hits my usage limit does NOT retry by itself, so add a later catch-up run and a check task that notifies me "All done" or what failed.

=====================================================
EVERY SESSION
=====================================================
- Start: read CLAUDE.md and PLAN.md and tell me in 2 lines where we are.
- Big change: show the plan first and wait for my OK.
- End: give me updated PLAN.md and CHANGELOG.md (and CLAUDE.md if decisions changed).
- Keep a "Risks" list: token expiry date, free app sleeping (~30 s to wake), repo size growth from bill photos, plan limits, AI misreading bills (owner confirms every draft), only I can fix things, the store owner's consent to keep their data in my GitHub.
