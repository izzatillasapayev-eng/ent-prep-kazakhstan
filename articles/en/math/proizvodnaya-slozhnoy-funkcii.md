---
id: "proizvodnaya-slozhnoy-funkcii"
title: "How to differentiate a composite function: worked examples"
description: "Learn how to differentiate a composite function. Work through derivatives of a power of a linear expression and the sine of a squared argument, then test yourself."
language: "en"
category: "math"
published: "2026-12-09"
source_url: "https://www.tezzy.kz/blog/proizvodnaya-slozhnoy-funkcii"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["derivative of a composite function", "how to differentiate a composite function", "chain rule formula", "composite function derivative examples", "derivative of sine with a composite argument"]
---

# How to differentiate a composite function: worked examples

Learn to tell the inner function from the outer function and find both factors in the derivative. The examples use a power and a sine function.

To differentiate a composite function, find the derivative of the outer function, evaluate it at the original inner expression, and multiply it by the derivative of the inner function. For sin(x²), for example, differentiating the sine gives cos(x²), and differentiating the square gives the factor 2x.

## How does the differentiation rule work?

Imagine calculating (2x − 1)⁵ on a calculator. First you work out 2x − 1, then you raise the result to the fifth power. These same two steps help you write a composite function as f(g(x)), where g is the inner function and f is the outer function.

**(f(g(x)))′ = f′(g(x))g′(x)**

The formula applies when g is differentiable at x and f is differentiable at g(x). The factor f′(g(x)) tells you how the outer function changes as its argument changes. The argument itself changes with x, which is what the factor g′(x) accounts for. You can look up the rule for each individual function in the [table of derivatives](https://www.tezzy.kz/blog/proizvodnaya-funkcii-zadachi).

![The two steps of function composition and the corresponding factors in the derivative.](https://www.tezzy.kz/blog/figures/proizvodnaya-slozhnoy-funkcii/cepochka.svg)

## How do you differentiate a composite function? Worked examples

### A power of a linear expression

> **Example.**
>
> Find the derivative of y = (2x − 1)⁵.
>
> 1. **Inner function** g(x) = 2x − 1. Its derivative is g′(x) = 2.
> 2. **Outer function** f(u) = u⁵. Using the rule (xⁿ)′ = nxⁿ⁻¹, we get f′(u) = 5u⁴.
> 3. Substitute u = 2x − 1 and multiply by the inner factor to get y′ = 5(2x − 1)⁴ · 2.
>
> **Answer** — 10(2x − 1)⁴.

The final coefficient of 10 combines the 5 from the exponent and the 2 from the coefficient of x. The expression inside the parentheses stays intact, and its exponent drops to 4. To practise reading nested expressions before differentiating them, review [powers and roots](https://www.tezzy.kz/blog/svoystva-stepeney).

### Sine with a nonlinear argument

> **Example.**
>
> Find the derivative of y = sin(x²). The argument of the sine is in radians.
>
> 1. **Inner function** g(x) = x². Its derivative is g′(x) = 2x.
> 2. **Outer function** f(u) = sin u. Using the formula (sin x)′ = cos x, we get f′(u) = cos u.
> 3. Substitute u = x² and write both factors on one line. This gives y′ = cos(x²) · 2x.
>
> **Answer** — 2x cos(x²).

Here the inner factor depends on x. If you are asked for the derivative at a point, substitute its x-coordinate into both the cosine and the factor 2x. The value of the derivative at a point will come in handy when finding the slope using the [equation of a tangent line](https://www.tezzy.kz/blog/uravnenie-kasatelnoy-k-grafiku-funkcii).

## How can you remember the order and check the factors?

On scratch paper, write “outer” and “inner” on two separate lines. Circle the expression you calculate first and write it on the second line. Then mentally replace the circled expression with u to see which operation is left on the outside. After differentiating, put the original expression back in place of u and check both lines against your answer.

Read your solution backwards. The factor g′(x) should match the result on the “inner” line. The argument of f′ should contain the same expression in parentheses that you started with. In the sine example, cos x immediately shows that the square is missing. Writing cos(x²) without 2x preserves the argument but leaves out one of the factors.

> **Common test pitfall.**
>
> If you have only 5(2x − 1)⁴ for the derivative of (2x − 1)⁵, add the factor 2. In the sine example, the square stays inside the cosine, and its derivative 2x appears as a separate factor. If the problem gives you a point, substitute it into the final derivative after making these checks.

## Can you apply the chain rule?

### Test yourself

**1. What is the outer function in (2x − 1)⁵?**

- A) f(u) = 2u − 1
- B) f(u) = u⁵
- C) f(u) = u⁴
- D) f(u) = 5u⁴

<details><summary>Answer</summary>

**B) f(u) = u⁵** — First you calculate 2x − 1. You raise the result to the fifth power, so the outer function is u⁵.

</details>

**2. Find the derivative of y = sin(x²).**

- A) cos(x²)
- B) 2x sin(x²)
- C) 2x cos x
- D) 2x cos(x²)

<details><summary>Answer</summary>

**D) 2x cos(x²)** — Differentiating the sine gives cos(x²). Multiply this by the derivative of the square, 2x.

</details>

**3. What is the derivative of y = √(2x + 1) at x = 4?**

- A) 1/3
- B) 1/6
- C) 1/9
- D) 3

<details><summary>Answer</summary>

**A) 1/3** — Differentiating the square root gives 1/(2√(2x + 1)), and the inner factor is 2. After cancelling, substitute x = 4 to get 1/√9 = 1/3.

</details>

## How to study this topic in Tezzy

1. Open [“Study Guides”](https://www.tezzy.org/app/conspects), choose mathematics and find “Introduction to Calculus”. Open the section on derivatives in the chapter list, then look at “Key Points” and the quick reference. Use the written rule to work out where each factor comes from.
2. While travelling, you can turn on narration that highlights the current paragraph. You can increase the speed up to 2×, and there are video explanations for maths formulas. After watching, write the rule from memory and apply it to one example.
3. There are about 30 questions at the end of the topic to test yourself. In the [formula trainer](https://www.tezzy.org/app/drill), answer “true” or “false” and review your mistakes at the end of the round. If you left out a factor, write the inner function next to its derivative and return to the line where you substituted the argument.

The study guide goes on to cover function analysis, antiderivatives and integrals.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math), with content based on the UNT (ENT) specification, audio and a test right after the reading.

## Frequently asked questions

**How can I tell whether a function is composite?**

In the expression f(g(x)), you calculate g(x) first and then use that value as the argument of f. For example, in sin(x²), you square x first and then take the sine.

**When do I substitute the point in a derivative problem?**

First find the formula for the derivative. Then substitute the required value of x into that expression.

**Why can't I replace f′(g(x)) with f′(x)?**

The outer function takes g(x) as its argument. So you evaluate its derivative at g(x) and multiply by g′(x).

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/proizvodnaya-slozhnoy-funkcii). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
