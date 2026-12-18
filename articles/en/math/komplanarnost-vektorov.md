---
id: "komplanarnost-vektorov"
title: "Coplanar vectors: how to check whether vectors lie in the same plane"
description: "Learn how to check whether three vectors are coplanar using their coordinates, express one vector in terms of two others, and find an unknown coordinate. Includes worked problems and a short quiz."
language: "en"
category: "math"
published: "2026-12-11"
source_url: "https://www.tezzy.kz/blog/komplanarnost-treh-vektorov"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["coplanar vectors", "how to check if three vectors are coplanar using coordinates", "coplanarity test for vectors", "how to express a vector in terms of two other vectors", "find an unknown coordinate using coplanarity"]
---

# Coplanar vectors: how to check whether vectors lie in the same plane

Use two worked problems to check whether three vectors lie in the same plane and to find an unknown coordinate.

**Coplanar vectors** are vectors that lie in the same plane when drawn from the same point. To check whether three vectors are coplanar using their coordinates, choose two noncollinear vectors and try expressing the third in terms of those two. If the same coefficients work for all three coordinates, the vectors are coplanar. If two of the vectors are collinear, all three are coplanar regardless of the third vector.

Imagine two arrows starting at the same point on a desk. If one points along the edge and the other points diagonally, you can reach any point in the plane of the desk by moving in those two directions. A third arrow stays in the plane of the desk if you can get it by adding two such movements.

## How do you check whether three vectors are coplanar using their coordinates?

If a⃗ and b⃗ are noncollinear, then c⃗ is coplanar with them if and only if the following equation holds.

c⃗ = xa⃗ + yb⃗

Here, x and y are numbers that are uniquely determined for the chosen pair. Imagine moving first along a⃗ and then along b⃗. Each coefficient gives the length of the step as a multiple of the corresponding vector's length, and its sign tells you whether to move in the direction of the arrow or the opposite direction. The sum of the two steps stays in the same plane.

Write a separate equation for each coordinate. Choose two equations that uniquely determine x and y, then substitute those values into the remaining equation. If the coefficients are hard to find mentally, use [substitution or elimination](https://www.tezzy.kz/blog/sistemy-lineynyh-uravneniy).

> **Example.**
>
> Take the coordinate vectors i⃗(1; 0; 0) and j⃗(0; 1; 0). They are noncollinear. How can you express c⃗(x; y; 0) in terms of these vectors?
>
> Multiply the first vector by x and the second by y. Their sum is (x; 0; 0) + (0; y; 0) = (x; y; 0). The third coordinate of this sum is always zero. If the third coordinate of c⃗ is nonzero, no choice of coefficients can change that.
>
> **Answer.** c⃗ = xi⃗ + yj⃗. The vectors are coplanar.

![Vectors with the same x and y coordinates and different third coordinates.](https://www.tezzy.kz/blog/figures/komplanarnost-vektorov/z-zero.svg)

## How do you use coplanarity to find an unknown coordinate?

If a⃗ and b⃗ are noncollinear, the equation must hold for all three coordinates for the vectors to be coplanar. First try to find the coefficients from two equations that do not contain the parameter, then calculate the unknown coordinate. If these two equations do not determine the coefficients uniquely, check whether the whole system, including the parameter, has a solution.

> **Example.**
>
> For what value of m are the vectors a⃗(1; 2; 0), b⃗(0; 1; 1), and c⃗(2; m; 3) coplanar?
>
> 1. Vectors a⃗ and b⃗ are noncollinear. The first vector has a nonzero first coordinate, while the second has a first coordinate of zero. Also, b⃗ is a nonzero vector.
> 2. In the equation c⃗ = xa⃗ + yb⃗, the first coordinate gives x = 2, and the third gives y = 3.
> 3. The second coordinate gives m = 2x + y = 2 · 2 + 3 = 7. Check the whole vector: 2a⃗ + 3b⃗ = (2; 4; 0) + (0; 3; 3) = (2; 7; 3).
>
> **Answer.** m = 7.

![Vector c is the sum of 2a and 3b.](https://www.tezzy.kz/blog/figures/komplanarnost-vektorov/vector-sum.svg)

## How can you remember the steps?

Remember the three steps as “pair, coefficients, substitution.” First check the pair. If the vectors are noncollinear, find the coefficients and substitute them into the equation for the coordinate you have yet to use. If you are unsure about the signs when subtracting, review [vector operations using coordinates](https://www.tezzy.kz/blog/vektory-formuly-koordinaty).

> **Test trap: Two checks that are easy to miss.**
>
> Matching two coordinates is insufficient. For a noncollinear pair, if the third equation does not hold with the coefficients you already found, the vectors are not coplanar. If your two equations do not determine the coefficients uniquely, use a different pair of equations.
>
> If a⃗ and b⃗ are collinear, their linear combinations lie along a single line or give the zero vector. Even if c⃗ cannot be expressed as a combination of the pair, all three are still coplanar. Draw all three vectors from the same point. The direction of the pair and the direction of the third vector fit in a single plane.

## Where is coplanarity useful?

In problems involving the [equation of a plane](https://www.tezzy.kz/blog/uravnenie-ploskosti-po-tochke-i-normali), you often need to check which points lie in the same plane. Draw vectors from one point to the other three, and checking whether four points lie in one plane becomes a matter of checking three vectors.

## Check your understanding

### Check your understanding

**1. Which vector can be expressed in terms of i⃗(1; 0; 0) and j⃗(0; 1; 0) for any x, y, z?**

- A) (x; y; 1)
- B) (x; y; 0)
- C) (x; y; z) when z ≠ 0

<details><summary>Answer</summary>

**B) (x; y; 0)** — The third coordinates of i⃗ and j⃗ are zero. The third coordinate of any linear combination of these vectors is also zero.

</details>

**2. For a⃗(1; 2; 0), b⃗(0; 1; 1), and c⃗(2; m; 3), you already know that x = 2 and y = 3 in c⃗ = xa⃗ + yb⃗. Which equation still needs to be checked?**

- A) m = x + y
- B) m = x + 2y
- C) m = 2x + y
- D) m = 2x − y

<details><summary>Answer</summary>

**C) m = 2x + y** — For the second coordinate, the first vector contributes 2x and the second contributes y. This gives m = 4 + 3 = 7.

</details>

**3. Two nonzero vectors are collinear. A third points at an angle to them. Are all three coplanar?**

- A) Yes, all three can be drawn in the same plane.
- B) No, all three have to be collinear.
- C) Yes, but only if the third vector is replaced with the zero vector.

<details><summary>Answer</summary>

**A) Yes, all three can be drawn in the same plane.** — Draw the vectors from the same point. The line through the first two vectors and the third vector define a common plane.

</details>

## How to study this topic in Tezzy

1. Open [Study Notes](https://www.tezzy.org/app/conspects), select mathematics, and choose “Vectors and Transformations in Space.” Start with the chapter on vector operations. Before solving problems, look at the “Key Points” section and find the coplanarity test in the formula sheet.
2. Turn on the audio narration while you are on the go. The current paragraph is highlighted, and you can increase the speed up to 2×. When you can look at the written formulas, open the video explanations for the math formulas and repeat the calculations on paper.
3. After finishing the topic, answer the review questions. There are about 30. If you got a vector problem wrong, write out the equation for each coordinate again. You can review the formulas with true-or-false cards in the [formula trainer](https://www.tezzy.org/app/drill).

**What else do the study notes cover?** The dot product, equations of lines and planes, the sphere, and transformations in space.

> **Study notes on this topic** are available in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage based on the UNT (ENT) specifications, audio, and a test right after the reading.

## Frequently asked questions

**Are two vectors always coplanar?**

Yes. If you draw them from the same starting point, there is a plane that contains both.

**Is checking two coordinates enough to establish coplanarity?**

No. The coefficients found from two equations must also work in the third.

**What if two of the three vectors are collinear?**

All three are coplanar. The collinear pair defines one direction, and that direction and the third vector lie in a common plane.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/komplanarnost-treh-vektorov). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
