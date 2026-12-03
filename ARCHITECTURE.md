# Credit Comeback: architecture

## Stack

- One static `index.html`: HTML, `<style>`, `<script>`; vanilla JavaScript with template-literal views (`VIEWS` object: `home`, `items`, `letters`, `cards`, `more`) and `data-a` actions. No framework, no build step.
- **Storage:** `localStorage['creditComeback.v1']` (`KEY`). Default shape `DEF`: `{profile:{}, accounts:[], items:[], disputes:[], scores:[], reports:[], drafts:{}, checks:{}, goal:720, printCover:true}`. Asks the browser for persistent storage.
- **Libraries (CDN, cached by the service worker):** jsPDF 2.5.1 and pdf.js 3.11.174 (cdnjs), Tesseract.js (jsDelivr).
- **Offline:** `sw.js`, cache `credit-comeback-v3`. Page is network-first with offline fallback; PDF libraries pre-cached at install; CDN/tessdata requests cache-first.
- **Icons** are embedded as data URIs in `index.html` (there is no `manifest.webmanifest`).

## Folder structure

```
index.html   the whole app
sw.js        offline support
```

## Main code areas

- Constants: `BUREAUS` (addresses), `LETTERS`, `LETTER_TITLE`, `TYPES`, `RESULTS`, `FOLLOWUP_KINDS`, tap-question options (`WRONG_OPTS`, `PROOF_OPTS`, `GW_OPTS`, …), `ISSUERS`.
- Privacy masking (around line 274): long digit runs reduced to last 4; `profile.ssn` deleted, `ssn4` kept.
- Report parser: `PATTERNS`, `LABEL_DEFS`, `LABEL_RX`, regexes for headers, addresses, phones; `PARSER_V = 2` triggers re-parsing saved reports.
- Money/credit logic: `utilization()`, `scoresSorted()`, `overdueList()`, `nextSteps()`, `agesOff()`.

## Technical decisions to preserve

- Data stays on the phone; no backend.
- Never store full SSNs, card or account numbers.
- Letters are generated only from the user's answers and cannot contradict them.
- Single file, no build step; network-first page so updates arrive when online.
- Bump `PARSER_V` when the parser changes so saved reports are re-read; bump `CACHE` in `sw.js` when cached assets change.

## Backup

Learn tab → **Backup** (`backupSheet()`): **Save backup file** downloads the whole state `S` as JSON; **Restore** reads a JSON file and, after confirmation, replaces all data (`importData`). **Erase** resets to `DEF`. Restoring replaces; it does not merge.
