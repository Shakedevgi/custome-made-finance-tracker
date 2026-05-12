# Personal Finance Tracker

A dark, local-first monthly finance dashboard built as a single HTML file.

## File

- `finance-tracker.html` - Complete app (HTML + CSS + JS in one file)

## How To Run

1. Open `finance-tracker.html` in Chrome, Firefox, or Edge.
2. No install, no build, no server required.

## Data Storage

- All app data is saved in browser `localStorage` under:
  - `financeTracker`
- Changes are auto-saved with a short debounce.

## Main Features

- Month tabs with add/delete month actions
- Top overview stat bar:
  - Net Salary
  - Total Charges
  - Savings
  - Net Worth
- Trend line chart across months (Charges vs Net Worth)
- Income & balances editor
- Credit card charges:
  - Manual add/edit/delete
  - Excel import (`.xlsx`) via picker or drag-and-drop
  - Sorting, category filtering, totals
- Category breakdown:
  - Donut chart
  - Category totals and percentages
- Investment portfolio + bank accounts + net worth summary
- Export JSON backup
- Import JSON restore (with overwrite confirmation)
- Toasts and custom confirmation modals

## Excel Import Notes

The importer auto-detects the header row and maps columns.

Important behavior:
- For charge amount, the importer **prioritizes `סכום חיוב`**.
- It does **not** use `סכום עסקה` as the charge amount source.
- Rows are imported only when date and amount are valid.
- Rows with `סוג עסקה = צבירה למועדון` are skipped.
- Re-import replaces only previously imported rows (`source: "imported"`), keeping manual rows.

## Backup / Restore

- Click `Export JSON` to download full data.
- Click `Import JSON` to restore from backup.
- If current data exists, the app asks for confirmation before overwrite.

## Tech

- Vanilla HTML/CSS/JS (`<script type="module">`)
- [Chart.js](https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js)
- [SheetJS xlsx](https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js)

