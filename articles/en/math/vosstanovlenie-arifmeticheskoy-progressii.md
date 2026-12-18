---
id: "vosstanovlenie-arifmeticheskoy-progressii"
title: "How to find the first term and common difference of an arithmetic sequence"
description: "Find the first term and common difference of an arithmetic sequence from two terms or partial sums. Learn the formulas, check by substitution, and take a short quiz."
language: "en"
category: "math"
published: "2026-12-09"
source_url: "https://www.tezzy.kz/blog/kak-nayti-pervyy-chlen-i-raznost-progressii"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to find the first term and common difference of an arithmetic sequence", "how to find an arithmetic sequence given two terms", "how to find the common difference of an arithmetic sequence", "arithmetic sequence given two partial sums", "partial sum of an arithmetic sequence"]
---

# How to find the first term and common difference of an arithmetic sequence

Find the first term and common difference from two values or partial sums. Check your result by substituting it back into both original conditions.

To find the first term and common difference of an arithmetic sequence from two known terms, divide the difference between their values by the difference between their positions. This gives you d, the change in one step. Then work backward from either known term to the first, subtracting d for each step. If you are given two partial sums, substitute them into the sum formula and solve the system for a₁ and d.

## How do you find an arithmetic sequence from two terms?

In an arithmetic sequence, you add the same number d each time you move to the next term. There are exactly n − 1 steps from the first term to the nth term, so aₙ = a₁ + (n − 1)d. If you draw a diagram, count the gaps between marks. The same diagram will show the number of steps between the known terms and the number of steps back to the first term.

If you know aₘ and aₙ with m ≠ n, then d = (aₙ − aₘ)/(n − m). You can then find the first term using a₁ = aₘ − (m − 1)d.

> **Example with the third and eighth terms given.**
>
> Let a₃ = 7 and a₈ = 22. There are 8 − 3 = 5 steps between them. The value increased by 22 − 7 = 15, so d = 15/5 = 3.
>
> There are two steps from the first term to the third. So a₁ = 7 − 2 · 3 = 1.
>
> Check both original values. We get a₃ = 1 + 2 · 3 = 7 and a₈ = 1 + 7 · 3 = 22.
>
> **Answer** — a₁ = 1, d = 3.

![Five steps from the third term to the eighth and two back to the first.](https://www.tezzy.kz/blog/figures/vosstanovlenie-arifmeticheskoy-progressii/steps.svg)

## How do you find the first term and common difference from partial sums?

Sₙ is the sum of the first n terms. If you do not know the last term, express the sum in terms of a₁ and d as **Sₙ = n(2a₁ + (n − 1)d)/2**. Divide both sides by n to get the average of the first n terms, Sₙ/n = a₁ + (n − 1)d/2.

> **Example with the sums of the first m and first n terms given, where m ≠ n.**
>
> Write two equations for the averages.
>
> - Sₘ/m = a₁ + (m − 1)d/2.
> - Sₙ/n = a₁ + (n − 1)d/2.
>
> Subtract the first equation from the second. The first term cancels, leaving (n − m)/2 as the coefficient of d. This gives **d = 2(Sₙ/n − Sₘ/m)/(n − m)**. Substitute d into the first equation to get **a₁ = Sₘ/m − (m − 1)d/2**.
>
> The formula for a₁ gives you an immediate check of the first average. To check the second, substitute the first term you found. This gives a₁ + (n − 1)d/2 = Sₘ/m + (n − m)d/2 = Sₙ/n. Multiply the averages by m and n to recover both original sums.

Subtraction worked because the coefficient of a₁ is one in both equations. You can practice this technique with [systems of linear equations](https://www.tezzy.kz/blog/sistemy-lineynyh-uravneniy).

> **Common test mistake.**
>
> In the formula for d, subtract the values and their positions in the same order. For example, if the denominator is n − m, the numerator must be aₙ − aₘ. Before substituting, check the notation. aₙ is a single term, and Sₙ is the sum of the first n terms.

## Short quiz

### Check your understanding

**1. a₃ = 7 and a₈ = 22. What is the common difference of the sequence?**

- A) 5
- B) 3
- C) 15

<details><summary>Answer</summary>

**B) 3** — The value changed by 22 − 7 = 15 over 8 − 3 = 5 steps. So d = 15/5 = 3.

</details>

**2. An arithmetic sequence has a₁ = 30 and d = −4. What is the sum of the first eight terms?**

- A) 2
- B) 30
- C) 128

<details><summary>Answer</summary>

**C) 128** — The eighth term is 30 + (8 − 1) · (−4) = 2. The average of the first and eighth terms is (30 + 2)/2. Multiply by 8 to get 128.

</details>

**3. What is Sₙ − Sₙ₋₁ for n ≥ 2 in any arithmetic sequence?**

- A) aₙ
- B) a₁
- C) d

<details><summary>Answer</summary>

**A) aₙ** — Both sums include the same first n − 1 terms. Subtracting leaves aₙ.

</details>

For more problems on the nth term and sums, see the section on [sequences](https://www.tezzy.kz/blog/arifmeticheskaya-progressiya-formuly).

## How to study this topic in Tezzy

1. Open [“Study Guides”](https://www.tezzy.org/app/conspects), select math, and choose “Arithmetic and Geometric Sequences.” Start with the chapter on arithmetic sequences, and keep the “Key Points” section and the reference sheet handy to review after doing the problems.
2. On the go, turn on audio narration with the current paragraph highlighted and choose a comfortable speed up to 2×. If you keep forgetting to divide by two in the sum formula, watch the video explanation of the formulas and then try writing the formula from memory.
3. After studying the topic, answer about 30 self-check questions. If you mix up subscripts or parentheses, practice with the true-or-false cards in the [formula trainer](https://www.tezzy.org/app/drill).

**What else does the study guide cover?** Geometric sequences, infinite decreasing geometric sequences, repeating decimals, and nth terms of sequences.

> **Study guide for this topic** — [Tezzy](https://www.tezzy.kz/konspekty/math) covers the topic according to the UNT (ENT) specification, with audio and a quiz right after the reading.

## Frequently asked questions

**Can you find the common difference if you know only one term of an arithmetic sequence?**

One term is insufficient. For any chosen d, you can pick an a₁ that puts the known term in its given position.

**Can the common difference of an arithmetic sequence be zero?**

Yes. If two terms in different positions have the same value, d = 0 and every term equals the first.

**How do you find a term from two consecutive partial sums?**

Subtract the previous sum from the next one. For n ≥ 2, the difference Sₙ − Sₙ₋₁ equals aₙ.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-nayti-pervyy-chlen-i-raznost-progressii). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
