---
id: "kvadratnye-uravneniya"
title: "Quadratic Equations: The Discriminant, the Quadratic Formula, and Vieta’s Formulas"
description: "Learn how to solve quadratic equations using the discriminant and Vieta’s formulas. Includes three worked examples with answers, an explanation of incomplete quadratic equations, and a short quiz."
language: "en"
category: "math"
published: "2026-12-01"
source_url: "https://www.tezzy.kz/blog/kvadratnoe-uravnenie-formula"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["quadratic equation", "discriminant formula", "Vieta’s formulas", "quadratic formula", "how to solve quadratic equations", "incomplete quadratic equation"]
---

# Quadratic Equations: The Discriminant, the Quadratic Formula, and Vieta’s Formulas

How the sign of the discriminant tells you how many roots there are, when Vieta’s formulas come in handy, and why you can’t divide the equation by x.

A quadratic equation has the form ax² + bx + c = 0, where a ≠ 0. To find out how many real roots it has, calculate the discriminant D = b² − 4ac. Its sign tells you whether to look for two roots, one root, or conclude that there are no real roots.

## How do you solve a quadratic equation using the discriminant?

First, rearrange the equation so that there is a zero on the right. Then a is the leading coefficient of x², b is the coefficient of x, and c is the constant term. Include the sign of each coefficient. If x² disappears after simplification, check whether you can solve the problem as a [linear equation](https://www.tezzy.kz/blog/lineynye-uravneniya).

1. Write down a, b, and c and substitute them into D = b² − 4ac. If b is negative, put it in parentheses before squaring it.
2. Check the sign of D. If D > 0, there are two distinct real roots. If D = 0, there is one double root. If D < 0, there are no real roots.
3. If D ≥ 0, use the formula x₁,₂ = (−b ± √D)/(2a). If D is positive, calculate the result separately for the plus and minus signs. If D = 0, both signs give the same value x = −b/(2a).
4. Substitute the values you found into the original equation. If you obtained your equation by rearranging another one, check your answers in the equation you were originally given.

Where does the formula come from? Completing the square reduces the equation to (2ax + b)² = D. Now you can see why the sign of D matters. A square can be positive or zero. If it is positive, the expression 2ax + b has two possible values with the same absolute value and opposite signs. That’s where the ± in the formula comes from. To see how to get the square, review the [special product formulas](https://www.tezzy.kz/blog/formuly-sokrashchennogo-umnozheniya).

> **Example.**
>
> **Example 1. Solve 3x² − 5x − 2 = 0.**
>
> Here a = 3, b = −5, c = −2. We get D = (−5)² − 4·3·(−2) = 25 + 24 = 49. The square root of 49 is 7, and the denominator 2a is 6.
>
> With the plus sign, we get (5 + 7)/6 = 2. With the minus sign, we get (5 − 7)/6 = −1/3. Checking by substitution gives 12 − 10 − 2 = 0 and 1/3 + 5/3 − 2 = 0.
>
> **Answer:** 2 and −1/3.

## How do you solve incomplete quadratic equations?

In an incomplete quadratic equation, b or c is zero. See which term is missing and simplify the left-hand side. If you are left with ax² = 0, there is one root, x = 0. If you are left with ax² + c = 0, you get x² = −c/a. If −c/a > 0, write x = ±√(−c/a). If the right-hand side is negative, there are no real roots. If you’re unsure when to use ±, review [powers and roots](https://www.tezzy.kz/blog/svoystva-stepeney).

> **Example.**
>
> **Example 2. Solve 4x² + 12x = 0.**
>
> Factor out the common factor x. This gives x(4x + 12) = 0. The product is zero when x = 0 or 4x + 12 = 0. In the second case, we get x = −3. Substituting zero gives 0 + 0 = 0, and when x = −3, the left-hand side equals 36 − 36 = 0.
>
> **Answer:** 0 and −3.

## How do you find roots using Vieta’s formulas?

If real roots exist, Vieta’s formulas relate them to the coefficients. Their sum is S = x₁ + x₂ = −b/a, and their product is P = x₁x₂ = c/a. To see why, write the trinomial as a(x − x₁)(x − x₂). When you expand the brackets, both roots contribute to the terms containing x. To get the constant term, multiply the two numbers in the brackets and include the factor a.

![How the roots determine the coefficients b and c.](https://www.tezzy.kz/blog/figures/kvadratnye-uravneniya/vieta.svg)

The converse lets you work from the coefficients to the roots. If you find two numbers with the required sum and product, those are the roots. When you can spot the pair right away, this saves you some calculation.

> **Example.**
>
> **Example 3. Solve x² + 2x − 15 = 0.**
>
> We need two numbers with a sum of −2 and a product of −15. The numbers −5 and 3 work because −5 + 3 = −2 and (−5)·3 = −15. Substituting them gives 25 − 10 − 15 = 0 and 9 + 6 − 15 = 0.
>
> **Answer:** −5 and 3.

## How can you remember the formulas and avoid mistakes?

Cover the formulas and write two lines from memory. On the first line, write the discriminant and its three possible signs. On the second, write “sum” and “product” and recall the corresponding Vieta formulas. Uncover the formulas and check where you put the minus sign. Then go back to the first example and try repeating just the substitution step.

> **Common test trap.**
>
> Put the entire numerator in parentheses in the quadratic formula. Both −b and √D are divided by 2a. In Vieta’s formulas, reverse the sign of b when finding the sum and keep the sign of c when finding the product. If the constant term is zero, factor out x. Dividing by x will lose the root x = 0.

## Where will you see quadratic equations again?

On a graph, the roots are the x-coordinates of the points where the parabola meets the x-axis. If it just touches the axis, there is one point. If it crosses the axis, there are two points. Try sketching all three cases, including a parabola that never meets the axis, and label each sketch with the sign of the discriminant.

![Parabolas cross the x-axis, touch it, or stay above it.](https://www.tezzy.kz/blog/figures/kvadratnye-uravneniya/discriminant.svg)

## Short quiz

### Check your understanding

**1. What is the discriminant of 2x² − 3x − 2 = 0?**

- A) −7
- B) 25
- C) 9
- D) 16

<details><summary>Answer</summary>

**B) 25** — Square −3 and subtract 4·2·(−2). This gives 9 + 16 = 25.

</details>

**2. How many distinct real roots does x² − 8x + 16 = 0 have?**

- A) None
- B) One
- C) Two
- D) Four

<details><summary>Answer</summary>

**B) One** — D = 64 − 64 = 0. Both signs in the formula give x = 8/2 = 4.

</details>

**3. Which pair gives the roots of x² − x − 12 = 0?**

- A) −4 and 3
- B) 2 and −6
- C) 4 and −3
- D) 4 and 3

<details><summary>Answer</summary>

**C) 4 and −3** — The sum must be 1 and the product must be −12. The numbers 4 and −3 meet both conditions.

</details>

## How to study this topic in Tezzy

1. Open [“Study Notes”](https://www.tezzy.org/app/conspects), select Mathematics, and find the topic on quadratic equations. Look through the chapter and the “Key Points” section. Go back to the study guide once you’ve written out the formulas from memory.
2. Listen to the audio on the go. The current paragraph is highlighted, and you can increase playback speed to 2×. When you have time to sit down with a notebook, open the video explanations of the formulas and work through the calculations yourself.
3. Open [“Parameters: How Many Roots?”](https://www.tezzy.kz/interaktivy) and practice finding how the number of roots depends on the parameter.
4. Answer the roughly 30 review questions at the end of the topic. If you keep getting the signs wrong, do a round of true-or-false flashcards in the [formula trainer](https://www.tezzy.org/app/drill).

## What else the study notes cover

Biquadratic equations, substitution, and expressions involving roots are covered in the [mathematics study notes](https://www.tezzy.kz/konspekty/math).

> **Study notes on this topic** — on [Tezzy](https://www.tezzy.kz/konspekty/math), with material based on the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**What do you do if a quadratic equation has a number on the right-hand side?**

Move the number to the left-hand side with the opposite sign and combine like terms. Then write down the coefficients of x² and x and the constant term.

**Can you use the discriminant formula for an incomplete quadratic equation?**

Yes, if a ≠ 0. Substitute zero for the missing coefficient b or c. If you can immediately see a common factor of x, factoring it out is usually faster.

**How do you account for a double root in Vieta’s formulas?**

If D = 0, there is only one root value. Substitute it for both x₁ and x₂ in Vieta’s sum and product formulas.

**What if you can’t find the roots using Vieta’s formulas?**

Calculate the discriminant, and if D ≥ 0, use the quadratic formula. You can then check your results using Vieta’s sum and product.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kvadratnoe-uravnenie-formula). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
