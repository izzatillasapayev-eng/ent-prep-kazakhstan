---
id: "svoystva-logarifmov"
title: "Logarithm Rules and Simple Logarithmic Equations"
description: "Learn what a logarithm is and how to use logarithm rules for products, quotients, and powers. Includes three worked examples with checks and a short quiz."
language: "en"
category: "math"
published: "2026-12-01"
source_url: "https://www.tezzy.kz/blog/svoystva-logarifmov-s-primerami"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["logarithm rules", "what is a logarithm", "logarithmic equations", "logarithm properties formulas", "quotient rule for logarithms", "logarithm rules with examples"]
---

# Logarithm Rules and Simple Logarithmic Equations

Read a logarithm as a question about an exponent, work through three examples, and check which roots satisfy the original equation.

A logarithm is the exponent you raise a base to in order to get a given number. If 2³ = 8, then log₂ 8 = 3. Logarithm rules help you find these exponents and solve equations. For example, you can rewrite the difference of two logarithms with the same base as the logarithm of a quotient.

In logₐ b, a is the base and b is the argument. To read the expression, ask yourself, “What power of a gives b?” The answer is the exponent c.

**logₐ b = c ⇔ aᶜ = b** when a > 0, a ≠ 1, and b > 0.

![How a logarithm relates to an exponent](https://www.tezzy.kz/blog/figures/svoystva-logarifmov/log-power.svg)

With a base of 1, every exponent gives 1, so the result cannot tell you the exponent. With a valid base, the power is always positive, so the argument must be strictly greater than zero. If you still need to talk yourself through the switch from a logarithm to a power, try recalling a few familiar [powers and roots](https://www.tezzy.kz/blog/svoystva-stepeney) first.

## Logarithm rules for products, quotients, and powers

A logarithm gives you an exponent, so the rules for powers can help you remember what to do. The formulas below use the same base, with a > 0 and a ≠ 1. The arguments b and c are positive.

- **Product:** logₐ(bc) = logₐ b + logₐ c. Think of both factors as powers with the same base. When you multiply powers, you add the exponents.
- **Quotient:** logₐ(b/c) = logₐ b − logₐ c. When you divide powers, subtract the denominator’s exponent from the numerator’s exponent. The order of the arguments determines the order of subtraction.
- **Power:** logₐ bᵖ = p logₐ b. When you raise a power to a power, you multiply the exponents. That is why p becomes the factor in front of the logarithm.

![Operations with powers and their exponents when taking logarithms](https://www.tezzy.kz/blog/figures/svoystva-logarifmov/log-operations.svg)

> **Example.**
>
> **Calculation.** Find log₂ 48 − log₂ 3.
>
> The arguments are positive and the bases are the same. The quotient rule gives log₂ 48 − log₂ 3 = log₂ 16 because 48/3 = 16. Now find the exponent of 2. Check that 2⁴ = 16.
>
> **Answer:** 4.

## How do you solve simple logarithmic equations?

For a single logarithm, use the definition logₐ f(x) = b ⇔ f(x) = aᵇ when a > 0 and a ≠ 1. In a logarithmic equation, the argument often contains x. Start with the domain, meaning the values of x for which the expressions in the original equation are defined. Write down the restrictions before combining a sum or difference of logarithms.

> **Example.**
>
> **An equation with one logarithm.** Solve log₂(x + 1) = 3.
>
> The argument must be positive, so x > −1. By definition, x + 1 = 2³ = 8. Subtracting one gives x = 7. To check, 7 + 1 = 8 and log₂ 8 = 3.
>
> **Answer:** x = 7.

> **Example.**
>
> **An equation with a sum.** Solve log₂(x − 1) + log₂(x + 1) = 3.
>
> 1. Write the domain restrictions x − 1 > 0 and x + 1 > 0. Both conditions hold when x > 1.
> 2. Combine the logarithms to get log₂(x² − 1) = 3. By definition, x² − 1 = 8. This gives x² = 9 and two possible solutions, −3 and 3.
> 3. When x = −3, both original arguments are negative, −4 and −2. When x = 3, you get log₂ 2 + log₂ 4 = 1 + 2 = 3.
>
> **Answer:** x = 3.

> **Common test trap.**
>
> Check each argument in the original equation. In the example, when x = −3, the product (−4) · (−2) equals 8, so the combined logarithm is defined. At that value of x, the individual logarithms with arguments −4 and −2 are undefined.

## How can you remember the rules, and when will you use them again?

Underline the operation inside the logarithm. For a product, recall that you add exponents. For a quotient, you subtract them. For a power, you multiply them. In logₐ(b + c), the argument is a sum, so the product rule does not apply. Next time, cover the formulas and try writing them down from memory. That’s a way to practice [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie).

Switching between a power and a logarithm also works in the other direction. In [exponential equations](https://www.tezzy.kz/blog/pokazatelnye-uravneniya), the unknown is in the exponent, so you can express it using a logarithm. If rewriting in exponential form gives a quadratic equation, find its roots first, then check them against the domain restrictions you wrote down.

## Quick quiz on logarithm rules

### Check your understanding

**1. What is log₅ 125?**

- A) 2
- B) 3
- C) 5

<details><summary>Answer</summary>

**B) 3** — Find the exponent of 5. Since 5³ = 125, the answer is 3.

</details>

**2. What is the difference log₂ 32 − log₂ 8?**

- A) 4
- B) 8
- C) 2

<details><summary>Answer</summary>

**C) 2** — Divide the arguments to get 32/8 = 4. Then log₂ 4 = 2 because 2² = 4.

</details>

**3. Which value of x satisfies log₂(x − 1) = 4?**

- A) 17
- B) 16
- C) 15

<details><summary>Answer</summary>

**A) 17** — The argument must equal 2⁴ = 16. When x = 17, you get 17 − 1 = 16, which is positive.

</details>

## How to study this topic in Tezzy

1. Open [“Study Notes”](https://www.tezzy.org/app/conspects) → “Mathematics” → “Exponential Equations. Logarithmic Equations.” Start with “Key Points,” then open the chapter on logarithms. Keep the quick reference handy as you solve your first problems.
2. On the go, turn on the audio, which highlights the current paragraph. You can increase the speed to 2×. At home, watch the video explanation for the formula you stopped at.
3. Open the [“Exponential Functions and Logarithms”](https://www.tezzy.kz/interaktivy) interactive lesson, go through the explanation with audio, and check that you can switch between exponential and logarithmic forms.
4. After completing the topic, answer about 30 review questions. For extra practice with the formulas, open the [formula trainer](https://www.tezzy.org/app/drill) and work through the “True / False” cards.

**What else the study notes cover.** Substitution, logarithms with different bases, variable bases, and nested logarithms.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math): a topic based on the UNT (ENT) exam specifications, with audio and a quiz right after reading.

## Frequently asked questions

**What is a logarithm in simple terms?**

It tells you what the exponent must be. If you know the base and the positive result of raising it to a power, the logarithm gives you that exponent.

**Which logarithm rule applies to division?**

You can write the logarithm of the quotient of two positive numbers as the difference of their logarithms with the same base. The logarithm of the numerator comes first.

**How is the square of a logarithm different from the logarithm of a square?**

To find the square of a logarithm, take the logarithm first and then square the result. To find the logarithm of a square, square the argument first and then take the logarithm.

**What is the natural logarithm?**

It is the logarithm with base e. It is written as ln b, where b > 0.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/svoystva-logarifmov-s-primerami). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
