---
id: "irracionalnye-neravenstva"
title: "How to solve radical inequalities: what to check before squaring"
description: "Learn how to solve radical inequalities. Find the domain, check the sign of the right-hand side, and combine intervals. Includes two examples and a short quiz."
language: "en"
category: "math"
published: "2026-12-08"
source_url: "https://www.tezzy.kz/blog/kak-reshat-irracionalnye-neravenstva"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to solve radical inequalities", "solving radical inequalities", "how to solve square root inequalities", "how to solve radical inequalities using a sign chart"]
---

# How to solve radical inequalities: what to check before squaring

Work through two inequalities that compare a square root with an expression. Check when you need to square both sides and how to combine intervals to get the answer.

To solve a radical inequality with a square root, start with the domain and the sign of the expression to the right of the root. On its domain, the square root is nonnegative, so it is always greater than a negative right-hand side. Square both sides only where they are nonnegative. On such an interval, the squared inequality is equivalent to the original.

In a radical inequality, the variable appears under a radical sign. For example, in √(2x − 1) < x, the expression 2x − 1 must be nonnegative for the left-hand side to be defined. To review how to find allowable values in other problems, see [how to find the domain of a function](https://www.tezzy.kz/blog/kak-nayti-oblast-opredeleniya-funkcii).

## How do you solve a radical inequality with a less-than sign?

For **√f < g**, all three conditions must hold: f ≥ 0, g > 0, and f < g². See how they work in **√(2x − 1) < x**.

1. **Find the domain.** From 2x − 1 ≥ 0, it follows that x ≥ ½.
2. **Check the right-hand side.** For the strict inequality, x must be positive. The condition x ≥ ½ already guarantees this.
3. **Square both sides.** This gives 2x − 1 < x². Move everything to the right and rewrite the trinomial as a perfect square. The condition (x − 1)² > 0 holds for every x except 1.
4. **Intersect the conditions.** Remove the point 1 from the ray [½; +∞). This gives **[½; 1) ∪ (1; +∞)**.

Substitute both boundary values into the original inequality. At x = ½, you get 0 < ½, so the left endpoint takes a square bracket. At x = 1, you get 1 < 1, so parentheses on both sides exclude that point.

On the number line, use a filled dot at ½ and an open circle at 1. Check the domain boundary by substitution. A strict inequality excludes points where the two sides are equal, and at ½ the left-hand side really is smaller than the right-hand side.

> **Common test trap. Check the sign of the right-hand side first.**
>
> If the number on the right is negative, the square root is already greater than it throughout the domain. Squaring makes a negative right-hand side positive, and the new inequality may rule out some solutions. Checking signs matters in [radical equations](https://www.tezzy.kz/blog/kak-reshat-irracionalnye-uravneniya) as well.

## What if the square root is greater than the expression on the right?

Solve **√(x + 5) > x − 1**. The domain is given by x ≥ −5. The right-hand side changes sign at x = 1, so it helps to use two separate lines on your scratch paper, one for each case.

**If x < 1**, the right-hand side is negative. The square root is greater than it for every x in the domain. Intersect x < 1 with the domain to get **[−5; 1)**.

**If x ≥ 1**, both sides are nonnegative. Squaring gives x + 5 > (x − 1)². Move the terms and factor the trinomial. This leaves (x − 4)(x + 1) < 0. Using the [sign chart method](https://www.tezzy.kz/blog/metod-intervalov), the product is negative between −1 and 4. Intersect this interval with the case condition x ≥ 1 and the domain. This leaves **[1; 4)**.

Now take the **union** of [−5; 1) and [1; 4). The point 1 belongs to the second interval, so there is no gap between them. At −5, the square root is zero and the right-hand side is negative. At 4, the two sides are equal. **Answer** — [−5; 4).

![The two cases and their union on a number line.](https://www.tezzy.kz/blog/figures/irracionalnye-neravenstva/sign-branches.svg)

## How do you remember when to use an intersection or a union?

Label each case “right-hand side negative” or “right-hand side zero or positive.” Within a case, think “and.” A number must be in the domain, meet the condition for that case, and satisfy the inequality. Between cases, think “or,” because satisfying one case is enough.

Check where the point that makes the right-hand side zero ends up in your answer. In the example with >, the point 1 belongs to the case x ≥ 1. In the example with <, the right-hand side must be strictly positive, so any value that makes it zero is excluded before squaring.

## Check your understanding

### Check your understanding

**1. Can √f be strictly less than g if g = 0?**

- A) Yes, if f = 0.
- B) Yes, if f > 0.
- C) No, for any allowable f.

<details><summary>Answer</summary>

**C) No, for any allowable f.** — The square root can equal zero and is always nonnegative.

</details>

**2. Why does √(x + 5) > x − 1 hold throughout [−5; 1)?**

- A) Both sides are negative.
- B) The square root is defined and the right-hand side is negative.
- C) The right-hand side equals zero.

<details><summary>Answer</summary>

**B) The square root is defined and the right-hand side is negative.** — Throughout the interval, the square root is defined and x − 1 is strictly negative.

</details>

**3. What is the union of [−5; 1) and [1; 4)?**

- A) [−5; 1) ∪ (1; 4)
- B) [−5; 4)
- C) [−5; 4]

<details><summary>Answer</summary>

**B) [−5; 4)** — The point 1 belongs to the second interval, and the point 4 is excluded.

</details>

## How to study this topic in Tezzy

1. Open [“Study Notes”](https://www.tezzy.org/app/conspects), choose math, and select “Linear, Quadratic, and Rational Inequalities.” In the chapter on radical inequalities, find the rule for the inequality sign you need. The “Key Points” section and the quick reference help when you want a reminder of the order of the steps.
2. Play the audio while you are on the go. Tezzy highlights the paragraph being read, and you can adjust the speed up to 2×. When you sit down with your notebook, return to the formulas with video explanations and try to state the condition for the next step before it is shown.
3. There are about 30 practice questions after the topic. Start with a few and write down where you went wrong when stating the domain, choosing a case, or checking a boundary value. Review that step before moving on to the next question.

**What else the notes cover** — linear, quadratic, rational, trigonometric, exponential, and logarithmic inequalities.

> **Study notes on this topic** — [Tezzy](https://www.tezzy.kz/konspekty/math) covers this topic from the UNT (ENT) specifications, with audio and a test right after the reading.

## Frequently asked questions

**How do you solve radical inequalities using a sign chart?**

First, write down the domain and the condition on the sign of the right-hand side. If squaring both sides under valid conditions gives a product, find the intervals where it has the required sign and keep only the values that satisfy the conditions for that case.

**What if the right-hand side of a radical inequality equals zero?**

Compare the square root directly with zero. If the sign is >, the expression under the root must be positive. If the sign is ≤, it must equal zero.

**How do you solve an inequality with square roots on both sides?**

Require both expressions under the roots to be nonnegative. Then compare those expressions using the same inequality sign and keep the original restrictions.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-reshat-irracionalnye-neravenstva). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
