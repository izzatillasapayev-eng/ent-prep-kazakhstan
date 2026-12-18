---
id: "vektory"
title: "Vectors: coordinates, length, and the dot product"
description: "Learn how to find a vector's coordinates and length, calculate the dot product, and determine the angle between vectors. Includes two worked examples with checks."
language: "en"
category: "math"
published: "2026-08-03"
source_url: "https://www.tezzy.kz/blog/vektory-formuly-koordinaty"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["vectors", "vector dot product", "vector magnitude", "vector formulas", "vectors in 3D", "vector operations"]
---

# Vectors: coordinates, length, and the dot product

A quick guide to vector coordinates, length, and the dot product. It includes two step-by-step solutions, common mistakes, and a mini quiz.

Coordinates make vector calculations straightforward. To find the coordinates of a vector, subtract the starting point from the endpoint. To find its length, take the square root of the sum of the squared coordinates. To find the dot product, multiply corresponding coordinates and add the products. These three operations turn a diagram with arrows into simple arithmetic.

Imagine the route from home to school. It has both a distance and a direction, just like a vector. If you turn around and go back, the length stays the same and the direction reverses.

## What are vectors, and how do you write their coordinates?

**Vector** means a directed line segment with a starting point and an endpoint. For points A(x₁; y₁; z₁) and B(x₂; y₂; z₂), use the rule “endpoint minus starting point” to find the vector's coordinates.

**AB = (x₂ − x₁; y₂ − y₁; z₂ − z₁)**

The same rule works in a plane. If there is no third coordinate, use only x and y. Reversing the direction changes the signs: BA = −AB.

You can perform familiar operations on vectors. For addition and subtraction, work with each coordinate separately. To multiply by a number, multiply each coordinate by that number.

## How do you find a vector's length from its coordinates?

For a vector a(x; y; z), the length, or magnitude, is given by the following formula.

**|a| = √(x² + y² + z²)**

Squaring makes the result nonnegative, and taking the square root gives the actual length. This follows the same principle as the Pythagorean theorem, with a third coordinate in three-dimensional space.

> **Worked example 1. Coordinates and length.**
>
> Given points A(1; −2; 3) and B(3; 0; 2), let's find AB by hand.
>
> 1. Subtract the starting point from the endpoint to get AB = (3 − 1; 0 − (−2); 2 − 3) = (2; 2; −1).
> 2. Substitute the coordinates into the length formula to get |AB| = √(2² + 2² + (−1)²).
> 3. Evaluate the squares to get √(4 + 4 + 1) = √9 = 3.
>
> **Answer: |AB| = 3.** As a quick check, reversing the order of the points gives BA = (−2; −2; 1), which also has length 3.

## What does the dot product tell you about two vectors?

The dot product of two vectors is a number. For a(x₁; y₁; z₁) and b(x₂; y₂; z₂), use this formula.

**a · b = x₁x₂ + y₁y₂ + z₁z₂**

The same number is related to the angle φ between two nonzero vectors.

**cos φ = (a · b) / (|a| · |b|)**

The sign tells you what kind of angle it is. A positive result indicates an acute angle, a negative result an obtuse angle, and zero a right angle. Taking the absolute value of the numerator would hide an obtuse angle, so keep the sign.

> **Worked example 2. The dot product and the angle.**
>
> Given a(1; −2; 2) and b(3; 0; −4), let's find the cosine of the angle.
>
> 1. Find the dot product: a · b = 1 · 3 + (−2) · 0 + 2 · (−4) = 3 + 0 − 8 = −5.
> 2. Find the lengths: |a| = √(1 + 4 + 4) = 3; |b| = √(9 + 0 + 16) = 5.
> 3. Substitute into the formula: cos φ = −5 / (3 · 5) = −1/3.
>
> **Answer: cos φ = −1/3.** The negative sign confirms that the angle is obtuse.

## How can you remember vector formulas without cramming?

Keep three instructions in mind. **Subtract, square, multiply**.

1. To find coordinates from two points, subtract the starting point from the endpoint.
2. To find the length, square the coordinates, add them, and take the square root.
3. To find the dot product, multiply corresponding coordinates and add the products.

Write down a pair of vectors of your own and check them in all three ways. To practice, use [flashcards](https://www.tezzy.kz/blog/kartochki-dlya-zapominaniya). Put the problem on one side and the formula and a quick check on the other.

> **Common test mistake.**
>
> The most common mistakes are adding the coordinates of the points instead of computing B − A, forgetting the square root in the length formula, assuming that |a + b| always equals |a| + |b|, and taking the absolute value of the dot product when finding the angle between vectors.

## Where will you use vectors next?

Vectors connect coordinate geometry to problems involving lines and planes. Direction vectors help you find angles between lines, and normal vectors help you work with planes. You'll use both again in [solid geometry](https://www.tezzy.kz/blog/stereometriya-formuly).

The [basic trigonometric formulas](https://www.tezzy.kz/blog/trigonometriya-formuly) will help you work with angles, and you can use the [plane geometry formulas](https://www.tezzy.kz/blog/formuly-ploshchadey-figur) to review diagrams and the properties of shapes.

> **Tip.**
>
> If you're preparing for the UNT (ENT), learn to perform the three basic operations in this article accurately before moving on to angles between lines and planes.

## See how well you understand the topic

### Check your understanding

**1. What is the vector AB if A(2; 1; 0), B(5; −1; 4)?**

- A) (7; 0; 4)
- B) (3; −2; 4)
- C) (−3; 2; −4)
- D) (3; 0; 4)

<details><summary>Answer</summary>

**B) (3; −2; 4)** — Subtract the coordinates of A from those of B: (5 − 2; −1 − 1; 4 − 0).

</details>

**2. What is the length of the vector a(2; −1; 2)?**

- A) 5
- B) √7
- C) 3
- D) 9

<details><summary>Answer</summary>

**C) 3** — |a| = √(2² + (−1)² + 2²) = √9 = 3.

</details>

**3. What can you say about two nonzero vectors if a · b = 0?**

- A) They are collinear
- B) They are perpendicular
- C) They are equal
- D) Their lengths are zero

<details><summary>Answer</summary>

**B) They are perpendicular** — A zero dot product is the condition for two nonzero vectors to be perpendicular.

</details>

## What else do the study notes cover?

The [full math study notes](https://www.tezzy.kz/konspekty/math) also cover vector operations, collinearity and coplanarity, equations of a sphere, a plane, and a line, and transformations and symmetry in three dimensions.

> **Study notes on this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage aligned to the UNT specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**How do you find a vector's coordinates from two points?**

Subtract each coordinate of the starting point from the corresponding coordinate of the endpoint: AB = B − A. The order matters because BA = −AB.

**How do you calculate a vector's length?**

Square the coordinates, add the results, and take the square root. For a(x; y; z), the length is |a| = √(x² + y² + z²).

**How do you find the dot product of two vectors?**

Multiply corresponding coordinates and add the products: a · b = x₁x₂ + y₁y₂ + z₁z₂. The result is a single number rather than a vector.

**When are vectors perpendicular?**

Nonzero vectors are perpendicular if their dot product is zero. Keep this separate from collinearity, which means the coordinates of the vectors are proportional.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/vektory-formuly-koordinaty). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
