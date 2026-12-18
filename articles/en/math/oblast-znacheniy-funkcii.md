---
id: "oblast-znacheniy-funkcii"
title: "How to find the range of a function from its graph: projection onto the y-axis"
description: "Find the range of a function from its graph by projecting points onto the y-axis. Use two examples to see when an endpoint belongs in the answer."
language: "en"
category: "math"
published: "2026-12-05"
source_url: "https://www.tezzy.kz/blog/kak-nayti-mnozhestvo-znacheniy-funkcii"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to find the set of values of a function", "how to find the range of a function", "how to find the range of a function from its graph", "how to find the range of a quadratic function", "projecting a graph onto the y-axis", "open circle on a function graph"]
---

# How to find the range of a function from its graph: projection onto the y-axis

Look at two graphs projected onto the y-axis. Work out which type of bracket to use at an endpoint and when an open endpoint changes the answer.

To find the range of a function from its graph, project all its points onto the vertical y-axis. For each point, imagine drawing a horizontal line to the axis and mark the height. All the marked y-values make up the range of the function, denoted E(f).

Imagine the graph casting a shadow on a wall beside it. When two points are at the same height, they leave a single mark on the axis. This is useful when one point is open and another point at the same height belongs to the graph.

## How do you find the range of a function from its graph?

First, find the y-axis in the diagram. Then check which heights the entire graph covers. If the graph has several parts, check each one and combine their projections. A height belongs in the answer if a horizontal line at that level meets at least one point on the graph.

### First graph — a line segment with filled endpoints

Take the part of the line y = x + 1 where 0 ≤ x ≤ 3. In the diagram, ● marks a point included in the graph, and the double vertical line shows the interior of the projection. The dotted line helps you project the upper endpoint onto the y-axis.

```
 y ↑
 4 ●···········●
   ║         ╱
 3 ║       ╱
   ║     ╱
 2 ║   ╱
   ║ ╱
 1 ●
   │
 0 └───┬───┬───┬──→ x
   0   1   2   3
```

1. The lower endpoint is at (0; 1). It is already on the y-axis and gives the lower bound of 1.
2. Project the upper endpoint (3; 4) horizontally to the mark at 4. Between the endpoints, the segment passes through every height from 1 to 4.
3. Both endpoints are filled, so both bounds are included. **Answer — E(f) = [1; 4].**

![Line segments with filled endpoints and their projections onto the y-axis.](https://www.tezzy.kz/blog/figures/oblast-znacheniy-funkcii/segment.svg)

> **Test trap.**
>
> The numbers 0 and 3 also appear in the diagram. They bound the allowed x-values, so [0; 3] is the domain. If the question asks for the function’s range, read the answer from the y-axis. To check, refer to the [guide to finding the domain](https://www.tezzy.kz/blog/kak-nayti-oblast-opredeleniya-funkcii).

## How do you handle an open endpoint on a graph?

A hollow circle ○ marks an open endpoint. Draw a horizontal line through the circle and see whether any other points on the graph lie on that line. A single other point on the graph at that height is enough to keep the height in the answer.

### Second graph — part of a parabola with an open endpoint

Take the part of the parabola y = (x − 2)² − 1 where **1 ≤ x < 4**. In the diagram, ● marks a point on the graph, and ○ marks the open endpoint or its projection. The x-values beneath the endpoints and the vertex show where these points lie along the parabola.

```
 y ↑
 3 ○·······················○
   ║                      ╱
 2 ║                     ╱
   ║                    ╱
 1 ║                   ╱
   ║                 ╱
 0 ╫─────●───────────●─────┬──→ x
   ║      ╲         ╱
−1 ●···········●
   0     1     2     3     4
```

First, look at the vertex (2; −1). Its horizontal projection gives −1, and the point belongs to the graph, so use a square bracket on the left. To the right of the vertex, the branch passes through every intermediate height up to 3. There are no included points at height 3, so use a parenthesis on the right. **Answer — E(f) = [−1; 3).**

![Projections of parts of parabolas with open endpoints onto the y-axis.](https://www.tezzy.kz/blog/figures/oblast-znacheniy-funkcii/parabola.svg)

Now imagine that the same graph starts at x = 0 and that endpoint is filled. The point (0; 3) is then at the same height as the open endpoint (4; 3), so the answer changes to [−1; 3]. To see how the shape of the branches relates to the vertex, learn [how to graph a parabola](https://www.tezzy.kz/blog/kak-postroit-parabolu).

## How can you remember which type of bracket to use?

Draw a small y-axis next to your answer and project the two extreme heights onto it. Ask yourself one question for each height. Can you point to a point on the graph at this level? If you can, use a square bracket. If the graph only approaches that height and no point reaches it, use a parenthesis.

## Where else can you use this method?

You can check heights in the same way when looking for the maximum or minimum value from a graph. The second graph has a minimum value of −1. It has no maximum value, although you can see the height that the right branch approaches. For problems that compare values at interior points and endpoints of an interval, see the article on [extrema of a function](https://www.tezzy.kz/blog/ekstremumy-funkcii).

## Check yourself

### Check yourself

**1. What is the range of the line y = x + 1 in the first diagram if you keep only 0 < x ≤ 3?**

- A) [1; 4]
- B) (1; 4]
- C) [0; 3]

<details><summary>Answer</summary>

**B) (1; 4]** — The height 1 disappears along with the point (0; 1). The graph still reaches height 4.

</details>

**2. What is the range of the parabola in the second diagram if you take 1 ≤ x ≤ 4?**

- A) [−1; 3]
- B) [−1; 3)
- C) [1; 4]

<details><summary>Answer</summary>

**A) [−1; 3]** — The lowest y-value is still −1. The graph now reaches the upper bound of 3 at the point (4; 3).

</details>

**3. A graph goes no higher than y = 3. Its right endpoint is open, but another point on the graph has a y-value of 3. How do you write the upper bound?**

- A) Put a parenthesis after 3.
- B) Put a square bracket after 3.
- C) There is not enough information to determine the upper bound.

<details><summary>Answer</summary>

**B) Put a square bracket after 3.** — One included point is enough for the number to belong to the range.

</details>

## How to study this topic in Tezzy

1. Open [Study Guides](https://www.tezzy.org/app/conspects), choose Mathematics, and find “Introduction to Calculus.” Start with the chapter “Properties and Graphs of Functions.” For a quick overview of the whole topic, look at “Key Points,” then use the recap to check the notation you need.
2. Watch the video explaining the formulas for graph transformations. Then draw one of the graphs in your notebook and mark its extreme heights. When you’re on the go, play the chapter audio with the current paragraph highlighted and choose a speed of up to 2×.
3. Answer the self-check questions after the topic. There are about 30. If you choose the wrong type of bracket, go back to the diagram and mark the point that shows the bound is included, or check that there are no points at that height.

**What else the study guide covers.** Limits, continuity, asymptotes, derivatives and tangents, antiderivatives and integrals, and mathematical modeling.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage aligned with the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**How does the domain of a function differ from its range?**

The domain is the set of allowed inputs x. The range is the set of outputs f(x) you get from those inputs.

**How do you find the range of a quadratic function from its graph?**

If the entire parabola is shown, use the y-coordinate of the vertex as an included bound. From there, the range extends to positive infinity if the parabola opens upward and to negative infinity if it opens downward.

**Can there be a gap in the range?**

Yes. For the hyperbola y = k/x with k ≠ 0, neither branch crosses the horizontal line y = 0, so zero is outside the range.

**When do you put a parenthesis at a bound of the range?**

Use one when the function approaches that bound but never takes that value. Use parentheses at +∞ and −∞ as well.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-nayti-mnozhestvo-znacheniy-funkcii). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
