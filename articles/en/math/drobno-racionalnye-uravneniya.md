---
id: "drobno-racionalnye-uravneniya"
title: "How to Solve Rational Equations Using a Common Denominator"
description: "Learn to solve rational equations with two examples. Find the common denominator, solve an equation with x in the denominator, and check the solutions against the original domain."
language: "en"
category: "math"
published: "2026-12-01"
source_url: "https://www.tezzy.kz/blog/drobno-racionalnye-uravneniya"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["rational equations", "how to solve equations with fractions and x in the denominator", "solving rational equations", "common denominator in an equation", "domain restrictions for rational equations", "extraneous solutions in rational equations"]
---

# How to Solve Rational Equations Using a Common Denominator

Find a common denominator and solve an equation with a variable in the denominator. Check which values you found belong to the original domain.

To solve a rational equation, list the values of x that make the original denominators zero and exclude them. Then find a common denominator, multiply each term in the equation by it, and solve the resulting equation. Include only valid solutions in your answer.

In a rational equation, at least one side is a fractional expression with a variable in the denominator. Start by checking the expressions under the fraction bars. A nonzero numerical denominator puts no restrictions on x.

## How do you find a common denominator?

Start by factoring the denominators. Use the highest power of each factor that appears, and find the least common multiple of the numerical factors.

To rewrite a fraction with the common denominator, multiply both its numerator and denominator by the missing factor. This factor is nonzero throughout the domain, so the fraction keeps its value. When you multiply the entire equation by the common denominator, the fraction bars disappear and the extra factors remain in the numerators.

![Multiplying each term in the equation by the common denominator](https://www.tezzy.kz/blog/figures/drobno-racionalnye-uravneniya/common-denominator.svg)

To check, divide the common denominator by each original denominator. Each one should divide the common denominator evenly as a polynomial. If a factor remains in the denominator of the quotient, add that factor to the common denominator. If an original denominator already matches the common denominator, leave that fraction's numerator as it is.

> **Example with two fractions on the left and one on the right.**
>
> Solve 1/(x − 2) + 1/(x + 2) = 4/(x² − 4).
>
> 1. Factor the denominator on the right to get x² − 4 = (x − 2)(x + 2). Write down the domain restrictions, x ≠ 2 and x ≠ −2.
> 2. Use (x − 2)(x + 2) as the common denominator. The missing factor is x + 2 in the first fraction and x − 2 in the second. The fraction on the right already has the common denominator.
> 3. Multiply each term and the right-hand side by the common denominator. You get (x + 2) + (x − 2) = 4. Combine like terms. From 2x = 4, you get x = 2.
> 4. Check the original denominator of the first fraction. It is zero at x = 2, so exclude this value.
>
> **Answer — no solutions.**

## Why might a value you find fail to solve the equation?

The domain is the set of values of x for which both sides of the original equation are defined. When you clear the denominators, the restrictions still apply. The resulting equation without fractions may give a value that would make you divide by zero in the original equation.

![Checking the candidate x = 2 on a number line](https://www.tezzy.kz/blog/figures/drobno-racionalnye-uravneniya/excluded-root.svg)

When a fraction equals zero, the rule is **A/B = 0 ⇔ A = 0 and B ≠ 0**. You can see this by multiplying by B. If B is nonzero, the condition reduces to A = 0. If B = 0, the original fraction is undefined. You can simplify **((x − r)A)/((x − r)B) = A/B** only when x ≠ r and B ≠ 0.

> **Example where the numerator gives two candidates.**
>
> Solve (x² − 4)/(x − 2) = 0.
>
> 1. Before canceling, write down x ≠ 2. This restriction comes from the original denominator.
> 2. Set the numerator equal to zero. From x² − 4 = 0, you get two candidates, x = −2 and x = 2. The second makes the denominator zero, so cross it out.
> 3. Check x = −2. The numerator is 4 − 4 = 0 and the denominator is −2 − 2 = −4. The fraction 0/(−4) equals zero. If you cancel the factor x − 2, you get the same equation x + 2 = 0, with the restriction x ≠ 2 still in place.
>
> **Answer — x = −2.**

## How do you remember the steps and avoid mistakes?

Write three words in the margin: “restrictions, factors, substitution.” First look at the original denominators, then check what each term gets multiplied by, and finally return to the first line. If you are working in a notebook, keep the domain restrictions in view until you write the answer.

> **Test pitfall — two mistakes when multiplying.**
>
> If there is an integer on the right, multiply it by the common denominator too. In the equation 1/x + 1/(x − 2) = 1, the right-hand side becomes x(x − 2) after you multiply by x(x − 2).
>
> If the numerator contains a sum, put it in parentheses before multiplying. This makes it clear that the missing factor applies to the entire numerator.

## Where else can you use this method?

If the common denominator is hard to spot, review the [special product formulas](https://www.tezzy.kz/blog/formuly-sokrashchennogo-umnozheniya). After multiplying, the degree of the resulting equation tells you what to do next. For degree one, use [linear equations](https://www.tezzy.kz/blog/lineynye-uravneniya). For degree two, see the guide to [quadratic equations](https://www.tezzy.kz/blog/kvadratnoe-uravnenie-formula). In both cases, check the answer against the original domain.

## Can you solve these without a hint?

### Check your understanding

**1. Which values does the domain of 1/(x − 2) + 1/(x + 2) = 4/(x² − 4) exclude?**

- A) Only −2
- B) Only 2
- C) −2 and 2
- D) None

<details><summary>Answer</summary>

**C) −2 and 2** — At x = 2, x − 2 is zero. At x = −2, x + 2 is zero. The denominator on the right contains both factors.

</details>

**2. What common denominator do you need in the equation 1/x + 1/(x − 2) = 1?**

- A) x
- B) x − 2
- C) x(x − 2)
- D) x² − 4

<details><summary>Answer</summary>

**C) x(x − 2)** — The fractions have two different denominators, x and x − 2. Their product is divisible by each of them.

</details>

**3. What is the solution to (x² − 4)/(x − 2) = 0?**

- A) Only 2
- B) −2 and 2
- C) No solutions
- D) Only −2

<details><summary>Answer</summary>

**D) Only −2** — Both values make the numerator zero, but at x = 2 the denominator is zero. At x = −2 the denominator is −4.

</details>

## How to study this topic in Tezzy

1. Open [Study Notes](https://www.tezzy.org/app/conspects), choose math, and select “Linear Equations.” Go to the chapter on rational equations. Read “Key Points” first, and keep the reference sheet handy while you solve problems.
2. If you like to review on the go, turn on audio narration. Tezzy highlights the current paragraph, and you can speed up playback to 2×. At your desk, open the video explanations for the formulas and try writing down the next step before seeing it on screen.
3. After the topic, go through about 30 self-check questions. If you mix up when to use the formulas, open the [formula trainer](https://www.tezzy.org/app/drill) with true-or-false cards and explain each choice to yourself.

## What else do the study notes cover?

Equations with parameters and absolute values, Vieta's formulas, substitution, and word problems.

> **Study notes on this topic** — [Tezzy](https://www.tezzy.kz/konspekty/math) covers the topic according to the UNT (ENT) specifications, with audio and a quiz right after the reading.

## Frequently asked questions

**What if two denominators already have a common factor?**

After factoring, compare the powers of that factor. Include it in the common denominator with the higher of the two powers.

**Why does a zero numerator alone fail to give you a solution?**

Substitute the value you found into the original denominator too. If it also becomes zero, the fraction is undefined at that value of x.

**Can you multiply an equation by an expression containing x?**

Yes, if the expression is nonzero throughout the domain. A common denominator made from the factors of the original denominators meets that condition.

**What should you write if all the values you found are outside the domain?**

Write that the original equation has no solutions. Exclude every value that makes any of the original denominators zero.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/drobno-racionalnye-uravneniya). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
