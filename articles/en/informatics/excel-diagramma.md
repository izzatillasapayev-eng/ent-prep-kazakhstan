---
id: "excel-diagramma"
title: "How to create a chart from table data in Excel and choose a chart type"
description: "Learn how to create a chart from table data in Excel. Make a scatter chart from two columns and a line chart by month, then check the axes and legend."
language: "en"
category: "informatics"
published: "2026-12-06"
source_url: "https://www.tezzy.kz/blog/kak-postroit-diagrammu-v-excel"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to create a chart in Excel", "how to make an Excel chart", "how to create a chart from a table in Excel", "how to make a scatter chart in Excel", "how to make a monthly line chart in Excel"]
---

# How to create a chart from table data in Excel and choose a chart type

Two tables, two tasks. Make a scatter chart for a pair of quantities and a line chart by month, then check the axes and legend against the data.

To create a chart in Excel, select the data and choose a chart type. A **scatter chart** shows the relationship between two numerical quantities, and a **line chart** helps you track how a value changes over time. Check the axes to see which quantities are plotted and the legend to see which series each line represents.

## How do you make a scatter chart from two columns?

Use the function **y = x² − 4**. For a scatter chart, each row needs an input x and the corresponding calculated value y. For example, when x = 0, y = −4, and when x = 2, y = 0.

| x | y |
| --- | --- |
| −3 | 5 |
| −2 | 0 |
| 0 | −4 |
| 2 | 0 |
| 3 | 5 |

If x is in B1, the Excel formula for y is `=B1*B1-4`. Select both data columns and choose “Scatter with Smooth Lines.” Assign the x column to the horizontal axis and the y column to the vertical axis. On the finished chart, find the point where x = 0. It should be below the points at x = −2 and x = 2. Those two points are at the same height because their y values are both zero.

> **Common test mistake.**
>
> Check the spacing along the horizontal axis. The gap from 0 to 2 is larger than the gap from 2 to 3. If all neighboring points are equally spaced horizontally, check that you chose a scatter chart and used the input values for the X axis.

## How do you make a line chart by month?

Suppose you have a monthly report on school library visits. Use sample data for two months.

| Month | Visits before class | Visits after class |
| --- | --- | --- |
| First month | 10 | 20 |
| Next month | 20 | 30 |

Select the table with its headers and choose “Line.” Check the order of the months on the horizontal axis and the visit counts on the vertical axis. Find the series you want in the legend, then follow its line to see how the number of visits changed.

To check the finished chart, choose one month and one line. Compare its value with the cell where that month and column intersect. For example, in the next month the “Visits after class” line should show 30. The “Visits before class” line should show 20 for the same month. The lesson on [information objects](https://www.tezzy.kz/blog/informacionnye-obekty) can help you understand how tables are organized.

## Check your understanding

### Check your understanding

**1. Where is the point for x = 2 on the chart of y = x² − 4?**

- A) At X = 0, Y = 2
- B) At X = 2, Y = 0
- C) At X = 2, Y = −4

<details><summary>Answer</summary>

**B) At X = 2, Y = 0** — When x = 2, we get 2² − 4 = 0. Plot the input horizontally and the result vertically.

</details>

**2. Which chart type should you choose to show how the number of visits changes from month to month?**

- A) Line chart
- B) Pie chart
- C) Scatter chart for the x and y pairs from the function example

<details><summary>Answer</summary>

**A) Line chart** — A line chart shows how a value changes over consecutive months.

</details>

**3. Where can you see which line shows visits after class?**

- A) In the legend
- B) In the vertical axis title
- C) In the month labels on the horizontal axis

<details><summary>Answer</summary>

**A) In the legend** — The legend matches the line to the series name.

</details>

## How to study this topic in Tezzy

1. Open [Tezzy practice tests](https://www.tezzy.org/app) and choose an informatics topic on spreadsheets. Before answering a chart question, say what each axis shows and find the relevant series in the legend.
2. If you make a mistake, open the AI explanation for the question and compare it with your reasoning. Write down exactly what went wrong. For example, you might have used the number for the neighboring month or read the value from another group's line.
3. After reviewing the explanation, return to Excel and repeat the check on your own table. Ask a friend to choose a point or a month, read the value from the chart, and find the original cell. This checks both how well you read the chart and how clearly it is labeled.

## What else should you know about this topic?

Function graphs, sparklines, and trendlines. If you need to gather data before making a chart, see the lessons on [counting cells that meet a condition](https://www.tezzy.kz/blog/kak-poschitat-yacheyki-s-opredelennym-znacheniem) and [summing a range](https://www.tezzy.kz/blog/kak-poschitat-summu-v-excel). In Tezzy, you can take practice tests on the topic and open the AI explanation for an answer.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**When should you use a scatter chart in Excel?**

Use one to show the relationship between two numerical quantities. For example, each row with an x and a y will have its own point on the chart.

**How do you check the axes of a scatter chart?**

Take one row of the table and find its matching point. Its horizontal position should match the x value in the table and its vertical position should match the y value.

**How do you show changes by month?**

List the months in chronological order, enter each month's value next to it, and choose “Line.”

**What is a chart legend for?**

The legend tells you which data series each line or marker represents.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-postroit-diagrammu-v-excel). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
