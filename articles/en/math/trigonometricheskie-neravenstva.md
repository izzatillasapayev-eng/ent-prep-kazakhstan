---
id: "trigonometricheskie-neravenstva"
title: "Trigonometric Inequalities: How to Solve Them Using the Unit Circle"
description: "Solve trigonometric inequalities on the unit circle by choosing an arc for sine or cosine, checking its endpoints, and using the period to write the solution."
language: "en"
category: "math"
published: "2026-12-02"
source_url: "https://www.tezzy.kz/blog/trigonometricheskie-neravenstva-na-okruzhnosti"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["trigonometric inequalities", "how to solve trig inequalities on the unit circle", "sine inequalities", "cosine inequalities", "period in a trigonometric inequality"]
---

# Trigonometric Inequalities: How to Solve Them Using the Unit Circle

Choose an arc on the unit circle, check its endpoints, and account for all full turns. Two examples show how to do this for sine and cosine.

To solve an inequality involving sin x or cos x on the unit circle, find the points where equality holds, mark the arc that satisfies the inequality, and write down the corresponding angles. For sine, compare the heights of the points. For cosine, compare their horizontal positions. A strict inequality excludes the endpoints of the arc, while a non-strict inequality includes them. To write the general solution, add 2πn to both endpoints, where n ∈ ℤ.

## How do you choose the arc on the unit circle?

The sine of an angle is the y-coordinate of its point on the circle, or its vertical coordinate. The cosine is the x-coordinate of the same point, or its horizontal coordinate. For sine, draw a horizontal line at height a. For cosine, draw a vertical line through a on the horizontal axis.

The points where the line crosses the circle give you the angles where equality holds. Review how to find those angles in the guide to [trigonometric equations](https://www.tezzy.kz/blog/trigonometricheskie-uravneniya). Then check a point on the arc. For sine, “greater than” means above the line. For cosine, it means to the right of the line. For “less than,” choose the part below or to the left, respectively.

## How do you solve a sine inequality?

The formula for a strict inequality applies when −1 < a < 1 and n ∈ ℤ.

**sin x > a ⇔ arcsin a + 2πn < x < π − arcsin a + 2πn**

Points with the same sine are symmetric across the vertical axis. If arcsin a is the angle at one end of the arc, π − arcsin a is the angle at the other. To review which angle each inverse function returns, see the guide to [arcsine and arccosine](https://www.tezzy.kz/blog/arksinus-arkkosinus-arktangens).

> **Example.**
>
> Solve sin x > 1/2. Draw a horizontal line at height 1/2. The angle at the first intersection is arcsin(1/2) = π/6, and at the second it is π − π/6 = 5π/6. **Mark the upper arc from π/6 to 5π/6 through π/2.**
>
> Check your choice. On the marked arc, sin(π/2) = 1, and on the other arc, sin 0 = 0. Sine equals 1/2 at both endpoints, so the strict inequality excludes them from the solution.
>
> **Answer.** x ∈ (π/6 + 2πn; 5π/6 + 2πn), n ∈ ℤ.

![Open arc above the line y = 1/2.](https://www.tezzy.kz/blog/figures/trigonometricheskie-neravenstva/sine-arc.svg)

## How do you solve a cosine inequality on a closed interval?

The formula gives the arc on the right when −1 < a < 1 and n ∈ ℤ.

**cos x > a ⇔ −arccos a + 2πn < x < arccos a + 2πn**

The arc to the right of the vertical line passes through angle 0. It's convenient to write its endpoints on opposite sides of zero. With ≥, the points where equality holds also satisfy the inequality.

> **Example.**
>
> Find the solutions to cos x ≥ 1/2 on [0; 2π]. Draw a vertical line through 1/2 on the horizontal axis. It crosses the circle at angles −π/3 and π/3. **Mark the arc on the right from −π/3 to π/3 through 0.** Here cos 0 = 1, and on the opposite side cos π = −1. Cosine equals 1/2 at both ends of the selected arc, so include both endpoints.
>
> The general solution has the form [−π/3 + 2πn; π/3 + 2πn], n ∈ ℤ. When n = 0, the portion [0; π/3] lies within the given interval. When n = 1, the portion [5π/3; 2π] lies within it. For all other values of n, the corresponding intervals do not overlap the given interval.
>
> **Answer.** x ∈ [0; π/3] ∪ [5π/3; 2π].

> **Test trap.**
>
> The angles 0 and 2π correspond to the same point on the circle, but they are different values of x on the number line. If you're given the interval [0; 2π], substitute both endpoints to check them.

In the [interval method](https://www.tezzy.kz/blog/metod-intervalov), you also test the sign at a point between the endpoints. On the circle, you still need to account for the period after that check.

![Two consecutive solution intervals for sin x > 1/2 on the number line.](https://www.tezzy.kz/blog/figures/trigonometricheskie-neravenstva/sine-period.svg)

## Short quiz

### Check your understanding

**1. Which of the angles π/6 and 5π/6 satisfy sin x ≥ 1/2?**

- A) Only π/6
- B) Only 5π/6
- C) Both angles, π/6 and 5π/6
- D) Neither angle

<details><summary>Answer</summary>

**C) Both angles, π/6 and 5π/6** — Sine equals 1/2 at both angles, and ≥ allows equality.

</details>

**2. How do you account for every repeat of the arc in the solution to sin x > 1/2?**

- A) Add 2πn to the left endpoint only
- B) Add the same 2πn to both endpoints
- C) Add 2πn to the left endpoint and subtract it from the right endpoint
- D) Keep only the arc from the first turn

<details><summary>Answer</summary>

**B) Add the same 2πn to both endpoints** — A full turn leaves the value of sine the same and shifts both endpoints by the same amount.

</details>

**3. Where does cos x > 1/2 hold on [0; 2π]?**

- A) [0; π/3] ∪ [5π/3; 2π]
- B) (π/3; 5π/3)
- C) (0; π/3) ∪ (5π/3; 2π)
- D) [0; π/3) ∪ (5π/3; 2π]

<details><summary>Answer</summary>

**D) [0; π/3) ∪ (5π/3; 2π]** — The angles π/3 and 5π/3 give equality and are excluded. At 0 and 2π, cosine equals 1, so both angles satisfy the inequality.

</details>

## How to study this topic in Tezzy

1. Open [Study Guides in Tezzy](https://www.tezzy.org/app/conspects), select math, and choose “Linear, Quadratic, and Rational Inequalities.” In the trigonometry chapter, work through how an arc translates into an interval on the number line. Then look at “Key Points” and the reference sheet.
2. Watch the video explanation of the formulas and try drawing the arc before you see the answer. While you're on the go, you can listen to the audio at up to 2× speed. Tezzy highlights the current paragraph during playback.
3. Check your understanding with the questions at the end of the topic. There are about 30. If you mix up the formulas, open the [formula practice tool](https://www.tezzy.org/app/drill) with its true-or-false cards. Before answering, try naming both endpoints of the arc in your head.

**What else the study guide covers.** Linear, quadratic, and rational inequalities, along with basic radical, exponential, and logarithmic inequalities.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with content aligned to the UNT (ENT) specification, audio, and a quiz right after the reading.

## Frequently asked questions

**How do you decide which arc to mark on the circle?**

Solve the equation to find the endpoints of the arcs. For sine, compare the point's y-coordinate with the given number. For cosine, compare its x-coordinate. Checking one interior point on each arc is enough.

**Which brackets do you use at the endpoints of the solution?**

If equality holds at an endpoint, use a square bracket for ≥ or ≤ and a parenthesis for > or <. You can check the endpoints of the given interval by direct substitution.

**Why do you write 2πn in the answer?**

A full turn brings the point back to the same position. Add the same 2πn to both endpoints, where n is any integer.

**What if you need the solution on a closed interval?**

Write the general solution using the period. Keep only the portions of its intervals that lie within the given interval, and check both endpoints of the given interval.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/trigonometricheskie-neravenstva-na-okruzhnosti). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
