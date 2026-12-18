---
id: "trigonometricheskie-uravneniya"
title: "Trigonometric Equations: How to Solve Them Without Missing Roots"
description: "A clear guide to trigonometric equations, with formulas for sin x = a and cos x = a, two families of solutions, and two worked examples with checks."
language: "en"
category: "math"
published: "2026-07-16"
source_url: "https://www.tezzy.kz/blog/trigonometricheskie-uravneniya"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["trigonometric equations", "how to solve trigonometric equations", "sin x = a", "trigonometric equation formulas", "trigonometric equation examples", "basic trigonometric equations"]
---

# Trigonometric Equations: How to Solve Them Without Missing Roots

We'll solve basic trigonometric equations, write out every family of solutions, and learn to pick the answers that fall within a given interval.

Solving a trigonometric equation means writing down **all the roots that repeat periodically**. For sin x = a, first check that |a| ≤ 1, then find the principal value and add the periodic term. Forgetting the period or the second family of roots is the most common way to turn an almost correct solution into an incomplete answer.

Picture the unit circle. A horizontal line at the right height usually crosses it at two points. The angles at those points have the same sine. After a full turn, you're back at the same points, so the answer consists of families of values.

## What formulas do you need for basic trigonometric equations?

In a **trigonometric equation**, a variable appears inside a trigonometric function. In the simplest case, the equation is already in the form sin x = a or cos x = a.

For sine:

sin x = a ⇔ x = (−1)ⁿ arcsin a + πn, where n ∈ ℤ and |a| ≤ 1.

You can write the same solution as two families:

- x = arcsin a + 2πn;
- x = π − arcsin a + 2πn.

For cosine:

cos x = a ⇔ x = ± arccos a + 2πn, where n ∈ ℤ and |a| ≤ 1.

If you've forgotten the common values, start by reviewing the [basic trigonometry formulas](https://www.tezzy.kz/blog/trigonometriya-formuly). Focus on spotting the starting angle and the step between successive roots in the formula. That matters more than memorizing the line by rote.

> **Test trap.**
>
> arcsin a gives only the principal value. If you stop after calculating the arcsine, you'll miss an infinite family of roots.

## How do you solve trigonometric equations step by step?

Follow these five steps:

1. Isolate one trigonometric function.
2. For sine or cosine, check that the right-hand side is between −1 and 1.
3. Look up the value of the inverse function.
4. Substitute it into the general formula and be sure to specify n ∈ ℤ.
5. If you're given an interval, find the general solution first and then pick the roots that fit.

Keep the steps in order. If you start picking roots before writing the general formula, it's easy to spot one familiar angle and forget its symmetric partner.

## Example 1: How do you solve 2 cos x − √3 = 0?

> **Example.**
>
> Move the constant to the other side and divide both sides by 2:
>
> 2 cos x − √3 = 0
>
> 2 cos x = √3
>
> cos x = √3/2
>
> The table gives arccos(√3/2) = π/6. Substitute this into the cosine formula:
>
> x = ±π/6 + 2πn, n ∈ ℤ.
>
> Let's check both branches by hand. At x = π/6, cosine equals √3/2, so the left-hand side is √3 − √3 = 0. At x = −π/6, cosine has the same value. Adding 2πn leaves that value unchanged.

Keep the ± sign here because it represents both families. Writing only π/6 + 2πn gives half the solution.

## Example 2: How do you solve sin x = −√2/2 and pick the roots in the interval?

> **Example.**
>
> The principal value is:
>
> arcsin(−√2/2) = −π/4.
>
> The general formula gives:
>
> x = (−1)ⁿ(−π/4) + πn, or x = (−1)ⁿ⁺¹π/4 + πn, n ∈ ℤ.
>
> To pick the roots in [0; 2π), it's easier to use the two families:
>
> - x = −π/4 + 2πn gives 7π/4 when n = 1;
> - x = π − (−π/4) + 2πn = 5π/4 + 2πn gives 5π/4 when n = 0.
>
> So the roots in [0; 2π) are 5π/4 and 7π/4. Both have sine −√2/2. The left endpoint is included, but 0 does not satisfy the equation, and 2π lies outside the interval.

Picking roots from a family is similar to working with intervals in general. If this step confuses you, review the [interval method](https://www.tezzy.kz/blog/metod-intervalov). The habit of marking endpoints carefully helps here too.

## How can you remember both families without missing roots?

Draw a circle and a horizontal line. The two intersections give you the two sine families, and a full turn gives you the term 2πn. For cosine, picture a vertical line. The angles are mirror images across the horizontal axis, which gives you the ± sign.

Then cover the formula and reconstruct it from your drawing. This is [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie). It shows you where you're getting stuck faster than rereading the answer.

> Write the general solution first, then pick the roots in the interval. The order matters.

## Where will you see this topic again?

A basic trigonometric equation is often the final step after factoring, making a substitution, or reducing an expression to a single function. The same skill of isolating the basic form, solving it, and checking the restrictions also helps with [exponential equations](https://www.tezzy.kz/blog/pokazatelnye-uravneniya).

> **Tip.**
>
> If you want to divide by sin x or cos x as you rearrange an equation, first check separately what happens when the divisor is zero. Otherwise, you could lose a whole family of roots.

## Short quiz

### Check your understanding

**1. What should you check first for the equation sin x = a?**

- A) That a is positive
- B) That |a| ≤ 1
- C) That a is an integer
- D) That x lies in [0; 2π)

<details><summary>Answer</summary>

**B) That |a| ≤ 1** — Sine takes values only from −1 to 1.

</details>

**2. Which is the complete solution to cos x = √3/2?**

- A) x = π/6
- B) x = π/6 + 2πn
- C) x = ±π/6 + 2πn, n ∈ ℤ
- D) x = ±π/6 + πn, n ∈ ℤ

<details><summary>Answer</summary>

**C) x = ±π/6 + 2πn, n ∈ ℤ** — Cosine gives two symmetric families and repeats every 2π.

</details>

**3. What roots does sin x = −√2/2 have in [0; 2π)?**

- A) π/4 and 3π/4
- B) 5π/4 and 7π/4
- C) 3π/4 and 5π/4
- D) Only 7π/4

<details><summary>Answer</summary>

**B) 5π/4 and 7π/4** — Sine is negative on the lower half of the circle. Keep both points.

</details>

## What else does the study guide cover?

The guide also covers equations equating values of the same trigonometric function, reduction to a single function, homogeneous equations, the auxiliary angle method, the universal trigonometric substitution, and radical equations.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with content aligned to the UNT (ENT) specification, audio, and a quiz right after the reading.

## Frequently asked questions

**How do you solve basic trigonometric equations?**

Rearrange the equation so a function equals a number, check that the right-hand side is in the allowed range, and write the general formula. Then substitute the value from the table and check that you've included every family of roots.

**How many roots does sin x = a have?**

If |a| > 1, there are no roots. If |a| ≤ 1, the solutions repeat periodically and are written using a general formula with an integer n.

**Why does sin x = a give two families of roots?**

Over one full period, sine usually takes the same value at two points. These points repeat every 2π, so it's convenient to write them as two families.

**How can you avoid missing roots of a trigonometric equation?**

Before dividing by an expression that might be zero, check that case separately. When picking roots within an interval, write out both families and check each endpoint.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/trigonometricheskie-uravneniya). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
