---
id: "sistemy-pokazatelnyh-uravneniy"
title: "Systems of Exponential Equations: How to Use Substitution"
description: "Learn how to solve systems of exponential equations by rewriting powers with a common base or using substitution. Work through two examples and check your understanding with a quick quiz."
language: "en"
category: "math"
published: "2026-12-09"
source_url: "https://www.tezzy.kz/blog/sistemy-pokazatelnyh-uravneniy"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["systems of exponential equations", "how to solve systems of exponential equations", "systems of exponential equations with solutions", "substitution in systems of exponential equations", "how to set exponents equal"]
---

# Systems of Exponential Equations: How to Use Substitution

Work through two examples to see when to set exponents equal, how to substitute variables for powers, and why both new variables must be positive.

To solve a system of exponential equations, look at how the powers are related. If there is a power on each side, try rewriting both with the same base and setting the exponents equal. If the powers are added, assign them new variables, write down that each must be positive, and solve before returning to the original unknowns.

## When can you set the exponents equal?

For a > 0 and a ≠ 1, **aᶠ = aᵍ ⇔ f = g**. Picture the graph of an exponential function. When a > 1, it keeps rising, and when 0 < a < 1, it keeps falling. It reaches any given height only once, so each value of the power corresponds to a single exponent.

![The line y = 2 crosses each graph at one point.](https://www.tezzy.kz/blog/figures/sistemy-pokazatelnyh-uravneniy/one-height.svg)

The rule **(aˣ)ᵏ = aᵏˣ** for a > 0 often helps you get a common base. For example, you can write nine as 3² and multiply its exponent by two. To practice this step on its own, see the guide to [exponential equations](https://www.tezzy.kz/blog/pokazatelnye-uravneniya).

> **Example: A common base for two powers.**
>
> Solve the system 3ˣ = 9ʸ and x + y = 6.
>
> 1. Rewrite 9ʸ as (3²)ʸ = 3²ʸ. The first equation is now 3ˣ = 3²ʸ. This gives x = 2y.
> 2. Substitute x = 2y into the second equation. You get 2y + y = 6, so y = 2 and x = 4.
> 3. Check both equations. In the first, 3⁴ = 81 and 9² = 81. In the second, 4 + 2 = 6.
>
> **Answer** — (4; 2).

Once you have set the exponents equal, you can work with x = 2y and x + y = 6 as you would with any [system of linear equations](https://www.tezzy.kz/blog/sistemy-lineynyh-uravneniy). Here it is quicker to substitute 2y for x because the first equation already gives an expression for x.

## How do you use substitution when powers are added?

For a sum of powers with the same base, define **u = aˣ > 0** and **v = aʸ > 0**. The first equation gives u + v. The second can give the product uv if it tells you the sum of the exponents.

If you know x + y = c, the rule **aˣ · aʸ = aˣ⁺ʸ** gives **uv = aᶜ**. For positive integer exponents, you can see this by writing out the factors. When you multiply two powers, you put the factors with the same base together, so their counts add up. You now know the sum and product of two numbers. If u + v = s and uv = p, the numbers are the roots of **t² − st + p = 0**. You can find them using the same methods as for any [quadratic equation](https://www.tezzy.kz/blog/kvadratnoe-uravnenie-formula).

> **Example: A sum of powers and a sum of exponents.**
>
> Solve the system 2ˣ + 2ʸ = 12 and x + y = 5.
>
> 1. Write u = 2ˣ > 0 and v = 2ʸ > 0. The first equation gives u + v = 12, and the second gives uv = 2ˣ⁺ʸ = 2⁵ = 32.
> 2. Write the equation t² − 12t + 32 = 0. It factors as (t − 4)(t − 8) = 0. The roots 4 and 8 are strictly positive. Their sum is 12 and their product is 32, so both orders work: (4; 8) and (8; 4).
> 3. For (u; v) = (4; 8), we have 2ˣ = 2² and 2ʸ = 2³, so (x; y) = (2; 3). For (8; 4), we get (3; 2).
> 4. Check both pairs. For (2; 3), we have 4 + 8 = 12 and 2 + 3 = 5. For (3; 2), we get 8 + 4 = 12 and 3 + 2 = 5.
>
> **Answer** — (2; 3) and (3; 2).

![The diagram shows the substitution and how it leads to two pairs of exponents.](https://www.tezzy.kz/blog/figures/sistemy-pokazatelnyh-uravneniy/substitution.svg)

## How do you remember the steps and avoid mistakes?

Label two columns in your rough work “powers” and “exponents.” Keep the values of u and v in the first column and put the x and y you find in the second. Write > 0 beside each new variable right away. Before giving your answer, substitute the numbers from the second column into both original equations.

> **Common Test Mistake.**
>
> The rule for adding exponents applies when you multiply powers. The plus sign in 2ˣ + 2ʸ suggests trying substitution. If the product after substitution is positive, still check the sign of each factor separately.
>
> When you swap the coordinates, check both original equations. In the second example, both orders preserve the sums. In the first, the swapped pair (2; 4) gives the required sum but violates x = 2y, which came from the equality of the powers.

> **Tip: Where else this method helps.**
>
> The same approach works for a problem with one equation. If it contains aˣ and a²ˣ, setting u = aˣ > 0 turns the second power into u². This gives you a quadratic equation to solve before recovering x.

## Quick Quiz

### Check Your Understanding

**1. Which equality between exponents follows from 3ˣ = 9ʸ?**

- A) x = y
- B) x = 2y
- C) 2x = y

<details><summary>Answer</summary>

**B) x = 2y** — Since 9 = 3², the first equation becomes 3ˣ = 3²ʸ. The exponent on the left is x, and the one on the right is 2y.

</details>

**2. Which condition gives the exact sign restrictions for u = aˣ and v = aʸ when a > 0 and a ≠ 1?**

- A) u + v > 0
- B) uv > 0
- C) u > 0 and v > 0

<details><summary>Answer</summary>

**C) u > 0 and v > 0** — Both powers are strictly positive. A sum can be positive with one negative term, and a product can be positive with two negative factors.

</details>

**3. After substituting u = 2ˣ and v = 2ʸ, you get (u; v) = (4; 8). What is the original pair (x; y)?**

- A) (4; 8)
- B) (3; 2)
- C) (2; 3)

<details><summary>Answer</summary>

**C) (2; 3)** — From 2ˣ = 4 and 2ʸ = 8, we get x = 2 and y = 3. The substitution itself determines the order.

</details>

## How to study this topic in Tezzy

1. Open [Study Notes](https://www.tezzy.org/app/conspects) in Tezzy, choose math, and find the chapter on exponential systems in the topic on systems of equations. Start with “Key Points.” Then open the reference sheet and explain from memory when you can set the exponents equal.
2. If you study on the go, turn on the audio. It highlights the current paragraph, and you can increase the speed to 2×. The math notes include video explanations of the formulas. Review the exponent rules and check which one turns a sum of exponents into a product of powers.
3. After the topic, answer the roughly 30 self-check questions. If you mixed up the exponent rules, review them in the [formula trainer](https://www.tezzy.org/app/drill) with true-or-false flashcards. Then try the example you got wrong again.

**What else the study notes cover** — systems of trigonometric, radical, and logarithmic equations.

> **Study notes on this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with content aligned to the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently Asked Questions

**Can you set exponents equal when the powers have different bases?**

First write both powers with the same base. You can set the exponents equal if the new base is positive and different from one.

**Can the substitution u = 2ˣ give a negative x?**

Yes. For example, u = ⅛ gives x = −3 because 2⁻³ = ⅛. The condition u > 0 applies to the value of the power.

**How do you know whether to write both orders of the roots?**

Check whether both equations still hold when you swap x and y. If the system is symmetric and the coordinates differ, include both pairs in the answer.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/sistemy-pokazatelnyh-uravneniy). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
