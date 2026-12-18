---
id: "logicheskie-operacii"
title: "Truth Tables and Logical Operations in Computer Science"
description: "Learn truth tables without rote memorization. Understand AND, OR, NOT, and implication, build a table step by step, and solve common computer science problems."
language: "en"
category: "informatics"
published: "2026-08-12"
source_url: "https://www.tezzy.kz/blog/tablicy-istinnosti-informatika"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["truth tables", "logical operations", "Boolean algebra", "truth tables for logical expressions", "truth table practice problems", "truth tables in computer science", "UNT (ENT) truth tables"]
---

# Truth Tables and Logical Operations in Computer Science

Learn how AND, OR, NOT, and implication work, build a truth table step by step, and practice with problems without getting bogged down in theory.

Truth tables show the result of a logical expression for every possible combination of inputs. Break the expression into AND, OR, NOT, and implication operations, and you can fill in the columns systematically without guessing.

Imagine signing in to a school account. You only get access if several conditions are true at the same time. The computer receives **1** and **0** values, meaning “true” and “false,” and evaluates the logical operations in order without reasoning in words.

## What Do Truth Tables for Logical Expressions Show?

A **truth table** lists every possible combination of operand values and the result of the operation for each combination. For two variables, A and B, there are four rows: 00, 01, 10, and 11. This accounts for every case.

Start by listing the combinations of A and B. If you try to evaluate the whole expression in your head right away, it's easy to skip a row or change the order of the values without realizing it. Working with zeros and ones will also help when you study [number systems](https://www.tezzy.kz/blog/sistemy-schisleniya).

## How Do AND, OR, and NOT Work?

Each of the three basic operations has a simple rule.

| Operation | Notation | When the result is 1 |
| --- | --- | --- |
| AND, conjunction | A ∧ B | Only when A = 1 and B = 1 |
| OR, disjunction | A ∨ B | When at least one variable is 1 |
| NOT, negation | ¬A | When A = 0 |

In Python, these operations are written as `and`, `or`, and `not`. The article on [Python for the UNT](https://www.tezzy.kz/blog/python-na-ent-informatika) explains compound conditions and how to write them in detail. Here, focus on what they mean.

An easy way to remember them: **AND needs all**, **OR needs at least one**, and **NOT flips the value**. For example, A ∧ B requires both conditions to be true. Ordinary logical OR is also true when both statements are true.

## When Is an Implication False?

Read the implication A → B as “if A, then B.” It is false only when A = 1 and B = 0. The condition holds, but the promised result does not.

| A | B | A → B |
| --- | --- | --- |
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Avoid reading the arrow as an ordinary cause-and-effect story. The table only checks the pair of values. A useful way to remember it is that **the promise is “broken” only in the row 1 → 0**.

## How Do You Build a Truth Table Step by Step?

Take the expression **A ∧ ¬B**. Find the negation of B before applying AND.

1. List all four combinations of A and B.
2. Add an intermediate column for ¬B and replace 0 with 1 and 1 with 0 in that column.
3. For the final column, apply AND to A and ¬B.
4. Check that the result is 1 only where both values used are 1.

| A | B | ¬B | A ∧ ¬B |
| --- | --- | --- | --- |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |

> **Tip: How to keep track of a long expression.**
>
> Give each intermediate result its own column. The usual order is NOT → AND → OR → implication → equivalence. Parentheses can move an operation earlier in the order, so mark them first.

## How Do You Solve Problems Involving Logical Operations?

> **Example.**
>
> **Problem 1.** Let A = 0, B = 1. Find the value of ¬A ∨ B.
>
> First, ¬A = 1. Then 1 ∨ 1 = 1 because OR needs at least one input of 1.
>
> **Answer:** 1.

> **Example.**
>
> **Problem 2.** For which combination is A ∧ ¬B equal to 1?
>
> AND needs both inputs to be 1: A = 1 and ¬B = 1. Therefore, B = 0.
>
> **Answer:** A = 1, B = 0.

After solving the problem, cover the table and reconstruct it from memory. This kind of [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie) quickly shows whether you understand the rule or simply recognize the finished table.

## How Does the UNT Test Truth Tables?

A problem may ask you to evaluate an expression for given values, find the right row in a table, or identify an operation from its results. Use the same process each time: **input combinations → intermediate columns → final result → row check**.

> **Common test pitfall.**
>
> A common UNT pitfall is to interpret A ∨ B as “exactly one of the two.” Ordinary disjunction also equals 1 when A = 1, B = 1. Another common mistake is to apply AND before negation in A ∧ ¬B.

### Check Your Understanding

**1. When is A ∧ B equal to 1?**

- A) When at least one variable is 1
- B) Only when both variables are 1
- C) Only when both variables are 0
- D) When the values are different

<details><summary>Answer</summary>

**B) Only when both variables are 1** — Conjunction requires both statements to be true.

</details>

**2. What is ¬A if A = 0?**

- A) 1
- B) 0
- C) It depends on B
- D) It cannot be determined

<details><summary>Answer</summary>

**A) 1** — NOT changes the value to its opposite.

</details>

**3. For which combination is the implication A → B false?**

- A) A = 0, B = 0
- B) A = 0, B = 1
- C) A = 1, B = 0
- D) A = 1, B = 1

<details><summary>Answer</summary>

**C) A = 1, B = 0** — An implication is false only when the condition is true and the conclusion is false.

</details>

When you get a row wrong, record the specific mistake, such as “treated OR as an exclusive choice” or “forgot to apply NOT.” A [mistake log](https://www.tezzy.kz/blog/zhurnal-oshibok-ent) helps you correct your understanding of the rule as well as recalculate the answer.

**What else the UNT tests on this topic:** logic gates and circuits, compound conditions, processor structure, the laws of Boolean algebra, half adders, RS flip-flops, and the history of Boolean algebra. Practice with a topic quiz in [Tezzy](https://www.tezzy.org/app). The AI analysis for each question explains the rule and shows the full solution.

> **Study notes on this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), aligned with the UNT exam specifications, with audio and a quiz right after the reading.

## Frequently Asked Questions

**What is a truth table?**

It's a table that lists every possible combination of values for the logical variables and gives the result of the expression for each combination. It helps you check the expression without guessing.

**Which basic logical operations do you need to know?**

The basic operations are AND, OR, and NOT. In Python, these are and, or, and not. You may also encounter implication, “if A, then B,” in problems.

**How do you build a truth table for a logical expression?**

First list every combination of variable values, then add a separate column for each intermediate operation. The last column gives the result of the expression.

**When is an implication false?**

The implication A → B is false only when A = 1 and B = 0. It is true for every other combination.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/tablicy-istinnosti-informatika). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
