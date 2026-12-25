# KOL Outreach & Campaign Tracker

A lightweight Web3 marketing pipeline app built with **HTML, CSS, JavaScript, and LocalStorage**. Tracks X (Twitter) KOL contacts, outreach stages, deadlines, deliverables, and campaign spend with live KPI totals and CSV export.

## How to Run
Open `index.html` in any browser (or host free on GitHub Pages). No installation required.

## How It Works (4 Simple Steps)
1. **State (`items`)**: Stores all KOL records in one JavaScript array.
2. **Persistence (`loadData` / `saveData`)**: Saves the array to browser `localStorage` so data stays saved across page reloads.
3. **Render (`render`)**: Computes conversion counts, committed spend, and total reach, then draws the filtered table with inline status updates.
4. **Export (`exportCSV`)**: Downloads the filtered pipeline as a `.csv` file.
