# Student Performance Dashboard

**Practice project** by Muhammad Zaviar Shahid — built to demonstrate Excel skills.
All student names and marks are invented sample data; this is not real student data.

## What it does

An Excel workbook that turns raw class marks into a clear performance summary:

- **Marks sheet** — 25 sample students with marks in 6 subjects (Math, English, Urdu,
  Science, Islamiyat, Computer, each out of 100). Total, percentage, grade, pass/fail
  result and class rank are all calculated with live Excel formulas — change any mark
  and everything updates.
- **Dashboard sheet** — class average, highest/lowest percentage, pass/fail counts,
  pass percentage, subject-wise average marks, the top 5 performers (pulled
  automatically with `INDEX`/`MATCH`), and a bar chart of subject-wise averages.
- **Conditional formatting** — subject marks below 40 are highlighted in red so weak
  areas stand out immediately, and percentages use a red-to-green colour scale.

## Skills used

- Formulas: `SUM`, `AVERAGE`, `MAX`/`MIN`, `COUNTIF`, nested `IF` for grades,
  `RANK` with a tie-breaker, `INDEX`/`MATCH` for the top-5 list
- Conditional formatting (cell rules + colour scales)
- Charts, filters, freeze panes, print-friendly formatting

## How to use

1. Open `student-performance-dashboard.xlsx`.
2. On the **Marks** sheet, type real marks over the sample marks (keep the formula
   columns untouched).
3. Check the **Dashboard** sheet — every figure and the chart update automatically.
4. To add students, insert rows inside the existing table and copy the formulas down.
