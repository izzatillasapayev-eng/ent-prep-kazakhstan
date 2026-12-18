---
id: "ploshchad-treugolnika-formuly"
title: "Triangle area: All the formulas, including Heron's formula"
description: "How to find the area of a triangle using its height, three sides, or an angle. Includes Heron's formula, a table to help you choose a formula, and three worked problems."
language: "en"
category: "math"
published: "2026-11-30"
source_url: "https://www.tezzy.kz/blog/ploshchad-treugolnika-formuly"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["area of a triangle", "Heron's formula", "triangle area formulas", "triangle area from three sides", "triangle area from base and height", "area of a right triangle", "triangle area using sine"]
---

# Triangle area: All the formulas, including Heron's formula

Seven triangle area formulas in one table. Choose the one that fits the problem and check your understanding with three worked examples.

The area of a triangle is half the product of the base and its corresponding height: S = ½ahₐ. If you can't measure the height, look at what you're given. Use Heron's formula if you know all three sides, or a formula with sine if you know two sides and the angle between them.

Imagine cutting a triangular flag out of cardboard. If you make an identical flag and fit it to the first along one of the slanted sides, you get a parallelogram. It has the same base and height as the first flag and twice its area. That's where the factor of one half in the basic formula comes from.

## How do you find the area of a triangle from its base and height?

Use side a as the base. The height hₐ runs from the opposite vertex at a right angle to the line containing a. If the perpendicular meets the line beyond the end of the side, extend the base in your diagram. Use its original length in the calculation.

![The height of an obtuse triangle meets the extension of its base.](https://www.tezzy.kz/blog/figures/ploshchad-treugolnika-formuly/base-height.svg)

> **Example.**
>
> **Problem 1. Base and height.** A triangular flag has a base of 14 cm and a height of 9 cm to that base. How much cardboard does the flag take up?
>
> A parallelogram made from two such flags would take up 14 · 9 = 126 cm². Divide that area in half: S = ½ · 14 · 9 = 63 cm².
>
> **Answer — 63 cm².**

If you know two sides and the angle between them, draw the height to one of those sides. Picture the second side as a slanted bar. The sine of the angle tells you what fraction of the bar's length the height is. That's how b and sin C take the place of hₐ in the formula. You can check sine values for familiar angles in the [table of trigonometric formulas](https://www.tezzy.kz/blog/trigonometriya-formuly).

## How do you find the area of a triangle from three sides?

**Heron's formula** is written as S = √(p(p − a)(p − b)(p − c)), where p = (a + b + c)/2 is the semiperimeter. Knowing the three sides already determines the shape of the triangle. Heron's formula lets you get the area directly from those lengths. The formula comes from the same calculation using the height: express the squared area in terms of the sides, put the factors together under the square root, and take the root.

![The three sides of a triangle and how they are labeled in Heron's formula.](https://www.tezzy.kz/blog/figures/ploshchad-treugolnika-formuly/heron.svg)

> **Example.**
>
> **Problem 2. Three sides.** A triangle has sides of 13, 14, and 15 cm. Find its area.
>
> First, p = (13 + 14 + 15)/2 = 21 cm. Then write down the three differences: 8, 7, and 6 cm. Under the square root, we get 21 · 8 · 7 · 6 = 168 · 42 = 7056. Since 84² = 7056, the area is 84 cm².
>
> **Answer — 84 cm².**

## Which area formula should you choose based on what you're given?

Below, a, b, and c are the side lengths. Before substituting, convert all lengths to the same unit and write your answer in square units.

| What you're given | Area formula |
| --- | --- |
| Side a and its corresponding height hₐ | S = ½ahₐ |
| Sides a, b and the included angle C | S = ½ab sin C |
| Three sides a, b, c | S = √(p(p − a)(p − b)(p − c)) |
| Semiperimeter p and inradius r | S = pr |
| Three sides and circumradius R | S = abc/(4R) |
| Legs a and b of a right triangle | S = ab/2 |
| Side a of an equilateral triangle | S = a²√3/4 |

In a right triangle, one leg is the base and the other is the height. If you're given one leg and the hypotenuse, you can find the other leg using the Pythagorean theorem. For an equilateral triangle, one side is enough because it also determines the height.

The circle inside the triangle touches all three sides. Join its center to the vertices to get three triangles with the same height r. Their areas add up to pr. The formula with R comes from the sine formula. The law of sines lets you substitute the ratio of c to 2R for sin C.

> **Example.**
>
> **Problem 3. Two sides and an angle.** The sides are 8 and 10 cm, and the angle between them is 30°. Find the area.
>
> Substitute sin 30° = ½: S = ½ · 8 · 10 · ½ = 20 cm². To check, use the 8 cm side as the base. The height is half of 10 cm, which is 5 cm. Half the product of 8 and 5 is also 20.
>
> **Answer — 20 cm².**

## How can you remember the formulas, and what mistakes are easy to make?

First, circle the information given on the diagram. A height and its base point to half their product. Two sides and the angle at their shared vertex point to sine. Three marked sides tell you to start with the semiperimeter.

> **Common test trap.**
>
> For Heron's formula, add the sides and divide the sum by two. Check that the longest side is shorter than the sum of the other two. For the sine formula, mark the angle between the sides you've chosen. Write the factor ½ before substituting the numbers.

This technique helps when you need to split a shape into parts. See how to choose formulas for other shapes in the [plane geometry guide](https://www.tezzy.kz/blog/formuly-ploshchadey-figur).

## Mini quiz

### Check your understanding

**1. The base is 7 cm, and its corresponding height is 4 cm. What is the area?**

- A) 28 cm²
- B) 14 cm²
- C) 11 cm²
- D) 22 cm²

<details><summary>Answer</summary>

**B) 14 cm²** — The product is 28 cm². Half of that is 14 cm².

</details>

**2. The sides are 6, 8, and 10 cm. What value of p should you substitute into Heron's formula?**

- A) 24 cm
- B) 10 cm
- C) 7 cm
- D) 12 cm

<details><summary>Answer</summary>

**D) 12 cm** — The perimeter is 6 + 8 + 10 = 24 cm. The semiperimeter is 12 cm.

</details>

**3. The semiperimeter is 18 cm and the inradius is 2 cm. What is the area?**

- A) 36 cm²
- B) 18 cm²
- C) 72 cm²
- D) 9 cm²

<details><summary>Answer</summary>

**A) 36 cm²** — Using S = pr, we get 18 · 2 = 36 cm².

</details>

## How to study this topic in Tezzy

1. Open [“Study Notes”](https://www.tezzy.org/app/conspects) in Tezzy, choose Math, and select “Metric Relationships.” Start with the chapter on areas, heights, and radii. After reading the explanation, check “Key Points” and the quick reference.
2. When you're on the go, play the audio with the current paragraph highlighted. You can adjust the speed up to 2×. There are video explanations of the formulas, which are easy to follow with a diagram in front of you.
3. Open the interactive exercise [“The Dynamic Triangle”](https://www.tezzy.kz/interaktivy) and drag the vertices. See where the altitudes and medians intersect, then check your understanding with the questions after the explanation.
4. After the topic, answer about 30 review questions. Then open the [formula trainer](https://www.tezzy.org/app/drill) with true/false cards and check whether you remember where the factor of one half belongs.

**What else the study notes cover.** Medians and angle bisectors, circles and sectors, [coordinates and vectors](https://www.tezzy.kz/blog/vektory-formuly-koordinaty), transformations, and similarity.

> **Study notes on this topic** — on [Tezzy](https://www.tezzy.kz/konspekty/math): a topic aligned with the UNT (ENT) exam specifications, audio, and a quiz right after reading.

## Frequently asked questions

**How do you find the area of a triangle from its base and height?**

Multiply the base length by the length of the perpendicular from the opposite vertex to the line containing the base. Divide the result by two.

**How do you apply Heron's formula when you know three sides?**

Add the side lengths and take half the sum. Multiply that number by the three differences between it and each side length, then take the square root.

**How do you find the area of a right triangle?**

Multiply the lengths of the two sides that form the right angle and divide the product by two.

**How do you find the area of a triangle circumscribed about a circle?**

First find half the sum of the three sides. Multiply it by the radius of the circle that touches all three sides from the inside.

**How do you find the area of an equilateral triangle?**

Square the side length, multiply by √3, and divide by four.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/ploshchad-treugolnika-formuly). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
