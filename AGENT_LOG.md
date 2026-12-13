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
