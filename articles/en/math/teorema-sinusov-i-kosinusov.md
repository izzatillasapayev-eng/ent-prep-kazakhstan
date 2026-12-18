---
id: "teorema-sinusov-i-kosinusov"
title: "The Law of Sines and the Law of Cosines: Formulas and Problems"
description: "Use the law of sines and the law of cosines to solve triangles. Choose a formula using the table, work through three problems with answers, and check your understanding with a short quiz."
language: "en"
category: "math"
published: "2026-11-29"
source_url: "https://www.tezzy.kz/blog/teorema-sinusov-i-kosinusov"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["law of sines", "law of cosines", "law of sines and cosines practice problems", "law of sines formula", "law of cosines formula", "law of sines and cosines grade 9"]
---

# The Law of Sines and the Law of Cosines: Formulas and Problems

How can you tell which law to use from the sides and angles you know? Use the table, three worked problems, and a short quiz with explanations.

The law of sines relates each side of a triangle to the angle opposite it. It helps you find a side if you know two angles and one side. The law of cosines gives you the third side from two sides and the angle between them, and lets you find an angle if you know all three sides.

Imagine you need to find the distance to a tree on the other side of a river. Mark points A and B on your bank and measure the distance between them. At each point, measure the angle between the direction toward the tree and the direction toward the other mark. This gives you a triangle with one known side and two known angles. When you already have a diagram, start the same way by identifying the triangle and marking the values you know.

## The law of sines formula for a triangle

In triangle ABC, side a is opposite angle A, side b is opposite B, and side c is opposite C. The letter R denotes the radius of the circumcircle.

**a / sin A = b / sin B = c / sin C = 2R**

Imagine the circumcircle passing through all three vertices. Each side of the triangle is a chord of this circle, and the angle opposite the side subtends that chord. The sine relates the length of the chord to the diameter. The three ratios give the same result because all three chords belong to a circle with the same diameter.

![Chord a lies opposite angle A in a triangle inscribed in a circle.](https://www.tezzy.kz/blog/figures/teorema-sinusov-i-kosinusov/sine-circle.svg)

### Problem 1. Find a side given two angles

> **Example.**
>
> In triangle ABC, you know that a = 6 cm, A = 30°, and B = 60°. Find b.
>
> Start with the known pair a and A. Angle B is already given, so you only need two ratios to find b: 6 / sin 30° = b / sin 60°.
>
> The left side gives 6 / (1/2) = 12. Then b = 12 · (√3 / 2) = 6√3 cm.
>
> **Answer — 6√3 cm.**

## How do you find a side or angle with the law of cosines?

**a² = b² + c² − 2bc cos A**

**cos A = (b² + c² − a²) / (2bc)**

Imagine two rulers of lengths b and c joined at point A. The distance between their free ends is a. When the rulers form a right angle, the cosine is zero and the formula reduces to the [Pythagorean theorem](https://www.tezzy.kz/blog/teorema-pifagora-formula). If you spread the rulers farther apart, the cosine becomes negative and the correction term increases the square of the distance. This is how the formula accounts for the angle between the sides.

![Side a for angles A of 60°, 90°, and 120°.](https://www.tezzy.kz/blog/figures/teorema-sinusov-i-kosinusov/cosine-angle.svg)

### Problem 2. Find the third side

> **Example.**
>
> Given b = 5 cm, c = 8 cm, and A = 60°, find a.
>
> Sides b and c form angle A. Substitute cos 60° = 1/2 to get a² = 25 + 64 − 2 · 5 · 8 · (1/2) = 89 − 40 = 49. The length is positive, so a = 7 cm.
>
> **Answer — 7 cm.**

### Problem 3. Find an angle given three sides

> **Example.**
>
> Given a = 7 cm, b = 3 cm, and c = 5 cm, find A.
>
> Substitute the sides into the formula for the cosine to get cos A = (9 + 25 − 49) / (2 · 3 · 5) = −15 / 30 = −1/2. The cosine is negative, so the angle is obtuse. The value −1/2 corresponds to 120°.
>
> **Answer — 120°.**

## How do you choose a law using the information in the diagram?

| What you know | What to use |
| --- | --- |
| One side and two angles | The law of sines. If you need the third angle, find it using A + B + C = 180°. |
| Two sides and the angle between them | The law of cosines to find the third side. |
| Three sides | The law of cosines to find the cosine of the angle you need. |
| Two sides and the angle opposite one of them | The law of sines. Check both possible values for the second angle. |

### How to remember which angles to use

Mark an angle and its opposite side with the same color in the diagram. That shows you the pair for the law of sines. For the law of cosines, circle the two sides that meet at the given vertex. Use the cosine of the angle at that vertex in the formula.

> **Common test trap.**
>
> An angle and its supplement have the same sine. If you use the sine to find a value for angle B, also check 180° − B. Keep each option for which the sum of the two angles is less than 180°. Also check the sign of the cosine of an obtuse angle, and remember that 2R in the law of sines is the diameter.

## Where else are these laws useful?

When you need to [find the area of a triangle](https://www.tezzy.kz/blog/ploshchad-treugolnika-formuly), check whether you already have enough information. For example, if the formula you chose requires three sides and you know two sides and the angle between them, start with the law of cosines. Many [plane geometry problems](https://www.tezzy.kz/blog/formuly-ploshchadey-figur) require the radius of a circle. The law of sines helps you find it from a side and the angle opposite it.

## Mini quiz on the laws of sines and cosines

### Check your understanding

**1. You know b, c, and angle A between them. How do you find side a?**

- A) Use the law of sines with the pair a and A
- B) Use the law of cosines
- C) Use the sum of the angles of a triangle

<details><summary>Answer</summary>

**B) Use the law of cosines** — You already know all the values on the right-hand side of the formula for a²: b, c, and A.

</details>

**2. Side a = 9 cm and angle A = 30°. What is the radius of the circumcircle?**

- A) 4.5 cm
- B) 9 cm
- C) 18 cm

<details><summary>Answer</summary>

**B) 9 cm** — The ratio 9 / (1/2) gives 18 cm. This is the diameter, so the radius is 9 cm.

</details>

**3. In a triangle, A = 60°, and the law of sines gives sin B = 1/2. Which value of B works?**

- A) Only 30°
- B) Only 150°
- C) Both 30° and 150°

<details><summary>Answer</summary>

**A) Only 30°** — The sine is 1/2 for both angles. The sum 60° + 30° equals 90°, while 60° + 150° gives 210°, so the second option is impossible.

</details>

## How to study this topic in Tezzy

1. In Tezzy, open [“Study Guides”](https://www.tezzy.org/app/conspects), choose mathematics, and select “Metric Relations.” Find the chapter on triangles. Start with “Key Points,” then check how you wrote the formulas against the quick reference after solving the problems.
2. Turn on the audio while you’re on the go, with the current paragraph highlighted. You can choose a speed of up to 2×. The math formulas come with video explanations you can return to when you have the diagram in front of you.
3. Open [“The Laws of Sines and Cosines”](https://www.tezzy.kz/interaktivy), listen to the walkthrough, and check what information you use to choose each formula.
4. After the topic, answer the self-check questions. There are about 30. Then open the [formula trainer](https://www.tezzy.org/app/drill) and practice spotting a wrong sign or a missing factor in the true-or-false flashcards.

## What else the study guide covers

Areas, heights and radii, circles and regular polygons, vectors and coordinates, transformations, and similarity.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage aligned with the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**How do you write the law of sines?**

In a triangle with sides a, b, c and opposite angles A, B, C, the relationship is a / sin A = b / sin B = c / sin C = 2R. Here, 2R is the diameter of the circumcircle.

**How do you use the law of cosines if you know all three sides?**

For angle A, square each of the sides that form it, add the squares, and subtract the square of the side opposite A. Divide the result by twice the product of the adjacent sides and use the resulting cosine to find the angle.

**Does the law of sines work in a right triangle?**

Yes. If C is a right angle, c is the hypotenuse. Then c / sin C = c = 2R, so the hypotenuse equals the diameter of the circumcircle.

**Why can a law of sines problem have two answers?**

An acute angle B and the angle 180° − B have the same sine. Both angles are valid if each adds up to less than 180° when combined with the angle you already know.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/teorema-sinusov-i-kosinusov). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
