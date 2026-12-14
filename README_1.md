# 🧾 Organize Receipts — AI Receipt Scanner for FSA/HSA Tracking

An AI workflow that reads receipt photos from Google Drive, logs FSA and prescription amounts to a yearly Excel tracker, then renames and files each photo into the right year folder — automatically.

> Built as a product manager to turn a shoebox of receipt photos into an audit-ready FSA claims record.

---

## 🧩 Problem

- FSA/HRA claims need proof, but receipt photos pile up with meaningless names like `IMG_4821.jpg`.
- Finding the FSA-eligible and Rx amounts on each receipt is slow and error-prone.
- Receipts from different years get mixed together, making claims and year-end reviews painful.

## 💡 Solution

A reusable AI skill with **four actions**:

1. **Analyze** — reads each new photo in `Receipts-Inbox` and extracts store, date/time, payment card (last 4), FSA items, Rx items and approved FSA/HRA amount. Cross-checks totals and asks instead of guessing when something doesn't reconcile.
2. **Log** — adds a row to `receipts_all_years.xlsx` (one tab per year) and skips receipts already logged.
3. **Rename** — gives each photo a consistent name: `YYYY-MM-DD_Store-StoreNumber_CardLast4.jpg`
4. **File** — moves the photo into its `Receipts-<year>` folder.

## 📊 Excel Tracker Columns

| Store | Date/Time | Payment | Total FSA Items ($) | Total Rx Items ($) | Approved FSA/HRA Amount ($) | Photo File |
|---|---|---|---|---|---|---|

## 🏗️ How It Works

```
Google Drive: Receipts-Inbox/
        │  new photos
        ▼
AI reads & extracts details ──► validation (totals reconcile?)
        │                              │ no → ask the user
        ▼ yes
Update receipts_all_years.xlsx (tab per year) ──► upload to Drive
        │
        ▼
Rename photo  ──►  Move to Receipts-Inbox/Receipts-<year>/
        │
        ▼
Summary report: logged, renamed, moved, skipped
```

## 📁 Drive Structure

```
My Drive/
├── receipts_all_years.xlsx
└── Receipts-Inbox/
    ├── (new receipt photos)
    ├── Receipts-2022/
    ├── Receipts-2023/
    ├── Receipts-2025/
    └── Receipts-2026/
```

## ✅ Business Rules

- **No guessing:** unreadable dates or amounts are held for review.
- **No duplicates:** the original file name is stored in the log and checked before processing.
- **Dental/medical:** only the patient-paid amount (after insurance) is logged as FSA-eligible.
- **Safe file handling:** only photos that were logged successfully get renamed and moved.

## 🛠️ Built With

- **Claude** (AI assistant) with a custom skill (`SKILL.md`)
- **Google Drive connector** for reading, renaming and moving files
- **Excel (.xlsx)** with consistent formatting, frozen headers and filters

## 📈 Outcomes

- Turns [X] minutes of manual entry per receipt into a one-command run.
- One clean, filterable record of all FSA/Rx spending across years.
- Every receipt photo is findable by date and store.

## 🗺️ Roadmap

- [ ] Monthly scheduled run to process new receipts automatically
- [ ] Year-to-date FSA spend vs. annual limit summary
- [ ] Support for HSA and other reimbursement categories
- [ ] Export a claim-ready PDF packet per year

## 👤 About

Built by Dheeman Chatterji, Product Manager with ~20 years in immigration tech and financial services.
[LinkedIn]linkedin.com/in/dheeman-chatterji
