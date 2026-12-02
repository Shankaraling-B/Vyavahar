# HANDOFF.md – Moving Vyavahar to your other Claude account
Written 2026-12-02 23:15 IST. Follow the steps in order on your iPad.

## Where we are
- **Done:**
  - Phase 0 (questions answered with defaults)
  - Phase 1 (brain files)
  - The GitHub repo **Shankaraling-B/Vyavahar** (public for now) holds all the files.
- **Waiting on you:** your OK on the Phase 2 data design (DATA-DESIGN.md) and 3 small questions. Each has a default:
  1. New buying price on a bill → offer to update the item's price with one tap? **Default: yes**
  2. Loose items (rice, dal) sold in kg with decimals (0.5 kg)? **Default: yes**
  3. A quick "opening stock" screen for day one, with expiry optional? **Default: yes**
- **Next after that:** Phase 3, Claude's two recipes (prompts/read_bill.md, prompts/weekly_summary.md).

## Step 1 – Get the files onto your iPad
1. In Safari, open https://github.com/Shankaraling-B/Vyavahar
2. Tap each of these files, then tap the **download** (↓) button to save it to the Files app:
   - CLAUDE.md
   - PLAN.md
   - CHANGELOG.md
   - DATA-DESIGN.md
   - BRIEF.md
   - HANDOFF.md

   You can also save them from this chat, where they are attached.

## Step 2 – Connect GitHub in the new account
1. In Safari, sign in to claude.ai with your **new** Claude account.
2. In the same Safari, make sure GitHub is signed in as **Shankaraling-B**.
3. Open https://claude.ai/connect-github and approve.
4. If GitHub asks which repositories Claude may use, choose **Vyavahar** (or All repositories).

## Step 3 – Create the new Claude Project
1. On claude.ai, tap **Projects**, then **+ New project** (or "Create project").
2. Name: **Vyavahar**
3. Description: *Stock, expiry, sales and supplier-ledger app for local kirana stores*
4. Open the project, then tap **Instructions** (or "Set project instructions") and paste the text from the box in **Step 4** below.
5. Tap **Files** (or "Add content"), then **Upload**, and pick the 6 files from Step 1.
6. If the project lets you attach a GitHub repository, add **Shankaraling-B/Vyavahar**.

## Step 4 – Project instructions (copy everything in the box)
```
This project builds and improves Vyavahar, a stock, expiry, sales and supplier-ledger app for local kirana stores (pilot: one store).
GitHub repo: Shankaraling-B/Vyavahar (public for now; must be made private before any real store data).

At the start of every new chat:
1. Read CLAUDE.md (what the app is, rules, decisions). BRIEF.md is my original full brief; CLAUDE.md decisions win where they differ.
2. Read PLAN.md and continue from the next open item unless I ask otherwise. Tell me in 2 lines where we are.

Rules:
- I'm not a Python or GitHub user. Explain each step simply, one at a time, for an iPad. Wait for me when a step needs me.
- Ask at most 5 questions at a time, each with a suggested default.
- Never change the files in prompts/ unless I ask.
- Keep everything free: no Claude API key, no paid hosting, no paid database.
- Money and stock numbers are always calculated by app rules (Python), never by AI.
- Never put passwords, tokens or keys in the repo. They go in Streamlit Secrets only.
- Plan and agree the design with me before any big change. Build on a branch; merge to main only after I approve.
- If something can't be done from a chat (writing to GitHub, scheduled tasks), tell me to continue in Claude Code (claude.ai/code) with the repo attached.
- At the end of every session, give me updated PLAN.md and CHANGELOG.md (and CLAUDE.md if decisions changed) so I can replace them in this project, and commit them to the repo.
```

## Step 5 – First message in the new project (copy everything in the box)
Use Claude Code (claude.ai/code) with the **Shankaraling-B/Vyavahar** repo selected, so Claude can save files to GitHub. A normal chat inside the project also works for planning.
```
Continue Vyavahar. Read CLAUDE.md, PLAN.md, DATA-DESIGN.md and BRIEF.md, then tell me in 2 lines where we are.

My answers to the 3 data-design questions: defaults OK (1 yes, 2 yes, 3 yes).
[change any answer here if you want]

Then:
1. Fold the approved data design into CLAUDE.md sections 6–8 and mark Phase 2 done in PLAN.md.
2. Start Phase 3: draft prompts/read_bill.md and prompts/weekly_summary.md as described in BRIEF.md, show them to me, and wait for my OK before saving them to the repo.
```

## Step 6 – Things to remember
- The repo is **public**. Before any real store data goes in, make it private: GitHub → Vyavahar → Settings → Danger Zone → Change visibility → Private.
- The GitHub account is **Shankaraling-B**. Streamlit and the access key later must use that same account.
- Ask the store owner's OK before putting real data in.
