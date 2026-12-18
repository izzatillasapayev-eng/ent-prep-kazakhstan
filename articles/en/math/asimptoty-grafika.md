---
id: "asimptoty-grafika"
title: "How to Find Asymptotes of a Function Using Limits"
description: "Learn to find asymptotes using limits at a point and at infinity. Two worked examples with rational functions show how to tell an asymptote from a hole in the graph."
language: "en"
category: "math"
published: "2026-12-03"
source_url: "https://www.tezzy.kz/blog/kak-nayti-asimptoty-funkcii"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to find asymptotes of a function", "vertical and horizontal asymptotes", "asymptotes of a graph", "asymptotes of rational functions", "hole in a function graph"]
---

# How to Find Asymptotes of a Function Using Limits

See how vertical and horizontal asymptotes work in two examples involving fractions. Learn where to take the limit and how to spot a hole in a graph.

To find the asymptotes of a function, check its limits in two places. Near x = p, an infinite limit from at least one side gives the vertical asymptote x = p. If the function approaches a finite number b as x tends to +∞ or −∞, the horizontal asymptote is y = b.

## How do you find a vertical asymptote using a limit?

For a rational function, first list the zeros of the original denominator. These are the values of x where the fraction is undefined. This list is also useful when solving [rational equations](https://www.tezzy.kz/blog/drobno-racionalnye-uravneniya). Then factor the numerator and denominator and check what remains after canceling common factors.

If the denominator is still zero at x = p after cancellation, check the sign of the fraction on each side. If the numerator is nonzero, the absolute value of the fraction increases without bound. The sign tells you whether the branch goes to +∞ or −∞.

If the fraction after cancellation has a finite limit as x → p, the graph has a **hole**. You can fill that hole by defining the function at that point to be equal to the limit.

## How do you find a horizontal asymptote using a limit?

For a ratio of polynomials, divide the numerator and denominator by the highest power of x in the denominator. If the degrees are the same, the limit is the ratio of the leading coefficients. See how this works with two fractions.

### Example 1. The fraction (2x + 1)/(x − 3)

> **Example.**
>
> Let f(x) = (2x + 1)/(x − 3). At x = 3, the denominator is zero, and the numerator approaches 7. On the left, the denominator is negative, so lim(x → 3⁻) f(x) = −∞. On the right, it is positive, so lim(x → 3⁺) f(x) = +∞.
>
> For x ≠ 0, divide the numerator and denominator by x. This gives f(x) = (2 + 1/x)/(1 − 3/x). In both directions, as x → +∞ and as x → −∞, the terms 1/x and 3/x approach zero, so the limit is 2/1 = 2.
>
> **Answer.** The vertical asymptote is x = 3, and the horizontal asymptote is y = 2.

### Example 2. The fraction (x² − 9)/(x² − 3x)

> **Example.**
>
> Let g(x) = (x² − 9)/(x² − 3x). First exclude x = 0 and x = 3. Factoring the numerator is also useful in other problems involving a [difference of squares](https://www.tezzy.kz/blog/formuly-sokrashchennogo-umnozheniya). Here, (x − 3)(x + 3)/(x(x − 3)) = (x + 3)/x for x ≠ 0 and x ≠ 3.
>
> Near zero, the numerator of the simplified fraction, x + 3, is positive. The denominator x is negative on the left and positive on the right, so lim(x → 0⁻) g(x) = −∞ and lim(x → 0⁺) g(x) = +∞. As x → 3 from either side, the simplified fraction approaches (3 + 3)/3 = 2. The graph has a hole at (3; 2).
>
> For limits at infinity, it helps to write g(x) = 1 + 3/x. As x → +∞ and as x → −∞, the term 3/x approaches zero. Both limits equal 1.
>
> **Answer.** The vertical asymptote is x = 0, and the horizontal asymptote is y = 1. At x = 3, there is a hole at (3; 2).

![Graph of g(x) with two asymptotes and a hole.](https://www.tezzy.kz/blog/figures/asimptoty-grafika/asymptotes-and-hole.svg)

> **Test trap.**
>
> Write down the domain before canceling common factors. In the second example, x = 3 remains excluded even though you can substitute it into the simplified formula to find the limit.

To see where a branch rises or falls, continue by [analyzing the function using its derivative](https://www.tezzy.kz/blog/ekstremumy-funkcii).

## Mini-quiz on asymptotes

### Check your understanding

**1. What does (1 − x)/(x + 2) approach as x approaches −2 from the left?**

- A) 0
- B) +∞
- C) −∞
- D) −1

<details><summary>Answer</summary>

**C) −∞** — The numerator approaches 1 − (−2) = 3, while the denominator x + 2 is negative and approaches zero. The fraction goes to −∞.

</details>

**2. What is the horizontal asymptote of (3x² − x + 1)/(2x² + 5)?**

- A) y = 0
- B) y = 3/2
- C) y = 2/3
- D) y = 3

<details><summary>Answer</summary>

**B) y = 3/2** — Dividing by x² gives (3 − 1/x + 1/x²)/(2 + 5/x²). As x → +∞ and x → −∞, the limit is 3/2.

</details>

**3. What happens to the graph of (x² − 1)/(x − 1) at x = 1?**

- A) There is a hole at (1; 2)
- B) There is a vertical asymptote x = 1
- C) The graph passes through (1; 2)
- D) There is a hole at (1; 0)

<details><summary>Answer</summary>

**A) There is a hole at (1; 2)** — For x ≠ 1, the fraction equals x + 1, so the limit is 2 from both sides. The original denominator excludes x = 1.

</details>

## How to study this topic in Tezzy

1. Open [Study Notes](https://www.tezzy.org/app/conspects), select Mathematics, and choose “Introduction to Calculus.” Start with the chapter on limits, continuity, and asymptotes. After reading, look at the “Key Points” section and the quick reference guide to check the formulas against your solution.
2. Turn on the audio while you're on the go. Tezzy highlights the paragraph being read, and you can increase the speed to 2×. When you have your notebook, watch the video explanations for the formulas and try writing out each step of the limit calculation yourself.
3. After finishing the topic, answer about 30 review questions. Then open the [formula practice tool](https://www.tezzy.org/app/drill) with “true / false” cards. Before choosing an answer, say aloud the condition under which the formula applies.

**What else the study notes cover.** Continuity, slant asymptotes, derivatives and tangent lines, antiderivatives and integrals, and mathematical modeling.

> **Study notes on this topic** — [Tezzy](https://www.tezzy.kz/konspekty/math) covers the topic according to the UNT (ENT) specifications, with audio and a quiz you can take right after reading.

## Frequently Asked Questions

**Is one infinite limit enough for a vertical asymptote?**

Yes. If a branch goes to +∞ or −∞ on at least one side of x = p, the line x = p is a vertical asymptote. The limit on the other side describes what the other branch does, if one exists there.

**When is the x-axis a horizontal asymptote?**

When the function has a limit of zero in at least one direction at infinity. The equation of the x-axis is y = 0.

**Why can a hole remain after you simplify a fraction?**

If the original fraction is undefined at a point but its limit there is finite, the graph still has a hole. The limit gives the y-coordinate of the hole.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-nayti-asimptoty-funkcii). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
