---
id: "dvugrannyy-ugol"
title: "Dihedral angles: how to construct and find the linear angle"
description: "What is a dihedral angle, and how do you find it in a pyramid? Construct a linear angle in a prism, calculate the angle at the base of a pyramid, and check your understanding."
language: "en"
category: "math"
published: "2026-12-10"
source_url: "https://www.tezzy.kz/blog/dvugrannyy-ugol-kak-nayti"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["dihedral angle", "how to find the dihedral angle of a pyramid", "linear angle of a dihedral angle", "dihedral angle in a prism", "dihedral angle at the base of a pyramid"]
---

# Dihedral angles: how to construct and find the linear angle

Draw two perpendiculars to the common edge and solve the problem in a plane cross-section. Construct the angle in a prism and calculate the angle at the base of a pyramid.

To find a dihedral angle, choose a point on the common edge of the two faces. Draw one ray from that point into each face, with both rays perpendicular to the edge. The angle between these rays is called the linear angle. Its measure in degrees is the measure of the dihedral angle.

Picture an open book. The fold is the common edge, and the open pages represent the two faces. If you look along the fold, the opening of the book looks like an ordinary angle. In a drawing, a cross-section across the edge gives the same view.

## How do you construct the linear angle in a prism?

A dihedral angle is formed by an edge and two half-planes in different planes that share the edge as their boundary. In a problem about a polyhedron, first mark the two faces you need and highlight their common edge. Then check your construction against three criteria.

1. Both rays share a vertex on the common edge.
2. Each ray points into its own face.
3. Each ray is perpendicular to the common edge.

Choose whichever point is most convenient for the vertex. For example, on a lateral edge of a right prism, it is convenient to choose the lower endpoint and look for both rays in the plane of the base.

![Two lateral faces of a prism and the linear angle in its base.](https://www.tezzy.kz/blog/figures/dvugrannyy-ugol/prism.svg)

> **Example.**
>
> A right triangular prism has base ABC. Two of its lateral faces pass through AB and AC. Construct the linear angle between these faces.
>
> The common edge is AA₁. Choose point A on it. Ray AB lies in the first face, and ray AC lies in the second. Edge AA₁ is perpendicular to the plane of the base, so AB ⟂ AA₁ and AC ⟂ AA₁.
>
> **Answer.** The linear angle is ∠BAC. To calculate it, find this angle in the base triangle.

## How do you find a dihedral angle in a pyramid?

For a regular pyramid, draw a cross-section through the apex, the center of the base, and the midpoint of the chosen side of the base. This section shows the height H, the slant height hₐ, and the radius r₍осн₎ of the circle inscribed in the base. The slant height is the altitude of a lateral face drawn from the apex of the pyramid.

tg φ = H / r₍осн₎

The height and radius are the legs of a right triangle, and the slant height is the hypotenuse. Viewed from the midpoint of the edge, the height is opposite angle φ, and the radius is adjacent to it. These are the sides used in the tangent ratio.

![Cross-section of a pyramid through the apex and the midpoint of a base edge.](https://www.tezzy.kz/blog/figures/dvugrannyy-ugol/pyramid.svg)

> **Example.**
>
> A regular pyramid SABCD has a square base of side length 6 and a height of 3√3. Find the dihedral angle between the base and face SAB.
>
> Take the midpoint M of side AB and label the center of the square O. In the base, OM ⟂ AB because OM is the radius to the point where the inscribed circle touches side AB. In face SAB, SM ⟂ AB as well. Since OM is the projection of the slanted segment SM onto the base, the theorem of three perpendiculars tells us that SM is perpendicular to the same side AB. Rays MO and MS share vertex M, so the angle you need is ∠SMO.
>
> Triangle SOM has a right angle at O. The length of OM is half the side of the square, so 6/2 = 3. The height SO is 3√3, so tg φ = (3√3)/3 = √3. The tangent of an acute angle is √3 when φ = 60°.
>
> **Answer.** 60°.

## How can you remember the construction and avoid mistakes?

Remember the sequence **edge → point → two perpendiculars**. If the drawing is crowded, write the edge label and the two perpendicularity conditions next to it. Then highlight the two rays and redraw the resulting triangle on its own.

> **Common test trap.**
>
> In a pyramid, it is easy to draw a ray from a vertex of the base to the apex and start calculating the angle of inclination of a lateral edge. Check the first line of your solution. For the angle at AB, both rays must start at the same point on AB and be perpendicular to AB. In a regular pyramid, the ray in the lateral face runs along the slant height.

Another trap is automatically choosing the acute angle. The dihedral angle between the specified faces may be obtuse. If the question asks for the angle between two intersecting **planes**, choose the smaller of the dihedral angles they form.

## Where else is this construction useful?

In problems about polyhedra, you may need the same drawing for both the angle and the slant height. Keep the cross-section triangle so you can use the segment you found in problems about lateral surface area. If you know the height and radius, you can find the slant height using the [Pythagorean theorem](https://www.tezzy.kz/blog/teorema-pifagora-formula). Area formulas are covered in the [solid geometry guide](https://www.tezzy.kz/blog/stereometriya-formuly). If you need to find the measure of an acute angle in degrees from its tangent, see the [guide to arctangent](https://www.tezzy.kz/blog/arksinus-arkkosinus-arktangens).

## Check your understanding

### Check your understanding

**1. How do you draw the two rays for the linear angle?**

- A) From different points on the edge, both perpendicular to the edge
- B) From the same point on the edge, one in each face and both perpendicular to the edge
- C) From the same point on the edge, both in the same face
- D) From the same point on the edge, with one ray along the edge itself

<details><summary>Answer</summary>

**B) From the same point on the edge, one in each face and both perpendicular to the edge** — Both rays share a vertex. Each lies in its own face and makes a 90° angle with the edge.

</details>

**2. What length do you divide by the radius of the circle inscribed in the base to get the tangent of the dihedral angle at the base of a regular pyramid?**

- A) The slant height
- B) The length of a lateral edge
- C) The height of the pyramid
- D) The sum of the height and a side of the base

<details><summary>Answer</summary>

**C) The height of the pyramid** — In the cross-section, the height is the leg opposite the angle you are looking for, and the radius is the adjacent leg.

</details>

**3. What is the angle between the planes if the given dihedral angle is obtuse?**

- A) The adjacent acute angle
- B) The same obtuse angle
- C) A straight angle
- D) Always a right angle

<details><summary>Answer</summary>

**A) The adjacent acute angle** — Choose the smaller of the two adjacent dihedral angles. It is acute if the given angle is obtuse.

</details>

## How to study this topic in Tezzy

1. Open [“Study Notes”](https://www.tezzy.org/app/conspects), choose math, and select “Metric Relationships in Space.” Start with the “Key Points” section, then find the chapter on angles and copy the notation from the reference guide into the margin next to your drawing.
2. While you are on the go, turn on the audio narration with paragraph highlighting and choose a comfortable playback speed, up to 2×. When you get back to your notebook, watch the video explanation of the formula and try to reconstruct the cross-section on your own.
3. After studying the topic, answer about 30 self-check questions. If you get stuck on the calculations, open the [formula practice tool](https://www.tezzy.org/app/drill) with “true / false” cards and review your mistakes after the round. Then redo the problem where you mixed up the sides of the triangle.

**What else the study notes cover.** Distances in space, diagonals of parallelepipeds and cubes, solids of revolution, similarity and cross-sections of solids, and combinations of solids.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage based on the UNT (ENT) exam specification, audio, and a test right after you finish reading.

## Frequently asked questions

**Where is the vertex of the linear angle?**

It is on the common edge of the two faces. An endpoint or the midpoint is usually a good choice if it makes both perpendiculars easy to draw.

**How do you find the dihedral angle of a regular pyramid from its height and the side length of its square base?**

Divide the height by half the side length of the square. This gives the tangent of the angle between the base and a lateral face.

**When can a dihedral angle be greater than 90°?**

When the rays drawn into the given faces perpendicular to their common edge form an obtuse angle.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/dvugrannyy-ugol-kak-nayti). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
