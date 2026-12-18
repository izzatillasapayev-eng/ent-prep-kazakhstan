---
id: "ploshchad-mezhdu-grafikami"
title: "Area between curves: How to find it using an integral"
description: "Find the area between curves using a definite integral. Two examples show how to identify the upper curve and where to split the interval."
language: "en"
category: "math"
published: "2026-12-09"
source_url: "https://www.tezzy.kz/blog/ploshchad-mezhdu-grafikami-funkciy"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["area between curves", "area between two curves using an integral", "area between a line and a parabola", "how to find area using a definite integral", "finding intersections for integration"]
---

# Area between curves: How to find it using an integral

Subtract the lower function from the upper one and integrate the difference. Two examples show how to find the bounds and what to do when the curves switch places.

To find the area between curves, subtract the lower function from the upper one and take the definite integral of the difference. If the curves switch places on the given interval, split the interval at the points where their order changes. On each part, subtract the lower function from the upper one again, then add the resulting areas.

Imagine cutting the shaded region in the diagram into narrow vertical strips. The height of each strip is the distance from the lower curve to the upper curve at the same x. The thinner the strips, the more accurately the sum of their areas describes the whole region.

## How do you find the area if one curve is always above the other?

For continuous functions on the interval from a to b where f ≥ g, the formula below gives the area.

**S = ∫ₐᵇ(f(x) − g(x)) dx.**

The difference inside the integral gives the height of the strip. The bounds a and b mark its leftmost and rightmost positions along the x-axis. If the curves themselves enclose the region, the x-coordinates of their intersections give the bounds. If the problem gives you the bounds, mark them on the diagram right away.

![A vertical strip between the curves on the interval from a to b.](https://www.tezzy.kz/blog/figures/ploshchad-mezhdu-grafikami/poloska.svg)

Even if both curves lie below the x-axis, calculate the strip's height in the same order. Subtract the smaller function value from the larger one at the same x.

Use the Newton–Leibniz formula to evaluate the integral.

**∫ₐᵇ f(x) dx = F(b) − F(a).**

Here F is an antiderivative of the integrand. In an area problem, find the antiderivative of the difference. If this step still takes you the longest, read the explanation of [antiderivatives and definite integrals](https://www.tezzy.kz/blog/pervoobraznaya-i-integral).

### A line and a parabola

> **Example.**
>
> Find the area of the region bounded by the graphs of y = 2x and y = x².
>
> 1. Set the function values equal. From x² = 2x, you get x(x − 2) = 0, so x = 0 or x = 2. If factoring the expression is difficult, review [solving quadratic equations](https://www.tezzy.kz/blog/kvadratnoe-uravnenie-formula).
> 2. Test x = 1 between the intersections. On the line, y = 2. On the parabola, y = 1. There are no other intersections between 0 and 2, so the line stays above the parabola throughout this interval.
> 3. Write S = ∫₀²(2x − x²) dx. An antiderivative of the difference is x² − x³/3. At x = 2, it is 4 − 8/3 = 4/3, and at x = 0, it is 0.
>
> **Answer — 4/3 square units.**

## What if the curves switch places?

Mark the endpoints of the given interval and every intersection inside it. Between each pair of neighboring marks, compare the function values at one test point. For continuous curves, the order stays the same over that part until they meet again. The familiar technique from the [interval method](https://www.tezzy.kz/blog/metod-intervalov) is useful here.

Pick a convenient number strictly inside the part you're checking. At an intersection, the values are equal, so substituting the endpoint won't tell you which curve is higher. If the equation for the intersections has several roots, check each one against the bounds given in the problem.

### The same curves on the interval from 0 to 3

![Two regions between the line and the parabola on either side of the intersection.](https://www.tezzy.kz/blog/figures/ploshchad-mezhdu-grafikami/peresechenie.svg)

> **Example.**
>
> Find the area between y = 2x and y = x² bounded on the sides by the lines x = 0 and x = 3.
>
> The intersection with x-coordinate 2 now lies inside the interval. From 0 to 2, the line is higher, as in the first example. To the right of the intersection, x² is greater than 2x: the difference x² − 2x = x(x − 2) is positive when x > 2. The parabola is higher there.
>
> S = ∫₀²(2x − x²) dx + ∫₂³(x² − 2x) dx.
>
> - From 0 to 2, integrate 2x − x². The area of this part is 4/3.
> - From 2 to 3, integrate x² − 2x. The antiderivative x³/3 − x² gives 9 − 9 = 0 at x = 3 and 8/3 − 4 = −4/3 at x = 2. The area of the second part is 0 − (−4/3) = 4/3.
>
> **Answer — 4/3 + 4/3 = 8/3 square units.**

## How can you remember the order and avoid mistakes?

On scratch paper, draw a vertical segment between the curves. Put a plus sign at the top and a minus sign at the bottom. Where the curves cross, repeat these markings on both sides and label the bounds of each part. Then check that each part has its own integral with the correct order of subtraction.

> **Common test trap.**
>
> Taking the absolute value of the whole integral can hide part of the area. In the example on the interval from 0 to 3, integrating 2x − x² gives 0 because the result to the left of the intersection is 4/3 and the result to the right is −4/3. To find the area, add the positive areas of the individual parts. When evaluating the antiderivative, always start with its value at the right bound and subtract its value at the left bound.

## Check your understanding

### Check your understanding

**1. Which difference should you use for the area between y = 2x and y = x² to the right of the intersection with x-coordinate 2?**

- A) 2x − x²
- B) x² − 2x
- C) x² + 2x
- D) x²

<details><summary>Answer</summary>

**B) x² − 2x** — When x > 2, the difference x² − 2x = x(x − 2) is positive. The parabola is higher, so subtract 2x from x².

</details>

**2. Where should you split the interval from 0 to 3 to calculate the area between y = x² and y = 2x?**

- A) At x = 0
- B) At x = 2
- C) At x = 3
- D) No split is needed

<details><summary>Answer</summary>

**B) At x = 2** — The equation x(x − 2) = 0 gives 0 and 2. Only 2 lies inside the interval, and the difference changes sign as you cross that point.

</details>

**3. What is the area between y = 2x and y = x² on the interval from 0 to 3 if the area on each side of the intersection is 4/3?**

- A) 0
- B) 4/3
- C) 8/3
- D) −4/3

<details><summary>Answer</summary>

**C) 8/3** — Add the areas of the two parts: 4/3 + 4/3 = 8/3.

</details>

## How to study this topic in Tezzy

1. Open [“Study Notes”](https://www.tezzy.org/app/conspects), choose Math, and find “Introduction to Calculus.” Start with the chapter on antiderivatives and integrals, then compare your notes with “Key Points” and the quick reference.
2. When you're on the go, play the audio with the current paragraph highlighted. You can increase the speed to 2×. At home, watch the video explanation of the area formula and repeat the calculation in your notebook.
3. Open [“The Integral Is Area”](https://www.tezzy.kz/interaktivy) and move the limits of integration to see how the shaded region changes right away. In check mode, set the bounds at the intersections of the curves.
4. Answer the questions at the end of the topic. There are about 30. After each solution, check that the limits of integration match the bounds in your diagram. If you mix up how the formulas are written, practice with the true/false cards in the formula trainer.

## What else the study notes cover

Limits, derivatives and tangent lines, and volumes of solids of revolution.

> **Study notes on this topic** — on [Tezzy](https://www.tezzy.kz/konspekty/math): a topic aligned with the UNT (ENT) exam specifications, audio, and a quiz right after reading.

## Frequently asked questions

**How do you find the limits of integration if they aren't given?**

Set the function values equal. For a region enclosed by two curves, use the x-coordinates of the intersections at its left and right edges.

**Do you need to split the region if both curves are below the x-axis?**

Look at how the curves are positioned relative to each other. Even if both are below the axis, the upper function's value minus the lower function's value is still nonnegative.

**Where do you split the interval if the curves switch places?**

Split the interval at the x-coordinates of the intersections where the upper curve becomes the lower one. Determine the order of subtraction afresh on each part.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/ploshchad-mezhdu-grafikami-funkciy). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
