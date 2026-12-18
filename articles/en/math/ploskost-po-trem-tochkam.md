---
id: "ploskost-po-trem-tochkam"
title: "How to Find the Equation of a Plane Through Three Points: A Normal from Two Vectors"
description: "Learn how to find the equation of a plane through three points. Find the normal from two vectors, check your answer by substitution, and see what happens when the points are collinear."
language: "en"
category: "math"
published: "2026-12-09"
source_url: "https://www.tezzy.kz/blog/kak-sostavit-uravnenie-ploskosti-po-trem-tochkam"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["equation of a plane through three points", "how to find a plane equation given 3 points", "find the equation of a plane from three points", "general equation of a plane through three points", "how to find a normal vector from two vectors", "plane through three collinear points"]
---

# How to Find the Equation of a Plane Through Three Points: A Normal from Two Vectors

Draw two vectors from the same point, find a normal perpendicular to both, and check the equation using all three points. See what happens when the points lie on a single line.

To find the equation of a plane through three points, draw two vectors from one point to the other two. Find a nonzero normal vector perpendicular to both vectors, and use its components as the coefficients of x, y, and z. Use any of the three points to find the constant term D. The three points determine a unique plane if they do not lie on a single line.

Imagine a sheet of cardboard with three marks on it. Draw two arrows from one mark to the other two. Both arrows lie in the sheet, and you can picture the normal as a pencil sticking out of the sheet at a right angle. If the marks line up, you can rotate the sheet around that line and keep all three points on it.

## How do you find a common normal from three points?

Suppose you are given points P, Q, and R. Start both arrows at P and label them PQ⃗ and PR⃗. For each vector, subtract the starting point's coordinates from the endpoint's coordinates. Using the [formula for vector components](https://www.tezzy.kz/blog/vektory-formuly-koordinaty), if P = (x₁; y₁; z₁) and Q = (x₂; y₂; z₂), then

**PQ⃗ = (x₂ − x₁; y₂ − y₁; z₂ − z₁).**

Write the normal vector as n⃗(A; B; C). The components of two nonzero perpendicular vectors satisfy the following equation.

**x₁x₂ + y₁y₂ + z₁z₂ = 0**

Apply this condition twice. First, multiply the corresponding components of the normal and PQ⃗ and set their sum equal to zero. Then do the same with PR⃗. This gives you two equations in A, B, and C. If the vectors are noncollinear, any displacement along the plane can be expressed in terms of them. So it is enough to set both [dot products](https://www.tezzy.kz/blog/skalyarnoe-proizvedenie-vektorov) equal to zero.

Express two components of the normal in terms of the remaining free component. You can give that component any convenient nonzero value. In the example below, the system shows which component you can choose and how the others depend on it.

![The normal is perpendicular to vectors PQ and PR.](https://www.tezzy.kz/blog/figures/ploskost-po-trem-tochkam/normal.svg)

## How do you write the general equation of a plane through three points?

Once you have the normal, choose one of the original points with coordinates x₀, y₀, z₀. For any point in the plane, the arrow from the chosen point to that point is perpendicular to the normal. The differences in parentheses are the components of that arrow, and the entire left-hand side is its dot product with the normal.

**A(x − x₀) + B(y − y₀) + C(z − z₀) = 0**

Expand the parentheses to get **Ax + By + Cz + D = 0**. If you prefer to find the constant term directly, use **D = −(Ax₀ + By₀ + Cz₀)**. The guide to [finding a plane equation from a point and a normal](https://www.tezzy.kz/blog/uravnenie-ploskosti-po-tochke-i-normali) gives you more practice with this step.

> **Example: Three points on the coordinate axes.**
>
> Find the plane through P(1; 0; 0), Q(0; 1; 0), and R(0; 0; 1).
>
> 1. Subtract the coordinates of P. You get PQ⃗ = (−1; 1; 0) and PR⃗ = (−1; 0; 1).
> 2. Set the dot products equal to zero: −A + B = 0 and −A + C = 0. This gives B = A and C = A. With A = 1, the normal is (1; 1; 1).
> 3. Substitute the coordinates of P: (x − 1) + y + z = 0.
>
> **The answer is x + y + z − 1 = 0.** Substituting P gives 1 + 0 + 0 − 1 = 0, substituting Q gives 0 + 1 + 0 − 1 = 0, and substituting R gives 0 + 0 + 1 − 1 = 0.

## What if the three points lie on a single line?

> **Example: Three points on the same axis.**
>
> Replace Q and R in the example with (0; 0; 0) and (−1; 0; 0). Then PQ⃗ = (−1; 0; 0) and PR⃗ = (−2; 0; 0). The second vector is twice the first, so the points lie on a single line.
>
> Both perpendicularity conditions give A = 0. Using P gives D = 0. You can use any equation By + Cz = 0 where B and C are not both zero. For example, all three points satisfy both y = 0 and z = 0. Infinitely many planes pass through the line they share.

## How can you remember the steps and avoid mistakes?

Keep four words in mind: **arrows, normal, point, check**. Subtract the coordinates of the same starting point from the coordinates of both endpoints. Check the normal with two dot products. The point determines the constant term, and substituting all three points catches sign errors.

> **Common test trap.**
>
> The zero triple (0; 0; 0) gives two zero dot products, but it has no direction. Use a nonzero normal. When simplifying an equation, divide all the coefficients, including D, by the same nonzero factor.

## When is the equation of a plane useful?

For example, the three vertices of a triangular face determine the plane of that face. If you then need to find the [distance from a point to a plane](https://www.tezzy.kz/blog/rasstoyanie-ot-tochki-do-ploskosti), start with the plane's equation. You will use the coefficients you already found.

## Mini-quiz

### Check your understanding

**1. Which vector is perpendicular to both (−1; 1; 0) and (−1; 0; 1)?**

- A) (1; 1; −1)
- B) (1; 1; 1)
- C) (1; 0; 1)

<details><summary>Answer</summary>

**B) (1; 1; 1)** — The dot products give −1 + 1 + 0 = 0 and −1 + 0 + 1 = 0.

</details>

**2. A plane with normal (1; 1; 1) passes through (0; 0; 1). What is D?**

- A) 1
- B) 0
- C) −1

<details><summary>Answer</summary>

**C) −1** — Substitute the coordinates to get 0 + 0 + 1 + D = 0. So D = −1.

</details>

**3. How many planes pass through three distinct points on a single line?**

- A) One
- B) Infinitely many
- C) None

<details><summary>Answer</summary>

**B) Infinitely many** — Any plane containing that line passes through all three points.

</details>

## How to study this topic in Tezzy

1. Open [“Study Guides”](https://www.tezzy.org/app/conspects), select mathematics, and choose “Vectors and Transformations in Space.” Start with the chapter on equations. After working through the example, look at “Key Points” and the quick reference to recall the steps from memory.
2. If you are reading at home, write down the coordinates from the example and try to find the normal on your own. On the go, play the audio at up to 2× speed. The app highlights the current paragraph, so it is easy to find where you left off after a pause.
3. The topic ends with around 30 review questions. Start with a few and note which step tripped you up. Reinforce the formulas with the true-or-false cards in the [formula trainer](https://www.tezzy.org/app/drill).

**What else the study guide covers.** The equation of a sphere, angles in space, symmetry, translation, and dilation.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math), with material aligned to the UNT (ENT) specifications, audio, and a test right after the reading.

## Frequently asked questions

**How do you find the equation of a plane through three points?**

Draw vectors from one point to the other two. Solve two equations for their common normal, then substitute the coordinates of one point to determine the constant term.

**Can you find the general equation of a plane through three points without finding a normal?**

Yes. Substitute the coordinates of each point into Ax + By + Cz + D = 0 and solve the system. If the points do not lie on a single line, all valid sets of coefficients differ by a common nonzero factor.

**How can you check that the plane passes through all three given points?**

Substitute each set of three coordinates into the left-hand side of the general equation. All three results should equal zero.

**Can you find a unique equation if the three points lie on a single line?**

Infinitely many planes pass through these three points. Each contains the entire line on which the points lie.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-sostavit-uravnenie-ploskosti-po-trem-tochkam). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
