---
id: "uravnenie-pryamoy-v-prostranstve"
title: "Equation of a line in 3D: How to find it from two points"
description: "Write the equation of a line in 3D from two points. Two examples show when to write three fractions and how to handle a zero vector component."
language: "en"
category: "math"
published: "2026-12-11"
source_url: "https://www.tezzy.kz/blog/uravnenie-pryamoy-v-prostranstve"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["equation of a line in 3D", "parametric and symmetric equations of a line in 3D", "equation of a line through two points", "direction vector from two points", "symmetric equation of a line with a zero denominator"]
---

# Equation of a line in 3D: How to find it from two points

Go from the coordinates of two points to the parametric and symmetric equations of a line. Two examples with checks and a short quiz.

To write the equation of a line in 3D through two distinct points A and B, use A as the starting point and subtract its coordinates from those of B. This gives you a direction vector. Add each component of that vector to the corresponding coordinate of A after multiplying the component by the same parameter t. This gives you a parametric form that works even when a vector component is zero.

Imagine a diagram with two marks fixed on a taut string. The first mark gives you a starting point, and moving from the first to the second shows you how to travel along the string. If you imagine extending the string in both directions, you can use that same direction to describe the entire line.

## How do you write the parametric equation of a line from two points?

Write A(x₁; y₁; z₁) and B(x₂; y₂; z₂) one below the other. For each coordinate, use the rule “end minus start.” For a refresher, see [how to find a vector's components from two points](https://www.tezzy.kz/blog/vektory-formuly-koordinaty).

AB⃗(x₂ − x₁; y₂ − y₁; z₂ − z₁)

Use A as M₀(x₀; y₀; z₀) and AB⃗ as the direction vector a⃗(a₁; a₂; a₃). A direction vector of a line is any nonzero vector that lies along the line or is parallel to it. For two distinct points, at least one component of AB⃗ is nonzero.

**Parametric equation of a line**

x = x₀ + a₁t, y = y₀ + a₂t, z = z₀ + a₃t

The parameter t can be any real number. At t = 0, you are at the starting point. At t = 1, you travel from A to B, and at t = −1, you take the same step in the opposite direction. Each set of three coordinates comes from a single value of t.

> **Example — all components of the direction vector are nonzero.**
>
> Write the equation of the line through A(0; 3; −3) and B(6; 0; 3).
>
> 1. Subtract the coordinates of A from those of B. You get AB⃗ = (6 − 0; 0 − 3; 3 − (−3)) = (6; −3; 6).
> 2. Substitute the coordinates of A and the vector components to get x = 6t, y = 3 − 3t, z = −3 + 6t.
> 3. Check both points. At t = 0 you get (0; 3; −3), and at t = 1 you get (6; 0; 3).

![The direction vector from A to B and its components.](https://www.tezzy.kz/blog/figures/uravnenie-pryamoy-v-prostranstve/direction.svg)

## When can you write the symmetric equation of a line?

In the parametric form, subtract the corresponding coordinate of the starting point from each coordinate. Then divide each difference by the corresponding component of the direction vector. Each of the three fractions gives the same value t, so you can set them equal to one another. To use all three fractions, you need **three nonzero components**.

**Symmetric equation of a line**

(x − x₀)/a₁ = (y − y₀)/a₂ = (z − z₀)/a₃

For the line in the example, this gives **x/6 = (y − 3)/(−3) = (z + 3)/6**. At A, all three fractions equal 0. At B, you get 6/6 = (−3)/(−3) = 6/6 = 1. Both forms describe the same line.

> **Example — one component is zero.**
>
> Write the equation of the line through A(1; −2; 4) and B(2; −1; 4). Subtracting the coordinates gives AB⃗ = (1; 1; 0). At t = 0 you get A, and at t = 1 you get B.
>
> The parametric form is **x = 1 + t, y = −2 + t, z = 4**. Eliminating t leaves the conditions **x − 1 = y + 2** and **z = 4**. Both must hold at the same time. The equation x − 1 = y + 2 on its own describes a plane.

![The line through A and B in the plane z = 4.](https://www.tezzy.kz/blog/figures/uravnenie-pryamoy-v-prostranstve/z-plane.svg)

## How can you remember the formulas and avoid mistakes?

On scratch paper, write two reminders next to the formulas. Use “start” for the point's coordinates and “step” for the coefficients of t. Then check your equations using the original points. If you started with A and the vector AB⃗, substituting 0 should give A and substituting 1 should give B.

> **Common test mistake.**
>
> If a denominator is zero, replace that fraction with an equation setting its numerator equal to zero. For example, if a₁ = 0, write x = x₀ and keep this condition alongside the others. When checking a new point, substitute the value of t you found into all three equations.

## Where is the equation of a line useful?

If a line and a plane intersect at one point, substitute the parametric expressions for x, y, and z into the [equation of the plane](https://www.tezzy.kz/blog/uravnenie-ploskosti-po-tochke-i-normali). Substitute the resulting t back into the line's equations to find the coordinates of the intersection. If a coordinate is constant in one of the equations, substitute it as a number.

## Short quiz

### Check your understanding

**1. What are the components of AB⃗ for A(0; 3; −3) and B(6; 0; 3)?**

- A) (−6; 3; −6)
- B) (6; −3; 6)
- C) (6; 3; 0)
- D) (6; −3; −6)

<details><summary>Answer</summary>

**B) (6; −3; 6)** — Subtract the coordinates of A from those of B to get (6 − 0; 0 − 3; 3 − (−3)) = (6; −3; 6).

</details>

**2. Which point lies on the line x = 1 + t, y = −2 + t, z = 4?**

- A) (1; −1; 4)
- B) (2; −1; 0)
- C) (2; −1; 4)
- D) (2; −2; 4)

<details><summary>Answer</summary>

**C) (2; −1; 4)** — When x = 2, t equals 1. Then y = −1 and z = 4. For the point with x = 1, substitute t = 0 to get y = −2.

</details>

**3. How do you eliminate t from x = 1 + t, y = −2 + t, z = 4?**

- A) x − 1 = y + 2 and z = 4
- B) x + 1 = y + 2 and z = 4
- C) x − 1 = y − 2 and z = 4
- D) x − 1 = y + 2 and z = 0

<details><summary>Answer</summary>

**A) x − 1 = y + 2 and z = 4** — The first two equations give t = x − 1 and t = y + 2. Set the expressions equal and keep the condition z = 4.

</details>

## How to study this topic in Tezzy

1. Open [“Study Guides”](https://www.tezzy.org/app/conspects) in Tezzy, choose Mathematics, and select “Vectors and Transformations in Space.” Start with the chapter on equations. Before doing the problems, check “Key Points” and the quick reference to refresh your memory of the notation.
2. Turn on the audio while you're on the go. The current paragraph is highlighted, and you can speed up playback to 2×. If you're having trouble following how a formula is derived, open the math formula videos and keep some scratch paper handy.
3. After the topic, answer about 30 questions to check your understanding. For a quick review, open [formula practice](https://www.tezzy.org/app/drill) and use the true-or-false cards. Review your mistakes at the end of the round and try writing the formula from memory again.

**What else the study guide covers.** [Coplanarity of vectors](https://www.tezzy.kz/blog/komplanarnost-treh-vektorov), the equation of a sphere, angles in space, symmetries, and dilations.

> **Study guide for this topic** — on [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage based on the UNT (ENT) specifications, audio, and a quiz you can take right after reading.

## Frequently asked questions

**What should you do if a denominator in the symmetric equation of a line is zero?**

Write an equation for the constant coordinate and keep the remaining ratios equal. For example, if a₁ = 0, write x = x₀ without dividing by a₁.

**Can you use the second point as the starting point when writing the equation of a line?**

Yes. If you start at B and use the vector BA⃗, you get B at t = 0 and A at t = 1.

**Can you write the equation of a line if the two given points coincide?**

To get a unique answer, you also need a direction or another point. Subtracting the coordinates of coincident points gives the zero vector.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/uravnenie-pryamoy-v-prostranstve). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
