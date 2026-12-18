---
id: "excel-poschitat-yacheyki"
title: "How to count cells with a specific value in Excel: COUNTIF for numbers and text"
description: "Learn how to count cells with a specific value in Excel. Three examples you can check by hand cover counting by number, by text, and by both conditions at once."
language: "en"
category: "informatics"
published: "2026-12-02"
source_url: "https://www.tezzy.kz/blog/kak-poschitat-yacheyki-s-opredelennym-znacheniem"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to count cells with a specific value in Excel", "how to count cells with matching text in Excel", "how to count cells with specific text in Excel", "Excel COUNTIF example", "how to count cells with two criteria in Excel"]
---

# How to count cells with a specific value in Excel: COUNTIF for numbers and text

Count cells by number and by text. Check where the range and criterion go in the formula, then count entries that meet two conditions in a practice table.

To count cells with a specific value in Excel, enter a COUNTIF formula in an empty cell. Inside the parentheses, enter the range first, then a semicolon followed by the criterion. For example, =COUNTIF(A2:A7;5) shows how often the number 5 appears in that column.

Imagine you have a spreadsheet of orders from a school fair. One column records how many kits were ordered, and another shows whether the order is ready. From the same data, you can find out how many orders were for exactly five kits, how many orders are ready, and how many rows meet both conditions.

## Where do the range and criterion go in the COUNTIF formula?

The format is **COUNTIF(range; criterion)**. When you enter the formula in a cell, start with an equals sign. The range answers “Where should I look?” and the criterion, or condition, answers “What should I count?”

In A2:A7, the colon connects the addresses of the first and last cells. Together they form one argument. The semicolon separates it from the second argument, such as the number 5. If you still get row and column addresses mixed up, see the [lesson on spreadsheets and cell references](https://www.tezzy.kz/blog/informacionnye-obekty).

## How do you count cells with matching text or numbers?

Enter the practice table on a worksheet. Put the headers “Kits” and “Status” in A1 and B1 and start entering the data in row 2. You'll use column C to check both conditions. Leave C empty for now.

| Row | A · Kits | B · Status |
| --- | --- | --- |
| 2 | 5 | Ready |
| 3 | 3 | Ready |
| 4 | 5 | In progress |
| 5 | 4 | In progress |
| 6 | 5 | Ready |
| 7 | 2 | Ready |

### Example 1. How many orders were for exactly five kits?

Enter `=COUNTIF(A2:A7;5)` in an empty cell. The formula counts matches in A2:A7. Checking by hand gives A2, A4, and A6. **Answer — 3 orders.**

### Example 2. How many orders have the status “Ready”?

Change the range to B2:B7 and put the text criterion in straight double quotation marks. The formula is `=COUNTIF(B2:B7;"Ready")`. Checking by hand gives B2, B3, B6, and B7. **Answer — 4 orders.**

### Example 3. How many ready orders are for exactly five kits?

Enter `=IF(AND(A2=5;B2="Ready");1;0)` in C2 and fill the formula down through C7. The row numbers in the references change with each row. For example, in C3 the formula checks A3 and B3. AND checks the number and the text in the same row. When both checks are true, IF returns 1. The remaining rows get 0. You can represent pairs of checks like these with a [truth table for logical AND](https://www.tezzy.kz/blog/tablicy-istinnosti-informatika).

Both values match in rows 2 and 6. Only the status matches in rows 3 and 7, only the number matches in row 4, and neither value matches in row 5. Enter `=SUM(C2:C7)` in C8. Checking by hand gives 1 + 0 + 0 + 0 + 1 + 0 = 2. **Answer — 2 orders.**

## How do you remember the order and spot a mistake?

Say the task aloud before entering the formula. “I'm looking in column B from row two through row seven for the word ‘Ready’.” The parts of the sentence follow the same order as the arguments. For a quick check, say the address of the first cell and the address of the last cell first.

> **Common test mistake.**
>
> If the result surprises you, check which column the range refers to and whether it includes the last row. Make sure the text criterion “Ready” uses straight double quotation marks and enter the number 5 without quotation marks. In formulas with AND, compare the row numbers in both addresses. For example, the pair A2 and B3 would check information from two different orders.

## Check your understanding with the order table

### Check your understanding

**1. How many 5s will the formula =COUNTIF(A2:A5;5) count?**

- A) 1
- B) 2
- C) 3
- D) 4

<details><summary>Answer</summary>

**B) 2** — The range contains four numbers: 5, 3, 5, and 4. The 5s are in A2 and A4.

</details>

**2. What does the formula =COUNTIF(B3:B6;"Ready") return?**

- A) 1
- B) 4
- C) 2
- D) 3

<details><summary>Answer</summary>

**C) 2** — In rows three through six, the status “Ready” appears in B3 and B6.

</details>

**3. How many ready orders for five kits are there in rows three through six inclusive?**

- A) 0
- B) 1
- C) 2
- D) 3

<details><summary>Answer</summary>

**B) 1** — Row 4 has five kits, but the order is still in progress. The order in row 3 is ready, but it is for three kits. Neither value matches in row 5. Both conditions are met in row 6.

</details>

## How to study this topic in Tezzy

1. Open [Tezzy practice tests](https://www.tezzy.org/app), choose informatics, and start with spreadsheet questions. Before answering, write down the range the formula checks and briefly state the condition.
2. After the test, open the AI explanation for a question you got wrong. Compare your solution with the explanation and find the exact step where the answers started to differ. For example, check whether you included the last row and counted entries in the correct column.
3. Return to the practice table and change the order status in row 4 to “Ready.” Recalculate the totals by hand first. You should get 3 orders for five kits, 5 ready orders, and 3 ready orders for five kits. Then take another practice test on the topic and see whether you can read the formulas without hints.

## What else should you know about this topic?

Conditional formatting and [creating charts](https://www.tezzy.kz/blog/kak-postroit-diagrammu-v-excel). You can practice counting by criteria with Tezzy tests that include AI explanations.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**How do you count cells containing a specific number in Excel?**

In COUNTIF, enter the range as the first argument and the number to look for as the second. For example, =COUNTIF(A2:A7;5) counts the 5s in cells A2–A7.

**How do you count cells with matching text in Excel?**

Enter the text you want to find as the second argument, in straight double quotation marks. For example, =COUNTIF(B2:B7;"Ready") counts cells with the status “Ready.”

**How do you count rows that meet two conditions in Excel?**

In each row, use AND to check both conditions and IF to return 1 when both match or 0 otherwise. Add up the resulting column to find the number of matching rows.

**Why did the COUNTIF formula skip the last match?**

Compare the last cell with the end of the range. If the formula checks A2:A7, the value in A8 will be left out.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-poschitat-yacheyki-s-opredelennym-znacheniem). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
