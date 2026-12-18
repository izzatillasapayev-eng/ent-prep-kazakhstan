---
id: "proizvodnaya"
title: "Derivatives for the UNT (ENT): Meaning, Rules, and Problems"
description: "Derivatives in simple terms: the rate of change, a short reference table, differentiation rules, and two worked problems for the UNT."
language: "en"
category: "math"
published: "2026-10-13"
source_url: "https://www.tezzy.kz/blog/proizvodnaya-funkcii-zadachi"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["derivative of a function","derivative","differentiation rules","UNT derivatives","derivative of sine","derivative of a logarithm","derivative practice problems"]
---

# Derivatives for the UNT: Meaning, Rules, and Problems

Understand the derivative as a rate of change, learn the basic formulas, and work through two problems without unnecessary theory.

The derivative of a function tells you how quickly its value changes at a particular point. If you picture the graph as a road, the derivative tells you how fast you are moving and in which direction, rather than where you are. That is why derivatives are useful for finding tangents to graphs and solving motion problems.

Finding derivatives is easier if you avoid trying to memorize the whole table at once. Start with the meaning, then practice a few basic formulas and three rules. You can find the remaining cases in the [math study notes](https://www.tezzy.kz/konspekty/math).

## What is a derivative in simple terms?

Formally, the derivative at a point is the limit of the ratio of the change in the function’s value to the change in its input as Δx → 0:

> f′(x₀) = lim (f(x₀ + Δx) − f(x₀)) / Δx

Imagine that s(t) describes how far you have traveled. Over a long time interval, you can calculate your average speed, while the speedometer shows your speed right now. As the time interval approaches zero, you get the instantaneous speed: **v(t) = s′(t)**.

On a graph, the same idea appears as the slope of the tangent line. A positive derivative means the graph rises at that point, a negative derivative means it falls, and a zero derivative corresponds to a horizontal tangent. This is how one number describes both the direction and steepness of the change.

## How do you find the derivatives of sine, logarithms, and square roots?

You only need part of the table to get started. The inputs of the trigonometric functions here are measured in radians.

| Function | Derivative | Condition |
| --- | --- | --- |
| xⁿ | nxⁿ⁻¹ | x > 0 for a noninteger exponent |
| √x | 1/(2√x) | x > 0 |
| sin x | cos x | Input in radians |
| cos x | −sin x | Input in radians |
| ln x | 1/x | x > 0 |

It is especially easy to drop the minus sign when differentiating cosine. Say both formulas together: “sine becomes cosine, and cosine becomes negative sine.” If you review formulas on your phone, put them on [flashcards](https://www.tezzy.kz/blog/kartochki-dlya-zapominaniya) and say the answer before flipping each card.

## Which differentiation rules do you need for these problems?

The table gives derivatives of individual functions, and the rules tell you how to combine them:

- sum and difference: (u ± v)′ = u′ ± v′;
- constant multiple: (Cu)′ = Cu′;
- quotient: (u/v)′ = (u′v − uv′)/v², where v ≠ 0;
- chain rule: (f(g(x)))′ = f′(g(x))g′(x).

For a composite function, first identify the two layers. For example, in √(2x + 1), the outer function is the square root and the inner function is 2x + 1. After differentiating the outer function, you still have to multiply by the derivative of the inner one.

> **Tip: Three steps.**
>
> Simplify the expression. Choose a formula or rule. Only then substitute the given input into the derivative you found.

## How do you solve derivative problems?

> **Example: Example 1. Composite function.**
>
> Find the derivative of f(x) = √(2x + 1) at x₀ = 4.
>
> By the chain rule, f′(x) = 1/(2√(2x + 1)) · 2 = 1/√(2x + 1). Now substitute the given input: f′(4) = 1/√9 = 1/3.
>
> Answer: 1/3.

A common mistake here is to stop at 1/(2√(2x + 1)) and leave out the derivative of the inner expression.

> **Example: Example 2. Quotient.**
>
> Find the derivative of f(x) = x/(x + 1).
>
> Let u = x and v = x + 1. Then u′ = 1 and v′ = 1:
>
> f′(x) = ((x + 1) − x)/(x + 1)² = 1/(x + 1)².

The numerator starts with u′v, and then you subtract uv′. If you switch them, you get the wrong sign.

## How can you remember the differentiation rules?

Instead of rereading the table over and over, take a blank sheet of paper and write out the five rows from memory. Then work through one short example each for a power, a composite function, and a quotient. This is [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie): you practice retrieving the formula from memory, just as you will need to on the test.

Group your mistakes into three types: “couldn’t remember the table,” “chose the wrong rule,” and “dropped a sign or left out the inner derivative.” Writing down the reason in an [error log](https://www.tezzy.kz/blog/zhurnal-oshibok-ent) is more useful than doing five more problems of the same kind without reviewing what went wrong.

## How are derivatives tested on the UNT?

A question may ask you to find the derivative itself, find its value at a point, or identify the rule you need. Before calculating, underline the structure: a sum, a quotient, or a function inside another function. Then find the derivative before working with the given point.

> **Test trap.**
>
> The trap is substituting x₀ into the original function instead of the derivative. Two other common mistakes are dropping the minus sign in the derivative of cosine and reversing the order of the terms in the numerator of the quotient rule.

When practicing with a mix of problems, start with the ones where you can see which formula to use right away. Save the longer expressions for a second pass. This is in line with the general [test-taking strategy](https://www.tezzy.kz/blog/kak-raspredelit-vremya-na-ent).

### Check your understanding

**1. What does the derivative of a function at a point tell you?**

- A) Only the value of the function
- B) The rate of change of the function
- C) The domain
- D) The number of roots

<details><summary>Answer</summary>

**B) The rate of change of the function** — The derivative describes the instantaneous rate of change. On the graph, it gives the slope of the tangent line.

</details>

**2. What is the derivative of cos x?**

- A) cos x
- B) sin x
- C) −sin x
- D) −cos x

<details><summary>Answer</summary>

**C) −sin x** — The derivative of cosine has a minus sign.

</details>

**3. Which factor must you keep when differentiating √(2x + 1)?**

- A) The variable x itself
- B) The derivative of the inner function
- C) The value of the original function
- D) The square of the denominator

<details><summary>Answer</summary>

**B) The derivative of the inner function** — For a composite function, multiply the result by the derivative of the inner expression.

</details>

**4. What is the derivative of x/(x + 1)?**

- A) −1/(x + 1)²
- B) 1/(x + 1)²
- C) x/(x + 1)²
- D) 1/(x + 1)

<details><summary>Answer</summary>

**B) 1/(x + 1)²** — After applying the quotient rule, the numerator simplifies to 1.

</details>

## What else do the study notes cover?

The full study notes cover limits and continuity, tangent lines, using derivatives to analyze functions, antiderivatives and integrals, properties of graphs, optimization, and differential equations. They also include a quick reference guide, video explanations, and questions to check your understanding.

> **Study notes on this topic** are available in [Tezzy](https://www.tezzy.kz/konspekty/math), with a topic aligned with the UNT specifications, audio, and a quiz right after you read.

## Frequently asked questions

**What is a derivative in simple terms?**

A derivative tells you the rate of change of a function at a particular point. Geometrically, it is the slope of the line tangent to the graph at that point.

**What are the derivatives of sine and cosine?**

The derivative of sin x is cos x, and the derivative of cos x is −sin x. The input in these formulas is in radians.

**How do you find the derivative of the natural logarithm?**

For x > 0, the derivative of ln x is 1/x. If there is another function inside the logarithm, multiply the result by its derivative.

**How do you apply the quotient rule?**

For u/v, the derivative is (u′v − uv′)/v² when v ≠ 0. Keep the terms in the numerator in that order.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/proizvodnaya-funkcii-zadachi). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
