# CHANGELOG.md – Vyavahar
Newest first.

## 2026-12-03 11:10 IST
**Asked:** Defaults OK for the 3 Phase 3 decisions; save the prompts.
**Changed:**
- Saved prompts/read_bill.md and prompts/weekly_summary.md to the repo.
- Decided: (1) the weekly summary numbers come from tools/weekly_facts.py (uses core.py), Claude only writes words; (2) bill drafts copy the printed total and the app adds up the lines; (3) both Claude jobs push straight to main.
- PLAN.md: Phase 3 done; added tools/weekly_facts.py to Phase 5.
- CLAUDE.md: decisions table updated (next commit).

## 2026-12-02 23:45 IST
**Asked:** Continue Vyavahar. Data-design answers: defaults OK (1 yes, 2 yes, 3 yes). Fold the design into CLAUDE.md 6–8, mark Phase 2 done, start Phase 3 drafts.
**Changed:**
- CLAUDE.md sections 6–8 now hold the final folder layout, data columns, saving rules and formulas. The 3 answers are added to the decisions table. Added one open question: where the "stock count was wrong" correction row is saved.
- PLAN.md: Phase 2 done; Phase 3 in progress.
- Drafted prompts/read_bill.md and prompts/weekly_summary.md for riyaz to review.

## 2026-12-02 23:15 IST
**Asked:** I'll continue from another Claude account in a new project; give me next steps and prompts.
**Changed:** Added HANDOFF.md (setup steps, project instructions, first prompt) and BRIEF.md (original brief, word for word). Updated PLAN.md.

## 2026-12-02 23:10 IST
**Asked:** Connected GitHub (account Shankaraling-B); keep the repo public for now.
**Changed:** Used the existing empty repo Shankaraling-B/Vyavahar and uploaded CLAUDE.md, PLAN.md, CHANGELOG.md and DATA-DESIGN.md. Added a risk: repo must be made private before any real store data.

## 2026-12-02 16:50 IST
**Asked:** Go further.
**Changed:** Drafted Phase 2 data design (DATA-DESIGN.md): folder tree, CSV columns, bill status contract, formulas with a worked example, save-safety rules.

## 2026-12-02 16:40 IST
**Asked:** Brain files look fine; what do you need from me next?
**Changed:** Accepted defaults for open questions (store-01, early January target, owner's OK before real data). Listed the setup steps riyaz needs to do.

## 2026-12-02 16:35 IST
**Asked:** Start Phase 0 from the full brief, then go ahead with the suggested defaults.
**Changed:**
- Checked the current limits for Streamlit Community Cloud, the GitHub API and Claude scheduled tasks. One store's daily volume fits.
- Decided (all defaults):
  - cart-style sales saved once per bill
  - about 500 items and 150 bills a day
  - owner plus helper on 2 phones
  - no udhaar, GST or barcode in v1
  - expiry alerts at 7/30 days
  - dead stock after 30 days
  - weekly summary on Monday
  - Kannada and English
- Created the first CLAUDE.md, PLAN.md and CHANGELOG.md.
