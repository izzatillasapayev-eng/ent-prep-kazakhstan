---
id: "dlina-hordy"
title: "How to Find a Chord Length from the Radius, Angle, or Distance"
description: "How do you find a chord length given the radius and central angle or the distance from the center? Two formulas, a diagram, and two worked examples."
language: "en"
category: "math"
published: "2026-12-11"
source_url: "https://www.tezzy.kz/blog/kak-nayti-hordu"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to find chord length", "chord length formula", "chord length from radius and angle", "chord length from distance to center", "how to find chord length from diameter"]
---

# How to Find a Chord Length from the Radius, Angle, or Distance

The diagram shows how a perpendicular from the center cuts the chord in half. Find the chord length using the radius and angle or the distance from the center.

To find a chord's length, you need the radius R and one more quantity: the central angle n° or the distance d from the center to the chord. Using the angle, the chord length is l = 2R sin(n°/2). Using the distance, it is l = 2√(R² − d²).

Mark two points on the circle. The part of the circle between them is an arc, and the line segment that connects the points directly is a chord.

## How Do You Find a Chord Length from the Radius and the Distance from the Center?

Mark the center O and the endpoints of the chord A and B. If AB does not pass through O, draw a perpendicular from O to the chord. Label the point where it meets the chord M. The perpendicular from the center bisects the chord. In the diagram, OA and OB are radii, OM is the distance d, and AM and MB are the two equal halves of the chord. The small square at M marks a right angle, and the matching tick marks on the chord show that the segments are equal.

```
            ╭───────────╮
        ╭───╯           ╰───╮
      ╭─╯                   ╰─╮
     ╱                         ╲
    │             O             │
    │          ╱  │  ╲          │
    │      R╱     │d    ╲R      │
     ╲   ╱       ┌┤        ╲   ╱
      A─────┼─────M─────┼─────B
       ╲ AM = l/2   MB = l/2 ╱
        ╰───╮           ╭───╯
            ╰───────────╯
```

First, identify triangle OMA in the diagram. The distance from the center to the chord is measured along the perpendicular OM. If the problem marks a segment from O to an endpoint of the chord, that segment is a radius. The hypotenuse of triangle OMA is the radius OA, and its legs are the distance OM and half the chord AM. By the [Pythagorean theorem](https://www.tezzy.kz/blog/teorema-pifagora-formula), the square of half the chord equals the square of the radius minus the square of the distance. Take the square root and double the result to get the full chord length.

![The radius, the perpendicular from the center, and the two equal halves of the chord.](https://www.tezzy.kz/blog/figures/dlina-hordy/distance.svg)

**Formula for d < R** — l = 2√(R² − d²). For a chord that passes through the center, d = 0. The formula gives 2R, which is the diameter.

> **Example.**
>
> The radius of the circle is 5 cm, and the distance from the center to the chord is 3 cm. Find the chord length.
>
> Half the chord is √(5² − 3²) = √16 = 4 cm. Double it to get **8 cm**. Check using right triangle OMA: 3² + 4² = 5².

## How Do You Calculate a Chord Length from the Radius and Central Angle?

In the same diagram, angle AOB lies between the radii. The perpendicular OM divides triangle AOB into two congruent right triangles: they share the leg OM, and their hypotenuses OA and OB are equal. So angle AOM is n°/2. The sine of this angle is the ratio of the leg AM to the radius OA. Multiply the sine by the radius and double the result.

![The perpendicular to the chord bisects the central angle.](https://www.tezzy.kz/blog/figures/dlina-hordy/angle.svg)

**Formula using angle n°** — l = 2R sin(n°/2).

> **Example.**
>
> The radius is 4 cm, and the central angle is 120°. Find the chord length.
>
> Half the central angle is 60°, and sin 60° = √3/2. Half the chord is 4 · (√3/2) = 2√3 cm. So the full chord length is **4√3 cm**.

Want to check your answer using the distance formula? In the problem with the 120° angle, the length of OM is 4 · cos 60° = 2 cm. Then 2√(4² − 2²) = 4√3 cm.

If the problem gives the degree measure of an [arc](https://www.tezzy.kz/blog/ploshchad-kruga-formula), use it as the measure of the central angle. In diagrams with [inscribed angles](https://www.tezzy.kz/blog/vpisannaya-okruzhnost-v-treugolnike), first check where the vertex of the given angle is. A central angle has its vertex at the center.

## How Can You Remember the Formulas and Check Your Work?

Recreate the diagram using the three points O, A, and M. Label the hypotenuse R, the vertical leg d, and the horizontal leg l/2. If you're given the radius and the distance, check that you're subtracting the square of the leg from the square of the hypotenuse. If you know the angle, label half of it at O and take the sine.

> **Test trap.**
>
> Keep track of both halves. Take the sine of half the central angle, then double the leg you find. If you're using a calculator and the angle is given in degrees, select degree mode.

## Mini Quiz

### Check Your Understanding

**1. The radius is 13 cm, and the distance from the center to the chord is 12 cm. What is the chord length?**

- A) 5 cm
- B) 10 cm
- C) 13 cm
- D) 12 cm

<details><summary>Answer</summary>

**B) 10 cm** — 13² − 12² = 25. Half the chord is 5 cm, so the full chord is 10 cm.

</details>

**2. The radius is 8 cm, and the central angle is 60°. What is the chord length?**

- A) 8 cm
- B) 4 cm
- C) 8√3 cm
- D) 16 cm

<details><summary>Answer</summary>

**A) 8 cm** — The sine of half the angle is sin 30° = 1/2, so 2 · 8 · (1/2) = 8 cm.

</details>

**3. What angle do you use in the sine function if the chord subtends a 90° arc?**

- A) 30°
- B) 60°
- C) 45°
- D) 90°

<details><summary>Answer</summary>

**C) 45°** — The degree measure of the arc gives a central angle of 90°. For the sine, use 90°/2 = 45°.

</details>

## How to Study This Topic in Tezzy

1. Go to [“Study Notes”](https://www.tezzy.org/app/conspects), choose Mathematics, and open “Metric Relationships.” Review the Pythagorean theorem in “Key Points,” then find the chapter on circles. Use the reference sheet to check what the letters in the formula stand for.
2. If you're on your way home, turn on audio playback. The current paragraph is highlighted, and you can increase the speed to 2×. Return to the video explanations of the formulas when you can look at the diagram and label the segments in your notebook.
3. After the topic, answer the questions to check your understanding. There are about 30. For a quick review, open the [formula practice tool](https://www.tezzy.org/app/drill) with true-or-false cards. As you go over your mistakes, try naming the quantities you need to know before using each formula.

**What else do the notes cover?** Projections of the legs of right triangles, areas of triangles, tangents and secants, vectors in the plane, and homothety.

> **Study notes on this topic** are available in [Tezzy](https://www.tezzy.kz/konspekty/math): a topic aligned with the UNT (ENT) specifications, audio, and a test right after the reading.

## Frequently Asked Questions

**Can you find a chord length if you only know the radius?**

The radius alone is insufficient. Mark two points on a circle and move one along the circle. The length of the segment between the points changes while the radius stays the same.

**How do you calculate a chord length from the diameter?**

Use half the diameter as the radius, along with the known angle or the distance from the center to the chord. If the chord itself passes through the center, its length equals the diameter.

**How do you find a chord length if you know the degree measure of the arc?**

The degree measure of the arc equals the measure of the central angle. Take the sine of half that angle and multiply it by twice the radius.

**Why does the chord length formula use half the central angle?**

If the chord does not pass through the center, the perpendicular from the center bisects both the chord and the angle between the radii drawn to its endpoints. Half the chord lies opposite half the angle.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-nayti-hordu). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
