---
id: "irracionalnye-uravneniya"
title: "Radical equations: how to solve them and check your solutions"
description: "Solve equations with one or two radicals. Two worked examples cover finding the domain, checking signs before squaring, and substituting your answers."
language: "en"
category: "math"
published: "2026-12-01"
source_url: "https://www.tezzy.kz/blog/kak-reshat-irracionalnye-uravneniya"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["radical equations", "how to solve radical equations", "square root equations", "worked examples of radical equations", "checking solutions to radical equations"]
---

# Radical equations: how to solve them and check your solutions

Two examples show how to isolate a radical, when you can square both sides, and how to use substitution to rule out an extraneous solution.

To solve a radical equation with square roots, write down the domain, isolate one radical, and check the sign of the other side. Then square both sides. If there is still a variable under a radical sign, repeat these steps and finally substitute the values you found into the original equation.

A radical equation has a variable under a radical sign. Squaring loses sign information. If one side equals U and the other equals −U, their squares will be equal. That’s why you should check the values you find after squaring in the original equation.

## How do you solve an equation with one radical?

When a ≥ 0, the square root √a is nonnegative and (√a)² = a. If the left side is a square root, the right side must also be nonnegative.

**√(f(x)) = g(x) ⇔ f(x) = (g(x))² and g(x) ≥ 0.**

The symbol ⇔ means the equivalence works both ways. The equation f(x) = g²(x) guarantees that the expression under the radical is nonnegative. The condition g(x) ≥ 0 lets you recover the original value of the right side from its square. The domain answers a different question: for which values of x are both sides defined?

> **Example: One radical and two possible solutions.**
>
> Solve √(2x − 1) = x − 2. For the domain, you need 2x − 1 ≥ 0, so x ≥ 1/2. The left side is nonnegative, so also require x − 2 ≥ 0. Together, these conditions give x ≥ 2.
>
> Square both sides on this interval. From 2x − 1 = (x − 2)², you get x² − 6x + 5 = 0, or (x − 1)(x − 5) = 0. The possible solutions are 1 and 5. At x = 1, the sign condition fails: the left side is √1 = 1 and the right side is 1 − 2 = −1.
>
> At x = 5, the left side is √(2 · 5 − 1) = √9 = 3 and the right side is 5 − 2 = 3. **The answer is x = 5.**

![The graphs intersect at x = 5.](https://www.tezzy.kz/blog/figures/irracionalnye-uravneniya/one-radical.svg)

If the factors aren’t obvious after rearranging, review the methods for solving [quadratic equations](https://www.tezzy.kz/blog/kvadratnoe-uravnenie-formula).

## How do you solve an equation with two radicals?

When there are two radicals on the left, try moving one to the right. After expanding the square, one radical usually remains in the cross term. Isolate it, check the signs again, and only then square both sides a second time.

> **Example: Two radicals and two rounds of squaring.**
>
> Solve √(x + 5) + √x = 5. You need both x + 5 ≥ 0 and x ≥ 0, so the domain is x ≥ 0.
>
> Keep √(x + 5) on the left. The right side is now 5 − √x, so you need 5 − √x ≥ 0 before squaring. Taking the domain into account gives 0 ≤ x ≤ 25.
>
> Square both sides to get x + 5 = 25 − 10√x + x. Subtract x from both sides and rearrange the terms. From 10√x = 20, you get √x = 2.
>
> Before squaring again, check that √x is defined for x ≥ 0 and that 2 ≥ 0. The result is x = 4, which lies in the interval from 0 to 25. Substitute it into the original equation: √(4 + 5) + √4 = 3 + 2 = 5. **The answer is x = 4.**

The term −10√x in (5 − √x)² comes from twice the product of 5 and −√x. If you miss a term at this step, review the [algebraic identities for expanding products](https://www.tezzy.kz/blog/formuly-sokrashchennogo-umnozheniya).

## Which mistakes lead to extraneous solutions?

> **Test trap.**
>
> In the first example, both sides are defined at x = 1, but they have different signs. The domain tells you whether an expression can be evaluated. The sign condition tells you whether it can equal a square root.
>
> If you see the square root of a square, use √(a²) = |a|. When a is negative, the absolute value keeps the square root nonnegative. Review the [properties of powers and roots](https://www.tezzy.kz/blog/svoystva-stepeney) if you lose track of the sign at this step.

Before each round of squaring, check the signs of both sides on the line you’re working with. At the end, return to the original equation and substitute your value where the radicals are still present.

## Where else can you use this method?

In a system of equations with radicals, you can sometimes express one variable in terms of the other and get a familiar equation with one radical. After solving it, find the second variable and substitute the resulting pair into both original equations.

## Mini-quiz

### Check your understanding

**1. What condition must you check for the right side of √(2x − 1) = x − 2 before squaring?**

- A) x ≥ ½
- B) x ≥ 2
- C) x ≤ 2
- D) x > 2

<details><summary>Answer</summary>

**B) x ≥ 2** — The square root is nonnegative, so x − 2 ≥ 0. The value 2 satisfies the sign condition.

</details>

**2. What is the solution to √(x + 5) + √x = 5?**

- A) x = 0
- B) x = 5
- C) x = 4
- D) No solutions

<details><summary>Answer</summary>

**C) x = 4** — After squaring √(x + 5) = 5 − √x, you get √x = 2. At x = 4, the original sum equals √9 + √4 = 3 + 2 = 5.

</details>

**3. What is √(a²) when a < 0?**

- A) a
- B) −a
- C) 0

<details><summary>Answer</summary>

**B) −a** — √(a²) = |a|. When a < 0, the absolute value equals −a.

</details>

## How to study this topic in Tezzy

1. Open [Study Notes](https://www.tezzy.org/app/conspects), choose math, and find the section on radical equations. Start with Key Points, then find the chapter that explains the step you’re stuck on. Check the quick-reference guide before you try the next problem.
2. On the go, turn on audio playback, which highlights the current paragraph. You can adjust the speed up to 2×. When you get back to your notebook, watch the video explanation for the formula and try writing the sign condition yourself.
3. Answer the questions at the end of the topic. There are about 30. If you often mix up the properties of radicals, practice with true-or-false cards in the [formula trainer](https://www.tezzy.org/app/drill). Then try the problem that gave you an extraneous solution again.

**What else the study notes cover.** Substitution, radicals in fractions, nested radicals, and finding the number of solutions from a graph.

> **Study notes on this topic** are available in [Tezzy](https://www.tezzy.kz/konspekty/math), with material aligned to the UNT (ENT) specification, audio, and a quiz right after the reading.

## Frequently asked questions

**What is a radical equation?**

In a radical equation, the variable appears under a radical sign. In √(2x − 1) = x − 2, it appears in the expression 2x − 1 under the square root.

**When can you square both sides of a radical equation?**

If both sides are defined and nonnegative, squaring gives an equivalent equation. Keep the conditions that make this valid until you’ve checked your answer.

**How can you tell if a solution is extraneous?**

Substitute the value you found into the original equation. If either side is undefined or the two sides have different values, rule it out.

**What should you do if a radical remains after squaring?**

Isolate the radical on one side of the equation. Check the domain and the sign of the other side before squaring again.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-reshat-irracionalnye-uravneniya). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
