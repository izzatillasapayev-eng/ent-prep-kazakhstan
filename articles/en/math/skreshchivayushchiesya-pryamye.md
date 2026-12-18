---
id: "skreshchivayushchiesya-pryamye"
title: "Skew lines: how to identify them and find the distance between them"
description: "Learn to identify skew lines in a diagram of a cube and find the distance between them using a parallel plane. Follow the construction and take a mini quiz."
language: "en"
category: "math"
published: "2026-12-04"
source_url: "https://www.tezzy.kz/blog/kak-opredelit-skreshchivayushchiesya-pryamye"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to identify skew lines", "distance between skew lines practice problems", "test for skew lines", "common perpendicular of skew lines", "skew lines in a diagram"]
---

# Skew lines: how to identify them and find the distance between them

Find a pair of skew lines in a diagram and use a familiar right triangle to calculate the distance between them.

Skew lines do not lie in the same plane. To identify them in a diagram, find a plane containing the first line and check that the second line intersects the plane at exactly one point off the first line. The distance between the lines is the length of their common perpendicular. You can calculate it using a plane that contains one line and is parallel to the other.

Imagine two tubes fixed at different heights. From above, they might look like a cross, even though one passes over the other. The same thing can happen with the edges of a box in a diagram. To tell how the edges are positioned, look at where the labeled vertices are in space.

## How do you identify skew lines in a diagram?

**Test for skew lines.** If a ⊂ α, b ∩ α = {M}, and M ∉ a, then the lines are skew. Picture plane α as a sheet of paper. The first line lies on the sheet, and the second pierces it at a point off the first. This point is enough to verify that the lines are skew if it is the only point where the second line meets the sheet.

![Line b intersects plane α at point M off line a.](https://www.tezzy.kz/blog/figures/skreshchivayushchiesya-pryamye/intersection.svg)

> **Example: Example 1. Choose a pair from the cube diagram.**
>
> Which of the lines BC, DC, and CC₁ is skew to AB in cube ABCDA₁B₁C₁D₁?
>
> ```text
>       D₁────────C₁
>      ╱│        ╱│
>    A₁────────B₁ │
>    │  │      │  │
>    │  D┄┄┄┄┄┄│┄┄C
>    │ ╱       │ ╱
>    A─────────B
> ```
>
> AB and BC share point B. Lines AB and DC both lie in the plane of the bottom face ABCD and are parallel. Line CC₁ intersects the plane of that face at exactly one point, C, which lies off AB. This satisfies the test for skew lines.
>
> **Answer.** AB and CC₁.

## How do you find the distance between skew lines?

The common perpendicular joins the two lines and is perpendicular to both. Its length is the distance between the lines. If the endpoints of this segment are hard to spot, it's easier to draw a perpendicular from a point to a plane.

1. Through a point on line b, draw a line parallel to a. This auxiliary line intersects b, and together they define plane α.
2. Check two conditions. Plane α contains b, and a is parallel to α and lies outside it. If a also lay in α, the skew lines would have a plane in common. If you use an existing face, find a line in the plane of that face that is parallel to a and check that a lies outside the plane.
3. Choose a convenient point A on a and draw AH perpendicular to α. The length of AH is the distance you are looking for.

Why can you choose any point on a? Imagine projecting the entire line onto the plane along perpendiculars of equal length. The projection keeps the direction of a, so it intersects line b, which is not parallel to it. At the intersection, one of these perpendiculars joins the original lines and is perpendicular to both. So the AH you chose gives you the right length even if H lies off b.

![The perpendicular AH to the plane and the common perpendicular PQ.](https://www.tezzy.kz/blog/figures/skreshchivayushchiesya-pryamye/distance.svg)

If you know the length l of the slanted segment and the length p of its projection, you can find the distance d using the [Pythagorean theorem](https://www.tezzy.kz/blog/teorema-pifagora-formula). These segments form a right triangle. The slanted segment is the hypotenuse, and the projection and the perpendicular are the legs. So **l² = d² + p²**.

> **Example: Example 2. Find the distance between AB and CC₁.**
>
> Let the edge length of the same cube be a. Choose plane α through the back face DCC₁D₁. The diagram shows the bottom face of the cube.
>
> ```text
> D───────────C   α = (DCC₁)
> │ ╲         │
> │    ╲      │
> │       ╲   │
> A───────────B
> ```
>
> CC₁ and CD lie in α. Line AB is parallel to CD and lies outside α, so AB ∥ α. Draw the perpendicular BC from B to α. This edge of the bottom face is perpendicular to both CD and CC₁, which intersect in plane α.
>
> Segment BC already gives you the answer. You can check its length using diagonal BD. In triangle BCD, the slanted segment BD has length a√2, and its projection CD has length a. So BC² = (a√2)² − a² = a².
>
> **Answer — a.**

## How can you remember the construction, and where can you use it?

Write three words on your scratch paper **“contains → parallel → perpendicular”**. First mark the line contained in the plane, then find the direction of the second line within that plane. Only then mark the right angle at the foot of the perpendicular.

Start with the edges of a familiar box, then try choosing an auxiliary plane for a face diagonal. The articles on [solid geometry](https://www.tezzy.kz/blog/stereometriya-formuly) and [polyhedra](https://www.tezzy.kz/blog/mnogogranniki-i-tela-vrashcheniya) can help you practice reading these diagrams.

> **Common test mistake: What can throw you off in a diagram.**
>
> - If lines cross in the drawing, use the vertices and faces to check whether the lines share a point in space.
> - You chose a plane that meets only one condition. If it contains b and intersects a, choose another plane through b that is parallel to a.
> - You used the slanted segment as the distance. BD is longer than BC because BD is the hypotenuse of right triangle BCD.

## Mini quiz

### Check your understanding

**1. Which line is skew to AB in cube ABCDA₁B₁C₁D₁?**

- A) AA₁
- B) DC
- C) CC₁
- D) BC

<details><summary>Answer</summary>

**C) CC₁** — CC₁ intersects plane ABCD at just one point, C, which lies off AB. AA₁ and BC each share a point with AB, and DC is parallel to AB.

</details>

**2. What condition should the plane meet when calculating the distance from a point on a to the skew line b?**

- A) The plane contains both lines
- B) The plane passes through b and is parallel to a
- C) The plane passes through b and intersects a
- D) The plane contains a

<details><summary>Answer</summary>

**B) The plane passes through b and is parallel to a** — Draw a perpendicular from a point on a to the plane that passes through b and is parallel to a.

</details>

**3. In cube ABCDA₁B₁C₁D₁ with edge length a, which segment is the common perpendicular of AB and CC₁?**

- A) BD
- B) CD
- C) BC
- D) AC

<details><summary>Answer</summary>

**C) BC** — The endpoints of BC lie on AB and CC₁. At vertex B, BC is perpendicular to AB, and at vertex C it is perpendicular to CC₁.

</details>

## How to study this topic in Tezzy

1. Open [“Study notes”](https://www.tezzy.org/app/conspects), choose mathematics, and select “Metric Relationships in Space.” Start with “Key Points,” then find the chapter on distances and check the notation against the reference sheet. Try drawing the diagram from the example from memory.
2. When you're on the go, play the audio with the current paragraph highlighted and choose a comfortable speed up to 2×. When you can look at the diagram, open the video explanation of the formulas and mark where the perpendicular runs and which segment is the projection.
3. After the topic, answer the self-check questions. There are about 30. Practice the formulas in the [formula drill](https://www.tezzy.org/app/drill) using the true-or-false cards. Before answering, say when the formula applies.

## What else do the study notes cover?

Angles in space, cross sections of solids, surface areas and volumes, similarity, and combinations of solids.

> **Study notes on this topic** — Available in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage aligned to the UNT (ENT) specification, audio, and a quiz you can take right after reading.

## Frequently asked questions

**Can skew lines cross in a drawing?**

The lines representing them in a flat drawing can cross. Use the labels to check whether the lines themselves have a point in common in space.

**How can you tell skew lines from parallel lines?**

Neither pair shares a point. If one plane can contain both lines, they are parallel. If they have no plane in common, they are skew.

**How do you choose a plane to calculate the distance between the lines?**

Through a point on the first line, draw an auxiliary line parallel to the second. It defines a plane together with the first line. Measure the distance from any point on the second line to that plane.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-opredelit-skreshchivayushchiesya-pryamye). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
