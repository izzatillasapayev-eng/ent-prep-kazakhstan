---
id: "vpisannaya-i-opisannaya-okruzhnost"
title: "Incircle and circumcircle radii, inscribed angles, and practice problems"
description: "Learn the difference between an incircle and a circumcircle, how to find both radii of a triangle, and how to find an inscribed angle from its arc. Includes formulas, three problems, and a short quiz."
language: "en"
category: "math"
published: "2026-12-03"
source_url: "https://www.tezzy.kz/blog/vpisannaya-okruzhnost-v-treugolnike"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["incircle", "circumcircle", "inscribed angle", "triangle incircle formulas", "incircle of a right triangle", "circumradius formula for a triangle"]
---

# Incircle and circumcircle radii, inscribed angles, and practice problems

How to find the two circle radii from the sides of a triangle and choose the right arc for an inscribed angle. Three problems with answers.

An incircle touches all three sides of a triangle, while a circumcircle passes through all three vertices. The radius of the first is denoted by r and the radius of the second by R. An inscribed angle is half the degree measure of the arc it intercepts.

Imagine placing a coin inside a triangular frame so that it touches each side. The edge of the coin shows what an incircle looks like. For the circumcircle, draw a circle first, mark three points on it, and join them. You can show both circles in a diagram with just one triangle.

## How do you find the inradius and circumradius of a triangle?

Let a, b, and c be the sides of the triangle, S its area, and p its semiperimeter. Write these symbols next to the diagram. You can use the same area to calculate both radii.

- The semiperimeter is p = (a + b + c)/2.
- The inradius is r = S/p.
- The circumradius is R = abc/(4S).

To see why you need the area to find r, join the center of the incircle to the vertices. This gives three small triangles with bases a, b, and c. They all have the same height because the radius to the point of tangency meets the side at a right angle. When you add the three areas, half the sum of the bases gives p, and the common height gives r.

![The radii of the two circles and the incircle’s points of tangency.](https://www.tezzy.kz/blog/figures/vpisannaya-i-opisannaya-okruzhnost/radii.svg)

In the formula for R, the area is in the denominator. Express the area using two sides and the sine of the angle between them. The [law of sines](https://www.tezzy.kz/blog/teorema-sinusov-i-kosinusov) relates this sine to R. When you substitute, the sine cancels and all three sides appear in the numerator.

When you know only the sides, first find S using [Heron’s formula](https://www.tezzy.kz/blog/ploshchad-treugolnika-formuly). The formula is S = √(p(p − a)(p − b)(p − c)).

> **Example.**
>
> **Problem 1.** The sides of a triangle are 5, 5, and 6 cm. Find both radii.
>
> 1. The semiperimeter is p = (5 + 5 + 6)/2 = 8 cm.
> 2. The area is S = √(8 · 3 · 3 · 2) = √144 = 12 cm².
> 3. Substitute the values into the formulas. r = 12/8 = 1.5 cm, R = (5 · 5 · 6)/(4 · 12) = 25/8 cm.
>
> **Answer.** r = 1.5 cm, R = 25/8 cm.

### The incircle of a right triangle

If a and b are the legs and c is the hypotenuse, you can use the shorter formulas r = (a + b − c)/2 and R = c/2. For r, substituting the area and semiperimeter of a right triangle and simplifying gives half the difference. In the diagram, the hypotenuse is the diameter of the circle, and the radius is half of it.

> **Example.**
>
> **Problem 2.** The legs are 9 and 12 cm, and the hypotenuse is 15 cm. Find the radii.
>
> Add the legs and subtract the hypotenuse to get 9 + 12 − 15 = 6 cm. Divide by two to get r = 3 cm. For the circumcircle, divide the hypotenuse by two. This gives R = 15/2 = 7.5 cm.
>
> **Answer.** r = 3 cm, R = 7.5 cm.

## How do you find an inscribed angle from its arc?

Mark A, B, and C on the circle. The vertex of angle ACB is C, and its sides pass through A and B. It intercepts the arc AB that excludes C.

![Inscribed and central angles intercepting the same arc.](https://www.tezzy.kz/blog/figures/vpisannaya-i-opisannaya-okruzhnost/angle.svg)

The degree measure of an arc equals the measure of the corresponding central angle. To see where the factor of one half comes from, draw the case where AC is a diameter and O is the center. In triangle BOC, two sides are radii, so the angles at B and C are equal. The central angle AOB is the sum of these two equal angles, and the inscribed angle ACB is one of them.

If the diameter joins A and B, the inscribed angle intercepts half the circle. The arc measures 180°, so the angle is a right angle.

> **Example.**
>
> **Problem 3.** Points A, B, and C lie on a circle. The arc AB that excludes C measures 232°. Find ∠ACB.
>
> The problem already tells you which arc to use. Divide 232° by two to get 116°.
>
> **Answer.** 116°.

## How can you remember the formulas and avoid mistakes?

Draw two triangles. On the first, mark the three points of tangency on the sides and label r. On the second, highlight the three vertices on the circle and label R. For an angle problem, use a colored pencil to trace the correct arc between the points where the sides of the angle meet the circle.

> **Common test mistake.**
>
> In the formula r = S/p, check that p is half the perimeter. Check the arc you chose before calculating the angle. Half of the other arc in problem 3 would give 64°. The angle you need is 116°.

## Where else are these formulas useful?

A problem may start with a base and height and end by asking for a radius. Write the intermediate goal S in the margin so you can see why you are calculating the area. Also pay attention to units when working with [circumference and arc length](https://www.tezzy.kz/blog/ploshchad-kruga-formula). To calculate an inscribed angle, you need the degree measure of the arc.

## Short quiz

### Check your understanding

**1. The area of a triangle is 30 cm² and its semiperimeter is 15 cm. What is r?**

- A) 1 cm
- B) 2 cm
- C) 4 cm
- D) 15 cm

<details><summary>Answer</summary>

**B) 2 cm** — Divide the area by the semiperimeter to get 30/15 = 2 cm.

</details>

**2. The legs of a right triangle are 7 and 24 cm, and the hypotenuse is 25 cm. What is r?**

- A) 3 cm
- B) 6 cm
- C) 12.5 cm
- D) 15.5 cm

<details><summary>Answer</summary>

**A) 3 cm** — Add the two legs, subtract the hypotenuse, and halve the result to get (7 + 24 − 25)/2 = 3 cm.

</details>

**3. An inscribed angle intercepts an arc of 156°. What is the angle?**

- A) 24°
- B) 102°
- C) 78°
- D) 156°

<details><summary>Answer</summary>

**C) 78°** — Half the arc measure is 156°/2 = 78°.

</details>

## How to study this topic in Tezzy

1. Open [“Study Guides”](https://www.tezzy.org/app/conspects), select math, and find “Metric Relationships.” Look at “Key Points,” then check your notation against the reference sheet after solving the problem.
2. On the go, turn on audio narration with the current paragraph highlighted. You can increase the speed up to 2×. When you can look at the diagram, open the video explanation for the formula and repeat the calculations on paper.
3. In the [“Inscribed Angle”](https://www.tezzy.kz/interaktivy) interactive activity, see how the angle relates to the arc, then take the self-check quiz.
4. After studying the topic, answer the self-check questions. There are about 30. For a quick review, use the [formula trainer](https://www.tezzy.org/app/drill) with true-or-false cards and review your mistakes at the end of the round.

**What else does the study guide cover?** Projections of the legs onto the hypotenuse, tangents and secants, vectors in the plane, and dilations.

> **Study guide for this topic** — [Tezzy](https://www.tezzy.kz/konspekty/math) covers the topic according to the UNT (ENT) specification, with audio and a quiz right after the reading.

## Frequently asked questions

**What is the circumcircle of a triangle?**

It is the circle that passes through all three vertices of the triangle. In a diagram, look for the points at the vertices for the circumcircle and the points of tangency on the sides for the incircle.

**How do you find the inradius if you know only the sides?**

Use the three sides to calculate the semiperimeter p and find the area S with Heron’s formula. The quotient S/p gives the radius.

**What is the circumradius of a right triangle?**

It is half the hypotenuse, since the hypotenuse is the diameter of the circle.

**Does an inscribed angle always intercept the smaller arc?**

Choose the arc between the points where the sides of the angle meet the circle that excludes the vertex. If that arc measures more than 180°, the angle is obtuse.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/vpisannaya-okruzhnost-v-treugolnike). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
