# Credit Comeback: project overview

## What the app is

Credit Comeback is a private, phone-first web app that helps the owner repair their own credit: read their credit reports, find negative items, answer simple tap questions, and produce dispute and goodwill letters, then track each letter to its outcome. It also tracks credit scores, card utilization and loans.

- Whole app in one file, `index.html` (~2,350 lines), plus `sw.js` (offline support).
- All data stays on the phone (`localStorage`). No accounts or server.
- Hosting: **unverified** (no URL is written in the repo; probably GitHub Pages like the owner's other apps).
- The app states: "This app helps you write your own letters. It isn't legal advice."

## Features (from the code and commit messages)

Five tabs (`TABS`): **Home, Report, Letters, Cards, Learn**.

- **Home:** score chart, average score, utilization, items found / letters mailed / items removed, next deadline, overdue alerts ("no answer after 35 days" with a ready follow-up letter), next steps, items close to ageing off.
- **My info profile** (button on Home): saved once, fills every letter. Only the last 4 of the SSN are kept.
- **Report scanner:** reads Equifax, Experian and TransUnion reports from PDF (pdf.js) or screenshots (Tesseract.js). Groups each account into one block and fills the item form (company, account number, amount, first missed payment date, dispute address, original creditor and collector). Hard inquiries filled in; soft ones skipped. Scanned reports are saved until deleted; saved reports are re-read when the parser improves (`PARSER_V`).
- **Items:** late payments, collections, medical, charge-offs, repossessions, inquiries and others. Tap questions decide the right letter and the reason; letters cannot claim anything the answers contradict. Item forms autosave.
- **Letter types** (`LETTERS`): bureau dispute (FCRA 611), direct dispute to the creditor (623), inquiry dispute (604/611), proof-of-permission request, obsolete-item (605), identity theft block (605B), method of verification, goodwill letters, follow-ups.
- **Letters tab:** copy, print, share/PDF (jsPDF), mark as mailed, "why this letter", mailing checklist, bureau addresses at the top; tracker with due dates (30 days, 45 with more info), status Draft/Mailed/Waiting/result, 35-day badge with follow-up and verification letters, CFPB complaint link.
- **Cards:** credit cards with limit/balance and overall utilization, loans, and a tip on statement balances.
- **Learn:** plain-language guidance, plus **My info (settings)** and **Backup** (save a JSON backup file, restore it, which replaces all data, or erase everything).
- **Privacy:** full SSNs, card and account numbers are masked to the last 4 before anything is saved.
- **Offline:** the app and its PDF libraries work offline after the first load.

## Requirements (from commit messages)

- Tap-only flows wherever possible; honest, editable letter text.
- Never store a full SSN or account number.
- Closing a window must never lose answers.

## Vision

**Unverified.** No roadmap or design specs are in the repo. Ask the owner.
