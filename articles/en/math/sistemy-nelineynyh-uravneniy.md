---
id: "sistemy-nelineynyh-uravneniy"
title: "Systems of Nonlinear Equations: How to Solve by Substitution"
description: "Learn to solve systems of nonlinear equations by substitution, find when a line is tangent to a parabola, and recover coordinates from their sum and product."
language: "en"
category: "math"
published: "2026-12-03"
source_url: "https://www.tezzy.kz/blog/sistemy-nelineynyh-uravneniy"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["systems of nonlinear equations", "solving nonlinear systems by substitution", "intersection of a line and a parabola", "symmetric systems of equations", "systems of equations with a sum and product"]
---

# Systems of Nonlinear Equations: How to Solve by Substitution

Learn how to check whether a line is tangent to a parabola and recover the solutions of a symmetric system from the sum and product.

If a system of nonlinear equations includes a linear equation, start your substitution there. Solve it for one variable and substitute the expression into the other equation. Find all the roots, calculate the second coordinate for each, and check each pair in both original equations. In a symmetric system, it helps to express the conditions in terms of the sum and product of the variables.

In a nonlinear system, at least one equation is nonlinear. You can practice substitution first with a [system of linear equations](https://www.tezzy.kz/blog/sistemy-lineynyh-uravneniy).

## How do you find where a line and a parabola intersect?

Suppose the line is given by y = mx + n and the parabola by y = αx² + βx + γ, where α ≠ 0. At a point they share, the right-hand sides are equal. Move mx + n to the left to get a quadratic equation.

**αx² + (β − m)x + γ − n = 0**

> **Example: What happens when the line is tangent?**
>
> Suppose substitution gives a discriminant of zero. The [quadratic formula](https://www.tezzy.kz/blog/kvadratnoe-uravnenie-formula) shows that there is one root x. To find the second coordinate of the point of tangency, substitute this x into y = mx + n. Substituting into the parabola’s equation gives the same y because you found x by setting the right-hand sides equal.

Here D is the discriminant of the quadratic equation. When D > 0, the line and parabola share two points. When D < 0, they share none.

![A line and a parabola with a positive, zero, and negative discriminant.](https://www.tezzy.kz/blog/figures/sistemy-nelineynyh-uravneniy/line-parabola.svg)

## How do you solve a symmetric system using the sum and product?

A symmetric system stays the same when you swap x and y. Define **S = x + y** and **P = xy**. To express the sum of squares, think about expanding the square of the sum. Besides the squares, the expansion contains two identical products xy. Subtract them to get **x² + y² = S² − 2P**. You can use the [algebraic identities](https://www.tezzy.kz/blog/formuly-sokrashchennogo-umnozheniya) to recall this step.

Find x and y as the roots of **t² − St + P = 0**. This is the equation you get by expanding (t − x)(t − y) = 0.

> **Example: The system x² + y² + x + y = 18 and xy = 6.**
>
> Set P = 6. After substitution, the first equation becomes S² − 12 + S = 18. Move everything to the left to get S² + S − 30 = 0. This factors as (S − 5)(S + 6) = 0, so S = 5 or S = −6.
>
> For S = 5, the equation t² − 5t + 6 = 0 has roots 2 and 3. For S = −6, we get t² + 6t + 6 = 0. Completing the square gives (t + 3)² = 3, with roots −3 + √3 and −3 − √3. Each set of roots can be ordered in two ways.
>
> Check the pairs in both equations. For (2; 3) and (3; 2), the sum of the squares is 4 + 9 = 13, the sum of the coordinates is 5, and the product is 6. For (−3 + √3; −3 − √3) and the pair with the coordinates reversed, the sum of the squares is 24, the sum of the coordinates is −6, and the product is 9 − 3 = 6. The first equation also holds in both cases, since 13 + 5 = 18 and 24 − 6 = 18.
>
> **Answer.** (2; 3), (3; 2), (−3 + √3; −3 − √3), and (−3 − √3; −3 + √3).

![Two solution pairs with roots 2 and 3.](https://www.tezzy.kz/blog/figures/sistemy-nelineynyh-uravneniy/sum-product.svg)

> **Common Test Mistake.**
>
> For each pair of values S and P, check the discriminant S² − 4P. If it is negative, there are no real coordinates. If it is zero, you get one pair with equal coordinates.

## Quick Quiz

### Check Your Understanding

**1. How many points do the line y = mx + n and the parabola share if substitution gives D = 0?**

- A) None
- B) One
- C) Two
- D) Infinitely many

<details><summary>Answer</summary>

**B) One** — The quadratic equation gives one value of x. The line gives a unique value of y for that x.

</details>

**2. Which expression equals the sum of the squares of x and y?**

- A) S²
- B) S² + 2P
- C) S² − 2P
- D) S² − 4P

<details><summary>Answer</summary>

**C) S² − 2P** — Expanding (x + y)² gives x² + 2xy + y². Subtracting 2P = 12 from S² = 25 gives 13.

</details>

**3. Which pairs have a sum of 5 and a product of 6?**

- A) Only (2; 3)
- B) Only (3; 2)
- C) (2; 3) and (3; 2)
- D) (5; 6) and (6; 5)

<details><summary>Answer</summary>

**C) (2; 3) and (3; 2)** — 2 + 3 = 5 and 2 · 3 = 6. Swapping the numbers preserves the sum and product.

</details>

## How to study this topic in Tezzy

1. Open [Study Notes](https://www.tezzy.org/app/conspects), choose math, and open “Systems of Linear Equations in Two Variables.” Start with “Key Points,” then open the chapter on nonlinear systems. Keep the reference sheet handy as you solve the next example.
2. On the go, listen to the audio at a comfortable speed of up to 2×. The highlighted paragraph helps you find the explanation you were listening to. At home, watch the video explaining the formulas and pause before the substitution to try that step yourself.
3. After the topic, work through around 30 self-check questions. If you mix up the signs, open the [formula trainer](https://www.tezzy.org/app/drill) with true-or-false flashcards and write down the formulas you got wrong.

### What else the study notes cover

Factoring, homogeneous systems, two circles, rational systems, and systems with absolute values.

> **Study notes on this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with content aligned to the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently Asked Questions

**How do you start solving a nonlinear system by substitution?**

If the linear equation already gives one variable in terms of the other, substitute it directly into the other equation. Otherwise, solve for a variable with a nonzero coefficient first.

**How can you tell whether a line is tangent to a parabola?**

For a line of the form y = mx + n, set its right-hand side equal to the expression for y on the parabola. A zero discriminant in the resulting quadratic equation means there is one point in common.

**When should you list both orderings in a symmetric system?**

If t² − St + P = 0 gives two distinct real roots, both coordinate orders work.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/sistemy-nelineynyh-uravneniy). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
