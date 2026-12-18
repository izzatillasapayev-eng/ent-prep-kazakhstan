---
id: "uravnenie-nerazryvnosti-potoka"
title: "The Continuity Equation: How to Find Flow Speed in a Narrow Pipe"
description: "A simple explanation of the continuity equation. Learn how to find the speed of water in a narrow pipe from cross-sectional areas or diameters and check your answer."
language: "en"
category: "physics"
published: "2026-12-08"
source_url: "https://www.tezzy.kz/blog/uravnenie-nerazryvnosti-potoka"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["continuity equation for fluid flow", "fluid continuity equation formula", "water speed in a narrow pipe", "volumetric flow rate of a liquid", "pipe cross-sectional area and flow speed"]
---

# The Continuity Equation: How to Find Flow Speed in a Narrow Pipe

Why does water flow faster in the narrow part of a pipe? Work through the formula and solve two problems using areas and diameters.

The continuity equation S₁v₁ = S₂v₂ helps you find the speed of water in a constriction. Multiply the speed in the wide part by the ratio of the wide cross-sectional area to the narrow one. If the water is treated as incompressible, the flow is steady, and no water enters or leaks out between the two cross sections, the same volume of water passes through both each second. This is why the average speed is higher in the narrow part.

## Where does the continuity equation for liquid flow come from?

Imagine marking two cross sections in a full pipe. When the flow is steady and the water density is constant, the volume that enters through the first cross section leaves through the second in the same amount of time, provided no water enters or leaks out between them.

**Q = V/t = Sv**

Q is the volumetric flow rate in m³/s, V is the volume that passed through in m³, and t is the time in seconds. S is the cross-sectional area in m², and v is the average speed across the section in m/s. If the speed varies across the section, use its cross-sectional average in the product Sv.

**S₁v₁ = S₂v₂ (Sv = const)**

Subscript 1 marks the first cross section, and subscript 2 marks the second. If the area decreases, the speed increases by exactly the factor by which the area decreased. To check your answer, substitute the result back in and compare the two products.

## How do you find speed from cross-sectional area?

> **Example: From the wide part to the narrow part.**
>
> Call the wide and narrow cross-sectional areas S₁ and S₂. In the wide section, the average water speed is v₁. By the continuity equation, the product S₁v₁ already gives the full flow rate. Under the same flow conditions, the same volume of water must pass through the narrow section per unit time.
>
> Divide this product by the area of the narrow cross section. You get **v₂ = S₁v₁/S₂**. If both areas are given in cm², the units cancel in the fraction. To calculate the flow rate itself in m³/s, convert the area to m².
>
> You can check the result in one line. Multiply your answer by S₂ and you get S₁v₁ again.

## How do you find speed if you know the diameters?

For a circular pipe, **S = πd²/4**, where d is the inside diameter. Substitute the areas into the ratio **v₁/v₂ = S₂/S₁**. The factors π and 1/4 cancel, leaving **v₁/v₂ = (d₂/d₁)²**. To brush up on the geometry, see the explanation of the [area of a circle](https://www.tezzy.kz/blog/ploshchad-kruga-formula).

> **Example: A circular pipe with a constriction.**
>
> Water flows steadily through a circular pipe with no inflows or leaks. The inside diameter decreases from 4 to 2 cm, and the average water speed in the wide section is 0.5 m/s. What is the speed after the constriction?
>
> 1. The circular cross-sectional areas are 4π cm² and π cm². The ratio of the wide area to the narrow area is 4.
> 2. At the same flow rate, the average speed in the narrow cross section is four times as high. Multiply 0.5 by 4 to get 2 m/s.
> 3. Compare the products Sv in both cross sections. 4π·0.5 = 2π, and π·2 gives the same value in the same units.
>
> **Answer — 2 m/s.**

![Diameters, cross-sectional areas, and water speeds in a narrowing pipe.](https://www.tezzy.kz/blog/figures/uravnenie-nerazryvnosti-potoka/pipe-contraction.svg)

## How can you remember the formula and avoid mistakes?

> **Test trap: Check what actually decreased.**
>
> If the area is halved, the speed doubles. If the diameter of a circular pipe is halved, square the diameter ratio first. The speed increases fourfold.

On scratch paper, draw the wide and narrow cross sections. Under each one, write the product of S and v with matching subscripts, then put an equals sign between the products. If your result shows that water moves more slowly in the narrow part at the same flow rate, check the order of the areas in the fraction.

Check the conditions in the problem, too. There may be a branch between the cross sections that carries some of the water away. In that case, the flow rate before the split equals the sum of the flow rates in the branches, so equating the main pipe’s flow rate with that of a single branch would be a mistake.

## Where will you use the equation next?

When a problem asks you to find the pressure in a constriction, the continuity equation gives you the speed to substitute into [Bernoulli’s equation](https://www.tezzy.kz/blog/uravnenie-bernulli).

## Check your understanding

### Check your understanding

**1. How do you find the average speed in the narrow cross section S₂ if it is v₁ in the wide cross section S₁ and the volumetric flow rate is constant?**

- A) v₁S₂/S₁
- B) v₁S₁/S₂
- C) v₁

<details><summary>Answer</summary>

**B) v₁S₁/S₂** — From S₁v₁ = S₂v₂, we get v₂ = v₁S₁/S₂. The ratio S₁/S₂ is greater than one, so the flow speeds up in the constriction.

</details>

**2. The inside diameter of a circular pipe is halved. How does the average speed change at the same flow rate?**

- A) It doubles
- B) It drops to one-quarter
- C) It quadruples
- D) It stays the same

<details><summary>Answer</summary>

**C) It quadruples** — With this constriction, the area drops to one-quarter. To keep the product Sv constant, the speed must increase by the same factor.

</details>

**3. Between two cross sections of the main pipe, a branch carries away some of the incompressible liquid. Where is the volumetric flow rate higher under steady flow?**

- A) At the cross section before the branch
- B) At the cross section after the branch
- C) It is the same at both cross sections

<details><summary>Answer</summary>

**A) At the cross section before the branch** — The flow rate before the branch equals the sum of the flow rates in the branch and in the main pipe after it.

</details>

## How to study this topic in Tezzy

1. Open the [physics quizzes](https://www.tezzy.org/app) and select fluid flow. Before looking at the options, write down the areas, diameters, or flow rate given in the problem. This makes it easier to see what to do first.
2. If you make a mistake, open the AI explanation for the question. Compare it with your own solution and find the first line where they differ. Then close the explanation and redo the calculations from that line.
3. In the [formula trainer](https://www.tezzy.org/app/drill), decide whether each card is true or false. Before answering, say to yourself which quantity is squared. After the round, review your mistakes and try to explain each formula in your own words.

## What else to know about this topic

Laminar and turbulent flow, the Venturi tube, viscosity, and [Torricelli’s formula](https://www.tezzy.kz/blog/formula-torrichelli-skorost-istecheniya). In Tezzy, you can take quizzes on the topic and review AI explanations of your mistakes.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage aligned with the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**What does continuity of flow in a pipe mean?**

If the liquid is incompressible, the flow is steady, and there are no inflows or leaks between two cross sections, the volumetric flow rate is the same through both.

**Why does speed depend on the square of the diameter?**

The area of a circular cross section is proportional to the square of its diameter. At a constant flow rate, speed varies inversely with area.

**Do you have to convert the diameters to meters to calculate speed?**

For the diameter ratio, both diameters can be in any one unit. To find the volumetric flow rate in m³/s, use area in m² and speed in m/s.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/uravnenie-nerazryvnosti-potoka). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
