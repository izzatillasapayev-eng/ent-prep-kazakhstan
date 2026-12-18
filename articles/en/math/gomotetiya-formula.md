---
id: "gomotetiya-formula"
title: "Homothety: formula and construction from a center and scale factor"
description: "Learn the homothety formula and how to construct the image of a point from a center and scale factor. See how the sign affects direction and how the absolute value affects distance."
language: "en"
category: "math"
published: "2026-12-03"
source_url: "https://www.tezzy.kz/blog/gomotetiya-formula-i-postroenie"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["homothety formula", "how to construct a dilation with a negative scale factor", "center of homothety", "how to construct the image of a point", "homothety in coordinates"]
---

# Homothety: formula and construction from a center and scale factor

Find the image of a point using the center of homothety. Compare where the image ends up with a positive and a negative scale factor.

Under a homothety, the image A′ of point A lies on line OA if A is different from the center O. If the scale factor k is positive, the image lies on ray OA, and if k is negative, it lies on the opposite ray. The distance from the center to the image is |k| · OA. If A coincides with O, its image stays at the center.

## How do you write the homothety formula?

A homothety with center O and scale factor k ≠ 0 multiplies the vector from O to A by k. Draw the new vector starting at O, and its endpoint gives you A′. If you need to review the “endpoint minus starting point” rule, see [how to find the components and magnitude of a vector](https://www.tezzy.kz/blog/vektory-formuly-koordinaty).

Let O(a; b) and A(x; y) be the center and the original point, with x′ and y′ the coordinates of the image. This gives two coordinate formulas.

**x′ = a + k(x − a), y′ = b + k(y − b).**

The expressions in parentheses tell you how many grid squares to move horizontally and vertically from the center to reach A. The scale factor k changes both offsets. Adding a and b back gives you the coordinates of the new vector's endpoint on the original grid.

## How do you construct a homothety with a positive or negative scale factor?

If O and A are distinct, draw a line through them. Choose a ray on that line starting at O according to the sign of k, then measure a distance of |k| · OA from O. If |k| is greater than one, the image is farther from the center. If |k| is less than one, the image is closer. If |k| equals one, the distance stays the same.

![Position of the image A′ for three values of the scale factor k](https://www.tezzy.kz/blog/figures/gomotetiya-formula/koefficient.svg)

In the formula, all offsets are measured from O. For example, if x = a, the horizontal offset stays zero after multiplication, so x′ = a. The original point and its image lie on the vertical line through the center.

> **Example with a positive scale factor.**
>
> When k = 1, each offset from O is multiplied by one, so A′ coincides with A. If k > 1, extend ray OA past point A and measure a distance of k · OA from the center.

> **Example with a negative scale factor.**
>
> The rule is the same in three dimensions. Find the image of point P(3; −1; 2) with center C(1; 1; 0) and k = −2.
>
> Subtract the center's coordinates to get the displacement (2; −2; 2). Multiply it by −2 to get (−4; 4; −4). Add the center's coordinates to find **P′(−3; 5; −4)**.
>
> The displacement from C to P′ points in the opposite direction and is twice as long as the displacement from C to P.

> **Common test pitfall.**
>
> Keep the sign of the scale factor when calculating coordinates. Use |k| for the distance. Measure the new length from the center O.

To construct the image of a triangle, apply the rule to each vertex and connect the resulting points. You can construct images of other [plane geometry figures](https://www.tezzy.kz/blog/formuly-ploshchadey-figur) in the same way.

![Triangle ABC and its image when k = −2](https://www.tezzy.kz/blog/figures/gomotetiya-formula/treugolnik.svg)

## Quick quiz on homothety

### Check your understanding

**1. Where is the image of a point A distinct from O if 0 < k < 1?**

- A) Between O and A
- B) Beyond A on ray OA
- C) On the opposite ray
- D) At point O

<details><summary>Answer</summary>

**A) Between O and A** — The sign of k is positive, and the distance from the center to the image is less than OA.

</details>

**2. How does the distance from the center to a point away from the center change when k = −2?**

- A) It is halved
- B) It stays the same
- C) It doubles
- D) It becomes negative

<details><summary>Answer</summary>

**C) It doubles** — The distance is multiplied by |−2| = 2.

</details>

**3. What transformation do you get when k = −1?**

- A) Translation by a nonzero vector
- B) Point reflection
- C) Identity transformation
- D) Reduction in size

<details><summary>Answer</summary>

**B) Point reflection** — The image lies on the opposite side of the center at the same distance. The center itself stays fixed.

</details>

## How to study this topic in Tezzy

1. Open [“Study Notes”](https://www.tezzy.org/app/conspects), select math, and choose “Metric Relationships.” Start with the chapter on transformations. After reading the explanation, check “Key Points” and the reference sheet to see the full formula again.
2. While you're on the go, turn on the audio with paragraph highlighting and choose a comfortable speed up to 2×. When you can open your notebook, watch the video explanation of the formulas and repeat the calculations using your own coordinates.
3. In the [“Transformations”](https://www.tezzy.kz/interaktivy) interactive activity, move the slider in the problem with a negative k and see which side of the center the image lands on.
4. Answer the roughly 30 questions at the end of the topic. For additional practice, open the [formula practice tool](https://www.tezzy.org/app/drill) and try the true-or-false flashcards.

**What else the notes cover.** Metric relationships in triangles, area, circles and regular polygons, symmetries, and composition of transformations.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math): coverage aligned with the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**Why can't the scale factor of a homothety be zero?**

At k = 0, the distance from the center to every image would be zero. Every point would map to O, so the homothety formula requires k ≠ 0.

**Does a negative scale factor always produce an enlargement?**

For any negative k, the image of a point away from the center lies on the opposite ray. The distance from the center increases if |k| > 1, decreases if |k| < 1, and stays the same if |k| = 1.

**What scale factor makes a homothety a point reflection?**

It happens when k = −1. If a point is away from the center, its image lies on the opposite side at the same distance from the center.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/gomotetiya-formula-i-postroenie). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
