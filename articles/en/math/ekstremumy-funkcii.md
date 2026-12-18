---
id: "ekstremumy-funkcii"
title: "Function extrema and intervals of increase and decrease"
description: "Learn to use the derivative to find a function's extrema and its intervals of increase and decrease, with two worked examples and a check of values on a closed interval."
language: "en"
category: "math"
published: "2026-12-02"
source_url: "https://www.tezzy.kz/blog/ekstremumy-funkcii"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["function extrema", "local maximum and minimum points", "intervals of increase and decrease", "function extrema worked examples", "find extrema from the derivative graph", "absolute maximum and minimum on a closed interval"]
---

# Function extrema and intervals of increase and decrease

What the sign of the derivative tells you, how to tell the location of an extremum from its value, and why you should check the endpoints.

The extrema of a function are its local maxima and minima. To find them, check the sign of the derivative on either side of each critical point where the function is continuous. A change from positive to negative gives a maximum, and a change from negative to positive gives a minimum. The same signs show where the function increases and where it decreases.

Imagine tracing a graph with a pencil from left to right. Your hand moves up at first, changes direction at the peak, then moves down. At a valley, the reverse happens. The sign of the derivative tells you where both turns occur, even without a graph.

## How do you find intervals of increase and decrease?

The derivative gives the slope of the tangent line. If f′ > 0 throughout an interval, the tangent line slopes upward to the right at every point and the function increases. If f′ < 0, the function decreases. The explanation of the [equation of a tangent line](https://www.tezzy.kz/blog/uravnenie-kasatelnoy-k-grafiku-funkcii) helps you visualize the slope.

1. Write down the domain and find the derivative. If you get stuck, review the [differentiation rules](https://www.tezzy.kz/blog/proizvodnaya-funkcii-zadachi).
2. On a number line, mark the zeros of the derivative and the interior points of the domain where the derivative does not exist. These are **critical points**. Domain boundaries and discontinuities also divide the number line into sections.
3. Find the sign of the derivative on each section. If the derivative is factored, use a [sign chart](https://www.tezzy.kz/blog/metod-intervalov). Mark where the function goes up and where it goes down.
4. At each critical point where the function is continuous, compare the signs on both sides. To find the value of the extremum, substitute the x you found into the original function.

### Example 1. Maximum and minimum points of a cubic function

> **Example.**
>
> Analyze y = x³ − 3x. The function is defined on the whole real number line. Its derivative f′(x) = 3x² − 3 = 3(x − 1)(x + 1) is zero at x = −1 and x = 1.
>
> To the left of −1, both factors in parentheses are negative. Between −1 and 1, they have opposite signs. To the right of 1, both are positive. This gives the sign pattern +, −, +. At x = −1, the function goes from increasing to decreasing. At x = 1, it goes from decreasing to increasing.
>
> Substitute the x-coordinates into the original formula. At x = −1, we get −1 + 3 = 2. At x = 1, we get 1 − 3 = −2.
>
> **Answer.** The function increases on (−∞; −1] and [1; +∞) and decreases on [−1; 1]. The maximum occurs at x = −1 and has a value of 2. The minimum occurs at x = 1 and has a value of −2. The finite endpoints are included in these intervals because the function is continuous.

![Signs of the derivative on either side of the maximum and minimum.](https://www.tezzy.kz/blog/figures/ekstremumy-funkcii/sign-changes.svg)

## How do you find the greatest and least values on a closed interval?

For a continuous function on [a; b], compare its values at the interior critical points and at both endpoints. Imagine that you can see only this segment of the graph. The highest or lowest point in view could be right at the edge.

### Example 2. Comparing values on a closed interval

> **Example.**
>
> Find the greatest and least values of f(x) = x³ − 6x² + 9x + 1 on [0; 4]. The derivative f′ = 3(x − 1)(x − 3) is zero at x = 1 and x = 3. Both critical points lie inside the interval. Add x = 0 and x = 4 to the comparison.
>
> - f(0) = 1.
> - f(1) = 1 − 6 + 9 + 1 = 5.
> - f(3) = 27 − 54 + 27 + 1 = 1.
> - f(4) = 64 − 96 + 36 + 1 = 5.
>
> **Answer.** The least value is 1 and occurs at x = 0 and x = 3. The greatest value is 5 and occurs at x = 1 and x = 4. Checking the endpoints gave one additional point for each value.

## How can you remember sign changes and avoid mistakes?

Draw an upward arrow above “+” and a downward arrow above “−.” The pattern ↗ ↘ looks like a peak, and ↘ ↗ looks like a valley. If you are given the graph of the derivative, use the x-axis as your reference. Above it, the sign is positive. Below it, the sign is negative. Check which side of the axis the graph is on as it approaches the zero and which side it is on as it leaves.

> **Common test mistake.**
>
> For y = x³, f′(0) = 0, but the function keeps increasing on both sides of zero. A horizontal tangent alone does not guarantee an extremum. For a problem on a closed interval, write down both endpoints before substituting any values and check whether the question asks for the x-coordinate or the value f(x).

![Graphs of x³ and its derivative, which is positive on both sides of zero.](https://www.tezzy.kz/blog/figures/ekstremumy-funkcii/zero-without-turn.svg)

## Where will you use this topic again?

Derivatives help you choose dimensions. For example, if you make an open box from a square sheet, a deep cut gives you taller sides and a smaller base. To find the box that holds the most, express the volume in terms of the size of the cut and find where the volume stops increasing and starts decreasing.

## Mini-quiz

### Check your understanding

**1. Which number in the first example is the value of the local maximum?**

- A) −1
- B) 1
- C) 2
- D) −2

<details><summary>Answer</summary>

**C) 2** — At x = −1, the derivative changes from positive to negative, and the function value is −1 + 3 = 2.

</details>

**2. Where does f(x) = x³ − 6x² + 9x + 1 reach its least value on [0; 4]?**

- A) Only at x = 3
- B) At x = 0 and x = 3
- C) At x = 1 and x = 4
- D) Only at x = 0

<details><summary>Answer</summary>

**B) At x = 0 and x = 3** — f(0) = 1 and f(3) = 27 − 54 + 27 + 1 = 1. The function value is 5 at both of the other candidates.

</details>

**3. Does y = x³ have an extremum at x = 0?**

- A) Yes, a minimum
- B) Yes, a maximum
- C) There is no extremum

<details><summary>Answer</summary>

**C) There is no extremum** — The derivative 3x² is positive on both sides of zero. The function keeps increasing.

</details>

## How to study this topic in Tezzy

1. Open [“Study Notes”](https://www.tezzy.org/app/conspects), choose mathematics, and select “Introduction to Calculus.” Find the chapter on analyzing functions. After solving a problem, check your steps against “Key Points” and the quick reference guide.
2. Watch the video explaining the formulas. If you're reviewing on the go, play the audio, which highlights the current paragraph. You can increase the speed to 2×.
3. Open the [“Box with the Greatest Volume”](https://www.tezzy.kz/interaktivy) interactive activity and change the size of the cut to find the box with the greatest volume.
4. After studying the topic, answer the roughly 30 questions to check your understanding. For a quick formula review, open the [formula drill](https://www.tezzy.org/app/drill) with “true / false” flashcards.

**What else do the study notes cover?** Limits, continuity and asymptotes, concavity and inflection points, antiderivatives and integrals, graph transformations, and mathematical modeling.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math): material aligned with the UNT (ENT) specifications, audio, and a quiz right after you read.

## Frequently asked questions

**Are the extrema of a function x-values or y-values?**

An extremum is the value y = f(x₀). The location of the extremum is the input x₀. If you are asked for the coordinates of the point on the graph, write (x₀; f(x₀)).

**How do you find the extrema of a function from the graph of its derivative?**

Mark the zeros where the graph of the derivative lies on opposite sides of the x-axis just before and just after the zero. A crossing from above to below gives the location of a maximum. A crossing from below to above gives the location of a minimum.

**Can there be a minimum at a point where the derivative does not exist?**

Yes. For y = |x|, the derivative does not exist at zero, but the function decreases up to zero and increases after it. The minimum value is 0.

**Why check both endpoints of a closed interval?**

A continuous function can reach its greatest or least value at an endpoint even if its derivative there is far from zero. Add the values at both endpoints to the list for comparison.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/ekstremumy-funkcii). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
