---
id: "beskonechno-ubyvayushchaya-progressiya"
title: "Convergent Geometric Series: Sums and Practice Problems"
description: "Learn the formula for the sum of a convergent geometric series, the condition |q| < 1, and three worked problems, including how to convert a repeating decimal to a fraction."
language: "en"
category: "math"
published: "2026-12-04"
source_url: "https://www.tezzy.kz/blog/beskonechno-ubyvayushchaya-geometricheskaya-progressiya"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["convergent geometric series", "sum of an infinite geometric series", "infinite geometric series sum formula", "infinite geometric series practice problems", "infinite geometric series quiz"]
---

# Convergent Geometric Series: Sums and Practice Problems

How can an infinite progression have a finite sum? Work through the formula, check the sign of the common ratio, and convert a repeating decimal to a fraction.

A convergent geometric series sums the terms of an infinite geometric progression with |q| < 1. Its sum is **S = b₁/(1 − q)**, where b₁ is the first term and q is the common ratio. The terms in a geometric progression are nonzero, so the full condition for this formula is **0 < |q| < 1**.

Imagine a strip of paper. Shade half of it, then half of what remains, then half of the remainder again. There is less left to shade at each step, and the total shaded length gets closer to the length of the whole strip. This is how adding infinitely many terms can give a definite result.

![The first four steps in shading the strip](https://www.tezzy.kz/blog/figures/beskonechno-ubyvayushchaya-progressiya/halves.svg)

## How Do You Find the Sum of an Infinite Geometric Series?

You get each term by multiplying the previous one by the same number q. If you know two consecutive terms, divide the later one by the earlier one to find the common ratio **q = bₙ₊₁/bₙ**. To review the basics, see the guide to [arithmetic and geometric progressions](https://www.tezzy.kz/blog/arifmeticheskaya-progressiya-formuly).

First, imagine adding only the first n terms. This gives the partial sum **Sₙ = b₁(1 − qⁿ)/(1 − q)**. When 0 < |q| < 1, each additional multiplication by q brings qⁿ closer to zero. So the factor 1 − qⁿ approaches one, and Sₙ approaches **b₁/(1 − q)**. The number the partial sums approach is the sum of the infinite series. If you’re unsure why the absolute value of the power decreases as the exponent increases, review the [rules of exponents](https://www.tezzy.kz/blog/svoystva-stepeney).

![Graph of partial sums with a negative common ratio](https://www.tezzy.kz/blog/figures/beskonechno-ubyvayushchaya-progressiya/alternating-sums.svg)

## Worked Problems on Finding the Sum

### Problem 1. Find the Sum from the First Few Terms

> **Example.**
>
> Find the sum of the infinite geometric progression 12, 6, 3, … . The first term is b₁ = 12. Divide the second term by the first to get q = 6/12 = 1/2. The ratio 3/6 gives the same result.
>
> The condition holds, since 0 < 1/2 < 1. Substitute into the formula to get S = 12/(1 − 1/2) = 12/(1/2) = 24. To check, add the terms shown: 12 + 6 + 3 = 21. The next term is 1.5, which brings the sum to 22.5.
>
> **The answer is 24.**

### Problem 2. Add Terms with Alternating Signs

> **Example.**
>
> Find the sum of the infinite geometric progression 9, −3, 1, … . Here b₁ = 9, and q = (−3)/9 = −1/3. The absolute value is |q| = 1/3, so the formula applies.
>
> Keep the sign of the common ratio: S = 9/(1 − (−1/3)) = 9/(4/3) = 27/4 = 6.75. The first two terms add up to 6, and the first three add up to 7. You can see the alternating signs in the partial sums too. Subtracting gives 6, and adding brings it back up to 7.
>
> **The answer is 27/4.**

### Problem 3. Write a Repeating Decimal as a Fraction

> **Example.**
>
> Convert 0.(27) to a fraction. The repeating block 27 gives each term in the sum: 0.(27) = 0.27 + 0.0027 + 0.000027 + … . The block moves two places to the right each time, so q = 0.01. The first term is 0.27.
>
> Substitute into the formula to get S = 0.27/(1 − 0.01) = 0.27/0.99 = 27/99 = 3/11. Check by dividing. Subtract 22 from 30 to get a remainder of 8. Subtract 77 from 80 to get a remainder of 3 again. The remainder is back to its starting value, so the digits 27 repeat.
>
> **The answer is 3/11.**

## How Can You Remember the Formula and Avoid Mistakes?

Write two lines in the margin. On the first, check the absolute value of q. On the second, write q with its sign and substitute it into 1 − q. When the problem works the other way and gives you S and q, use **b₁ = S(1 − q)**. If you prefer to solve the equation for b₁ first, review how to solve [linear equations](https://www.tezzy.kz/blog/lineynye-uravneniya).

> **Common test trap.**
>
> When q = −1, |q| equals 1, and the condition requires a value strictly less than 1. When q = −1/3, the condition holds, and the formula gives 1 − (−1/3) = 4/3. Using 1 − 1/3 gives you the sum of a different progression.

## Where Does This Topic Come Up Again?

Repeating decimals show why infinite sums are useful. To convert one to a fraction, look at how the same block of digits moves from one place value to another. Start by writing the first two terms and dividing the second by the first. The length of the repeating block determines the common ratio.

## Short Quiz on Convergent Geometric Series

### Check Your Understanding

**1. For which common ratio does an infinite geometric progression with a nonzero first term have a sum?**

- A) q = −1
- B) q = 2
- C) q = −2/3
- D) q = 1

<details><summary>Answer</summary>

**C) q = −2/3** — The absolute value of −2/3 is 2/3. It is the only option with an absolute value strictly between zero and one.

</details>

**2. What is the sum if b₁ = 10 and q = −1/4?**

- A) 40/3
- B) 8
- C) 10
- D) 40

<details><summary>Answer</summary>

**B) 8** — The denominator is 1 − (−1/4) = 5/4. Divide 10 by 5/4 to get 8.

</details>

**3. Which fraction is equal to 0.(18)?**

- A) 2/11
- B) 9/50
- C) 1/5
- D) 1/11

<details><summary>Answer</summary>

**A) 2/11** — The first term is 0.18, and the common ratio is 0.01. This gives 0.18/0.99 = 18/99 = 2/11.

</details>

## How to Study This Topic in Tezzy

1. Open [“Study Notes”](https://www.tezzy.org/app/conspects), select mathematics, and choose “Arithmetic and Geometric Progressions.” Find the relevant chapter, then open “Key Points” and the quick reference to gather the formulas before solving problems.
2. On the go, turn on the audio, which highlights the current paragraph. You can increase playback speed to 2×. If a step in the formula still seems unclear, watch the video explanation for it.
3. Open [“Progressions: Steps and Halves”](https://www.tezzy.kz/interaktivy). Watch how successively smaller halves fill the whole.
4. After the topic, answer about 30 practice questions. If the sign of q trips you up, use the [formula practice tool](https://www.tezzy.org/app/drill) to work through true-or-false flashcards.

**What else the notes cover** — numerical sequences, arithmetic progressions, reconstructing geometric progressions, inserting numbers, and terms shared by progressions.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage aligned to the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently Asked Questions

**What is the formula for the sum of a convergent geometric series?**

Divide the first term b₁ by 1 − q to get S = b₁/(1 − q). The formula applies when 0 < |q| < 1.

**Can the common ratio of a convergent geometric series be negative?**

Yes, if −1 < q < 0. For example, when q = −1/3, each multiplication changes the sign of the term and reduces its absolute value to one-third of the previous value.

**How do you find the common ratio from the first term and the infinite sum?**

Calculate q = 1 − b₁/S. Check that the absolute value of the result is strictly between zero and one.

**How do you convert a decimal that repeats immediately after the decimal point to a fraction?**

Use the number formed by the repeating digits as the numerator. In the denominator, write as many nines as there are digits in the repeating block. For example, 0.(36) = 36/99 = 4/11.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/beskonechno-ubyvayushchaya-geometricheskaya-progressiya). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
