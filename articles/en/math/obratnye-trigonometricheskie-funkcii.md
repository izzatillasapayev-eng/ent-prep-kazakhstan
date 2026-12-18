---
id: "obratnye-trigonometricheskie-funkcii"
title: "Arcsine, arccosine, and arctangent — how to solve sin x = a"
description: "Learn how to find the arcsine, arccosine, and arctangent and solve basic trigonometric equations. Three worked examples with checks and a short quiz."
language: "en"
category: "math"
published: "2026-12-04"
source_url: "https://www.tezzy.kz/blog/arksinus-arkkosinus-arktangens"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["arcsine", "arccosine", "arctangent", "basic trigonometric equations", "arcsine formula", "arcsin 1/2"]
---

# Arcsine, arccosine, and arctangent — how to solve sin x = a

Find an angle from its sine, cosine, or tangent, then write down all the solutions to the equation. Includes formulas and three worked examples with checks.

Arcsine, arccosine, and arctangent each return one angle with the given sine, cosine, or tangent. For example, arcsin(1/2) = π/6. If you need to solve sin x = 1/2, then 5π/6 also works, and both angles repeat with every full turn.

Imagine drawing a horizontal line through the unit circle, as shown on the cover. The two points of intersection are at the same height, so their corresponding angles have the same sine. Arcsine picks the angle in its range, while solving the equation means listing all the angles that work.

![Two angles with a sine of 1/2 on the unit circle.](https://www.tezzy.kz/blog/figures/obratnye-trigonometricheskie-funkcii/sine-roots.svg)

## Which angles do arcsine, arccosine, and arctangent return?

Each inverse function has its own interval from which it selects the **principal value**. The bounds are useful when checking an angle against a table or solving an equation.

- **Arcsine** arcsin a is the angle in [−π/2; π/2] whose sine is a. For arcsin 0, the angle is 0.
- **Arccosine** arccos a is the angle in [0; π] whose cosine is a. Of all the angles with a cosine of zero, π/2 lies in this interval.
- **Arctangent** arctg a is the angle in (−π/2; π/2) whose tangent is a. The endpoints are excluded because tangent is undefined there.
- **Arccotangent** arcctg a is the angle in (0; π) whose cotangent is a. This interval is useful in an equation involving ctg.

![Principal value ranges of the inverse trigonometric functions.](https://www.tezzy.kz/blog/figures/obratnye-trigonometricheskie-funkcii/principal-ranges.svg)

For arcsine and arccosine, a must lie in [−1; 1]. For arctangent and arccotangent, the input a can be any real number. If the angle you calculated falls outside the required bounds, mark it on the circle and look for an angle with the same function value within the required interval.

## How do you solve basic trigonometric equations?

First, leave the function on the left and the number on the right. For sine and cosine, if |a| > 1, you can immediately tell there are no solutions. In the formulas below, n ∈ ℤ, and the angles are in radians.

- sin x = a ⇔ x = (−1)ⁿ arcsin a + πn for |a| ≤ 1.
- cos x = a ⇔ x = ±arccos a + 2πn for |a| ≤ 1.
- tg x = a ⇔ x = arctg a + πn for cos x ≠ 0.
- ctg x = a ⇔ x = arcctg a + πn for sin x ≠ 0.

In the sine formula, even values of n give the family x = arcsin a + 2πn, and odd values give x = π − arcsin a + 2πn. For cosine, the ± sign gives both families. Sine and cosine repeat their values after one full turn, while tangent and cotangent repeat after half a turn.

To understand the ± sign for cosine, draw a vertical line through the interior of the circle. The two intersections will be one above the other and have the same horizontal coordinate. The upper point corresponds to the angle arccos a, and the lower point corresponds to the angle with the opposite sign. The ± sign lets you write both angles on one line.

### Three worked examples with checks

> **Example.**
>
> **1. Solve sin x = −√2/2.**
>
> The principal value is −π/4. When you write the solutions as two families, the first angle is −π/4 and the second is π − (−π/4) = 5π/4. Both angles correspond to points at the same height below the horizontal axis, so both have a sine of −√2/2.
>
> **Answer** — x = −π/4 + 2πn or x = 5π/4 + 2πn.

> **Example.**
>
> **2. Solve 2cos x − √3 = 0.**
>
> Move √3 to the right and divide by 2. From cos x = √3/2, you get arccos(√3/2) = π/6. Both angles ±π/6 have a cosine of √3/2, so the left side of the original equation becomes 2·(√3/2) − √3 = 0.
>
> **Answer** — x = ±π/6 + 2πn.

> **Example.**
>
> **3. Solve tg(x − π/4) = √3.**
>
> The table gives π/3 as the angle whose tangent is √3. So x − π/4 = π/3 + πn. Add π/3 and π/4 using a common denominator of 12. You get 7π/12. Substituting gives 7π/12 − π/4 = π/3, and adding πn leaves the tangent unchanged.
>
> **Answer** — x = 7π/12 + πn.

## How can you remember when you need two families of solutions?

Draw a circle and a horizontal line through its upper half. Mark both intersections and label the angle that arcsine selects. Then cover the formulas and use the diagram to recall the second angle and the step between repeated solutions.

> **Test trap.**
>
> Check both families in your answer to sin x = a. At the ends of the range, they can coincide, in which case one is enough. If x has a coefficient, divide the entire answer by it, including the term with n.

## Where will you see these equations again?

In a longer problem, you often reach a basic equation after rearranging it. Read the [guide to trigonometric equations](https://www.tezzy.kz/blog/trigonometricheskie-uravneniya) if you need to select the solutions that lie within an interval. When the problem involves a mix of angles, try the [reduction formulas](https://www.tezzy.kz/blog/formuly-privedeniya) and [double-angle formulas](https://www.tezzy.kz/blog/formuly-dvoynogo-ugla).

## Short quiz

### Check yourself

**1. What is arccos 0?**

- A) 0
- B) π/2
- C) −π/2
- D) π

<details><summary>Answer</summary>

**B) π/2** — On the interval [0; π], cosine is zero at π/2. The angle −π/2 lies outside this interval.

</details>

**2. How many real solutions does sin x = 2 have?**

- A) One
- B) Two
- C) Infinitely many
- D) None

<details><summary>Answer</summary>

**D) None** — The number 2 is greater than the maximum value of sine, which is 1.

</details>

**3. How do you write all the solutions to tg x = 1 for n ∈ ℤ?**

- A) x = π/4 + πn
- B) x = π/4 + 2πn
- C) x = π/2 + πn
- D) x = −π/4 + πn

<details><summary>Answer</summary>

**A) x = π/4 + πn** — arctg 1 = π/4, and tangent repeats every π. A step of 2π would miss solutions such as 5π/4.

</details>

## How to study this topic in Tezzy

1. Open [Study Guides](https://www.tezzy.org/app/conspects) in Tezzy, choose Mathematics, and select “Trigonometric Equations.” Look at “Key Points” and the recap, then find the chapter on basic equations and inverse functions.
2. Play the audio when you’re on the go. You can increase the speed to 2×, and the highlighting shows the current paragraph. If you get stuck on a formula, watch the video explanation and try to reconstruct the answer on your own.
3. Open [“Trigonometric Equations”](https://www.tezzy.kz/interaktivy), listen to the explanation, and check your understanding afterward.
4. Answer the self-check questions after the topic. There are about 30. If you mix up signs and periods, practice the formulas with true-or-false flashcards in the [trainer](https://www.tezzy.org/app/drill).

**What else the study guide covers.** Selecting solutions within an interval, homogeneous equations, the auxiliary angle method, the universal substitution, and radical equations.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage aligned with the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**What is the arcsine of 1?**

arcsin 1 = π/2. This is the upper bound of the interval from which arcsine selects an angle.

**How do you find the arcsine of √3/2 using a table?**

Find the angle in [−π/2; π/2] whose sine is √3/2. In the table, this is π/3.

**Why does sin x = 1/2 have two solutions in one full turn?**

The angles π/6 and 5π/6 have the same sine. These two angles are all the solutions on the interval [0; 2π).

**How do you find the arccosine of a negative number?**

For 0 < a ≤ 1, use arccos(−a) = π − arccos a. The resulting angle lies in [0; π].

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/arksinus-arkkosinus-arktangens). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
