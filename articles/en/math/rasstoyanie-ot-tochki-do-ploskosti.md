---
id: "rasstoyanie-ot-tochki-do-ploskosti"
title: "Distance from a Point to a Plane: Formula and Practice Problems"
description: "Find the distance from a point to a plane using coordinates and a cube diagram. Includes the formula, two step-by-step solutions, and a quick quiz with explanations."
language: "en"
category: "math"
published: "2026-12-04"
source_url: "https://www.tezzy.kz/blog/rasstoyanie-ot-tochki-do-ploskosti"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["distance from a point to a plane formula", "how to find distance from a point to a plane", "distance from a point to a plane in a cube", "perpendicular to a plane", "normal vector of a plane"]
---

# Distance from a Point to a Plane: Formula and Practice Problems

Substitute the coordinates into the formula and draw a perpendicular in a cube. Two worked examples show where to use absolute value and why the denominator contains a square root.

The distance from a point to a plane is the length of the perpendicular segment from the point to the plane. If you know the coordinates of the point and the equation of the plane, substitute the coordinates into the left-hand side of the equation, take the absolute value of the result, and divide by the length of the normal vector. In a diagram, look for a segment that starts at the point and meets the plane at a right angle.

In a drawing of a cube, a segment perpendicular to a plane may look slanted. Check it against lines in the plane or use the direction of the normal vector.

## How do you use the formula for the distance from a point to a plane?

Let plane α be given by Ax + By + Cz + D = 0 and let the point have coordinates M₀(x₀; y₀; z₀). The normal vector n⃗(A; B; C) is perpendicular to the plane. At least one of the coefficients A, B, C is nonzero.

**d = |Ax₀ + By₀ + Cz₀ + D| / √(A² + B² + C²)**

In the numerator, substitute the point’s coordinates for x, y, and z, add D, and take the absolute value of the entire sum. In the denominator, calculate the length of the normal vector from its three coordinates. If substitution gives zero, the point lies in the plane and the distance is also zero.

![Perpendicular segment AH and oblique segment AB to plane α.](https://www.tezzy.kz/blog/figures/rasstoyanie-ot-tochki-do-ploskosti/perpendicular.svg)

You can check the denominator by multiplying the entire plane equation by a nonzero number k. The sum in the numerator is multiplied by k, so taking its absolute value scales the numerator by |k|. The length of the normal vector in the denominator is also multiplied by |k|. These factors cancel in the fraction. To review how to calculate the length of a normal vector, see the explanation of [vectors and their coordinates](https://www.tezzy.kz/blog/vektory-formuly-koordinaty).

> **Example: Substituting the point’s coordinates.**
>
> Find the distance from M(1; 2; −1) to the plane 2x − y + 2z + 10 = 0.
>
> 1. Substitute the coordinates. You get 2 · 1 − 2 + 2 · (−1) + 10 = 8. The absolute value of this sum is 8.
> 2. Find the length of the normal vector (2; −1; 2). You get √(4 + 1 + 4) = 3.
> 3. Divide the absolute value by the length of the normal vector. **Answer — 8/3.**

## How do you draw a perpendicular in a cube?

To check a segment in the diagram, look for two intersecting lines in the plane. If the segment runs perpendicular to both lines, it is perpendicular to the plane. In a cube, start with edges and diagonals that are easy to draw between labeled vertices.

> **Example: Distance to plane A₁BD.**
>
> Cube ABCDA₁B₁C₁D₁ has edge length 2. Find the distance from A to plane A₁BD.
>
> 1. Draw the cube diagonal AC₁. It is perpendicular to plane A₁BD. If you need to locate the intersection in the diagram, mark the midpoint O of diagonal BD and draw A₁O. In the diagonal cross-section ACC₁A₁, the lines AC₁ and A₁O meet at H, the foot of the perpendicular.
> 2. To check, take A as the origin and set the axes along AB, AD, and AA₁. Plane A₁BD has equation x + y + z − 2 = 0. The direction of AC₁ matches the direction of the normal vector (1; 1; 1).
> 3. Substitute the coordinates of A into the distance formula. You get **AH = |−2| / √3 = 2√3/3**.

![Perpendicular segment AH to plane A₁BD along cube diagonal AC₁.](https://www.tezzy.kz/blog/figures/rasstoyanie-ot-tochki-do-ploskosti/cube.svg)

## How can you remember the formula and avoid mistakes?

Tell yourself “substitution on top, length on the bottom.” First, write down A, B, C, and D with their signs. Then do the calculations on two separate lines. This makes it easier to see where to add the constant term and where to take the square root.

> **Common test trap: Check the numerator, the denominator, and the diagram.**
>
> - Take the absolute value after adding all the terms in the numerator. If you take the absolute value of each term separately, the terms can no longer cancel.
> - In the denominator, keep only A² + B² + C² under the square root. You need the constant term D when you substitute, and the square root turns the sum of squares into the length of the normal vector.
> - Before calculating the length, mark the foot of the perpendicular. In the cube, the full segment AC₁ gives the direction, while the distance ends at H.

## Where will you use this topic again?

When a plane cuts through a solid sphere, the distance from the center of the sphere to the plane comes in handy. In a cross-section diagram, it helps you relate the radius of the sphere to the radius of the cross-section using the [Pythagorean theorem](https://www.tezzy.kz/blog/teorema-pifagora-formula). You will use the same skill of finding a perpendicular when working out the height of a solid in [solid geometry](https://www.tezzy.kz/blog/stereometriya-formuly) problems.

## Check your understanding

### Check your understanding

**1. A point satisfies the equation of a plane. What is its distance from that plane?**

- A) The length of the normal vector
- B) The absolute value of D
- C) Zero
- D) The square of the length of the normal vector

<details><summary>Answer</summary>

**C) Zero** — The point lies in the plane. The numerator of the formula is zero and the denominator is positive.

</details>

**2. What is the denominator of the distance formula for the plane x − 2y + 2z − 4 = 0?**

- A) 9
- B) √(1 + 4 + 4 + 16)
- C) √(4 + 4)
- D) 3

<details><summary>Answer</summary>

**D) 3** — The length of the normal vector is √(1 + 4 + 4) = 3. The constant term −4 is used only in the numerator.

</details>

**3. Cube ABCDA₁B₁C₁D₁ has edge length a. What is the distance from A₁ to the plane containing face ABCD?**

- A) a
- B) a/2
- C) a√2
- D) a√3

<details><summary>Answer</summary>

**A) a** — Edge A₁A is perpendicular to the intersecting edges AB and AD in plane ABCD. The distance is the length of A₁A.

</details>

## How to study this topic in Tezzy

1. Open the [study guides in Tezzy](https://www.tezzy.org/app/conspects), choose mathematics, and find “Metric Relationships in Space.” Start with “Key Points,” then find the chapter on perpendiculars. After reading, look at the quick reference and try to recall the formula from memory.
2. Turn on the audio when you’re on the go. The current paragraph is highlighted, and playback speed can be adjusted up to 2×. When you have a notebook handy, open the video explanation of the formula and write down where the numerator and denominator come from.
3. After studying the topic, answer the self-check questions. There are about 30. Then open the [formula trainer](https://www.tezzy.org/app/drill) with its true-or-false flashcards. Before answering, explain to yourself which term goes in the numerator and exactly what goes under the square root.

**What else does the study guide cover?** Angles in space, prisms and pyramids, solids of revolution, solid spheres and spherical surfaces, similar solids, and cross-sections.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math): aligned with the UNT (ENT) specification, with audio and a quiz right after the reading.

## Frequently asked questions

**How can you tell whether a point lies in a plane?**

Substitute the point’s coordinates into the plane equation. If the equation holds, the point lies in the plane and you can answer without calculating the length of the normal vector.

**What if one variable is missing from the plane equation?**

Use zero as its coefficient. For example, for the plane z = 0, the normal vector has coordinates (0; 0; 1), so the denominator is 1.

**Can you simplify the plane equation before calculating the distance?**

Yes. Divide all the coefficients, including the constant term, by the same nonzero divisor. When you substitute, the numerator and denominator will change by the same factor.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/rasstoyanie-ot-tochki-do-ploskosti). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
