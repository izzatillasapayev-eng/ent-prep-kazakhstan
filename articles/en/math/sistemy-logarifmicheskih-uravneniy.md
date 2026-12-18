---
id: "sistemy-logarifmicheskih-uravneniy"
title: "Systems of Logarithmic Equations: Substitution and Domain Checks"
description: "Worked examples of systems of logarithmic equations. Learn to find the domain, combine logarithms with the same base, use substitution, and check your answer."
language: "en"
category: "math"
published: "2026-12-08"
source_url: "https://www.tezzy.kz/blog/sistemy-logarifmicheskih-uravneniy"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["systems of logarithmic equations", "systems of logarithmic equations worked examples", "how to solve systems of logarithmic equations", "substitution in systems of logarithmic equations", "domain of a system of logarithmic equations"]
---

# Systems of Logarithmic Equations: Substitution and Domain Checks

Learn how to combine logarithms with the same base, use the domain to filter solutions, and recover the original variables after substitution.

To solve a system of logarithmic equations, first write down the domain restrictions for both equations. You can combine a sum of logarithms with the same base into the logarithm of a product. If the system is linear in the same logarithms, call them u and v. Finally, substitute each pair (x; y) into both original equations.

## How do you solve a system with the same base?

The argument of every logarithm must be strictly positive. The base must be positive and different from one. For example, logₓ y requires x > 0, x ≠ 1, and y > 0. Write down the restrictions before applying the [properties of logarithms](https://www.tezzy.kz/blog/svoystva-logarifmov-s-primerami).

> **Example: A sum of common logarithms.**
>
> Solve the system lg x + lg y = 2 and x − y = 15.
>
> 1. **Domain.** x > 0 and y > 0.
> 2. Combine the logarithms to get lg(xy) = 2. Rewriting in exponential form gives xy = 100.
> 3. The second equation gives x = y + 15. Substitute this expression into the product to get y² + 15y − 100 = (y − 5)(y + 20) = 0. If you need to review this step, see the guide to [quadratic equations](https://www.tezzy.kz/blog/kvadratnoe-uravnenie-formula).
> 4. When y = 5, we get x = 20, and when y = −20, we get x = −5. The pair (−5; −20) violates both domain restrictions.
> 5. Check (20; 5). The sum of the logarithms is lg 100 = 2, and the difference between the coordinates is 20 − 5 = 15.
>
> **Answer** — (20; 5).

> **Common test mistake: Forgetting to check each argument.**
>
> The pair (−5; −20) gives the required product of 100. Both common logarithms are undefined for this pair. That is why the conditions x > 0 and y > 0 still apply after you rewrite the sum using the product.

![Intersection points of the line and the hyperbola on a graph with the domain highlighted.](https://www.tezzy.kz/blog/figures/sistemy-logarifmicheskih-uravneniy/domain.svg)

## How do you replace two logarithms with new variables?

If one equation gives the sum of the logarithms and the other gives their difference, you can solve the system by adding the equations. First introduce the new variables, then find the values of the logarithms. To recover the original variables, raise each base to the corresponding power.

> **Example: The sum and difference of the logarithms are known.**
>
> Suppose logₐ x + logₐ y = A and logₐ x − logₐ y = B for a valid base a. Write down x > 0 and y > 0. Let u = logₐ x and v = logₐ y.
>
> From u + v = A and u − v = B, we get u = (A + B)/2 and v = (A − B)/2. You can review this step by practicing [solving linear systems](https://www.tezzy.kz/blog/sistemy-lineynyh-uravneniy).
>
> Now x = aᵘ and y = aᵛ, so both coordinates are positive. Substituting them gives the logarithms u and v again. Their sum is A and their difference is B, so both conditions hold.

A logarithm can have a negative value. After substitution, the restrictions on the original x and y still apply, and the sign of u or v alone cannot rule out a solution. Keep the domain restrictions next to your substitution so you check the quantities they actually apply to.

## Quick Quiz

### Check Your Understanding

**1. What conditions are required for logₓ y?**

- A) x > 0 and y > 0
- B) x > 0, x ≠ 1, and y > 0
- C) x > 0, y > 0, and y ≠ 1

<details><summary>Answer</summary>

**B) x > 0, x ≠ 1, and y > 0** — The base x cannot be one. The argument y can be any positive number.

</details>

**2. Does the pair (−5; −20) satisfy lg x + lg y = 2?**

- A) Yes, because the product is 100
- B) No, because both arguments are negative
- C) No, because the product is negative

<details><summary>Answer</summary>

**B) No, because both arguments are negative** — The product is 100, but both lg(−5) and lg(−20) are undefined.

</details>

**3. If u = logₐ x for a valid base a, how do you recover the original variable?**

- A) x = au
- B) x = u/a
- C) x = aᵘ

<details><summary>Answer</summary>

**C) x = aᵘ** — By the definition of a logarithm, u is the exponent you raise the base a to, so x = aᵘ.

</details>

## How to study this topic in Tezzy

1. Open [Study Notes](https://www.tezzy.org/app/conspects), choose math, and find the topic on systems of trigonometric equations. It includes a chapter on logarithmic systems. Start with the “Key Points” section and keep the reference sheet handy as you solve problems.
2. Review the properties of logarithms before working through the system. The math study notes include video explanations of the formulas. On the go, you can listen to the notes at a comfortable speed of up to 2×. The current paragraph is highlighted, making it easier to find where you left off.
3. After the topic, try a few of the roughly 30 self-check questions. Then open the [formula trainer](https://www.tezzy.org/app/drill) with true-or-false flashcards. Before answering a card, say the conditions under which the formula works.

**What else the study notes cover.** Change of base, reciprocal logarithms with variable bases, and the graphical method.

> **Study notes on this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with content aligned to the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently Asked Questions

**How do you write the domain restrictions for a system of logarithmic equations?**

Check two parts of every logarithm. The argument must be greater than zero, and the base must be greater than zero and different from one. A solution must satisfy all these conditions at once.

**What if the system contains logarithms with different bases?**

If the system is linear in the recurring logarithms, assign a different letter to each one. When you reverse the substitution, use the base of each original logarithm.

**Can you rule out a negative value of a new variable?**

A negative value of a logarithm is allowed. When you reverse the substitution using x = aᵘ, the argument x is positive even if u < 0.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/sistemy-logarifmicheskih-uravneniy). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
