---
id: "excel-vpr"
title: "How VLOOKUP works in Excel and how to look up a value by key"
description: "How does VLOOKUP work in Excel? Look up the number of sheets and the price by notebook name, and see how the column number changes the result of an exact match."
language: "en"
category: "informatics"
published: "2026-12-03"
source_url: "https://www.tezzy.kz/blog/kak-rabotaet-funkciya-vpr-v-excel"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how VLOOKUP works in Excel", "how to find the lookup function in Excel", "what VLOOKUP does in Excel", "Excel VLOOKUP syntax", "VLOOKUP not working in Excel", "VLOOKUP exact match"]
---

# How VLOOKUP works in Excel and how to look up a value by key

Use a notebook as an example to see how VLOOKUP retrieves the number of sheets or the price from the same row when you change the column number.

The **VLOOKUP** function searches for a value from top to bottom in the leftmost column of the selected range. When it finds the lookup key, it returns the answer from the specified column in the same row. For example, you can use a notebook's name to find its price.

## How do you set up an exact-match lookup?

For practice, make one row of a price list. Enter the name on the left, the number of sheets next to it, and the price on the right.

| Name | Sheets | Price, ₸ |
| --- | --- | --- |
| 48-sheet notebook | 48 | 120 |

Start entering the VLOOKUP function in the cell where you want the result. Use “48-sheet notebook” as the lookup value. Select the block of data for the search, starting with the column of names. Set the last argument to **0** or **FALSE** to find an exact match. If VLOOKUP cannot find the name, it returns `#N/A`.

## How does the column number change the result?

**Find the number of sheets.** In the argument that specifies the column number, select the second column of the range. VLOOKUP finds the name on the left, then reads the value in the “Sheets” column. The result is **48**.

**Find the price.** Keep the same name, range, and match setting. Specify the third column of the range for the result. VLOOKUP finds the same row and returns the price, **120 ₸**.

> **Common test mistake.**
>
> Count columns from the left edge of the range. Here, “Name” is the first column. If you specify the second column for the price, Excel returns 48. The lookup worked, but it took the answer from the “Sheets” column.

Trace the table with your finger, first down to the name, then right to the header you need. If the result is `#N/A`, check the name and the first column of the range. If you get a result from a different column, check the column number. You can review [cell addresses and ranges](https://www.tezzy.kz/blog/informacionnye-obekty) before repeating the lookup on your own worksheet.

## Check your understanding

### Check your understanding

**1. Which column does VLOOKUP search for “48-sheet notebook” in the table shown?**

- A) The “Name” column
- B) The “Sheets” column
- C) The “Price” column

<details><summary>Answer</summary>

**A) The “Name” column** — The names are in the leftmost column of the selected range.

</details>

**2. What result do you get if you specify the second column as the result column for the notebook you found?**

- A) 120
- B) 48
- C) 48-sheet notebook

<details><summary>Answer</summary>

**B) 48** — The second column is “Sheets.” VLOOKUP returns 48 from that column.

</details>

**3. What does VLOOKUP return with 0 as its last argument if the name is missing from the selected range?**

- A) The price from the first row
- B) The number 0
- C) #N/A

<details><summary>Answer</summary>

**C) #N/A** — An exact-match lookup returns #N/A when there is no match.

</details>

## How to study this topic in Tezzy

1. Open the [practice tests in Tezzy](https://www.tezzy.org/app) and choose spreadsheets under informatics. In a VLOOKUP question, first find the leftmost column of the range. Use its header to check what values can be looked up.
2. If you make a mistake, open the AI explanation for the question. Compare it with your own reasoning and note whether you went wrong when choosing the range, reading the lookup key, or counting the columns.
3. After reviewing the explanation, try a lookup on your own worksheet. Choose an item, find its row by hand, and identify the column with the answer. Then compare the expected result with the value in the cell. This shows you which step still needs practice.

## What else should you know about this topic?

Absolute references, conditional formatting, and [counting cells that meet a condition](https://www.tezzy.kz/blog/kak-poschitat-yacheyki-s-opredelennym-znacheniem) are useful in other spreadsheet tasks. You can practice reading formulas with topic tests in Tezzy that include AI explanations.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**What does VLOOKUP do in Excel?**

The function uses a name or another lookup value to find a row in the selected range and returns the value from the specified column.

**Which column does VLOOKUP search for the lookup value?**

It searches the leftmost column of the range. In the notebook example, that is the “Name” column.

**How do you find the column number for a VLOOKUP result?**

Start at the left edge of the selected range and count to the right until you reach the header you need.

**Why does VLOOKUP return #N/A in an exact-match lookup?**

This happens when the function cannot find a match in the leftmost column of the range. Check the lookup value and make sure the range includes the row you need.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-rabotaet-funkciya-vpr-v-excel). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
