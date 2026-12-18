---
id: "oblast-opredeleniya-funkcii"
title: "How to find the domain of a function with a root, logarithm, and fraction"
description: "Find the domain of a function from its formula. Write down the conditions for the root, logarithm, and denominator, and check which points stay excluded after simplifying the fraction."
language: "en"
category: "math"
published: "2026-12-07"
source_url: "https://www.tezzy.kz/blog/kak-nayti-oblast-opredeleniya-funkcii"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to find the domain of a function", "how to determine the domain of a function", "how to find the domain of a function from its formula", "how to find the domain of a radical function", "domain of a logarithmic function"]
---

# How to find the domain of a function with a root, logarithm, and fraction

Write down the restrictions before simplifying the fraction. Work through two examples to see how to check endpoints and keep excluded points out of the domain.

To find the domain of a function, list the restrictions in the original formula. The answer includes every value of x that satisfies all the conditions. If you can simplify the fraction, mark the zeros of the denominator before canceling any factors.

## What conditions should you write down from the formula?

- The expression under an even root must be nonnegative. Zero is allowed under a [square root](https://www.tezzy.kz/blog/svoystva-stepeney).
- A [logarithm](https://www.tezzy.kz/blog/svoystva-logarifmov-s-primerami) must have a positive argument and a positive base other than one. If the base depends on x, write down the conditions for it too.
- The denominator of a fraction must be nonzero. If the denominator contains a logarithm, check both the argument and the value of the logarithm itself.

Solve each condition separately and take the intersection. On a number line, these are the sections that satisfy all the conditions at once.

## How do you find the domain when the denominator is a logarithm?

> **Example: A root and a logarithm in the same fraction.**
>
> Find the domain of **y = √(x + 3) / lg(5 − x)**.
>
> 1. The root requires x + 3 ≥ 0, so x ≥ −3.
> 2. The argument of the logarithm requires 5 − x > 0, so x < 5.
> 3. The denominator requires lg(5 − x) ≠ 0. For a positive argument, the logarithm is zero only when the argument is 1. So 5 − x ≠ 1 and x ≠ 4.
>
> The result is **[−3; 4) ∪ (4; 5)**. Check the endpoints in the original fraction. At x = −3, the numerator is zero and the denominator is defined and nonzero. At x = 4, the denominator is lg 1 = 0. At x = 5, the argument of the logarithm is zero, so the logarithm is undefined.

![The intersection of three conditions on a number line.](https://www.tezzy.kz/blog/figures/oblast-opredeleniya-funkcii/domain-intersection.svg)

## Why does a point stay excluded after you cancel a factor?

> **Example: A common factor in the numerator and denominator.**
>
> Consider the fraction **(x − 1)²(x + 2) / ((x − 3)(x + 2))**. The original denominator has two factors. It equals zero at x = 3 and x = −2, so both values are excluded.
>
> Canceling x + 2 leaves the fraction (x − 1)² / (x − 3). Its denominator is nonzero at x = −2. The original fraction, however, is still undefined at x = −2. Its domain is therefore all real numbers except −2 and 3.

> **Test trap.**
>
> When solving a [rational equation](https://www.tezzy.kz/blog/drobno-racionalnye-uravneniya), keep the restrictions from the original denominator until the end. If a solution makes that denominator zero, cross it out.

## Check yourself

### Check yourself

**1. Why is x = 4 excluded from the domain of √(x + 3) / lg(5 − x)?**

- A) The expression under the root is negative.
- B) The argument of the logarithm is zero.
- C) The value of the logarithm is zero.

<details><summary>Answer</summary>

**C) The value of the logarithm is zero.** — At x = 4, the argument is 1, so lg(5 − x) = 0.

</details>

**2. Which of the two points −3 and 5 belong to the domain of √(x + 3) / lg(5 − x)?**

- A) Only −3.
- B) Only 5.
- C) Both points.

<details><summary>Answer</summary>

**A) Only −3.** — At x = −3, the numerator is √0. At x = 5, you would have to take the logarithm of zero.

</details>

**3. Which restrictions still apply after simplifying the fraction (x − 1)²(x + 2) / ((x − 3)(x + 2))?**

- A) Only x ≠ 3.
- B) Only x ≠ −2.
- C) Both x ≠ −2 and x ≠ 3.

<details><summary>Answer</summary>

**C) Both x ≠ −2 and x ≠ 3.** — Both restrictions come from the original denominator.

</details>

## How to study this topic in Tezzy

1. Open [Study Guides](https://www.tezzy.org/app/conspects), choose Mathematics, and select “Linear, Quadratic, and Rational Inequalities.” In “Key Points,” review the conditions for roots, logarithms, and denominators. In the chapter on logarithms, find the example with a fraction and check the endpoints yourself.
2. On the go, play the audio with paragraph highlighting and set the speed to up to 2×. At your desk, watch the video explanations of the formulas and write the conditions next to the original expression.
3. Answer about 30 questions after the topic. If you mix up strict and non-strict conditions, open the [formula trainer](https://www.tezzy.org/app/drill) and review the rules with true-or-false flashcards.

**What else the study guide covers.** The interval method, trigonometric inequalities, and exponential inequalities.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage aligned with the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**What is the domain of a function?**

It is the set of all values of x for which the function’s formula is defined.

**What should you check if the denominator is a logarithm?**

Check that the base is valid and that the argument is positive. Also exclude any values of x for which the logarithm itself is zero.

**Does simplifying a fraction change its original domain?**

The restrictions from the original fraction still apply. Values that make the original denominator zero remain excluded.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-nayti-oblast-opredeleniya-funkcii). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
