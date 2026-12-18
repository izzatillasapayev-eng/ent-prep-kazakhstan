---
id: "excel-summa-diapazona"
title: "How to calculate a sum in Excel: SUM and range boundaries"
description: "Learn how to calculate a sum in Excel for a column or a block of cells. Write a SUM formula and check by hand whether it includes an extra row."
language: "en"
category: "informatics"
published: "2026-12-10"
source_url: "https://www.tezzy.kz/blog/kak-poschitat-summu-v-excel"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to calculate a sum in Excel", "how to sum cells in Excel", "how to sum a column in Excel", "how to calculate a total in Excel", "Excel formula for sum", "Excel range boundaries"]
---

# How to calculate a sum in Excel: SUM and range boundaries

Find the sum of a column and of part of a table. Compare the SUM result with what you get by hand and find the extra row.

To calculate a sum in Excel, enter **`=SUM(A5:A9)`** in an empty cell. Excel adds the numbers in column A from A5 through A9 inclusive. In your own table, enter the addresses of the first and last cells you need inside the parentheses.

## How do you check a sum in a column?

You can read the colon in A5:A9 as “from A5 through A9.” Both addresses are in column A, so the formula only uses values from that column. Type the Latin letter A as it appears in the cell address.

> **Example — How many sheets were collected for the exhibition?**
>
> Imagine the numbers 10, 10, 0, and 0 are entered starting in A5, and A9 contains another 20 sheets from a different batch. If you only need the first four rows, the calculation by hand is 10 + 10 = **20 sheets**.
>
> The formula `=SUM(A5:A9)` gives **40 sheets** because it adds another 20 from A9. The difference, 40 − 20, equals the value in the extra row. To count only sheets from your batch, end the range one row earlier.

Check the “Total” row too, if your table has one. If it already contains the sum of the same numbers, including that row in the range will double the total.

## How do you sum values across adjacent columns?

Imagine the number of sheets of each type is now recorded in a separate column. Put the counts in adjacent cells:

| A1 | B1 |
| --- | --- |
| 10 | 20 |

If you need sheets of both types, enter the range from A1 to B1 in SUM. Add the values by hand to check. 10 + 20 = **30**.

For a block with several rows and columns, enter the addresses of its top-left and bottom-right cells, separated by a colon. Check the headers before calculating. If the price is listed next to the number of sheets, leave the price column out when adding up the quantities. The lesson on [information objects](https://www.tezzy.kz/blog/informacionnye-obekty) shows what makes up a cell address.

> **Common test mistake.**
>
> Enter the formula in a cell outside the range. Otherwise, the formula will refer to the cell that contains it.

## Quick quiz on SUM

### Check your understanding

**1. Which endpoints are included in the calculation =SUM(A5:A9)?**

- A) Only A5
- B) Only A9
- C) Both A5 and A9

<details><summary>Answer</summary>

**C) Both A5 and A9** — The colon defines a range from the first cell through the last cell, including both.

</details>

**2. A1 contains 10 and B1 contains 20. What is the total for both cells?**

- A) 10
- B) 20
- C) 30

<details><summary>Answer</summary>

**C) 30** — 10 + 20 = 30. The range includes both cells in the row.

</details>

**3. The correct sum is 20, but Excel showed 40 because of one extra row. What number is in that row?**

- A) 10
- B) 20
- C) 40

<details><summary>Answer</summary>

**B) 20** — The extra row added 40 − 20 = 20.

</details>

## How to study this topic in Tezzy

1. Open [Tezzy practice tests](https://www.tezzy.org/app), choose informatics, and take a test on spreadsheets. When a question gives you a range, write down which rows and columns it includes before looking at the answer choices.
2. After the test, open the AI explanation for a question you got wrong. Compare your steps with the explanation and find where the calculation changed. If your answer was incorrect, note the step where your work and the solution diverged.
3. To review, enter a similar example in Excel. Put a number in the row below the range and work out how much the total would change if the formula included that row. Then check both results on the worksheet.

## What else should you know about this topic?

The next topics to practice are [counting cells with a specific value](https://www.tezzy.kz/blog/kak-poschitat-yacheyki-s-opredelennym-znacheniem), [charts in Excel](https://www.tezzy.kz/blog/kak-postroit-diagrammu-v-excel), and relative references.

In Tezzy, you can take practice tests on the topic and view an AI explanation for each question.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**How do you calculate the total for a column in Excel?**

In a cell outside the range, enter the formula =SUM(A5:A9). Replace the addresses with those of the first and last cells you need in your column.

**How do you calculate a total across several adjacent columns?**

In SUM, specify the top-left and bottom-right corners of the block. Separate their addresses with a colon.

**Does SUM include the last cell in the range?**

Yes, the sum includes both endpoints. For example, =SUM(A5:A9) includes the values in both A5 and A9.

**Why is the sum in Excel higher than the one calculated by hand?**

Compare the first and last addresses in the formula with the boundaries of the data you need. Check whether the function included a neighboring row or an existing total.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-poschitat-summu-v-excel). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
