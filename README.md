<img src="assets/banner.png" alt="Personal Finance Dashboard" width="100%">

A single-file, dependency-free dashboard for tracking security purchases: market value, invested amount, unrealised result, return, allocation by asset class and a sortable holdings table.

> **What this shows:** A small front-end project with no dependencies: one HTML file with a holdings table, allocation and returns, on fictional data.

![Dashboard](docs/screenshot.png)

All data is **fictional**: invented instruments, quantities and prices. Prices are fixed sample values, not live quotes.

## What it does

- Aggregates purchases into positions (quantity, average cost, value, result, return).
- Donut chart of the allocation by asset class.
- Sortable table; add a purchase with the form and everything recalculates.
- Exports the purchase list as CSV.
- Dark theme, responsive, no build step, no external libraries.

## Run it

Open `index.html` in a browser. Nothing is sent anywhere.

## Use your own data

1. Replace `INSTRUMENTS` (ticker, name, asset class, price) and `SAMPLE_PURCHASES` at the top of the script.
2. Or export your purchases from a spreadsheet as CSV (`ticker,date,quantity,price`) and load them into `SAMPLE_PURCHASES`.

## Not included (ideas for next steps)

- Live quotes: would need a price API and a key, and a small server or scheduled job so the key is not exposed in the page.
- A live link to a spreadsheet stored in cloud storage.
- Multi-currency and FX conversion.

## Notes

The purchase list is kept in the browser's local storage when the browser allows it. Clearing site data or using "Reset sample data" restores the sample portfolio.
