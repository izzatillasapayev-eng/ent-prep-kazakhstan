---
id: "pervoobraznaya-i-integral"
title: "Antiderivatives and integrals: Formula table, the Newton–Leibniz formula, and area"
description: "What is an antiderivative, and how do you evaluate an integral using the Newton–Leibniz formula? Includes a formula table, two worked problems, and a mini-quiz on area under a curve."
language: "en"
category: "math"
published: "2026-12-01"
source_url: "https://www.tezzy.kz/blog/pervoobraznaya-i-integral"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["antiderivative", "integral", "Newton–Leibniz formula", "antiderivative and indefinite integral", "antiderivative table", "antiderivative of 1/x", "antiderivative of sine", "area under a curve"]
---

# Antiderivatives and integrals: Formula table, the Newton–Leibniz formula, and area

Find an antiderivative using the table, check it by differentiating, and calculate the area under a curve using the Newton–Leibniz formula.

An **antiderivative** of a function f on an interval is a function F for which F′(x) = f(x) at every point in that interval. The indefinite integral represents all such functions as F(x) + C, where C is an arbitrary constant. If the integral has limits, the Newton–Leibniz formula gives a number. When the graph lies above the x-axis, that number is the area under the curve.

Imagine shading the region under a parabola on graph paper. The squares along the curve are only partly shaded, which makes them awkward to count. An integral lets you calculate the area using the same antiderivative you can check in one step by taking its derivative.

## How do you find an antiderivative? Formula table

Read the table of [derivatives](https://www.tezzy.kz/blog/proizvodnaya-funkcii-zadachi) from right to left. When you differentiate a power, the exponent decreases by one and the original exponent becomes a factor. To recover the function, increase the exponent by one and divide by the new exponent. The factor then cancels when you check your work.

| What to integrate | Result | When to use it |
| --- | --- | --- |
| ∫ xⁿ dx | x⁽ⁿ⁺¹⁾/(n + 1) + C | n ≠ −1, on an interval where the power is defined |
| ∫ dx/x | ln ∣x∣ + C | On an interval where x ≠ 0 |
| ∫ sin x dx | −cos x + C | The argument is in radians |
| ∫ cos x dx | sin x + C | The argument is in radians |

The absolute value in ln ∣x∣ lets you write the answer for both positive and negative x. Choose an interval on one side of zero. Each side can have its own constant.

> **Example: Find the indefinite integral of 3x.**
>
> Use n = 1 in the power rule. The integral of x is x²/2 + C, and you can take the factor 3 outside the integral. This gives ∫ 3x dx = 3x²/2 + C, where C is still arbitrary.
>
> Check by differentiating. The derivative of x² is 2x, the factor 3/2 gives 3x, and the derivative of the constant is zero.
>
> **Answer — 3x²/2 + C.**

## How does the Newton–Leibniz formula work?

For a continuous function f on the interval [a, b], you can evaluate the definite integral using an antiderivative F.

**∫ₐᵇ f(x) dx = F(b) − F(a).**

If f(x) ≥ 0 throughout the interval, its graph, the x-axis, and the vertical lines x = a and x = b bound a **curvilinear trapezoid**. Its area is **S = ∫ₐᵇ f(x) dx**. On the diagram, start by drawing both vertical lines and shading the region down to the axis.

![A curvilinear trapezoid between the graph and the x-axis.](https://www.tezzy.kz/blog/figures/pervoobraznaya-i-integral/area.svg)

Why does the formula subtract one value from another? Imagine dividing the shape into narrow strips. The area of each strip is approximately its width times the height of the graph. Since F′ = f, this is also approximately the change in F across the same strip. When you add the changes, the values at shared boundaries cancel. The narrower the strips, the closer the approximation to the actual area, while the difference at the endpoints stays the same.

> **Example: Find the area under the parabola y = x² from x = 1 to x = 3.**
>
> The graph lies above the axis on this interval. You can use the antiderivative F(x) = x³/3. Evaluate it at each endpoint separately so you remember the lower limit.
>
> At the right endpoint, F(3) = 27/3 = 9. At the left endpoint, F(1) = 1/3. The difference is 9 − 1/3 = 26/3.
>
> **Answer — 26/3 square units.**

> **Common test trap: Where sign errors happen most often.**
>
> Substitute both limits into F and subtract the value at the lower limit from the value at the upper limit. Write a separate line for each limit. If the graph crosses the axis, split the shape at the crossing and add the areas of the two parts. In the definite integral, the region below the axis contributes a negative value.

![Areas of regions on both sides of the x-axis.](https://www.tezzy.kz/blog/figures/pervoobraznaya-i-integral/signed-area.svg)

## How can you remember the order of the steps?

On your scratch paper, write “find F → check F′ → substitute the limits” next to the ∫ sign. If there are no limits, finish by adding C. For sine and cosine, you can recover the correct sign by differentiating your proposed answer first. If you are unsure about the signs, review the [basic trigonometric formulas](https://www.tezzy.kz/blog/trigonometriya-formuly).

## Where else are integrals useful?

For shapes with straight sides, use [area formulas from plane geometry](https://www.tezzy.kz/blog/formuly-ploshchadey-figur). You need an integral when the upper boundary curves and the height changes from point to point. The same idea of adding small contributions works when you need to find displacement from a velocity graph.

## Mini-quiz

### Check your understanding

**1. How do you write all the antiderivatives of cos x?**

- A) −sin x + C
- B) sin x + C
- C) −cos x + C

<details><summary>Answer</summary>

**B) sin x + C** — The derivative of sin x is cos x, and the constant disappears when you differentiate.

</details>

**2. The antiderivative F equals 2 at the lower limit and 8 at the upper limit. What is the definite integral?**

- A) −6
- B) 10
- C) 6

<details><summary>Answer</summary>

**C) 6** — By the Newton–Leibniz formula, subtract the value at the lower limit from the value at the upper limit. This gives 8 − 2 = 6.

</details>

**3. A graph crosses the x-axis. The area above the axis is 5, and the area below it is 2. What is the total area of the shape?**

- A) 7
- B) 3
- C) −3

<details><summary>Answer</summary>

**A) 7** — Add the geometric areas. This gives 5 + 2 = 7.

</details>

## How to study this topic in Tezzy

1. Open [“Study Guides”](https://www.tezzy.org/app/conspects), choose mathematics, and find “Introduction to Calculus.” Read the chapter on antiderivatives, then skim “Key Points” and the reference sheet before solving problems.
2. While traveling, play the audio, which highlights the paragraph being read. You can increase the speed to 2×. At home, open the video explanations for the formulas and work through F(b) − F(a) again as you watch.
3. Open the [“An Integral Is an Area” interactive activity](https://www.tezzy.kz/interaktivy), follow the graph to see which region the integral describes, and check your understanding after the explanation.
4. Answer the questions at the end of the topic. There are about 30. If you mix up the sign of the antiderivative of sine, practice with true/false flashcards in the [formula trainer](https://www.tezzy.org/app/drill).

**What else the study guide covers** — substitution, area between curves, volume of a solid of revolution, distance traveled, and displacement.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage based on the UNT (ENT) specifications, audio, and a test you can take right after reading.

## Frequently asked questions

**What is an antiderivative of 2x?**

One antiderivative is x² because (x²)′ = 2x. All antiderivatives on the given interval can be written as x² + C.

**What is the indefinite integral of 1/x?**

It is ln ∣x∣ + C on each interval where x ≠ 0. When x > 0, the argument of the logarithm is x, and when x < 0, it is −x.

**What are the antiderivatives of sine and cosine?**

An antiderivative of sin x is −cos x, and an antiderivative of cos x is sin x. To write all antiderivatives of each function, add an arbitrary constant.

**What happens to C in the Newton–Leibniz formula?**

The constant appears in both values of the antiderivative and cancels out when you subtract. So for a definite integral, you can choose C = 0.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/pervoobraznaya-i-integral). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
