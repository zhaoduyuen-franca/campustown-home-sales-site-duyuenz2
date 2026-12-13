# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-12-12: Build Q1 median sale price answer

- **Asked:** "接下来，我需要继续在这个网页进行College-Town Home Sales (Part 2 - Final Project)的设计操作，请按照所给图片提供的指示，用之前本工作流已经搭建好的环境，链接到同一个github repository， 按照步骤完成各个part，每一个问题制作前先弹出对话框由我预览并确定，网页要求全英文，不要出现任何中文"
- **Agent produced:** After the Q1 preview was approved, replaced the earlier general median-price page with an English Q1 section. It calculates city medians and qualifying sale counts from the CSV, shows a ranked horizontal bar chart, an answer paragraph, and a table.
- **Checked or changed:** Recomputed Q1 medians from the CSV using the inclusive $10,000–$5,000,000 scope. Confirmed the data contains 18 cities and 35,371 qualifying sales; the highest median is Davis, CA at $889,000 across 941 sales. Kept the changes on a separate branch so `main` remains untouched.

## 2026-12-12: Build Q2 mean-to-median comparison

- **Asked:** "确认，同时注意Q2需要（Show the mean and median of every city, and explain in one or two sentences what causes the largest gap. Compute the gap as (mean minus median) divided by the median.）"
- **Agent produced:** Added an English Q2 answer, a connected-dot comparison chart, and a table with the mean, median, sale count, and gap for each city. Q2 uses all recorded sale prices, with no price rule, and calculates the gap as (mean minus median) divided by the median.
- **Checked or changed:** Recomputed the statistics from the CSV and confirmed Athens, GA has the largest gap: $491,377 mean, $370,000 median, and 32.8%. The explanation attributes the gap to four Athens sales above $5,000,000, including one at $81,510,000; it also states the mean and gap after removing that largest sale. Kept the work on the existing feature branch, away from `main`.

## 2026-12-12: Build Q3 city ranking comparison

- **Asked:** "确认"
- **Agent produced:** Added an English Q3 answer, a slope chart comparing city mean-price ranks from all rows and from the inclusive $10,000–$5,000,000 price scope, a mobile rank list, and a table of every city’s ranks.
- **Checked or changed:** Recomputed both sets of mean-price ranks from the CSV. The full dataset has 35,442 sales and the price rule retains 35,371. Madison rises from rank 10 to 9, State College from 11 to 10, and Athens falls from 9 to 11; 15 cities keep their ranks. A browser preview was not available in this turn, so this change was not visually checked there. The work remains off `main`.

## 2026-12-13: Build Q4 campus-area price changes

- **Asked:** "确定"
- **Agent produced:** After the Q4 preview was confirmed, added an English section comparing campus-area median sale prices in 2024 and 2025. It includes a diverging percentage-change chart, an answer naming the largest increase and every decrease, and a table with both medians and sales counts.
- **Checked or changed:** Recomputed the results from `sale_date`, `university`, and `sale_price` in the CSV, using the inclusive $10,000–$5,000,000 price scope. University of Illinois Urbana-Champaign has the largest increase (+7.6%); University of California, Davis (−1.7%) and The University of North Carolina at Chapel Hill (−4.6%) declined. All 11 campus areas have sales in both years. Browser preview was unavailable, so the section was not visually checked there. Kept the change on `part2-q1`, away from `main`.

## 2026-12-13: Build Q5 days-on-market comparison

- **Asked:** "确认"
- **Agent produced:** Added an English Q5 section with campus-area median days-on-market bars, slowest and fastest callouts, sale counts in the chart, and a complete results table.
- **Checked or changed:** Recomputed `contract_date - list_date` for rows with both dates and prices from $10,000 to $5,000,000. There are 28,028 qualifying sales across 11 campus areas. Georgia is slowest at 27.0 days (2,278 sales). Illinois Urbana-Champaign, Michigan, Virginia and Wisconsin-Madison tie for fastest at 7.0 days. Checked that no included dates produce negative durations and ran `git diff --check`; browser preview was unavailable. The change remains on `part2-q1`, away from `main`.

## 2026-12-13: Build Q6 campus-area tax burden

- **Asked:** "确认"
- **Agent produced:** Added an English Q6 answer, ranked bar chart, and table of each campus area’s annual tax total, sale-price total, eligible sales count, and tax burden.
- **Checked or changed:** Recomputed the totals from CSV rows with prices from $10,000 to $5,000,000, annual tax above $0, and annual tax below 10% of sale price. Illinois Urbana-Champaign has the highest burden (1.9%); Purdue has the lowest (0.6%). The 11 campus areas include 34,683 eligible sales. Ran `git diff --check`; browser preview was unavailable, so the change was not visually checked. Kept work on `part2-q1`, away from `main`.

## 2026-12-13: Build Q7 bedroom-count comparison

- **Asked:** "确认"
- **Agent produced:** Added an English Q7 section with an exact bedroom-count input defaulting to 3. The answer, ranked chart, and table update together; all cities remain listed, including those with no sales for the selected count.
- **Checked or changed:** Recomputed the default three-bedroom results from in-scope CSV rows. Champaign, IL has the lowest median at $215,000 across 1,106 sales; all 18 cities have results at this setting, totaling 17,028 sales. Ran `git diff --check`; browser preview was unavailable, so the change was not visually checked. Kept work on `part2-q1`, away from `main`.

## 2026-12-13: Build Q8 price-range days-on-market comparison

- **Asked:** "确认"
- **Agent produced:** Added an English Q8 section with editable minimum and maximum price inputs defaulting to $200,000 and $600,000. The city-level answer, chart, and table recalculate when either amount changes; all cities are included, with no-sales cities labeled.
- **Checked or changed:** Recomputed the default range using inclusive endpoints, the $10,000–$5,000,000 project scope, and rows with both listing and contract dates. The range has 18,816 qualifying sales across 18 cities; Champaign, IL has the shortest median at 6.0 days across 1,119 sales. Ran `git diff --check`; browser preview was unavailable, so the section was not visually checked. Kept work on `part2-q1`, away from `main`.

## 2026-12-13: Build Q9 monthly sale counts

- **Asked:** "确认"
- **Agent produced:** Added an English Q9 section with city and year selectors, a January–December bar chart, an answer identifying the month or months with the most sales, and a monthly count table.
- **Checked or changed:** Recomputed the default Gainesville, FL, 2025 counts from every row with a valid sale_date, with no price filter. There are 1,918 sales; June is highest at 223. Ran `git diff --check`; browser preview was unavailable, so the section was not visually checked. Kept work on `part2-q1`, away from `main`.

## 2026-12-13: Build Q10 campus distance explorer

- **Asked:** "确认 Q10"
- **Agent produced:** Added an English Q10 section with campus-area selection, maximum budget, and minimum-bedroom controls. The answer, matching-sale count, and one-mile distance histogram update when a control changes; the median distance band is highlighted.
- **Checked or changed:** Recomputed the default University of Florida selection at a $400,000 budget and at least 3 bedrooms using the inclusive $10,000–$5,000,000 price scope. It includes 2,949 sales with a median campus distance of 3.8 miles. Ran `git diff --check`; browser preview was unavailable, so the section was not visually checked. Kept work on `part2-q1`, away from `main`.

## 2026-12-13: Add Part 2 Insights and clarify section labels

- **Asked:** "需要检查一下，上面10个问题是part1，如果没有标part1需要更改为part1，我不知道你的p1是什么，但是现在已经完成了图一的part1，接下来完成part2，继续在原网站范围内，做好不同section的分布"
- **Agent produced:** Added explicit Part 1 and Part 2 headings with in-page navigation, then placed the ten graded questions under Part 1 and the separate P1/P2 Insights under Part 2. P1 explains the data sheet's “Some prices are impossible” issue with an Athens before/after table; P2 describes the coding-agent workflow.
- **Checked or changed:** The user caught that “P1” could be confused with “Part 1.” I clarified both Insight labels as “Part 2 · P1/P2,” and explicitly connected P1 to the data description sheet issue. Recomputed Athens counts, rounded means, medians, and gaps from the CSV: 2,814 rows and 32.8% before the price rule; 2,805 rows and 23.1% after. Confirmed five low and four high Athens prices are excluded, with a maximum of $81,510,000. Both Insights were previewed and confirmed before finalizing. The page is English-only. Ran `git diff --check`; no dataset files were edited.

## 2026-12-13: Remove points from part headings

- **Asked:** "可以，目前只需要修改一个问题，part1 Graded questions和part2 insights后不需要跟多少points，后续part也不需要，去掉point后，来看part3怎么完成"
- **Agent produced:** Removed the point totals from the Part 1 and Part 2 headings. Future part headings will follow the same no-points format.
- **Checked or changed:** Confirmed the page no longer has point totals in its Part 1 or Part 2 headings and ran `git diff --check`. Reviewed the Part 3 rubric against current page features to prepare a staged implementation proposal; no Part 3 features have been changed yet.

## 2026-12-13: Part 3 feature 1 explorer controls

- **Asked:** "可以，这四个顺序每个顺序内会完成哪些标号的功能页请列出（如果一个功能可能不止一个顺序也可以说明），现在开始制作part3"
- **Agent produced:** Added a Part 3 navigation anchor and a separate Explore section with campus, city, sale-year, bedroom-count, and valid-price filters. Matching-sale count, median price, and a city median-price bar chart update from the CSV.
- **Checked or changed:** Kept the explore filter state isolated so it cannot change the fixed full-dataset answers in Q1–Q6. Enforced the inclusive $10,000–$5,000,000 price scope, included an empty-match message, and added tablet/phone control layouts. The first phase covers feature #1; features #3, #4, and #5 are planned for phase 2, #2, #6, and #7 for phase 3, and #8, #9, and #10 for phase 4. No dataset files were edited.

## 2026-12-13: Complete Part 3 required features

- **Asked:** "可以，这四个顺序每个顺序内会完成哪些标号的功能页请列出（如果一个功能可能不止一个顺序也可以说明），现在开始制作part3"
- **Agent produced:** Completed the Part 3 Explore area. Phase 1 covers #1 (campus/city, year, bedrooms, and valid-price filters with dynamic sale count, median, and chart). Phase 2 covers #3 (miles-to-campus slider and synchronized number bounds), #4 (garage, basement, and fireplace with Any/Yes/No/Unknown), and #5 (filter state in the URL with a copy-link button). Phase 3 covers #2 (interactive city map using median sale coordinates), #6 (two-city side-by-side median and count comparison), and #7 (sortable results table). Phase 4 covers #8 (responsive layout), #9 (light/dark theme), and #10 (Data & Methods source citation and analysis rules). Feature #5 shares settings introduced in phases 1–3; responsive layout #8 applies across every section.
- **Checked or changed:** Kept Part 3 filters separate from the fixed Q1–Q6 results. Map markers select city filters; comparisons use their selected cities and shared non-location filters. The valid-price scope and inclusive endpoints are enforced, blanks in home-feature fields map to Unknown, and no-sales/error states are described in English. The data citation follows the description sheet. Ran `git diff --check`; no dataset files were edited.

## 2026-12-13: Fix part label badges and prevent wrapping

- **Asked:** "把part1-part3所有这个图标改掉，因为显示不完整，要求使用显示完整的方框来展示，不需要换行，都在一行内展示完成"
- **Agent produced:** Replaced the clipped oval question/part badges with full-width rectangular labels and kept each label on a single line. Applied the shared treatment to Q1–Q10 and Part 2/3 labels as well.
- **Checked or changed:** Set badges to size to their text, added no-wrap behavior to the label row, and reduced label spacing/type size on phone widths to keep long Part 3 feature labels on one line. Ran `git diff --check`.

## 2026-12-13: Part 4 design round 1 — typography and palette

- **Asked:** "好的，现在进行part4，根据part4的7个要求，认真复核是否完成，如果没有请根据要求进一步完善"
- **Agent produced:** Added the open-source DM Sans and Source Serif 4 type families, clarified the heading/body hierarchy, and moved focus, chart grid, marker, and input-border colors into theme-aware palette tokens.
- **Checked or changed:** Audited the theme tokens after replacing hard-coded colors, fixed a self-referencing focus token caught during review, and ran `git diff --check`. The browser preview is not yet available in this round.

## 2026-12-13: Part 4 design round 2 — chart labels and themed tooltips

- **Asked:** "好的，现在进行part4，根据part4的7个要求，认真复核是否完成，如果没有请根据要求进一步完善"
- **Agent produced:** Replaced the browser-native chart hover hints with a shared, theme-aware tooltip that also appears when a chart mark receives keyboard focus. Added an explicit monthly-count axis label to Q9.
- **Checked or changed:** Audited all eight dynamic chart tooltip strings and confirmed the existing chart headings and axis captions for Q1–Q10, then clarified Q9's count scale. Ran `git diff --check`; no browser preview was run.

## 2026-12-13: Part 4 design round 3 — responsive and interaction finish

- **Asked:** "好的，现在进行part4，根据part4的7个要求，认真复核是否完成，如果没有请根据要求进一步完善"
- **Agent produced:** Finished a responsive and interaction pass: Explore controls now have consistent hover feedback and themed feature checkboxes, sortable headers have hover feedback in addition to their direction icons and keyboard focus, and hover/error colors follow the active theme. Clarified Q6's chart axis as a percent of total sale price.
- **Checked or changed:** Reviewed the phone-width layout rules, loading/no-sales/error copy, browser title, sortable-table state, headings and numeric axes across Q1–Q10, and the no-points Part 1–3 labels. Confirmed there is no leftover template/placeholder copy, then ran `git diff --check`. A browser preview was unavailable in this task environment.

## 2026-12-13: Final delivery review and preview data diagnosis

- **Asked:** "可以，现在复核之前提供的材料，是否都已完成任务，以及是否还需要什么步骤次啊能结束项目，最终网站data可以显示吗，因为目前从本工作流中打开preview所有的data图都 could not be loaded"
- **Agent produced:** Served the repository root over HTTP and verified the CSV returned status 200; the dataset summary and all ten question chart sections rendered from the 9 MB CSV. Confirmed the CSV is tracked in the repository, GitHub Pages is configured and public, and the current deployment runs from `main`. The failure is consistent with a preview that serves only `index.html` or opens it as `file://`, which cannot fetch the sibling CSV. This preview also could not reach the external Leaflet CDN, so the licensed Leaflet 1.9.4 files are now stored in `vendor/leaflet/` and referenced locally. Replaced the starter README with project, data/methods, live-link, and preview instructions.
- **Checked or changed:** The local HTTP preview showed 18 cities, 35,371 in-scope sales, 18 rows in Q1 and Explore charts, and all ten question sections visible. The map fallback appeared before vendoring Leaflet because external CDN access failed; after switching to the local files, the live preview showed the Leaflet controls and map copyright links. The preview data diagnosis was verified in the Python HTTP server log (`GET /` and `GET /data/college_town_home_sales.csv`, both 200). Kept changes on `part2-q1`; no dataset file or `main` branch was changed. The remaining assignment steps are to review the PR, wait until grades are released before merging, then verify the Pages workflow and submit the live URL plus coding-agent session links on Canvas.
