---
id: "uravnenie-ploskosti"
title: "Equation of a plane: How to write it from a point and a normal vector"
description: "Learn how to write the equation of a plane from a point and a normal vector, find the constant term, and check two points by substitution. Includes formulas, examples with answers, and a short quiz."
language: "en"
category: "math"
published: "2026-12-04"
source_url: "https://www.tezzy.kz/blog/uravnenie-ploskosti-po-tochke-i-normali"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["equation of a plane", "plane equation from a point and normal vector", "general equation of a plane", "normal vector of a plane", "how to tell if a point lies on a plane", "constant term in a plane equation"]
---

# Equation of a plane: How to write it from a point and a normal vector

Use the normal vector's components to get the coefficients and the given point to find the constant term. Then check two points by substitution.

To write the equation of a plane from a point and a normal vector, put the components of the normal vector in front of the parentheses. Inside the parentheses, subtract the point's coordinates from x, y, and z. For a point M₀(x₀; y₀; z₀) and a normal vector n⃗(A; B; C), you get the equation **A(x − x₀) + B(y − y₀) + C(z − z₀) = 0**. Expand the parentheses and combine the terms without variables to get the general form.

Picture a sheet of cardboard with a pencil held at a right angle to it. The pencil's direction tells you how the sheet is oriented. To show where the sheet itself lies, mark a point on it. In the problem, M₀ is that point, and the pencil represents a **normal vector**, any nonzero vector perpendicular to the plane.

## How do you write the equation of a plane from a point and a normal vector?

Start with the three differences in parentheses. They show how the coordinates change as you go from the known point M₀ to an arbitrary point M(x; y; z). If M also lies on the plane, the vector from M₀ to M runs along the plane and is perpendicular to the normal vector. At M₀ itself, all three differences are zero.

![The normal vector is at right angles to the vector from M₀ to M.](https://www.tezzy.kz/blog/figures/uravnenie-ploskosti/normal.svg)

The dot product of two perpendicular nonzero vectors is zero. Multiply each difference by the corresponding component of the normal vector and add the products to get the left-hand side of the equation. If the dot product is nonzero, M lies outside the plane.

If you need a refresher on finding a vector's components from two points, see the [guide to vectors](https://www.tezzy.kz/blog/vektory-formuly-koordinaty). The article on the [dot product](https://www.tezzy.kz/blog/skalyarnoe-proizvedenie-vektorov) explains why a right angle gives zero.

Expanding the parentheses gives **Ax + By + Cz + D = 0**. The coefficients A, B, and C stay with their respective variables and form the components of the normal vector. They satisfy **A² + B² + C² ≠ 0**. The constant term **D = −(Ax₀ + By₀ + Cz₀)** combines the constant terms and determines the position of the plane when A, B, and C are fixed.

> **Example.**
>
> **Write the equation** of the plane through A(1; −1; 2) with normal vector n⃗(3; −2; 1).
>
> 1. Substitute the given values. You get 3(x − 1) − 2(y + 1) + (z − 2) = 0. There is a plus sign in the parentheses with y because you subtract −1 from y.
> 2. Expand the parentheses. You get 3x − 3 − 2y − 2 + z − 2 = 0. The constant terms give −3 − 2 − 2 = −7.
> 3. Substitute the original point into the resulting equation. The left-hand side gives 3 + 2 + 2 − 7 = 0.
>
> **Answer — 3x − 2y + z − 7 = 0.**

## How do you check whether a point lies on a plane?

Substitute the point's coordinates for x, y, and z on the left-hand side of the general equation. If the result is exactly zero, the point lies on the plane. Substitute each new point separately and keep the constant term.

> **Example.**
>
> **Check two points** for the plane 6x + 3y + 2z − 6 = 0. The points are P(0; 2; 0) and Q(0; 0; 2).
>
> 1. For P, the terms with x and z are zero. That leaves 3 · 2 − 6 = 0.
> 2. For Q, the terms with x and y are zero. That leaves 2 · 2 − 6 = −2.
>
> **Answer.** P lies on the plane. Q lies outside the plane.

The points have the same nonzero coordinate value, but it is y for P and z for Q. The coefficients of y and z are different, so the substitutions give different results.

## How do you remember where the point and the normal vector go?

Write two reminders above the formula, **“normal vector outside the parentheses”** and **“point inside.”** Then substitute M₀ directly into the form with parentheses. In each pair of parentheses, a number is subtracted from itself. If any expression in parentheses is still nonzero, check the sign of that coordinate before expanding.

> **Common test mistake.**
>
> Check the minus signs before you expand. When y₀ = −1, you get y + 1, and multiplying by −2 during expansion gives a constant term of −2. If you divide the equation by a common nonzero factor, divide the constant term too.

## Where is the equation of a plane useful?

In a cube problem, you can put the origin at a vertex and run the axes along the edges. Then you can check whether a vertex lies on a given plane by substitution, even if it is hard to see in the diagram. To practice reading these diagrams, see the [guide to solid geometry problems](https://www.tezzy.kz/blog/stereometriya-formuly).

## Short quiz

### Check your understanding

**1. Which vector is normal to the plane 2x − 3y + 6z − 12 = 0?**

- A) (2; −3; −12)
- B) (2; −3; 6)
- C) (2; 3; 6)
- D) (−3; 2; 6)

<details><summary>Answer</summary>

**B) (2; −3; 6)** — Take the coefficients of x, y, and z in that order. The constant term −12 is separate from the components of the normal vector.

</details>

**2. What condition holds for a plane Ax + By + Cz + D = 0 that passes through the origin?**

- A) D = 0
- B) A = B = C = 0
- C) A² + B² + C² = 0
- D) D ≠ 0

<details><summary>Answer</summary>

**A) D = 0** — Substitute x = y = z = 0. Only D remains on the left, so D must equal zero.

</details>

**3. Which point lies on the plane 6x + 3y + 2z − 6 = 0?**

- A) (0; 0; 2)
- B) (0; 0; 0)
- C) (0; −4; 0)
- D) (0; 0; 3)

<details><summary>Answer</summary>

**D) (0; 0; 3)** — For the point (0; 0; 3), you get 2 · 3 − 6 = 0.

</details>

**4. How can you change the general equation and still get the same plane for any valid normal vector and any D?**

- A) Set D to zero
- B) Multiply only A, B, and C by −1
- C) Multiply A, B, C, and D by −1
- D) Replace the components of the normal vector with their squares

<details><summary>Answer</summary>

**C) Multiply A, B, C, and D by −1** — The entire left-hand side changes sign. Every point that made it zero still satisfies the equation.

</details>

## How to study this topic in Tezzy

1. Open [“Study Guides”](https://www.tezzy.org/app/conspects), choose Mathematics, and select “Vectors and Transformations in Space.” Find the plane formula in the chapter on equations, then look at “Key Points” and the quick reference. Cover the formula and write it from memory beside the diagram.
2. Play the study guide audio while you're on the go. It highlights the current paragraph, and you can increase the speed to 2×. At home, return to the formula and watch the math formula videos. Check the order of the coordinates in the equation.
3. After the topic, choose a few of the roughly 30 questions to check your understanding. To review formulas, open [formula practice](https://www.tezzy.org/app/drill) and use the true-or-false cards. After the round, review your mistakes and redo the substitution in the problem where you lost a sign.

**What else the study guide covers** — equations of spheres and lines, angles and distances in space, symmetries, and dilations.

> **Study guide for this topic** — on [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage based on the UNT (ENT) specifications, audio, and a quiz you can take right after reading.

## Frequently asked questions

**How do you write the equation of a plane from a point and a normal vector?**

Use the components of the normal vector as the coefficients of x, y, and z. Substitute the given point and choose a constant term that makes the sum equal zero.

**What does D mean in the equation of a plane?**

It is the constant term. When the coefficients of x, y, and z are fixed, changing D gives a parallel plane.

**How do you tell whether a point lies on a plane?**

Substitute the point's coordinates into the left-hand side of the general equation. If the result is zero, the point lies on the plane.

**Can y be absent from the equation of a plane?**

Yes. In that case, the coefficient of y is zero and the second component of the normal vector is also zero.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/uravnenie-ploskosti-po-tochke-i-normali). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
