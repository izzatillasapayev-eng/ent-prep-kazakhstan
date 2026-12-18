---
id: "formuly-dvoynogo-ugla"
title: "Double-angle formulas: sin 2α, cos 2α, tg 2α, and how to use them"
description: "Double-angle formulas for sine, cosine, and tangent. Three worked problems, power reduction, how to check the denominator, and a mini quiz with answers."
language: "en"
category: "math"
published: "2026-11-29"
source_url: "https://www.tezzy.kz/blog/formuly-dvoynogo-ugla"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["double-angle formulas", "sine double-angle formula", "cosine double-angle formula", "tangent double-angle formula", "double-angle formula examples", "power-reduction formulas"]
---

# Double-angle formulas: sin 2α, cos 2α, tg 2α, and how to use them

Learn how to choose a form for the cosine of a double angle, when you can calculate the tangent, and how to rewrite a squared sine. Three examples and a mini quiz.

Double-angle formulas let you find the sine, cosine, and tangent of 2α from the values of the functions of α. The sine of the double angle is twice the product of the sine and cosine of the original angle. For cosine, you can choose one of three equivalent forms. For tangent, you need to check the denominator.

Imagine rotating a ray on a circle twice through the same angle α. The second rotation takes you to the point corresponding to 2α. What you already know about the first rotation is enough to find the coordinates of that point.

## Double-angle formulas for sine, cosine, and tangent

- **Sine of a double angle:** sin 2α = 2 sin α cos α.
- **Cosine of a double angle:** cos 2α = cos²α − sin²α = 2 cos²α − 1 = 1 − 2 sin²α.
- **Tangent of a double angle:** tg 2α = (2 tg α)/(1 − tg²α) when α ≠ π/2 + πk and α ≠ π/4 + πk/2, where k is an integer.

All three formulas come from the same place. Write 2α as α + α and recall the [angle addition formulas](https://www.tezzy.kz/blog/trigonometriya-formuly). In the sine addition formula, the two products become identical, giving the factor of 2. In the cosine addition formula, each product becomes a square, with a minus sign between them. In the tangent addition formula, the numerator adds two identical tangents, and the denominator subtracts their product from 1.

![Two rotations through angle α give angle 2α on the unit circle.](https://www.tezzy.kz/blog/figures/formuly-dvoynogo-ugla/povoroty.svg)

The two shorter cosine forms follow from the fundamental identity sin²α + cos²α = 1. If you're given only sine, use 1 − 2 sin²α. If you're given only cosine, use 2 cos²α − 1. You can then substitute the known value directly and skip unnecessary calculations.

A problem may use x or an expression in parentheses in place of α. First identify the argument of the function, then write down half of it in your notes. This shows which angle the functions on the right use. When using the formula in reverse, check that both factors have the same argument. Double that argument when you rewrite the product as the sine of a double angle.

## How do you reduce the powers of sine and cosine?

The cosine formulas give 1 − cos 2α = 2 sin²α and 1 + cos 2α = 2 cos²α. Divide both sides of each equation by 2.

- sin²α = (1 − cos 2α)/2.
- cos²α = (1 + cos 2α)/2.

This substitution is useful when an expression contains squares and the cosine of a double angle. After substituting, you can combine like terms. The same technique helps with [trigonometric equations](https://www.tezzy.kz/blog/trigonometricheskie-uravneniya), where it can be useful to rewrite an expression in terms of one function with one argument.

Before rewriting, check the signs of the squared terms. If the expression already contains cosine squared minus sine squared, you can rewrite the difference directly as cos 2α. If the squared terms have different coefficients, use both power-reduction formulas and collect the constant terms separately from the cosine terms.

## Three examples using double-angle formulas

> **Example.**
>
> **1. Find sin 2α if sin α = 3/5 and α is in quadrant II.** The formula also needs cosine. By the fundamental identity, cos²α = 1 − 9/25 = 16/25. Cosine is negative in quadrant II, so cos α = −4/5. If you're unsure about the sign, review the [sign rules for related angles](https://www.tezzy.kz/blog/formuly-privedeniya).
>
> Substituting both values gives sin 2α = 2 · (3/5) · (−4/5) = −24/25.
>
> **Answer:** −24/25.

> **Example.**
>
> **2. Find tg 2α if tg α = 1/3.** The tangent of α is given. Check the second condition as well. You get 1 − (1/3)² = 8/9. The denominator is positive, so you can divide.
>
> tg 2α = (2/3)/(8/9) = (2/3) · (9/8) = 3/4.
>
> **Answer:** 3/4.

> **Example.**
>
> **3. Simplify 3 cos²α − sin²α.** Replace both squared terms using the power-reduction formulas. Keep the common denominator as you expand the parentheses.
>
> 3 cos²α − sin²α = [3(1 + cos 2α) − (1 − cos 2α)]/2 = (2 + 4 cos 2α)/2.
>
> **Answer:** 1 + 2 cos 2α.

## How can you remember the formulas and check your substitutions?

Write “α + α” in your notes and reconstruct the sine and cosine formulas. Then cover them and try to read them from right to left. Problems often give you a product or a difference of squares to rewrite as a single function.

> **Common exam mistakes.**
>
> In sin 2α, the 2 applies to the angle. In sin²α, the value of the sine is squared. When using a power-reduction formula, check the sign before cos 2α and make sure you divide the entire numerator by 2.
>
> For tangent, check that tg α is defined and that the denominator 1 − tg²α is nonzero. The first condition lets you write the fraction, and the second lets you divide.

## Mini quiz on double-angle formulas

### Check your understanding

**1. What is cos 2α if sin α = 1/2?**

- A) −1/2
- B) 1/2
- C) 3/4
- D) 0

<details><summary>Answer</summary>

**B) 1/2** — Use the form with sine to get 1 − 2 · (1/2)² = 1 − 1/2 = 1/2.

</details>

**2. How can you rewrite 6 sin α cos α?**

- A) 6 sin 2α
- B) 3 cos 2α
- C) 3 sin 2α
- D) sin 2α

<details><summary>Answer</summary>

**C) 3 sin 2α** — Pull out the factor of 2 for the sine double-angle formula. That leaves 3 in front of sin 2α.

</details>

**3. What can you say about tg 2α if tg α = 1?**

- A) It equals 2
- B) It equals 0
- C) It equals 1
- D) It is undefined

<details><summary>Answer</summary>

**D) It is undefined** — When tg α = 1, the angle 2α corresponds to a point where its cosine is zero. The denominator also shows this because 1 − 1² = 0.

</details>

## How to study this topic in Tezzy

1. In Tezzy, open [“Study Notes”](https://www.tezzy.org/app/conspects) → “Mathematics” → “Trigonometry.” Find the chapter on angle addition formulas, then look at “Key Points” and the quick reference to refresh your memory of the notation.
2. Watch the video explanations of the formulas. On the go, you can turn on audio, follow the highlighted paragraph, and choose a playback speed of up to 2×. When you get back to your notebook, reconstruct the formula from memory.
3. Open the [“Unit Circle”](https://www.tezzy.kz/interaktivy) and watch how the point's coordinates change as it rotates. Compare where the point is after one rotation with where it is after two identical rotations.
4. After studying the topic, answer the self-check questions. There are about 30. If you keep mixing up signs or factors, try a round of true-or-false cards in the [formula trainer](https://www.tezzy.org/app/drill).

**What else the study notes cover.** Radians, arc length and sector area, half angles, graph transformations, and inverse trigonometric functions.

> **Study notes on this topic** — In [Tezzy](https://www.tezzy.kz/konspekty/math), you'll find notes aligned with the UNT (ENT) specifications, audio, and a test you can take right after reading.

## Frequently asked questions

**How do you find the sine of a double angle?**

Multiply the sine of the original angle by its cosine and double the product. If you have to recover a function value from its square, take the quadrant of the original angle into account.

**Which cosine double-angle formula should you use?**

If you know cos α, substitute it into 2 cos²α − 1. If you know sin α, use 1 − 2 sin²α. The difference of squares is convenient when both values are given.

**When can't you use the fraction for the tangent of a double angle?**

The fraction in terms of tg α requires the original tangent to be defined and different from both 1 and −1. At α = π/2, the fraction itself cannot be used, and tg 2α = tg π = 0.

**How are the double-angle and half-angle formulas related?**

The power-reduction formulas relate the square of a function of α to the cosine of 2α. If you call the larger angle x, the same equations give the squares of the sine and cosine of x/2. When taking the square root, choose the sign based on the quadrant of x/2.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/formuly-dvoynogo-ugla). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
