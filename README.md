# SpendOptix — Inventory Explorer
Soham Kamble | Junior Product Manager follow-up assignment

## Run the submission
Open index.html directly in Chrome, Edge or Firefox, or run `python -m http.server 8000` in the repository and open http://localhost:8000. All application data and logic are embedded in index.html; no dependencies, API keys or login are required.

Live production build: https://spendoptix-inventory-explorer-topaz.vercel.app

## Walkthrough
1. Open the explorer: 22 canonical properties from 30 sample rows; four duplicates consolidated and four questionable rows held out.
2. Click **Load assignment test brief**: video, Top 8 metros, Hindi OR English, premium video, Female, 25–34, rate-card CPM below ₹250.
3. Four modeled matches: JioHotstar, ZEE5, Sun NXT, Xiaomi TV+. Average CPM ₹206.25; summed modeled reach 19,353,059 (audiences may overlap).
4. Open the detail drawer for offer-level data, assumptions, estimated audience splits, confidence and evidence.
5. Try Tamil/Telugu, sorting, shortlist, CSV export, budget and empty-state guidance.

## Assumptions
Rate and MAU are sample inputs, not verified live seller data. Demographic and metro estimates are property-specific, low-confidence planning proxies. Premium video is a classification proxy. Audience filters assume independence; language/category/affinity are eligibility filters, not measured audience shares. Overlapping audiences cannot be treated as unique campaign reach. Price outliers are flagged; questionable inventory is held or flagged.

## AI assistance
ChatGPT assisted with reviewing the brief, public product research, heuristic development, implementation, testing and documentation.

This repository contains the standalone runnable submission. The separate local development package contains additional build scripts and tests.