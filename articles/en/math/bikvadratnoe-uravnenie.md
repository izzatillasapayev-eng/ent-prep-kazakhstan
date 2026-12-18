---
id: "bikvadratnoe-uravnenie"
title: "Biquadratic Equations: How to Solve Them by Substitution"
description: "Solve a biquadratic equation with the substitution t = x². Two examples show how to discard negative values of t, go back to x, and count the roots."
language: "en"
category: "math"
published: "2026-12-08"
source_url: "https://www.tezzy.kz/blog/bikvadratnoe-uravnenie-zamena-peremennoy"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["biquadratic equation", "biquadratic equation worked examples", "solving biquadratic equations by substitution", "how to find the roots of a biquadratic equation", "how many roots does a biquadratic equation have"]
---

# Biquadratic Equations: How to Solve Them by Substitution

Replace x² with t, solve the quadratic equation, and go back to x. Two examples show why the number of roots changes when you substitute back.

To solve a biquadratic equation, make the substitution t = x² ≥ 0. This gives you a quadratic equation in t. Find its roots, discard any negative values of t, and go back to x. One positive value of t gives two roots of the original equation, while zero gives one.

## Why does replacing x² with t work?

A biquadratic equation has the form **ax⁴ + bx² + c = 0**, where a ≠ 0. Look closely at the highest power: x⁴ = (x²)². If you call the inner square t, x⁴ becomes t² and x² becomes t. The coefficients and the constant term stay the same.

In your notebook, write **at² + bt + c = 0** on a new line with the condition t ≥ 0 beside it. You can find the values of t by factoring or using the discriminant. To solve using the discriminant, review the [quadratic formula](https://www.tezzy.kz/blog/kvadratnoe-uravnenie-formula).

### How do you go back to x?

For each admissible value of t, solve x² = t. When t > 0, substituting back gives **x = ±√t**. Both signs work because opposite numbers have the same square. Write down both values even if √t remains in the answer.

When t = 0, there is one root, x = 0. When t < 0, x² = t has no real solutions. Count the roots of the original equation after you substitute back.

## How do you solve biquadratic equations? Worked examples

### Two positive values of t

> **Example.**
>
> Solve x⁴ − 5x² + 4 = 0.
>
> 1. Substituting t = x² gives t² − 5t + 4 = 0.
> 2. The left-hand side factors as (t − 1)(t − 4). Both values, t = 1 and t = 4, are admissible.
> 3. From x² = 1 we get x = ±1, and from x² = 4 we get x = ±2. To check, substitute 1 and 4 for x² in the original equation one at a time. In both cases, the left-hand side equals zero regardless of the sign of x.
>
> **Answer** — four distinct roots: −2, −1, 1, and 2.

![Two values of t on the parabola correspond to four roots.](https://www.tezzy.kz/blog/figures/bikvadratnoe-uravnenie/back-substitution.svg)

### One value of t is negative

> **Example.**
>
> Suppose the quadratic equation after substitution gives two roots t₁ < 0 < t₂. Go back to the original variable. No real x satisfies x² = t₁. For x² = t₂, you get two solutions with opposite signs.
>
> **Answer** — x = −√t₂ and x = √t₂.

The negative root in x is valid because squaring −√t₂ gives the positive value t₂. Check the condition t ≥ 0 before substituting back.

## Which mistakes are easy to spot before checking your answer?

> **Test trap.**
>
> After solving for t, check which letter appears on the “Answer” line. If it still says t, finish by substituting back. For positive t, check both signs in front of √. If the same value of t appears twice, solve the corresponding equation x² = t once.

Get into the habit of writing a column for “t → sign → x.” Put a dash next to each negative t, write a single zero next to zero, and list a pair next to each positive value. This makes it easier to spot a missing minus sign and count the distinct roots right away.

## Where else can you use substitution?

If the same expression in parentheses appears repeatedly in an equation, you can also represent it with one letter. Any restriction on the new variable depends on the expression inside the parentheses. [Special product formulas](https://www.tezzy.kz/blog/formuly-sokrashchennogo-umnozheniya) help you recognize a squared expression in expanded form. The [properties of powers and roots](https://www.tezzy.kz/blog/svoystva-stepeney) come in handy when substituting back.

## Check your understanding

### Check your understanding

**1. What does x⁴ become when you substitute t = x²?**

- A) t
- B) t²
- C) t⁴

<details><summary>Answer</summary>

**B) t²** — The fourth power is the square of the square, so x⁴ = (x²)² = t².

</details>

**2. Which roots in x does t = 9 give when you use t = x²?**

- A) Only 3
- B) Only −3
- C) −3 and 3
- D) −9 and 9

<details><summary>Answer</summary>

**C) −3 and 3** — Substituting back gives x² = 9. The squares of −3 and 3 both equal 9.

</details>

**3. How many distinct roots in x are there if one root in t is zero and the other is negative?**

- A) One
- B) Two
- C) Three
- D) None

<details><summary>Answer</summary>

**A) One** — From t = 0 you get x = 0. Discard the negative t because x² ≥ 0.

</details>

## How to study this topic in Tezzy

1. Open [Study Notes in Tezzy](https://www.tezzy.org/app/conspects), choose mathematics, and find “Linear Equations.” Start with the chapter on quadratic equations. Check the order of the steps in the section on substitution. The formula for substituting back is in the quick reference.
2. Play the audio on your way to school. The current paragraph is highlighted, and you can increase the speed up to 2×. If you have trouble solving the equation in t, watch the video on how the number of roots of a quadratic equation relates to the graph of a parabola.
3. After the topic, answer the self-check questions. There are about 30. If you get stuck on a sign or a power, practice the formulas with the true-or-false cards in the [formula drill](https://www.tezzy.org/app/drill), then solve the whole problem again.

## What else the study notes cover

Linear equations, parameters and absolute value, Vieta’s theorem, and rational equations with fractions.

> **Study notes on this topic** — [Tezzy](https://www.tezzy.kz/konspekty/math) covers the topic from the UNT (ENT) specification, with audio and a quiz right after the reading.

## Frequently asked questions

**Can a biquadratic equation have exactly three distinct roots?**

Yes. This happens when the equation in t gives zero and one positive number. Going back to x gives zero and a pair of opposite roots.

**What does a negative discriminant for the equation in t mean?**

In this case, the quadratic equation in t has no real roots. So no real value of x works.

**How can you check a pair of opposite roots?**

Substitute the square of either root for x² in the original equation. Opposite numbers have the same square, so the same check works for both signs.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/bikvadratnoe-uravnenie-zamena-peremennoy). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
