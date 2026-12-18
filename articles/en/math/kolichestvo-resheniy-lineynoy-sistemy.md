---
id: "kolichestvo-resheniy-lineynoy-sistemy"
title: "How to determine the number of solutions to a system of linear equations"
description: "Find the number of solutions to a system of linear equations from its coefficients and constant terms. Work through parallel and coincident lines and an example with a parameter."
language: "en"
category: "math"
published: "2026-12-08"
source_url: "https://www.tezzy.kz/blog/kolichestvo-resheniy-lineynoy-sistemy"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["number of solutions to a system of linear equations", "when does a system of linear equations have no solution", "when does a system have infinitely many solutions", "number of solutions to a system with a parameter", "how to determine the number of solutions from coefficients"]
---

# How to determine the number of solutions to a system of linear equations

Compare the coefficients and constant terms to tell intersecting, parallel, and coincident lines apart. Then work through an example with a parameter.

If each of the two linear equations describes a line, the number of solutions to the system equals the number of points the lines share. Intersecting lines give one solution, distinct parallel lines give no solutions, and coincident lines give infinitely many.

## How do you determine the number of solutions from the coefficients?

Rewrite the equations in the form a₁x + b₁y = c₁ and a₂x + b₂y = c₂. For each equation to describe a line, at least one variable's coefficient must be nonzero. If a₂, b₂, and c₂ are all nonzero, compare the ratios.

- a₁/a₂ ≠ b₁/b₂ — **one solution**. The lines intersect.
- a₁/a₂ = b₁/b₂ ≠ c₁/c₂ — **no solutions**. The lines are distinct and parallel.
- a₁/a₂ = b₁/b₂ = c₁/c₂ — **infinitely many solutions**. The lines coincide.

First, divide the x coefficient in the first equation by the x coefficient in the second. Use the same order for the y coefficients. If the ratios are equal, you can multiply one equation by a number to make the left-hand sides identical. Then compare the right-hand sides. If they are identical, both equations describe the same line, and any point on that line is a solution. If the numbers on the right differ, the system has no solutions because the same expression would have to equal two different values at once.

![Intersecting, parallel, and coincident lines shown on three graphs.](https://www.tezzy.kz/blog/figures/kolichestvo-resheniy-lineynoy-sistemy/tri-sluchaya.svg)

## For which value of the parameter does the system have no solution?

> **Example: A parameter as the coefficient of x.**
>
> Find when the system ax + y = 3 and 2x + 2y = 8 has no solution.
>
> Double the first equation to get 2ax + 2y = 6. For its left-hand side to match the second equation, you need 2a = 2, so a = 1. When a = 1, the same expression 2x + 2y has to equal both 6 and 8. The lines have no point of intersection.
>
> To check the other values of a, subtract the doubled first equation from the second. This gives (2 − 2a)x = 8 − 6. When a ≠ 1, the coefficient of x is nonzero, so there is exactly one possible value of x. The first equation then gives exactly one value of y.
>
> **Answer** — when a = 1 there are no solutions, and for every other value of a there is one solution.

## How can you tell parallel and coincident lines apart?

Once you make the left-hand sides identical, subtracting the equations eliminates both variables. If the right-hand side also becomes zero, you only need to keep one original equation because the other describes the same line. If a nonzero number remains on the right, the system is inconsistent.

> **Test trap.**
>
> Multiply both sides of the equation, including the constant term. If the denominator in one of the ratios is zero, use [elimination or substitution](https://www.tezzy.kz/blog/sistemy-lineynyh-uravneniy). If you need to divide by an expression containing a parameter, handle the case where it equals zero separately.

The coefficients tell you the number of solutions before you calculate any coordinates. If the lines intersect and you need the coordinates, eliminate one variable and solve the resulting [linear equation in one variable](https://www.tezzy.kz/blog/lineynye-uravneniya).

## Mini-quiz

### Check your understanding

**1. After rewriting two equations of lines so their left-hand sides match, you get different numbers on the right. How many solutions does the system have?**

- A) One
- B) Infinitely many
- C) None

<details><summary>Answer</summary>

**C) None** — Different right-hand sides with identical left-hand sides give a contradiction. The lines are parallel and share no points.

</details>

**2. You can get one equation of a line from the other by multiplying both sides by a nonzero number. How many solutions does the system have?**

- A) Infinitely many
- B) None
- C) One

<details><summary>Answer</summary>

**A) Infinitely many** — Multiplication preserves all the solutions of the original equation. Both lines pass through the same points.

</details>

**3. How many solutions does the system 2x + 3y = 12 and 4x − 3y = 6 have?**

- A) None
- B) One
- C) Infinitely many

<details><summary>Answer</summary>

**B) One** — Adding the equations gives 6x = 18, so x = 3 and y = 2. Substitution gives 6 + 6 = 12 and 12 − 6 = 6.

</details>

## How to study this topic in Tezzy

1. Open [Study Notes](https://www.tezzy.org/app/conspects), choose math, and select “Systems of Linear Equations in Two Variables.” Read the section on the number of solutions, then find the conditions in the quick-reference guide. Try writing them in your notebook from memory.
2. Watch the video explanation of the formulas and try sketching three pairs of lines. While traveling, you can listen to the study notes. The app highlights the current paragraph, and you can increase the speed to 2×.
3. After studying the topic, answer about 30 questions to check your understanding. If you mix up which ratios are equal, open the [formula trainer](https://www.tezzy.org/app/drill) and work through the true-or-false cards. At the end of the round, review your mistakes and rewrite the condition you got wrong.

**What else the study notes cover.** Substitution and elimination, models for word problems, symmetric systems, and systems involving circles.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage based on the UNT (ENT) exam specification, audio, and a test you can take right after reading.

## Frequently asked questions

**Can a system of two linear equations have exactly two solutions?**

If two lines pass through the same two points, they coincide. Every point on that line is then a solution to the system.

**When does a system of linear equations have no solution?**

For two equations that describe lines, this happens when the lines are distinct and parallel. Subtracting equations with identical left-hand sides gives a statement that zero equals a nonzero number.

**How do you determine the number of solutions if one coefficient is zero?**

If zero is in the denominator of a ratio, use elimination or substitution.

**What should you check after finding the parameter value?**

Plug the value into the original equations and compare the constant terms after making the left-hand sides identical. This lets you tell coincident lines from distinct parallel lines.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kolichestvo-resheniy-lineynoy-sistemy). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
