---
id: "period-trigonometricheskoy-funkcii"
title: "Period of a Trigonometric Function: How to Find It from the Formula"
description: "How to find the period of a trigonometric function from its formula. Calculate the periods of sine and tangent and see how shifting the graph affects the answer."
language: "en"
category: "math"
published: "2026-12-07"
source_url: "https://www.tezzy.kz/blog/period-trigonometricheskoy-funkcii"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["period of a trigonometric function", "how to find the period of sine and tangent", "sine period formula", "fundamental period of tangent", "period of a shifted sine wave"]
---

# Period of a Trigonometric Function: How to Find It from the Formula

Find the fundamental periods of sine and tangent from the coefficient of x. Three examples show how to check the answer by substitution and account for a shift.

To find the fundamental period of a trigonometric function with argument kx + b, divide the original period by the absolute value of the coefficient of x. The original period is 2π for sine and cosine and π for tangent and cotangent. The formula applies if k ≠ 0 and any multiplier in front of the function is nonzero.

On a sine wave, you can measure the period between adjacent peaks. A shift moves both peaks by the same distance. A horizontal compression brings them closer together.

## How do you use the formula to find the periods of sine and tangent?

For a periodic function, whenever x is in the domain, x ± T are also in the domain, and f(x + T) = f(x), where T ≠ 0. **The fundamental period is the smallest positive period.** If the graph repeats after one cycle, it also repeats after two cycles. To find the fundamental period, look for the shortest step.

For Af(kx + b) + m, where A ≠ 0 and k ≠ 0, use this formula.

**T = T₀/|k|**

Here, T₀ is the fundamental period of the original function. For sine and cosine, this gives **T = 2π/|k|**. For tangent and cotangent, it gives **T = π/|k|**.

Why are the original periods different? On the unit circle, sine and cosine return to their original values after a full revolution. Both change sign after half a revolution. Tangent is the ratio of sine to cosine, so the two minus signs in the fraction cancel and tangent repeats after half a revolution. To review this relationship, see the [explanation of basic trigonometric formulas](https://www.tezzy.kz/blog/trigonometriya-formuly).

Why divide? When x changes by T, the entire argument kx + b changes by kT. The larger |k| is, the smaller the step along the x-axis needed for the argument to go through one cycle. The absolute value accounts for both directions. When k is negative, the argument moves in the opposite direction, and the step length stays positive.

## How do you calculate the period in these three examples?

### Sine wave y = sin(2x)

> **Example.**
>
> The original period of sine is 2π. The coefficient of x is 2, so T = 2π/2 = π. To check, substitute and get 2(x + π) = 2x + 2π. The sine value repeats for every x.
>
> **Answer** — π.

![The periods of two sine waves are marked between adjacent peaks.](https://www.tezzy.kz/blog/figures/period-trigonometricheskoy-funkcii/sine-period.svg)

### Tangent graph y = tg(3x)

> **Example.**
>
> The original period of tangent is π. The coefficient of x is 3, so T = π/3. When you substitute x + π/3, the argument becomes 3x + π. Both the tangent values and the points where tangent is undefined repeat after π.
>
> **Answer** — π/3.

![Points with the same y-coordinate are marked on adjacent branches of the tangent graph.](https://www.tezzy.kz/blog/figures/period-trigonometricheskoy-funkcii/tangent-period.svg)

### Shifted sine wave y = −3 sin(2x − π/3) + 1

> **Example.**
>
> The coefficient of x is 2, so T = 2π/2 = π. Check the shift by substitution. When you replace x with x + π, the argument becomes 2x − π/3 + 2π. The sine value repeats, and −3 and +1 transform it in the same way at both points.
>
> The expression 2x − π/3 = 2(x − π/6) shows that the graph is shifted to the right by π/6. Its period is the same as that of sin(2x).
>
> **The answer is π.**

## How can you remember what changes the period?

Underline k inside the argument and picture an arrow from it to the denominator. The horizontal shift is −b/k. The term m shifts the graph vertically. A nonzero A changes the vertical scale and flips the graph if it is negative. In Af(kx + b) + m, the width of a cycle depends on |k|.

> **Common test trap.**
>
> When |k| is greater than one, the graph is compressed horizontally. If you multiplied the original period by |k| and got a wider cycle, check that step again. If you are reading the period of a sine wave from a diagram, compare adjacent peaks. The distance from a peak to the nearest trough is half a period.

## Where is periodicity useful?

When solving [trigonometric equations](https://www.tezzy.kz/blog/trigonometricheskie-uravneniya), the period helps you write down repeating solutions. In [reduction formulas](https://www.tezzy.kz/blog/formuly-privedeniya), the same idea lets you remove whole periods from an angle and work with a simpler argument.

## Can you find the period without a hint?

### Test yourself

**1. What happens to the fundamental period of sin(kx) if you replace k with −k when k ≠ 0?**

- A) It doubles
- B) It is halved
- C) It stays the same
- D) It becomes negative

<details><summary>Answer</summary>

**C) It stays the same** — The absolute value of the coefficient is unchanged, so 2π/|k| stays the same.

</details>

**2. What is the fundamental period of cos(2x)?**

- A) π/2
- B) π
- C) 2π
- D) 4π

<details><summary>Answer</summary>

**B) π** — The original period of cosine is 2π. Divide it by 2 to get π.

</details>

**3. What is the fundamental period of −cos x + 2?**

- A) π
- B) 2π
- C) 4π
- D) There is no fundamental period

<details><summary>Answer</summary>

**B) 2π** — The coefficient of x is 1. Multiplying by −1 and shifting upward by 2 preserve the period of cosine.

</details>

## How to study this topic in Tezzy

1. In Tezzy, open [“Study Notes”](https://www.tezzy.org/app/conspects), choose Mathematics, and find “Trigonometry.” Start with the chapter on graphs, then copy the period formula from the reference sheet. Use “Key Points” to quickly review the other ideas in the topic.
2. On your way home, turn on the audio and choose a comfortable speed up to 2×. The current paragraph is highlighted. Once you are back at your notebook, watch the video explanation of the formulas for graph transformations.
3. Open [“Graph Transformations”](https://www.tezzy.kz/interaktivy). Shift the sine wave, then compress it horizontally. In each case, compare the distance between adjacent peaks.
4. Answer the roughly 30 practice questions after the topic. Then open the [formula trainer](https://www.tezzy.org/app/drill) and use the “true / false” cards to check whether you remember to divide by the absolute value without consulting the reference sheet.

## What else the study notes cover

Angles and radians, signs by quadrant, trigonometric identities, rewriting expressions, and inverse trigonometric functions.

> **Study notes on this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage aligned with the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**What does “fundamental period” mean for a trigonometric function?**

It is the shortest positive step along the x-axis that makes the entire graph line up with itself, taking the domain into account.

**How do you find the period if the coefficient of x is negative?**

Divide the original period by the absolute value of the coefficient. Changing the sign of the coefficient leaves its absolute value and the step length along the x-axis unchanged.

**Does the period of sine change when you shift the graph upward?**

Adding a constant raises every point by the same amount. The wavelength along the x-axis stays the same.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/period-trigonometricheskoy-funkcii). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
