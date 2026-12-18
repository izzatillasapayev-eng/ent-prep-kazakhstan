---
id: "zamena-peremennoy-v-logarifmah"
title: "How to Solve Logarithmic Equations by Substitution"
description: "Use substitution to solve logarithmic equations in two worked examples. Learn how to set up a quadratic equation, handle a variable base, and check the roots."
language: "en"
category: "math"
published: "2026-12-08"
source_url: "https://www.tezzy.kz/blog/zamena-peremennoy-v-logarifmah"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["substitution in logarithmic equations", "logarithmic equations solved by substitution examples", "how to solve a quadratic equation in a logarithm", "how to rewrite logarithms with the same base", "domain of a logarithmic equation"]
---

# How to Solve Logarithmic Equations by Substitution

Learn how to replace a logarithm with t, account for restrictions on a variable base, and find the corresponding x for each root.

To solve a logarithmic equation by substitution, first write down the domain. If you need to rewrite the logarithms with a common base, do that before substituting. Then use t to represent the logarithm that appears more than once. Solve the equation for t and go back to the original variable for each value you find.

## How do you turn a logarithmic equation into a quadratic equation?

If the same logarithm appears on its own and squared, underline it in both places. With the substitution t = log₂ x, the logarithm on its own becomes t and its square becomes t². All the other terms stay where they are.

> **Example: The same logarithm in two terms.**
>
> Solve the equation (log₂ x)² − 3 log₂ x + 2 = 0.
>
> 1. **Domain.** The base 2 is valid, and the argument must be positive, so x > 0.
> 2. **Substitution.** Let t = log₂ x. Then t² − 3t + 2 = (t − 1)(t − 2) = 0, so t = 1 or t = 2.
> 3. **Back to x.** By the definition of a logarithm, x = 2ᵗ. This gives x = 2 and x = 4. Substituting into the original equation gives 1 − 3 + 2 = 0 and 4 − 6 + 2 = 0, respectively.
>
> **Answer** — 2 and 4.

![Replacing the logarithm with t and finding x for each of the two values of t](https://www.tezzy.kz/blog/figures/zamena-peremennoy-v-logarifmah/substitution.svg)

When looking for factors, you can use these [methods for solving quadratic equations](https://www.tezzy.kz/blog/kvadratnoe-uravnenie-formula). After factoring, write down the values of t separately. Raise the base to each of those powers.

## What if the logarithms have different bases?

If one base is a power of the other, use the rule for a > 0, a ≠ 1, and k ≠ 0. The logarithm to base aᵏ is the logarithm to base a divided by k. For example, since 4 = 2², we get log₄ 8 = (log₂ 8)/2 = 3/2. When the base itself depends on x, another [property of logarithms](https://www.tezzy.kz/blog/svoystva-logarifmov-s-primerami) can help. If you swap the base and the argument, the two logarithms are reciprocals, provided both are defined.

> **Example: A logarithm with a variable base.**
>
> Solve the equation logₓ 16 = log₂ x + 2.
>
> 1. **Domain.** The argument of log₂ x requires x > 0. The base of logₓ 16 also requires x ≠ 1.
> 2. **Substitution.** Let t = log₂ x. Since x ≠ 1, we have t ≠ 0. Using the change-of-base formula to convert to base 2, we get logₓ 16 = (log₂ 16)/(log₂ x) = 4/t.
> 3. **Solution.** From 4/t = t + 2, we get t² + 2t − 4 = 0, or (t + 1)² = 5. This gives t = −1 + √5 or t = −1 − √5. Both values are nonzero.
> 4. **Check.** Each t gives a different x = 2ᵗ. Both values of x are positive and different from one. For both values of t, we have t(t + 2) = 4. Dividing by t gives the original equality 4/t = t + 2.
>
> **Answer** — 2 to the power of (−1 + √5) and 2 to the power of (−1 − √5).

> **Test trap.**
>
> Before multiplying by t, check whether t can equal zero. For reciprocal logarithms, t = 0 corresponds to x = 1, and one cannot be the base of a logarithm. Negative values of t are allowed if they give values of x in the original domain.

## Mini quiz

### Check your understanding

**1. What is x if t = log₂ x and t = 2?**

- A) x = 2
- B) x = 4
- C) x = 8

<details><summary>Answer</summary>

**B) x = 4** — The equation means x = 2² = 4. Checking gives log₂ 4 = 2.

</details>

**2. Which value of t is excluded in the equation logₓ 16 = log₂ x + 2 when you substitute t = log₂ x?**

- A) t = 0
- B) t = 1
- C) t = 2

<details><summary>Answer</summary>

**A) t = 0** — When t = 0, we get x = 1. When t = 1 and t = 2, we get x = 2 and x = 4. These bases are valid, though they still need to be checked in the equation.

</details>

**3. What is log₄ 8?**

- A) 3
- B) 3/2
- C) 2

<details><summary>Answer</summary>

**B) 3/2** — Since 4 = 2², divide log₂ 8 = 3 by 2. To check, 4 to the power of 3/2 equals 8.

</details>

## How to study this topic in Tezzy

1. In Tezzy, open [“Study Guides”](https://www.tezzy.org/app/conspects), select math, and choose the topic on exponential and logarithmic equations. Start with “Key Points,” then read the chapter on logarithmic equations. Find the formula for converting to exponential form in the reference notes and try to write it from memory.
2. Play the audio while you're on the go. The current paragraph is highlighted, and you can increase the speed to 2×. Later, watch the video explanation on the domain and write down the conditions for the base and argument.
3. After studying the topic, do the practice questions. There are about 30. If you made a mistake when rewriting a base, open the [formula trainer](https://www.tezzy.org/app/drill) and practice with the “true / false” cards. Then write out both branches of the problem you got wrong again.

**What else the guide covers** — taking logarithms, monotonicity, and uniqueness of a root.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage aligned with the UNT (ENT) specifications, audio, and a test right after the reading.

## Frequently asked questions

**When is substitution helpful in a logarithmic equation?**

It helps when several terms can be rewritten using the same logarithm. For example, its square and the logarithm itself become t² and t after substitution.

**Can t be negative when substituting for a logarithm?**

Yes. A logarithm can take negative values. In the substitution t = logₐ x, the condition x > 0 applies to the argument.

**How do you find x if substitution gives you two values of t?**

For each t, calculate x = aᵗ if your substitution was t = logₐ x. Then check each value of x against the original domain.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/zamena-peremennoy-v-logarifmah). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
