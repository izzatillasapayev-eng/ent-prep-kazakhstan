---
id: "srednyaya-liniya-treugolnika"
title: "How to prove the properties of a triangle midsegment using similarity"
description: "How do you prove the properties of a triangle midsegment? Use similarity to show that it is parallel to the third side and to find the perimeter from the midsegments."
language: "en"
category: "math"
published: "2026-12-10"
source_url: "https://www.tezzy.kz/blog/kak-dokazat-srednyuyu-liniyu-treugolnika"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to prove the triangle midsegment theorem", "triangle midsegment proof", "how to prove triangle midsegment properties", "triangle midsegment theorem proof", "triangle midsegment proof using similarity", "how to find a triangle's perimeter from its midsegments"]
---

# How to prove the properties of a triangle midsegment using similarity

Connect the midpoints of two sides and prove that the triangles are similar. Derive the properties of the midsegment and use all three midsegments to find the perimeter.

To prove the properties of a triangle midsegment, connect the midpoints of two sides. This creates a smaller triangle that shares a vertex with the original triangle. Prove that the triangles are similar using two pairs of proportional sides and the angle between them. Equal corresponding angles establish that the lines are parallel, and the ratio of corresponding sides shows why the midsegment is half the length of the third side.

In a diagram, it is easy to mistake a segment for a midsegment if it passes roughly through the middle. To start the proof, mark exactly which sides it bisects. Use those marks to find the ratio of the side lengths.

## How do you prove the properties of a triangle midsegment using similarity?

Take triangle ABC. Let M be the midpoint of AB and N the midpoint of AC. Connect M and N. By definition, this is a **triangle midsegment**, a segment connecting the midpoints of two sides. It remains to prove that MN ∥ BC and MN = BC/2.

1. **Compare the sides at the shared vertex.** By the given conditions, AM = MB and AN = NC. So AM/AB = AN/AC = 1/2. Triangles AMN and ABC share the angle at A. Rays AM and AB coincide, as do rays AN and AC, so ∠MAN = ∠BAC.
2. **Apply the similarity criterion.** Two sides of one triangle are proportional to two sides of the other, and the angles between those sides are equal. Therefore, △AMN ∼ △ABC. The order of the letters shows that M corresponds to B and N corresponds to C.
3. **Show that the lines are parallel and find the length.** By similarity, ∠AMN = ∠ABC. These are corresponding angles formed by lines MN and BC and transversal AB, so MN ∥ BC. Sides MN and BC correspond, so MN/BC = AM/AB = 1/2. It follows that MN = BC/2.

![Side midpoints, a shared angle, and corresponding angles in two similar triangles.](https://www.tezzy.kz/blog/figures/srednyaya-liniya-treugolnika/podobie.svg)

> **Test trap.**
>
> Check why the angles are equal. If your first line says ∠AMN = ∠ABC because MN and BC are parallel, you have already assumed what you need to prove. Start with the angle at A, which both triangles share.

## How do you find the perimeter of a triangle from its midsegments?

Now mark K, the midpoint of BC. Segments MN, NK, and KM form an inner triangle. Each of its sides has a corresponding side in the outer triangle. MN corresponds to BC, NK to AB, and KM to AC. Each of the three midsegments is half as long as its corresponding side, so the sum of their lengths is half the original perimeter.

![The three midsegments and their corresponding sides in the triangle.](https://www.tezzy.kz/blog/figures/srednyaya-liniya-treugolnika/perimetr.svg)

> **Example.**
>
> The midsegments are 4, 5, and 6 cm long. Find the perimeter of the original triangle.
>
> First, add the lengths inside the figure. You get 4 + 5 + 6 = 15 cm. Multiply this sum by 2. The original perimeter is **30 cm**. To check, find the sides individually. They are 8, 10, and 12 cm long, and their sum is again 30 cm.

If the problem already gives the sum of the lengths of all three midsegments, simply double it. If it gives only one midsegment, doubling yields the length of one side. To find the perimeter, you need more information about the other sides. For more problems with diagrams and guidance on choosing formulas, see the [plane geometry guide](https://www.tezzy.kz/blog/formuly-ploshchadey-figur).

## How can you remember which side is parallel to the midsegment?

Trace the two sides on which the midsegment's endpoints lie and find their shared vertex. Then look at the unmarked side. It is opposite the shared vertex, and it is the side to compare with the midsegment. Try this again on the same diagram with a different pair of midpoints.

Want to reconstruct the proof without a hint? Write three lines from memory. On the first, write the two ratios for the sides at the shared vertex. On the second, write the shared angle and the similarity statement. On the third, write the pair of equal angles and the ratio of lengths. If you mix up the letters, check the order of the vertices in the similarity statement.

## Where is this method useful?

In [triangle area](https://www.tezzy.kz/blog/ploshchad-treugolnika-formuly) problems, first identify which figure the known length belongs to. If a midsegment is given, use it to find the parallel side and use that side as the base. To keep the sides straight, mark the [corresponding vertices of the similar triangles](https://www.tezzy.kz/blog/kak-dokazat-podobie-treugolnikov) on the diagram.

## Check your understanding

### Check your understanding

**1. M and N are the midpoints of AB and AC. What lets you use the similarity criterion based on two sides and the angle between them?**

- A) AM and AN have the same length
- B) The triangles have equal perimeters
- C) The ratios AM/AB = AN/AC = 1/2 and the shared angle at A
- D) Only the fact that the triangles share vertex A

<details><summary>Answer</summary>

**C) The ratios AM/AB = AN/AC = 1/2 and the shared angle at A** — The ratios of corresponding sides are equal. In both triangles, these sides form the same angle at A.

</details>

**2. Why does ∠AMN = ∠ABC imply that MN ∥ BC?**

- A) They are equal corresponding angles formed by transversal AB
- B) They are vertically opposite angles
- C) They form a linear pair
- D) They are same-side interior angles

<details><summary>Answer</summary>

**A) They are equal corresponding angles formed by transversal AB** — Rays MA and BA point towards A along the same transversal. The angles are in the same relative position where transversal AB crosses lines MN and BC.

</details>

**3. The perimeter of the triangle formed by the three midsegments is 12 cm. What is the perimeter of the original triangle?**

- A) 6 cm
- B) 12 cm
- C) 24 cm
- D) 18 cm

<details><summary>Answer</summary>

**C) 24 cm** — Each midsegment corresponds to a side twice as long. So the sum of all three lengths also doubles.

</details>

## How to study this topic in Tezzy

1. In [“Study Guides”](https://www.tezzy.org/app/conspects), choose mathematics and open “Introduction to Geometric Figures.” Start with the chapter on line segments in triangles. After reading it, look at “Key Points” and the reference sheet to reconstruct the steps of the proof using your own diagram.
2. If you prefer listening, turn on the narration while you are on the go. The current paragraph is highlighted, and playback can be sped up to 2×. When you return to the diagram, watch the video explanations for formulas in the mathematics study guides and try labelling two pairs of corresponding sides yourself.
3. After studying the topic, answer the questions to check your understanding. There are about 30. To review the formulas, open the [formula practice tool](https://www.tezzy.org/app/drill) with true-or-false cards. When reviewing a mistake, draw the figure and label the segment you are using in the formula.

### What else the study guide covers

Medians, angle bisectors, special points of a triangle, inscribed angles, and the relative positions of circles.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage aligned to the UNT (ENT) specification, audio, and a quiz right after the reading.

## Frequently asked questions

**How do you prove that a segment is a triangle midsegment?**

Show that its endpoints lie on two different sides and that each endpoint divides its side into two equal segments.

**Why is a triangle midsegment half the length of the third side?**

The sides of the smaller triangle at the shared vertex are half the length of the corresponding sides of the larger triangle. Once you prove similarity, you can apply the same scale factor of 1/2 to the third pair of sides.

**Why is the midsegment parallel to the third side?**

The similarity of the triangles gives equal corresponding angles at a transversal that passes through one midpoint and the shared vertex. Equal corresponding angles show that the lines are parallel.

**How do you find the perimeter of a triangle from its three midsegments?**

Add the lengths of the three segments and multiply the sum by two. Each midsegment has a corresponding parallel side that is twice as long.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-dokazat-srednyuyu-liniyu-treugolnika). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
