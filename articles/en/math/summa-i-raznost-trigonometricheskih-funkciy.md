---
id: "summa-i-raznost-trigonometricheskih-funkciy"
title: "Sine and Cosine Sum-to-Product Formulas"
description: "Write sums and differences of sines and cosines as products. Learn four formulas, work through two examples with checks, and practice handling angle order and signs."
language: "en"
category: "math"
published: "2026-12-07"
source_url: "https://www.tezzy.kz/blog/summa-i-raznost-sinusov-i-kosinusov"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["sum and difference of sines and cosines", "trigonometric sum-to-product formulas", "sine sum to product", "cosine difference to product", "half-sum and half-difference of angles"]
---

# Sine and Cosine Sum-to-Product Formulas

Learn how to find the half-sum and half-difference of two angles, choose a formula, and check the sign in front of the product. Includes two examples and a short quiz.

To turn a sum or difference of sines or cosines into a product, find the **half-sum** and **half-difference** of the arguments. Choose the formula based on the function and the sign between the terms. A difference of cosines gives two sine factors with a coefficient of −2.

In a fraction, rewriting an expression as a product can help you spot a common factor. When subtracting cosines, pay attention to the order of the arguments. If the first angle is smaller than the second, the half-difference is negative.

## Which formulas turn sums and differences into products?

| Expression to rewrite | Formula |
| --- | --- |
| Sum of sines | sin α + sin β = 2 sin((α + β)/2) cos((α − β)/2) |
| Difference of sines | sin α − sin β = 2 sin((α − β)/2) cos((α + β)/2) |
| Sum of cosines | cos α + cos β = 2 cos((α + β)/2) cos((α − β)/2) |
| Difference of cosines | cos α − cos β = −2 sin((α + β)/2) sin((α − β)/2) |

Use α for the argument on the left and β for the argument on the right. In the difference of sines, the sine takes the half-difference. In the sum of sines, it takes the half-sum. In the difference of cosines, both factors are sines, with −2 in front.

### Where do the half-sum and half-difference come from?

Picture two angles on a number line. Their half-sum is the midpoint, and their signed half-difference gives the displacement of α from that midpoint. Add that displacement to the midpoint to get α. Subtract it to get β.

![The half-sum and half-difference of 0° and 60° with the arguments in both possible orders.](https://www.tezzy.kz/blog/figures/summa-i-raznost-trigonometricheskih-funkciy/angle-midpoint.svg)

Now that both angles are written in terms of the midpoint and displacement, you can apply the angle addition formulas. When you add the two sines, terms with opposite signs cancel, and identical terms give a factor of 2. When you subtract the cosines, identical terms cancel, and the terms with sines give a factor of −2. You can find the angle addition formulas in the [overview of trigonometric formulas](https://www.tezzy.kz/blog/trigonometriya-formuly).

## How do you simplify a sum of sines and a difference of cosines?

### A sum of sines in the numerator

> **Example.**
>
> Evaluate (sin 70° + sin 50°)/cos 10°. The half-sum of the angles is (70° + 50°)/2 = 60°, and their half-difference is (70° − 50°)/2 = 10°.
>
> This gives 2 sin 60° cos 10°. Since sin 60° = √3/2, the numerator simplifies to √3 cos 10°. The angle 10° lies in quadrant I, so cos 10° > 0 and you can cancel this factor.
>
> **Answer** — √3.

### A difference of cosines with a negative half-difference

> **Example.**
>
> Evaluate cos 0° − cos 60°. The half-sum is 30°, and the half-difference is −30°.
>
> In the product −2 sin 30° sin(−30°), the second sine equals −sin 30°. This gives 2 · (1/2) · (1/2) = 1/2.
>
> **Answer** — 1/2. Checking with the original expression gives 1 − 1/2 = 1/2.

## How can you remember the formulas and keep track of the sign?

Start with the sum of cosines. The coefficient of the two cosine factors is 2, and their arguments are the half-sum first and the half-difference second. In the sine formulas, the half-difference goes inside the cosine for addition and inside the sine for subtraction. For the difference of cosines, write “−2 and two sines” on a separate line.

> **Common test trap.**
>
> When subtracting, write the half-difference in the same order as the original arguments. Replacing (α − β)/2 with (β − α)/2 inside a sine changes the sign of that factor. Another common mistake is to divide only β by 2. The parentheses around α ± β remind you to divide the entire sum or difference.

## When is it useful to rewrite an expression as a product?

In [trigonometric equations](https://www.tezzy.kz/blog/trigonometricheskie-uravneniya), you can set a product equal to zero and check when each factor is zero. If rewriting gives two factors with the same argument, see if a [double-angle formula](https://www.tezzy.kz/blog/formuly-dvoynogo-ugla) applies. In a fraction, rewriting as a product helps you spot a common factor. Before canceling, write down the restrictions from the original denominator and keep them in your answer.

## Check your understanding

### Check your understanding

**1. What is the argument of the sine in the formula for sin α − sin β?**

- A) (α + β)/2
- B) (α − β)/2
- C) (β − α)/2
- D) α − β

<details><summary>Answer</summary>

**B) (α − β)/2** — When subtracting sines, the sine takes the half-difference in the order α, β, and the cosine takes the half-sum.

</details>

**2. How do you write cos α + cos β as a product?**

- A) −2 sin((α + β)/2) sin((α − β)/2)
- B) 2 cos(α + β) cos(α − β)
- C) 2 cos((α + β)/2) cos((α − β)/2)
- D) 2 sin((α + β)/2) cos((α − β)/2)

<details><summary>Answer</summary>

**C) 2 cos((α + β)/2) cos((α − β)/2)** — For a sum of cosines, both factors are cosines, and both the sum and the difference of the arguments are divided by 2.

</details>

**3. What is cos 60° − cos 0°?**

- A) −1/2
- B) 1/2
- C) 0
- D) 1

<details><summary>Answer</summary>

**A) −1/2** — Both the half-sum and the half-difference are 30°. This gives −2 sin 30° sin 30° = −1/2, which agrees with 1/2 − 1.

</details>

## How to study this topic in Tezzy

1. Open [“Study Notes”](https://www.tezzy.org/app/conspects), select Mathematics and choose “Trigonometry.” Find the chapter on rewriting expressions. After the first read, use “Key Points” and the quick reference to check the formula you mix up most often.
2. On the go, turn on the audio, which highlights the current paragraph. You can increase the speed to 2×. When you have time to sit down with a notebook, use the video on the unit circle to review how to check the sign of a function by its quadrant.
3. After completing the topic, work through the roughly 30 review problems. If you got a coefficient or the order of the angles wrong, practice with the “True / False” cards in the [formula trainer](https://www.tezzy.org/app/drill).

## What else the study notes cover

Radians, reference-angle formulas, the half-angle, graphs, and inverse trigonometric functions.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math): a topic based on the UNT (ENT) exam specifications, with audio and a quiz right after reading.

## Frequently asked questions

**How do you write the sum of two sines as a product?**

Multiply the sine of the half-sum of the arguments by the cosine of their half-difference, then double the result.

**Why is there a minus sign in the formula for the difference of cosines?**

Write the arguments as the half-sum plus and minus the half-difference. In the difference of cosines, the identical cosine terms cancel, and the two sine terms give a coefficient of −2.

**What happens if the arguments are the same?**

The half-difference is zero. The sum is twice the value of the original function, and the difference is zero.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/summa-i-raznost-sinusov-i-kosinusov). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
