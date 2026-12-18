---
id: "informacionnye-obekty"
title: "Information objects: text, spreadsheets, and presentations"
description: "Explore information objects through clear examples. Learn how text documents, spreadsheets, and presentations differ, and how to write formulas and lock cell references in Excel."
language: "en"
category: "informatics"
published: "2026-11-21"
source_url: "https://www.tezzy.kz/blog/informacionnye-obekty"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["information objects", "types of information objects", "information object examples", "spreadsheet formulas", "word processor", "graphical information objects"]
---

# Information objects: text, spreadsheets, and presentations

Explore text documents, spreadsheets, and presentations, then learn how to calculate with formulas and copy cell references correctly.

Information objects are forms we use to create, store, and process information: text documents, spreadsheets, images, and presentations. Text works well for a continuous explanation, spreadsheets for data and calculations, and presentations for showing the main ideas on slides.

A single school project often combines several of these objects. You write an explanation in a word processor, calculate the results in a spreadsheet, and then put your conclusions in a presentation. The information is the same, but the format changes with the task.

## What are the different types of information objects?

You can recognize basic information objects by *how* they organize information.

- **A text document** organizes words, paragraphs, headings, footnotes, and hyperlinks.
- **A spreadsheet** arranges data in rows and columns and uses formulas to carry out calculations.
- **An image** communicates information visually. A raster image consists of pixels, while a vector image is described by lines and basic shapes.
- **A presentation** organizes material into a series of slides and helps you show it to an audience.

Choose a format based on what the task needs and give appearance less weight. A long proof is hard to read on a slide, and recalculating a price comparison in an ordinary paragraph is awkward. You make a similar choice between data types when working with [relational databases](https://www.tezzy.kz/blog/relyacionnaya-baza-dannyh).

## How does a word processor differ from a spreadsheet?

A word processor is useful when document structure and readability matter most. You can use it to create footnotes, hyperlinks, a table of contents, and tables. A table in a text document helps arrange information, but on its own it does not make the document a computational model.

The basic unit of a spreadsheet is the **cell**, where a row and column meet. A cell’s address combines the column name and row number, as in A1. A cell can contain a number, text, or a formula.

A presentation spreads the material across slides so that the details of a project do not all appear on one screen. It makes sense to prepare the same material in this order: detailed text → calculations in a spreadsheet → short conclusions to present.

## How do spreadsheet formulas work?

A formula starts with an equals sign. After it, you can enter cell references and mathematical operations. The spreadsheet substitutes the values and shows the result.

> **Example. Check a formula by hand.**
>
> Suppose A1 = 10 and B1 = 20. The formula `=A1*B1` multiplies the values in these cells.
>
> Calculate by hand. 10 × 20 = 200, so the correct result in the spreadsheet is **200**.
>
> Now A1 = 150, B1 = 250, and C1 = 5. For `=(A1+B1)*C1`, start with the operation in parentheses. First, 150 + 250 = 400. Then 400 × 5 = 2000. The answer is **2000**.

Checking by hand is useful even when the program calculates instantly. If you expected 2000 and got a different number, look for an error in the cell reference, operator, or parentheses. The same skill of working step by step helps when studying [algorithms](https://www.tezzy.kz/blog/algoritm-eto-prostymi-slovami).

## Why does a formula change when you copy it?

References in formulas can be relative, absolute, or mixed.

| Reference type | Example | What happens when copied down |
| --- | --- | --- |
| Relative | `A1` | Becomes `A2` |
| Absolute | `$A$1` | Stays `$A$1` |
| Mixed | `$A1` | Column A stays fixed and the row changes |
| Mixed | `A$1` | Row 1 stays fixed and the column can change |

Use a relative reference when the same formula needs to work across neighboring rows. Use an absolute reference for a fixed cell that all the calculations refer to. A mixed reference locks just one coordinate.

> **Common test trap.**
>
> Avoid putting a `$` sign everywhere just to be safe. If you lock the entire address, the formula stops moving to the next row’s data. If you leave a cell unlocked when it should stay fixed, the reference shifts along with the formula.

## How can you remember the reference types without rote memorization?

Think of each `$` sign as a lock. `$A$1` locks both the column and the row. `$A1` locks only the column. `A$1` locks only the row. `A1` leaves both unlocked.

Draw a small grid and move a formula once to the right and once down. Then cover the example and write all four versions from memory. This kind of [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie) reveals confusion faster than rereading the table.

> **Tip. Where this topic comes up next.**
>
> You will use formulas, cell references, and data types when working with models, charts, and databases. In Tezzy, you can take a test on a single topic, and the AI explanation walks through the rule and the full solution.

## Short quiz: check your understanding

### Check your understanding

**1. What symbol starts a spreadsheet formula?**

- A) A plus sign
- B) An equals sign
- C) A dollar sign
- D) A parenthesis

<details><summary>Answer</summary>

**B) An equals sign** — Start the formula with `=`. The `$` sign is used within a reference.

</details>

**2. What does `=A1*B1` return if A1 = 10 and B1 = 20?**

- A) 30
- B) 100
- C) 200
- D) 2000

<details><summary>Answer</summary>

**C) 200** — Check by hand. 10 × 20 = 200.

</details>

**3. Which reference stays the same when you copy the formula?**

- A) `A1`
- B) `$A1`
- C) `A$1`
- D) `$A$1`

<details><summary>Answer</summary>

**D) `$A$1`** — The two `$` signs lock both the column and the row.

</details>

**4. What does `=(A1+B1)*C1` return if A1 = 150, B1 = 250, and C1 = 5?**

- A) 650
- B) 1250
- C) 2000
- D) 7500

<details><summary>Answer</summary>

**C) 2000** — First 150 + 250 = 400, then 400 × 5 = 2000.

</details>

## What else is worth knowing about this topic?

Next, study footnotes and hyperlinks, raster and vector graphics, conditional formatting, charts, cloud technologies, and process modeling. Understanding [information encoding](https://www.tezzy.kz/blog/kodirovanie-informacii) helps you connect these objects to how computers store text, numbers, and images.

You can check your understanding of individual subtopics with Tezzy tests that give an AI explanation for each question.

> **Study notes on this topic** — [Tezzy](https://www.tezzy.kz/konspekty) covers this topic from the UNT (ENT) specifications, with audio and a test right after the reading.

## Frequently asked questions

**What are information objects?**

They are forms of representing information that people create and save. They include text documents, spreadsheets, images, presentations, and other digital materials.

**What types of digital information objects are there?**

Common examples are text documents, spreadsheets, images, presentations, and multimedia projects. Each type suits a different task.

**What symbol starts a spreadsheet formula?**

A formula starts with an equals sign. Cell references, operations, or built-in functions go after it.

**How does an absolute reference differ from a relative reference?**

A relative reference shifts when the formula is copied, while an absolute reference keeps the same address. An absolute reference has a dollar sign before the column and the row.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/informacionnye-obekty). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
