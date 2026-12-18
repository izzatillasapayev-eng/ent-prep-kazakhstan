---
id: "uravnenie-kasatelnoy"
title: "Equation of the Tangent Line to a Function: Formula and Steps"
description: "Use the derivative to write the equation of a tangent line. Find the point of tangency and the slope in four steps, work through two problems, and check your understanding."
language: "en"
category: "math"
published: "2026-12-02"
source_url: "https://www.tezzy.kz/blog/uravnenie-kasatelnoy-k-grafiku-funkcii"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["tangent line equation", "equation of the tangent line to a function", "geometric meaning of the derivative", "tangent line formula", "tangent line equation at x₀", "how to find a tangent line using the derivative", "tangent line parallel to a given line"]
---

# Equation of the Tangent Line to a Function: Formula and Steps

Use the derivative to find the slope and write the tangent line equation. One example gives you the point of tangency, and the other gives you a parallel line.

The equation of the tangent line to the graph of a function at the point with x-coordinate x₀ is **y = f(x₀) + f′(x₀)(x − x₀)**. The value f(x₀) gives the height of the point of tangency, and f′(x₀) gives the slope of the line. This formula requires the derivative at x₀.

Imagine placing a ruler along the right branch of a parabola. Near the vertex, its edge is almost horizontal. Farther up the branch, you have to tilt it more. Where you place the ruler determines both the height of the point and the slope of the tangent line.

## What is the geometric meaning of the derivative?

Mark two points on the graph. Keep one fixed at x₀ and move the other along the curve toward it. The line through both points is called a secant line. As Δx → 0, the secant line approaches its limiting position, the tangent line.

![Secant and tangent lines for two positions of point B](https://www.tezzy.kz/blog/figures/uravnenie-kasatelnoy/secant.svg)

This is the **geometric meaning of the derivative**. The slope of the tangent line equals the value of the derivative.

**k = f′(x₀) = tg α**

Here α is the angle from the positive direction of the Ox axis to the tangent line, measured counterclockwise. The sign of k tells you what the line should look like. If k is positive, the line rises from left to right. If k is negative, it falls, and if k is zero, it is horizontal.

In the tangent line formula, x − x₀ tells you how far you have moved horizontally from the point of tangency. Multiply this displacement by the slope to find how much the height changes along the line. Add the starting height f(x₀). At x = x₀, the expression in parentheses is zero, so the line passes exactly through the point on the graph.

![Point of tangency and slope triangle for the tangent line](https://www.tezzy.kz/blog/figures/uravnenie-kasatelnoy/tangent.svg)

## How do you write the tangent line equation at x₀?

1. **Find f(x₀).** Substitute x₀ into the original function. This is the y-coordinate of the point of tangency.
2. **Calculate f′(x).** Use the differentiation rules. If you have forgotten how to differentiate a power or a sum, see the [guide to derivatives](https://www.tezzy.kz/blog/proizvodnaya-funkcii-zadachi).
3. **Find f′(x₀).** Substitute x₀ into the derivative you found. This value becomes the coefficient of x.
4. **Substitute both values into the formula.** Expand the parentheses and check your answer by substituting x₀. You should get the y-coordinate from the first step.

> **Example.**
>
> **Example 1.** Write the equation of the tangent line to the graph of f(x) = x² + 1 at x₀ = −2.
>
> 1. The y-coordinate of the point of tangency is f(−2) = (−2)² + 1 = 5.
> 2. The derivative of the function is f′(x) = 2x.
> 3. The slope is f′(−2) = −4.
> 4. Substitution gives y = 5 − 4(x + 2) = −4x − 3.
>
> **Answer:** y = −4x − 3. Checking at x = −2 gives 8 − 3 = 5. The slope is negative, so the tangent line falls from left to right.

## How do you find a tangent line parallel to a given line?

The line y = mx + n has slope m. A tangent line parallel to it has the same slope, so start with the equation **f′(x₀) = m**. If there are several roots, check each one. Different points of tangency can have the same slope.

> **Example.**
>
> **Example 2.** Find the tangent lines to the graph of f(x) = x³ that are parallel to the line y = 3x + 5.
>
> The derivative is f′(x) = 3x². Set it equal to 3 to get x₀² = 1. So x₀ = 1 or x₀ = −1.
>
> - At x₀ = 1, the y-coordinate is 1. The tangent line is y = 1 + 3(x − 1) = 3x − 2.
> - At x₀ = −1, the y-coordinate is −1. The tangent line is y = −1 + 3(x + 1) = 3x + 2.
>
> **Answer:** y = 3x − 2 and y = 3x + 2. Both lines have slope 3. The first gives 1 at x = 1, and the second gives −1 at x = −1.

## How can you remember the formula and avoid mistakes?

Write down two questions side by side: “At what height?” and “With what slope?” Under the first, write f(x₀), and under the second, write f′(x₀). After expanding the parentheses, check the height by substituting x₀ and check the slope by looking at the coefficient of x.

> **Test trap.**
>
> At x₀ = −2, write out the full difference: x − (−2) = x + 2. Another common mistake is to use the given line’s constant term for the parallel tangent line. Take the coefficient of x from the given line. The tangent line’s constant term comes from substituting the point of tangency. If you lose track of signs when expanding parentheses, practice with [linear equations](https://www.tezzy.kz/blog/lineynye-uravneniya).

Horizontal tangent lines are useful for [finding extrema of a function](https://www.tezzy.kz/blog/ekstremumy-funkcii). Look for points where f′(x₀) = 0, then check how the sign of the derivative changes around each point.

## Mini quiz

### Check your understanding

**1. What is the slope of the tangent line to f(x) = x² at x₀ = 3?**

- A) 9
- B) 6
- C) 3
- D) −6

<details><summary>Answer</summary>

**B) 6** — The derivative is 2x, so f′(3) = 6. The number 9 is the y-coordinate of the point of tangency.

</details>

**2. Which line is tangent to the graph of f(x) = x² + 2 at x₀ = 0?**

- A) y = 0
- B) y = 2x
- C) y = 2x + 2
- D) y = 2

<details><summary>Answer</summary>

**D) y = 2** — f(0) = 2 and f′(0) = 0. The line is horizontal and passes through (0, 2).

</details>

**3. At what x₀ is the tangent line to the graph of f(x) = x² parallel to the line y = −2x + 7?**

- A) x₀ = −1
- B) x₀ = 1
- C) x₀ = −2
- D) x₀ = 7

<details><summary>Answer</summary>

**A) x₀ = −1** — Set 2x₀ equal to −2. Divide both sides by 2 to get −1.

</details>

## How to study this topic in Tezzy

1. Open [“Study Guides”](https://www.tezzy.org/app/conspects), choose Mathematics, and select “Introduction to Calculus.” Read the chapter on derivatives and tangent lines, then look at “Key Points” and the quick reference. Try writing the formula from memory.
2. Watch the video explanation of the tangent line formula. If you are reviewing on the go, turn on the audio with paragraph highlighting. You can increase the playback speed to 2×.
3. Open [“Derivative and Slope”](https://www.tezzy.kz/interaktivy). Watch how the slope of the tangent line changes as the point of tangency moves along the graph.
4. After studying the topic, answer about 30 practice questions. Then open the [formula trainer](https://www.tezzy.org/app/drill) with true-or-false cards and review your mistakes at the end of the round.

**What else the study guide covers.** Limits, continuity and asymptotes, analyzing functions, antiderivatives and integrals, and mathematical modeling.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage aligned with the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**How do you find the equation of a tangent line that passes through a point off the graph?**

Write the tangent line formula with x₀ unknown, then substitute the coordinates of the point off the graph for x and y. The values you find for x₀ give the points of tangency. Write a separate equation for each one.

**When is the tangent line to a function’s graph horizontal?**

When f′(x₀) = 0 at the point of tangency. The term containing x vanishes, so the entire line stays at the same height: y = f(x₀).

**How do you check the tangent line equation at x₀?**

Write your answer in the form y = kx + b. At x = x₀, the right-hand side should equal f(x₀), and the coefficient k should equal f′(x₀).

**How do you find the point of tangency if the slope is given?**

Set the derivative equal to the given slope and solve for x₀. To get the y-coordinate of each point you find, substitute x₀ into the original function.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/uravnenie-kasatelnoy-k-grafiku-funkcii). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
