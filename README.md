# College-Town Home Sales

An English-language, data-driven report on completed home sales around 11 university campuses. The page answers ten project questions, presents two data and workflow insights, and provides an interactive Explore section.

## Website

- **GitHub Pages:** https://zhaoduyuen-franca.github.io/campustown-home-sales-site-duyuenz2/
- **Latest working version:** [Pull request #2](https://github.com/zhaoduyuen-franca/campustown-home-sales-site-duyuenz2/pull/2)

GitHub Pages publishes from `main`. The final project changes are currently on the pull request branch, so the live URL reflects the last deployment from `main` until the pull request is merged and its Pages workflow succeeds.

For a local or workflow preview, serve the repository root over HTTP so the browser can request `data/college_town_home_sales.csv`. Opening `index.html` directly as a `file://` URL blocks that CSV request in modern browsers. A preview must include the `data/` directory alongside `index.html`.

## What the report covers

- **Part 1:** Q1–Q10, each with a written answer and chart. Q7–Q10 recalculate from visitor-selected settings.
- **Part 2:** A before-and-after analysis of implausible prices and a reflection on the coding-agent workflow.
- **Part 3:** Shared filters and key values, city map, distance sliders and numeric inputs, home-feature filters, shareable URLs, city comparison, sortable table, responsive layout, light/dark themes, and Data & Methods.
- **Part 4:** Three documented design rounds covering typography, color, chart labels and tooltips, responsive behavior, and control feedback.

## Data and methods

The site reads `data/college_town_home_sales.csv` (35,442 completed sales). When a question calls for a valid sale price, the scope is inclusive from $10,000 to $5,000,000. Q2 and Q9 use all rows as specified. City means city plus state, and campus area uses the `university` field. `listing_id` identifies each sale; rows are never deduplicated by street address.

Days on market is `contract_date` minus `list_date`, in days. Rows missing either date are omitted, not treated as zero. Q6 sums annual property tax and sale prices for eligible sales, excluding tax values at or below zero and values at least 10% of sale price. Blank garage, basement, and fireplace values are labeled Unknown. The map uses each city's median recorded latitude and longitude; campus distance is straight-line miles.

## Built with

Plain HTML, CSS, and JavaScript, with Leaflet 1.9.4 stored in `vendor/leaflet/` under its included BSD 2-Clause license. All analysis figures are calculated from the project CSV in the browser.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
