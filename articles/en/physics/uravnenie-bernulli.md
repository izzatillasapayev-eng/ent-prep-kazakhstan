---
id: "uravnenie-bernulli"
title: "Bernoulli’s Equation: Why Planes Fly and Curtains Get Drawn Toward Open Windows"
description: "Bernoulli’s equation relates pressure, flow speed, and height. Work through the formula and solve two problems on a pipe constriction and the lift on a wing."
language: "en"
category: "physics"
published: "2026-12-05"
source_url: "https://www.tezzy.kz/blog/uravnenie-bernulli"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["Bernoulli’s equation", "Bernoulli’s principle", "wing lift", "Bernoulli equation formula", "Bernoulli equation practice problems", "continuity equation"]
---

# Bernoulli’s Equation: Why Planes Fly and Curtains Get Drawn Toward Open Windows

Why does pressure fall where a pipe narrows, and how does a difference in pressure help a wing keep a plane in the air? Work through the formulas with two problems.

Bernoulli’s equation relates pressure, flow speed, and height. At the same height along a streamline, if energy losses can be neglected, static pressure is lower where the flow is faster. This relationship helps explain why the pressure above a wing can be lower than the pressure below it, and why a lightweight curtain sometimes moves toward an open window.

## How do you write Bernoulli’s equation?

**p + ρv²/2 + ρgh = const**

Here p is static pressure in pascals, ρ is density in kg/m³, v is speed in m/s, g is acceleration due to gravity in m/s², and h is height in meters. The term ρv²/2 is called dynamic pressure. It gives the kinetic energy per unit volume. The term ρgh accounts for the energy associated with height.

Imagine a small portion of water in a flow. The liquid behind it pushes it forward, while the liquid ahead of it pushes back. The work done by pressure forces can speed up or lift that portion of water. That is how pressure, speed, and height end up in the same equation. This idea is easier to understand if you recall the [law of conservation of mechanical energy](https://www.tezzy.kz/blog/kineticheskaya-i-potencialnaya-energiya).

In this form, the equation describes the steady flow of an ideal incompressible fluid along a single streamline. Speed and pressure can differ between the points you choose, but both remain constant over time at each point. There must be no pump or significant energy loss between the points. If you are comparing flowing water with water at rest, start with [how pressure depends on depth](https://www.tezzy.kz/blog/zakon-arhimeda).

## Why use the continuity equation with Bernoulli’s equation?

The continuity equation lets you find the speed where a pipe changes width. Imagine an unbroken pipe with no leaks. In steady flow of an incompressible fluid, the same volume passes through the wide and narrow cross sections in the same amount of time. This volume can pass through the narrow cross section in time because the flow is faster there.

**S₁v₁ = S₂v₂**

S₁ and S₂ are the cross-sectional areas, and v₁ and v₂ are the average speeds through them. If both cross sections are at the same height, the height terms in Bernoulli’s equation cancel. You can write the pressure difference directly.

**p₁ − p₂ = ρ(v₂² − v₁²)/2**

![Cross sections, speed, and pressure in a pipe with a constriction.](https://www.tezzy.kz/blog/figures/uravnenie-bernulli/pipe.svg)

> **Example: How to find the pressure in a constriction.**
>
> Water with a density of 1000 kg/m³ flows through a horizontal pipe. In the wide part, the diameter is 6 cm, the speed is 2 m/s, and the pressure is 180 kPa. In the narrow part, the diameter is 3 cm. The flow is steady and we neglect energy losses.
>
> 1. The diameter is halved. The area of a circular cross section is proportional to the square of its diameter, so the area drops to one-quarter.
> 2. Use the continuity equation to find the speed in the narrow part. v₂ = 2 · 4 = 8 m/s.
> 3. Calculate the pressure difference. p₁ − p₂ = 1000 · (64 − 4)/2 = 30 000 Pa = 30 kPa. Subtract it from 180 kPa.
>
> **Answer.** The speed is 8 m/s and the pressure is 150 kPa.

## How does a wing generate lift, and what does that have to do with a curtain?

The shape of the wing and the angle at which it meets the oncoming air affect how air flows around it. If the air moves faster above the wing, the static pressure there is lower. The pressures above and below the wing produce a net force with an upward component. To estimate lift in level flight, ignore the difference in height and assume that the pressure difference is uniform across the wing area.

![Airflow around a wing and the direction of lift.](https://www.tezzy.kz/blog/figures/uravnenie-bernulli/wing.svg)

**F = Δp · S = ρ(v(в)² − v(н)²)S/2**

Here v(в) and v(н) are the air speeds above and below the wing, S is the wing area, and Δp is the pressure below minus the pressure above.

> **Example: How to estimate lift.**
>
> Suppose air flows over the wing at 70 m/s and below it at 60 m/s. The wing area is 30 m², and the air density is 1.29 kg/m³.
>
> 1. Squaring the speeds gives 4900 and 3600. The difference is 1300.
> 2. Multiply 1300 by 1.29 and divide by two. This gives a pressure difference of 838.5 Pa.
> 3. Multiply the pressure difference by the area. 838.5 · 30 = 25 155 N.
>
> **Answer.** About 25 kN.

For the curtain, first work out which side has higher pressure. If air flows quickly along the open window and the pressure on the room side is higher, the pressure difference pushes the fabric toward the opening. The direction depends on how air flows around that particular window.

In an air-jet sprayer, a pressure difference helps draw liquid up a tube. Fast-moving air passes over the tube opening, lowering the pressure there and picking up the liquid that rises.

## How can you remember Bernoulli’s principle and avoid mistakes?

Draw a pipe with a constriction and label the wide and narrow parts. To find the speed, compare the areas first. To find the pressure, mark the heights and check whether matching terms can cancel. If the pipe goes up or down, keep ρgh before substituting numbers.

> **Test trap.**
>
> In the wing problem, square each speed and then subtract. For 70 and 60 m/s, you get 4900 − 3600 = 1300. If you subtract the speeds first and then square the difference, you get 100 and underestimate the force.

## Check your understanding

### Check your understanding

**1. In a horizontal pipe with no leaks, the second cross section has one-third the area of the first. What is the speed of steady incompressible flow in the second cross section if it is 2 m/s in the first?**

- A) 2/3 m/s
- B) 6 m/s
- C) 2 m/s
- D) 18 m/s

<details><summary>Answer</summary>

**B) 6 m/s** — For the product of area and speed to stay the same, the speed must triple. 2 · 3 = 6 m/s.

</details>

**2. In a horizontal pipe with no energy losses, water with a density of 1000 kg/m³ speeds up from 2 to 4 m/s. How much does the static pressure drop?**

- A) By 2 kPa
- B) By 12 kPa
- C) By 6 kPa
- D) By 3 kPa

<details><summary>Answer</summary>

**C) By 6 kPa** — The difference between the squared speeds is 16 − 4 = 12. Half the product 1000 · 12 is 6000 Pa, or 6 kPa.

</details>

**3. Two cross sections lie on the same streamline at different heights. How should you write Bernoulli’s equation for ideal flow?**

- A) Keep the height terms on both sides
- B) Cancel the height terms immediately
- C) Keep only the dynamic pressure
- D) Set only the static pressures equal

<details><summary>Answer</summary>

**A) Keep the height terms on both sides** — The heights differ, so ρgh takes different values at the two cross sections and the terms cannot cancel.

</details>

## How to study this topic in Tezzy

1. Open the [physics quizzes](https://www.tezzy.org/app) and choose problems on the topic. Before answering the first question, decide which quantity you need and which formula relates it to the given values. This makes it easier to spot when a problem requires you to find the speed first.
2. After the quiz, open the AI explanations for the questions you got wrong. Compare the first step and how you substituted the numbers. If your answer has the opposite sign, mark the first and second cross sections again.
3. Open the [formula trainer](https://www.tezzy.org/app/drill) and play a round with true-or-false cards. Before choosing an answer, say the condition under which the formula applies. After the round, review your mistakes and write out the formula you were unsure about again.

## What else to know about this topic

The Venturi tube, the Magnus effect, and [free fall](https://www.tezzy.kz/blog/svobodnoe-padenie-formuly) in connection with Torricelli’s formula. In Tezzy, you can practice with quizzes that include AI explanations of the answers.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage aligned with the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**Which law is Bernoulli’s equation derived from?**

The law of conservation of energy. The equation accounts for how work done by pressure forces relates to changes in kinetic energy and in energy associated with height.

**Can Bernoulli’s equation be applied to a real fluid?**

You can use the simple formula as an approximation when energy losses are small. In a viscous fluid, pressure can fall even along a horizontal section of pipe with a constant cross section.

**Why do Bernoulli equation problems use the continuity equation?**

If you know the cross-sectional areas and the speed in one section, the continuity equation gives you the speed in the other. You can then use Bernoulli’s equation to calculate the pressure difference.

**How is Bernoulli’s equation used in aviation?**

Airflow speeds are used to estimate pressure at different points on a wing. In a simple problem, the pressure difference between the upper and lower surfaces is assumed to be uniform across the entire area and is used to calculate lift.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/uravnenie-bernulli). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
