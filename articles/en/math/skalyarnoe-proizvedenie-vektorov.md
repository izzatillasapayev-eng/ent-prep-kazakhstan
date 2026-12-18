---
id: "skalyarnoe-proizvedenie-vektorov"
title: "Vector dot product: formulas, angles, and perpendicularity"
description: "How to find the dot product from vector coordinates, calculate the angle, and check whether vectors are perpendicular. Three worked problems and a short quiz."
language: "en"
category: "math"
published: "2026-12-03"
source_url: "https://www.tezzy.kz/blog/skalyarnoe-proizvedenie-vektorov"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["vector dot product", "angle between two vectors", "vector magnitude", "dot product from coordinates", "dot product formula", "dot product practice problems", "perpendicular vectors"]
---

# Vector dot product: formulas, angles, and perpendicularity

Calculate the dot product from coordinates, find the angle, and check whether the vectors form a right angle. Work through three problems and take a short quiz.

The dot product of two vectors is a number equal to the product of their lengths and the cosine of the angle between them. If you know the coordinates, multiply the matching coordinates and add the results. For two nonzero vectors, a result of zero means the angle between them is a right angle.

Imagine two arrows starting at the same point. If you rotate one while keeping both lengths the same, the dot product changes. A zero tells you there is a right angle even if the problem has no diagram. If you need a reminder of how the arrows work and where their coordinates come from, see the [guide to vectors](https://www.tezzy.kz/blog/vektory-formuly-koordinaty).

## How do you find the dot product from vector coordinates?

Suppose a⃗(x₁; y₁; z₁) and b⃗(x₂; y₂; z₂) are given in a Cartesian coordinate system. First, multiply the coordinates along each axis. Then add the three products, keeping their signs.

**a⃗ · b⃗ = x₁x₂ + y₁y₂ + z₁z₂**

Imagine splitting each arrow into three components along the axes. Different axes are perpendicular, so the dot product of components along different axes is zero. The only pairs left in the sum are those along the same axis. It helps to write the coordinates in two rows, with matching coordinates directly one above the other.

> **Example.**
>
> **Problem 1.** Find the dot product of a⃗(2; −3; 1) and b⃗(4; 2; −5).
>
> First, work along each axis separately. For x, we get 2 · 4 = 8. For y, we get (−3) · 2 = −6. For z, we get 1 · (−5) = −5. Adding gives 8 − 6 − 5 = −3.
>
> **Answer — −3.**

## How do you find the angle between vectors and check whether they are perpendicular?

Draw two nonzero vectors from a common point. Let φ be the angle between them and |a⃗| and |b⃗| be their lengths. If the lengths and the angle are given, you can find the dot product directly.

**a⃗ · b⃗ = |a⃗| · |b⃗| · cos φ**

Picture the first arrow pointing to the right and see where the projection of the second arrow falls along that direction. At a right angle, the projection is zero. At an obtuse angle, the projection points left and the cosine is negative. The sign of the result helps you check your answer against a diagram.

![Vector projections at acute, right, and obtuse angles.](https://www.tezzy.kz/blog/figures/skalyarnoe-proizvedenie-vektorov/proektsiya.svg)

When you are given coordinates, first calculate the dot product, then find the length of each vector. The formula for the length of a⃗ is **|a⃗| = √(x₁² + y₁² + z₁²)**. Picture the arrow as the diagonal of a rectangular box. The [Pythagorean theorem](https://www.tezzy.kz/blog/teorema-pifagora-formula) relates the squares of the coordinates to the square of its length. Divide the dot product by the product of the two lengths to get the cosine.

**cos φ = (a⃗ · b⃗) / (|a⃗||b⃗|)**

> **Example.**
>
> **Problem 2.** Find the angle between a⃗(1; 1; 0) and b⃗(−1; 0; 1).
>
> The dot product is 1 · (−1) + 1 · 0 + 0 · 1 = −1. Each vector has length √2. In both cases, the expression under the square root is the sum of two squared units. We get cos φ = −1 / (√2 · √2) = −1/2. Between 0° and 180°, this cosine corresponds to 120°.
>
> **Answer — 120°.**

A single equation is enough to check for a right angle. The lengths of two nonzero vectors are positive, so the dot product is zero exactly when cos φ = 0.

**a⃗ ⟂ b⃗ ⇔ x₁x₂ + y₁y₂ + z₁z₂ = 0**

> **Example.**
>
> **Problem 3.** For what value of m are a⃗(2; m; 1) and b⃗(1; −3; 4) perpendicular?
>
> Set the dot product equal to zero to get 2 − 3m + 4 = 0. This gives 3m = 6, so m = 2. Substitute back to get 2 − 6 + 4 = 0. Both vectors are nonzero.
>
> **Answer — when m = 2.**

## How can you remember the formulas and avoid mistakes?

In the margin of your notebook, write two rows of coordinates and label them x, y, and z. For the dot product, imagine three vertical lines connecting coordinates with the same letter. For the length, circle just one row and write “square → add → take the square root” beside it. This makes it easier to remember the order when you need both calculations.

If a problem asks for the angle, draw a fraction bar in your notebook before calculating. Leave room above the bar for one signed number, and write the two lengths separately below it. This makes a missing term or square root easier to spot. If the answer needs to be in degrees, calculate the fraction, then write the angle on its own line.

> **Common test trap.**
>
> Keep the sign of the numerator in the cosine formula. Replacing −1/2 with 1/2 gives 60° instead of 120°. In the denominator, take the square root for each length before multiplying them. If one vector is the zero vector, the dot product is zero and the angle with it is undefined.

## Where will you use the dot product next?

In problems involving a cube, it helps to line up the coordinate axes with the edges that meet at one vertex. For example, you can then use vectors drawn from that vertex to find the angle between an edge and a diagonal. It is also useful in triangle problems where the side lengths are already known. The [law of cosines](https://www.tezzy.kz/blog/teorema-sinusov-i-kosinusov) helps you find the angle there.

## Short quiz

### Test yourself

**1. What is the dot product of a⃗(1; −2; 3) and b⃗(2; 1; −1)?**

- A) 3
- B) 1
- C) −3
- D) −1

<details><summary>Answer</summary>

**C) −3** — The sum of the products along the three axes is 2 − 2 − 3 = −3.

</details>

**2. Two vectors have lengths 4 and 3, and the angle between them is 60°. What is their dot product?**

- A) 12
- B) 6
- C) 2
- D) −6

<details><summary>Answer</summary>

**B) 6** — cos 60° = 1/2, so 4 · 3 · (1/2) = 6.

</details>

**3. Are a⃗(1; 2; −1) and b⃗(2; −1; 0) perpendicular?**

- A) Yes, their dot product is zero
- B) No, their dot product is positive
- C) No, their dot product is negative
- D) The angle between them is undefined

<details><summary>Answer</summary>

**A) Yes, their dot product is zero** — Both vectors are nonzero, and 1 · 2 + 2 · (−1) + (−1) · 0 = 0.

</details>

## How to study this topic in Tezzy

1. Open [Study Guides](https://www.tezzy.org/app/conspects), choose math, and select “Vectors and Transformations in Space.” Start with the chapter on the dot product, then check your notes against the key points and the reference sheet.
2. If you are on your way to school, play the audio. The current paragraph is highlighted, and you can increase playback speed up to 2×. When you can look at the screen, open the video explanations for the formulas.
3. In the [Vectors in Space](https://www.tezzy.kz/interaktivy) interactive activity, explore vectors in a 3D model and check your understanding.
4. There are about 30 questions after the topic. Try solving a few by hand first. To review the formulas, open the [formula practice tool](https://www.tezzy.org/app/drill) with true-or-false flashcards.

**What else the study guide covers.** Coplanarity, equations of spheres and planes, cross-sections, symmetries, and dilations.

> **Study guide for this topic** — on [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage based on the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**What is the dot product of two vectors, and how do you find it from their coordinates?**

It is a number. In three dimensions, each of the three terms is the product of the two coordinates along the same axis.

**How do you find the angle between vectors if you know their coordinates?**

Calculate the dot product and divide it by the product of the lengths. Then find the angle from 0° to 180° whose cosine equals that number.

**How do you find a vector’s length if one coordinate is negative?**

Square every coordinate, including the negative one. Then take the square root of the sum.

**How do you check whether vectors are perpendicular without calculating the angle?**

Make sure both vectors are nonzero and calculate their dot product. Zero means the vectors are perpendicular.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/skalyarnoe-proizvedenie-vektorov). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
