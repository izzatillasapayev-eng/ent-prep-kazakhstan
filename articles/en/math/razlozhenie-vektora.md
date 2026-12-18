---
id: "razlozhenie-vektora"
title: "How to Write a Vector as a Linear Combination: Finding Coefficients from Coordinates"
description: "Learn how to write a vector as a linear combination. Find the coefficients from coordinates in two examples, solve the system, and check by adding the vectors back together."
language: "en"
category: "math"
published: "2026-12-02"
source_url: "https://www.tezzy.kz/blog/kak-razlozhit-vektor-po-vektoram"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to write a vector as a linear combination", "how to express a vector in a basis", "write a vector as a combination of two noncollinear vectors", "write a vector as a combination of three noncoplanar vectors", "how to write a vector using i j k unit vectors", "express a vector in a basis example"]
---

# How to Write a Vector as a Linear Combination: Finding Coefficients from Coordinates

Two examples of writing a vector as a linear combination, one using the standard unit vectors and one using two non-unit vectors. In both cases, we check the answer by adding the vectors.

To write a vector as a linear combination, express it as a sum of the given vectors multiplied by unknown coefficients. Set corresponding coordinates equal, solve the system, and substitute the values back in. In the basis i⃗, j⃗, k⃗, the coefficients are already given by the vector’s coordinates.

Imagine walking from a gate to a house across a yard. You can walk straight to the house or take two steps in different directions and reach the same point. The coefficients determine the length and direction of each step. A negative coefficient reverses the arrow.

## How do you express a vector using the standard unit vectors i⃗, j⃗, k⃗?

The standard unit vectors i⃗(1; 0; 0), j⃗(0; 1; 0), k⃗(0; 0; 1) point along the positive coordinate axes. For a vector a⃗ with coordinates (x; y; z), the formula is as follows.

**a⃗ = xi⃗ + yj⃗ + zk⃗**

The first term changes only the first coordinate, the second term only the second coordinate, and the third term only the third coordinate. So when you add the terms, you get x in the first position, y in the second, and z in the third. In the plane with axes x and y, two terms are enough because the third coordinate is zero.

> **Example: Writing a vector using the standard unit vectors.**
>
> Given the vector a⃗(1; 2; 0), the coefficient of i⃗ is 1, the coefficient of j⃗ is 2, and the coefficient of k⃗ is 0.
>
> **Answer — a⃗ = i⃗ + 2j⃗.** You can leave out the term with a zero coefficient.
>
> **Check.** (1; 0; 0) + (0; 2; 0) = (1; 2; 0).

![A vector split into horizontal and vertical components.](https://www.tezzy.kz/blog/figures/razlozhenie-vektora/coordinate-steps.svg)

If the vector is given by two points, first find its coordinates by subtracting the starting point from the endpoint. For help, see the explanation of [vector operations using coordinates](https://www.tezzy.kz/blog/vektory-formuly-koordinaty).

## How do you express a vector using two noncollinear vectors?

If a⃗ and b⃗ are noncollinear and c⃗ lies in the same plane, the coefficients x and y in this equation are uniquely determined.

**c⃗ = xa⃗ + yb⃗**

The same x multiplies **every** coordinate of a⃗. Likewise, y multiplies every coordinate of b⃗. When you add the resulting vectors, each coordinate gives a separate equation. A step along one of two noncollinear vectors cannot be replaced by a step along the other.

> **Example: Writing a vector using two non-unit vectors.**
>
> You are given a⃗(1; 2; 0), b⃗(0; 1; 1), and c⃗(2; 7; 3). Vectors a⃗ and b⃗ are noncollinear. The third coordinate of any multiple of a⃗ is zero, and the third coordinate of b⃗ is 1.
>
> 1. Write c⃗ = xa⃗ + yb⃗. The first coordinate gives x = 2, and the third gives y = 3.
> 2. Check the second coordinate. With these coefficients, 2x + y = 4 + 3 = 7.
> 3. Add the full vectors. You get (2; 4; 0) + (0; 3; 3) = (2; 7; 3).
>
> **Answer — c⃗ = 2a⃗ + 3b⃗.**

![Vector c⃗ is the diagonal of the parallelogram with sides 2a⃗ and 3b⃗.](https://www.tezzy.kz/blog/figures/razlozhenie-vektora/parallelogram.svg)

Two noncollinear vectors form a basis for their plane. In three-dimensional space, check that all coordinates match even if two were enough to find the coefficients. To express any vector in space, you need a basis of three noncoplanar vectors. If the coordinate equations are linked, use methods for solving [systems of linear equations](https://www.tezzy.kz/blog/sistemy-lineynyh-uravneniy).

## How can you remember the steps and avoid mistakes?

Write the coefficient above each given vector and list its coordinates in a column. The first row gives the equation for the first coordinate, and the next row gives the equation for the second. Once you have solved the system, go through the same rows using the values you found. This makes it easier to spot a wrong sign or coordinates in the wrong order.

> **Common test trap.**
>
> You can use the coordinates in the question directly as coefficients when they are already given in the required basis. If the problem gives you new basis vectors, write equations for the coordinates. When substituting, multiply every coordinate of the corresponding vector by the negative coefficient.

## When is it useful to write a vector as a linear combination?

In [solid geometry](https://www.tezzy.kz/blog/stereometriya-formuly), it is useful to express the displacement between two vertices of a solid as a sum of vectors along its edges. To see how that works in a diagram, draw an arrow from start to finish, then trace a path along the edges between the same points. Mark the direction of each part of the path, especially where you go against a given arrow.

## Check your understanding

### Check your understanding

**1. How do you write b⃗(0; 1; 1) in the basis i⃗, j⃗, k⃗?**

- A) i⃗ + j⃗
- B) j⃗ + k⃗
- C) i⃗ + k⃗
- D) j⃗ − k⃗

<details><summary>Answer</summary>

**B) j⃗ + k⃗** — The first coordinate is zero. The coefficients of j⃗ and k⃗ are both 1.

</details>

**2. You are given a⃗(1; 2; 0) and b⃗(0; 1; 1). Which coordinate equation for b⃗ = λa⃗ has no solution on its own?**

- A) 0 = λ · 1
- B) 1 = λ · 2
- C) 1 = λ · 0

<details><summary>Answer</summary>

**C) 1 = λ · 0** — For any λ, the third coordinate of λa⃗ is zero, and the third coordinate of b⃗ is 1.

</details>

**3. You are given a⃗(1; 2; 0) and b⃗(0; 1; 1). What condition on m allows you to write c⃗(2; m; 3) as xa⃗ + yb⃗?**

- A) m = 2
- B) m = 3
- C) m = 7
- D) Any value of m works

<details><summary>Answer</summary>

**C) m = 7** — The first coordinate gives x = 2, and the third gives y = 3. The middle coordinate is therefore 2 · 2 + 3 = 7.

</details>

## How to study this topic in Tezzy

1. Open [“Study Guides” in Tezzy](https://www.tezzy.org/app/conspects), choose mathematics, and find “Vectors and Transformations in Space.” Start with the chapter on vector operations. Look at “Key Points” before solving, then check your work against the quick reference.
2. Turn on the audio if you are reading on the go. The current paragraph is highlighted, and you can increase playback speed up to 2×. When you have a notebook handy, open the video explanation of the formula and write it out step by step.
3. There are about 30 questions after the topic. Start with a few. For each answer you get wrong, check the order of the coordinates and the sign of the coefficient. To review the formulas themselves, use the [formula trainer](https://www.tezzy.org/app/drill) with its true-or-false flashcards.

## What else the study guide covers

The dot product and angles between vectors, equations of spheres, planes, and lines, and transformations in space.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math): aligned with the UNT (ENT) specification, with audio and a quiz right after the reading.

## Frequently asked questions

**How do you express a vector in a basis if you know the coordinates of all the vectors?**

Assign one unknown multiplier to each basis vector. Setting the coordinates on the left and right equal gives you a system of equations. Solving it gives the coefficients in the specified order.

**Can you express a vector using two collinear vectors?**

If at least one of the two collinear vectors is nonzero, you can express any vector along their common line using them. The coefficients are not unique.

**How do you express a vector using the standard unit vectors i⃗ and j⃗?**

In the plane, read the coordinates in order. The first number multiplies i⃗, and the second multiplies j⃗. If a coordinate is zero, you can leave out its term.

**How do you check whether three vectors can be used as a basis?**

If the three vectors include a collinear pair, they cannot form a basis for space. For a noncollinear pair, check whether you can express the third vector using that pair. The three vectors form a basis if no such combination exists.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-razlozhit-vektor-po-vektoram). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
