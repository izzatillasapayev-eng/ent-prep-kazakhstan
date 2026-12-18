---
id: "magnitnyy-potok-formula"
title: "Magnetic flux: the formula using magnetic flux density, area, and angle"
description: "How to calculate the magnetic flux through a loop using magnetic flux density, area, and angle. Two worked examples, common mistakes, and a short quiz to check your understanding."
language: "en"
category: "physics"
published: "2026-12-10"
source_url: "https://www.tezzy.kz/blog/magnitnyy-potok-formula"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["magnetic flux", "how to calculate magnetic flux through a loop", "magnetic flux formula", "angle between the magnetic field and the normal", "unit of magnetic flux"]
---

# Magnetic flux: the formula using magnetic flux density, area, and angle

Learn how to calculate the magnetic flux through a loop. Work through two examples to see which angle to use with cosine and when you need sine.

To find the magnetic flux through a flat loop in a uniform field, use **Φ = BS cos α**. Multiply the magnitude of the magnetic flux density B in teslas by the area S of the loop in square meters and by the cosine of the angle α between the field and the normal to the loop. The result is in webers (Wb).

Picture a wire loop that you can rotate while the field lines keep pointing in the same direction. When the loop is edge-on to the field lines, they run along its plane and the flux is zero. Turn the loop so its plane is perpendicular to the field lines, and the magnitude of the flux reaches its maximum.

## Why does the magnetic flux formula use cosine?

The normal is a unit vector perpendicular to the plane of the loop. Imagine the loop lying flat on a table. One normal points up and the other points down. The arrow you choose is the direction you measure the angle from, and it determines the sign of the flux.

The calculation uses the component of the magnetic flux density along that arrow, **Bₙ = B cos α**. The sign of this projection tells you whether the component points along the chosen normal or opposite to it. Multiply this component by the area inside the loop to get **Φ = BS cos α = BₙS**. If the field points along the normal, the cosine equals one and the full product BS goes into the calculation.

If the angle to the chosen normal is obtuse, both the cosine and the flux are negative. When the problem asks for the magnitude of the flux, you can drop the sign at the end. The geometry behind this calculation comes from the [dot product of two vectors](https://www.tezzy.kz/blog/skalyarnoe-proizvedenie-vektorov).

![Graph showing how magnetic flux changes with the angle to the normal.](https://www.tezzy.kz/blog/figures/magnitnyy-potok-formula/flux-graph.svg)

## How do you calculate the magnetic flux through a loop?

Start with a sketch. Draw a line for the plane of the loop, add a perpendicular arrow, and then draw an arrow for the field. Mark the given angle between the directions specified in the problem. The sketch will show you right away whether you can use that angle with cosine.

> **Example: The field points along the normal.**
>
> A loop with an area of 200 cm² is in a uniform field with a flux density of 0.5 T. The field and the normal point in the same direction, so α = 0° and cos 0° = 1.
>
> Convert the area: 200 cm² = 0.02 m². In this position, Φ = BS = 0.5 · 0.02 = 0.01 Wb.
>
> **Answer — 0.01 Wb.**

> **Example: The angle to the plane is given.**
>
> For the same loop, the field makes an angle of β = 30° with the plane. Choose the normal that makes an acute angle with the field. The normal is perpendicular to the plane, so α = 90° − 30° = 60°.
>
> Substitute the area in m²: Φ = 0.5 · 0.02 · cos 60° = 0.005 Wb. You can use the sine of the angle to the plane: sin 30° = cos 60°.
>
> **Answer — 5 mWb.**

![Angles between the magnetic flux density vector, the plane of the loop, and its normal.](https://www.tezzy.kz/blog/figures/magnitnyy-potok-formula/angles.svg)

> **Exam trap: Check the angle and area first.**
>
> If a specific normal is given, measure the angle from it. Reversing the normal changes the sign of the flux. To convert the area to SI units, use 1 cm² = 10⁻⁴ m². [Trigonometric reduction formulas](https://www.tezzy.kz/blog/formuly-privedeniya) help you go from the angle to the plane to the angle to the normal.

## Where is magnetic flux useful?

When a loop rotates in a steady field, the angle to the normal changes, so the flux changes too. If the loop is conductive and closed, the change in flux induces a current. See the article on [electromagnetic induction](https://www.tezzy.kz/blog/elektromagnitnaya-indukciya) to learn how a change in flux relates to electromotive force (EMF).

## Mini quiz

### Check your understanding

**1. The field points along the chosen normal to the loop. What is the flux?**

- A) 0
- B) BS
- C) −BS

<details><summary>Answer</summary>

**B) BS** — At α = 0°, the cosine equals one, so Φ = BS.

</details>

**2. The field makes an angle of 30° with the plane of the loop. Which angle should you use with cosine if the field and the chosen normal form an acute angle?**

- A) 30°
- B) 90°
- C) 60°

<details><summary>Answer</summary>

**C) 60°** — The normal is perpendicular to the plane: 90° − 30° = 60°.

</details>

**3. What is the magnetic flux if the field is parallel to the plane of the loop?**

- A) Zero
- B) Positive
- C) Negative

<details><summary>Answer</summary>

**A) Zero** — The field and the normal are perpendicular. At α = 90°, the cosine is zero.

</details>

## How to study this topic in Tezzy

1. Open the [physics quizzes](https://www.tezzy.org/app) and choose electromagnetic induction. For flux problems, draw the normal before doing any calculations. Write down the units of area next to your sketch so you remember to convert them before substituting.
2. After the quiz, read the AI explanation for each question you missed. Compare your solution with the full solution and find the first step where they differ. Then solve the problem on your own from that point.
3. Open the [formula practice tool](https://www.tezzy.org/app/drill). On the true-or-false cards, say aloud which direction the angle is measured from. At the end of the round, review your mistakes and try to write the formula and its symbols from memory.

## What else should you know about this topic?

Faraday’s law, Lenz’s law, self-induction, and how a generator works. You can reinforce what you’ve learned with Tezzy quizzes and AI explanations.

> **Study notes for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage aligned to the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**How do you calculate magnetic flux if the area is given in cm²?**

Multiply the area in cm² by 10⁻⁴ to get the area in m². Then substitute it and the magnetic flux density in teslas into the formula Φ = BS cos α.

**Which angle goes inside the cosine in the magnetic flux formula?**

The angle α is between the magnetic flux density vector and the chosen normal. The normal is perpendicular to the plane of the loop.

**Can magnetic flux be negative?**

Yes. If the angle between the field and the chosen normal is obtuse, cos α < 0, so the flux is negative when B and S are nonzero.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/magnitnyy-potok-formula). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
