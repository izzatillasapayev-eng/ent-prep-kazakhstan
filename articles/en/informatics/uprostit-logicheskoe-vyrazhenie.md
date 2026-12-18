---
id: "uprostit-logicheskoe-vyrazhenie"
title: "How to simplify a logical expression and check the result"
description: "Simplify logical expressions using De Morgan's laws and the absorption law. Follow two examples and check equivalence with a truth table."
language: "en"
category: "informatics"
published: "2026-12-05"
source_url: "https://www.tezzy.kz/blog/kak-uprostit-logicheskoe-vyrazhenie-po-informatike"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to simplify logical expressions", "how to simplify a Boolean function", "De Morgan's laws examples", "absorption law in Boolean algebra", "how to check equivalence with a truth table"]
---

# How to simplify a logical expression and check the result

Work through two expressions step by step. Apply De Morgan's laws and the absorption law, then compare the original and simplified versions in a truth table.

To simplify a logical expression, use a law of logic to replace part of it with an equivalent expression. Start with a NOT before parentheses or a part where the same condition appears twice. If there are only a few variables, check your result with a truth table.

Imagine a rule for a school group chat. Send a notification if it is time for the meeting or if it is time for the meeting and the organizer is online. The organizer's status looks like an extra check. But once it is time, the notification goes out anyway, and both parts of the condition are false before then. The rule can be reduced to checking the time alone.

## How do you simplify a Boolean function using the laws of logic?

In the formulas, ∧ means AND, ∨ means OR, and ¬ means NOT. When simplifying, look for a familiar pattern inside the formula and rewrite it using one rule at a time. This makes it easier to see which part of the expression produced the new result.

### Example 1. A NOT before parentheses

De Morgan's laws change the operation inside negated parentheses. For AND, the identity is ¬(A ∧ B) = ¬A ∨ ¬B. For OR, the matching rule is ¬(A ∨ B) = ¬A ∧ ¬B.

> **Example.**
>
> Simplify ¬(A ∧ (A ∨ B)). Inside the outer parentheses are two parts, A and (A ∨ B). Applying De Morgan's law gives ¬A ∨ ¬(A ∨ B).
>
> Apply the second law to the remaining parentheses. The result is ¬A ∨ (¬A ∧ ¬B). Now ¬A appears both outside and inside the parentheses. By the absorption law, only ¬A remains.

Why can you remove the second part? If ¬A is true, the outer OR already makes the result true. If ¬A is false, then ¬A ∧ ¬B is also false for any B. In both cases, ¬A alone determines the result.

On your scratch paper, circle ¬A in both places to spot the repetition. Then read the whole expression inside the parentheses. For ¬A ∧ ¬B, both conditions have to hold, and one of them already appears before the OR. The same reasoning worked for the school chat rule. If the meeting's scheduled start time has arrived, checking the organizer's status has no effect on whether the notification goes out.

### Example 2. Absorption that becomes visible after rewriting

The absorption law takes two forms. With OR on the outside, A ∨ (A ∧ B) = A. With AND on the outside, A ∧ (A ∨ B) = A. Look at the pair of operations and check that the entire part outside the parentheses is repeated inside.

> **Example.**
>
> Simplify A ∨ ¬(¬A ∨ B). First, handle the negation of the expression in parentheses. Applying De Morgan's law gives A ∨ (¬¬A ∧ ¬B).
>
> Now use double negation, ¬¬A = A. The expression becomes A ∨ (A ∧ ¬B). Substitute ¬B for B in the absorption formula A ∨ (A ∧ B) = A. Only A remains.

> **Test trap.**
>
> In ¬(A ∨ B), the NOT applies to everything inside the parentheses. If you write ¬A ∨ ¬B, then when A = 1 and B = 0, the original expression gives 0 and the new one gives 1. To avoid this error, check the operator between the negated terms after moving the NOT signs.

## How do you check equivalence with a truth table?

Let's check the first example. Write out every combination of A and B, even though B has disappeared from the answer. For the original expression, evaluate A ∨ B first, then A ∧ (A ∨ B), and only then apply the NOT. For the simplified version, calculate ¬A directly from the A column.

| A | B | A ∨ B | A ∧ (A ∨ B) | ¬(A ∧ (A ∨ B)) | ¬A |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 |

Both result columns read 1, 1, 0, 0 from top to bottom. Compare the values within the same row because each match applies to its own set of inputs. All four combinations match, so the original and simplified expressions are equivalent. If you need help with the intermediate columns, see the [guide to logical operations and truth tables](https://www.tezzy.kz/blog/tablicy-istinnosti-informatika).

If the values differ, take the exact pair of A and B values where that happened. Substitute them into both expressions and work through the parentheses again. If recalculating removes the difference, check how you filled in the table. If the difference remains, check which rewriting step broke the equality.

## How can you remember De Morgan's laws and the absorption law?

For De Morgan's laws, say to yourself, “Negate each part, switch the operator.” For absorption, imagine covering the part in parentheses and check both possible values of the repeated condition. If that condition already determines the result in each case, you can explain why only the simplified expression remains. Try [explaining the solution in your own words using the Feynman technique](https://www.tezzy.kz/blog/metod-feynmana-dlya-zapominaniya).

## Where do you use condition simplification?

In a program, a compound condition can determine which branch runs. When you see a check like the notification example, first mark which conditions repeat and compare the original and simplified versions using the same inputs. To go further, read the [guide to branching in algorithms](https://www.tezzy.kz/blog/algoritm-eto-prostymi-slovami).

## Mini quiz

### Check yourself

**1. How do you rewrite ¬(A ∧ B) using De Morgan's law?**

- A) ¬A ∧ ¬B
- B) ¬A ∨ ¬B
- C) A ∨ B
- D) A ∧ ¬B

<details><summary>Answer</summary>

**B) ¬A ∨ ¬B** — Negate each part and change AND to OR.

</details>

**2. What does A ∨ (A ∧ ¬B) simplify to?**

- A) ¬B
- B) A ∧ ¬B
- C) A
- D) ¬A

<details><summary>Answer</summary>

**C) A** — A appears twice. The outer OR and inner AND form the pattern for absorption.

</details>

**3. The result columns differ in one row. What does that row show?**

- A) The values need to be sorted and compared again.
- B) The results differ for one set of inputs, so the expressions are not equivalent.
- C) Matching results in the other rows are enough to establish equivalence.

<details><summary>Answer</summary>

**B) The results differ for one set of inputs, so the expressions are not equivalent.** — Equivalent expressions must agree for every combination of variable values.

</details>

## How to study this topic in Tezzy

1. Open [Tezzy tests](https://www.tezzy.org/app), choose computer science, and start with the topic on the logical foundations of computers. Write out the steps for each expression on scratch paper so you can see the result of each rewrite.
2. After the test, open the AI explanations for the questions you got wrong. Find the rule that explains the correct answer and compare it with your work. Mark the first step where your result differed from the explanation and write the correct operation beside the parentheses.
3. Solve the problem again from memory and check the result for every combination of inputs if there are only a few variables. Then take another problem and try to recognize the law you need before you start calculating.

## What else should you know about this topic?

Implication, logic circuits, and half adders. In Tezzy's tests on logic circuits, use the AI explanations to check whether you read each operation correctly.

> **Study notes for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with material based on the UNT (ENT) specifications, audio, and a test right after the reading.

## Frequently asked questions

**Where do you start when simplifying a Boolean function?**

Choose a part that matches a specific law, such as a NOT before parentheses. After rewriting it, look for double negation or a repeated part in the new expression.

**When does OR change to AND when you move a NOT inside?**

When the NOT applies to the entire OR expression in parentheses. By De Morgan's law, each of the two operands gets its own NOT.

**Why can a variable disappear after simplification?**

A variable disappears if changing it has no effect on the result for any combination of the other inputs. In A ∧ (A ∨ B), B makes no difference for either value of A.

**Can you check equivalence from one row of a truth table?**

One mismatch is enough to disprove equivalence. To establish equivalence with a truth table, compare the results for every combination of inputs.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-uprostit-logicheskoe-vyrazhenie-po-informatike). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
