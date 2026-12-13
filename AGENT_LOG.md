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
