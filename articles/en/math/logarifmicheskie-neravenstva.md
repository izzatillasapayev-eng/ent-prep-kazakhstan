---
id: "logarifmicheskie-neravenstva"
title: "How to Solve Logarithmic Inequalities for Different Bases"
description: "Learn how to solve logarithmic inequalities for different bases. Work through two examples that cover finding the domain, reversing the inequality sign, and checking endpoints, then take a short quiz."
language: "en"
category: "math"
published: "2026-12-02"
source_url: "https://www.tezzy.kz/blog/logarifmicheskie-neravenstva-s-primerami"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["logarithmic inequalities", "how to solve logarithmic inequalities", "logarithmic inequalities with worked examples", "domain of a logarithmic inequality", "logarithmic inequalities with a base less than 1"]
---

# How to Solve Logarithmic Inequalities for Different Bases

Compare the arguments for different logarithm bases. See how the domain and whether the inequality is strict determine which endpoints to include.

To solve a logarithmic inequality, first find the domain. Then rewrite both sides as logarithms with the same base and compare their arguments. If the base is greater than 1, keep the inequality sign as it is. If the base is between 0 and 1, reverse it. Include only values that satisfy the new inequality and lie in the original domain.

## When Do You Reverse the Sign in a Logarithmic Inequality?

The domain is the set of values for which the expressions are defined. Write down the conditions for each logarithm in the original inequality. The base a must satisfy a > 0 and a ≠ 1, and each argument must be strictly positive.

For two logarithms with a common base a, call their arguments f and g. The following two rules apply.

- When a > 1, **logₐ f > logₐ g ⇔ f > g > 0**.
- When 0 < a < 1, **logₐ f > logₐ g ⇔ 0 < f < g**.

Imagine tracing the graph of the logarithm to the right with your finger. When a > 1, the curve rises, so a larger argument gives a larger logarithm. When 0 < a < 1, the curve falls, so a larger argument gives a smaller logarithm. That's why the inequality sign reverses in the second case when you move from comparing the logarithms to comparing their arguments.

![Graphs of logarithms with bases 2 and 0.5](https://www.tezzy.kz/blog/figures/logarifmicheskie-neravenstva/monotonicity.svg)

If the right-hand side is a number b, write it as **b = logₐ(aᵇ)**. Now both sides have the same base, and the power aᵇ gives the boundary for the argument. If the exponent notation is still confusing, review how logarithms relate to powers in the guide to [properties of logarithms](https://www.tezzy.kz/blog/svoystva-logarifmov-s-primerami).

## How Do You Solve an Inequality With a Base Greater Than 1?

Take **log₃(x + 2) + log₃(x − 4) < 3**. There are two arguments, so first check which values of x make each logarithm defined.

1. **Domain.** From x + 2 > 0, we get x > −2. From x − 4 > 0, we get x > 4. Both conditions hold when x > 4, and 3 is a valid base.
2. **Common base.** Within the domain, combine the sum using logₐ f + logₐ g = logₐ(fg). On the right, 3 = log₃ 27 because 3³ = 27. The base is greater than 1, so we get (x + 2)(x − 4) < 27.
3. **Solve and intersect.** Expand the brackets and subtract 27. This gives x² − 2x − 35 < 0, or (x − 7)(x + 5) < 0. The product is negative when −5 < x < 7. Intersect this with the domain to get (−5; 7) ∩ (4; +∞) = (4; 7).

![Intersection of intervals on a number line](https://www.tezzy.kz/blog/figures/logarifmicheskie-neravenstva/intersection.svg)

**Answer — (4; 7).** At x = 4, the second argument is zero. At x = 7, the product of the arguments is 27, so the two sides are equal and the strict inequality does not hold.

## How Do You Solve an Inequality With a Base Between 0 and 1?

Take **log₀,₅(x² − 5x + 6) ≥ −1**. Solve it separately from the other conditions in the system.

1. **Domain.** The base 0.5 is valid. The argument x² − 5x + 6 must be positive. Factor it as (x − 2)(x − 3). Both factors have the same sign when x < 2 or x > 3.
2. **Common base.** Since (0,5)⁻¹ = 2, the right-hand side equals log₀,₅ 2. The logarithm decreases as its argument increases, so ≥ gives x² − 5x + 6 ≤ 2 when we compare the arguments.
3. **Solve and intersect.** Subtract 2 and factor x² − 5x + 4. From (x − 1)(x − 4) ≤ 0, we get 1 ≤ x ≤ 4. Intersect this with the domain to get [1; 4] ∩ ((−∞; 2) ∪ (3; +∞)) = [1; 2) ∪ (3; 4].

**Answer — [1; 2) ∪ (3; 4].** At x = 1 and x = 4, the argument equals 2, so both points give equality and are included in the solution. At x = 2 and x = 3, the argument is zero, so those endpoints are open. If you're unsure where the product is positive, review the [sign chart method](https://www.tezzy.kz/blog/metod-intervalov).

## How Can You Remember the Order of the Steps?

Underline the base and circle each argument. Use the circled expressions to find the domain, then draw an up or down arrow next to the base to match the direction of the graph. A down arrow reminds you to reverse the inequality sign when you compare the arguments. Keep strict inequalities strict and non-strict inequalities non-strict, and check which endpoints are allowed using the original inequality.

> **Test Trap: Check the Arguments Before Rewriting.**
>
> A positive product of two arguments doesn't guarantee that both logarithms are defined. In the inequality with base 3, both arguments are negative when x < −2, even though their product is positive. That's why you still need to find the original domain.

## Where Else Can You Use This Method?

In [systems of inequalities](https://www.tezzy.kz/blog/sistemy-lineynyh-neravenstv), one inequality might contain a logarithm while another contains, for example, a quadratic or exponential expression. First solve each inequality separately. If the logarithmic inequality gives you two intervals, check how each one intersects with the solutions to the other inequalities.

## Short Quiz

### Check Your Understanding

**1. Which sign belongs between log₀,₅ 2 and log₀,₅ 1?**

- A) >
- B) <
- C) =

<details><summary>Answer</summary>

**B) <** — The values are −1 and 0, respectively. With base 0.5, the logarithm decreases as its argument increases.

</details>

**2. What is the domain of the sum log₃(x + 2) + log₃(x − 4)?**

- A) x > −2
- B) x ≥ 4
- C) x > 4
- D) −2 < x < 4

<details><summary>Answer</summary>

**C) x > 4** — Both arguments must be positive. The stricter of the two conditions x > −2 and x > 4 is x > 4.

</details>

**3. What is the solution to the inequality log₁⁄₂(x + 1) > −2?**

- A) (−1; 3)
- B) (−∞; 3)
- C) (3; +∞)
- D) (−1; 3]

<details><summary>Answer</summary>

**A) (−1; 3)** — With base ½, reverse the sign to get x + 1 < (½)⁻² = 4. Combining this with x + 1 > 0 gives −1 < x < 3.

</details>

## How to Study This Topic in Tezzy

1. Open [“Study Notes” in Tezzy](https://www.tezzy.org/app/conspects), choose math, and select “Linear, Quadratic, and Rational Inequalities.” Find the chapter on logarithms. Before solving the problems, look at “Key Points.” Afterward, use the quick reference to check which conditions you wrote down.
2. If you get stuck when switching from logarithms to their arguments, watch the video explanation of the formulas and repeat that step in your notebook. You can play the audio on the go. The current paragraph is highlighted in the text, and you can increase playback speed up to 2×.
3. After finishing the topic, answer the self-check questions. There are about 30. If your mistakes are mostly in the formulas themselves, open the [formula practice tool](https://www.tezzy.org/app/drill) and do a round of true-or-false cards.

**What else the notes cover.** Linear, quadratic, and rational inequalities, basic trigonometric and radical inequalities, and exponential inequalities.

> **Study notes on this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage based on the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently Asked Questions

**For which logarithm bases do you need to reverse the inequality sign?**

When you switch from comparing logarithms to comparing their arguments, reverse the sign if the common base is greater than zero and less than one. The sign ≥ becomes ≤.

**Can a negative number be a solution to a logarithmic inequality?**

Yes, if substituting it leaves all arguments positive, all bases valid, and the original inequality true. The positivity requirement applies to the entire argument.

**When do you use a square bracket in the answer?**

Use one when the original inequality is defined at the endpoint and the endpoint satisfies it. If the argument is zero at that point, use a parenthesis.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/logarifmicheskie-neravenstva-s-primerami). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
