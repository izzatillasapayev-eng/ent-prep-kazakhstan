---
id: "kondensator-emkost"
title: "Capacitance: formulas, stored energy, and connections"
description: "What determines capacitance, how to find stored energy, and how to calculate total capacitance. Includes two worked problems and a short quiz."
language: "en"
category: "physics"
published: "2026-12-03"
source_url: "https://www.tezzy.kz/blog/elektroemkost-kondensatora-formula"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["capacitor capacitance", "energy stored in a capacitor", "capacitor formula", "parallel plate capacitor capacitance", "capacitors in series", "capacitors in parallel"]
---

# Capacitance: formulas, stored energy, and connections

How to find capacitance from the plate area, choose an energy formula, and calculate the total capacitance of connected capacitors. Includes two worked problems.

A capacitor's capacitance tells you how much charge it stores per volt of potential difference between its plates. It is denoted by C, measured in farads (F), and calculated using **C = q/U**. At the same voltage, a capacitor with greater capacitance stores a greater magnitude of charge on each plate.

## What determines the capacitance of a parallel-plate capacitor?

Imagine two metal plates separated by a dielectric. As the capacitor charges, one plate gains a charge of +q and the other gains −q. Use the magnitude of the charge on one plate in the capacitance formula. If you add the two charges with their signs, you get zero. The [article on electrostatics](https://www.tezzy.kz/blog/zakon-kulona-formula-zadachi) explains how charges create an electric field.

A farad equals one coulomb per volt. Problems often use smaller units: 1 μF = 10⁻⁶ F, 1 nF = 10⁻⁹ F, and 1 pF = 10⁻¹² F.

For a parallel-plate capacitor, **C = εε₀S/d**. Here, S is the overlapping area of the plates in m², d is the distance between them in metres, ε is the relative permittivity, and ε₀ = 8.85 · 10⁻¹² F/m is the vacuum permittivity. The formula applies when the gap is filled with a uniform dielectric and is much smaller than the dimensions of the plates.

Imagine sliding one plate sideways while keeping the gap the same. The overlapping area gets smaller, and so does the capacitance. If you move the plates farther apart instead, the capacitance also decreases. You can see this from the fraction: S is in the numerator and d is in the denominator.

## How do capacitor connections affect total capacitance?

In a **parallel connection**, both capacitors are connected to the same pair of points. They have the same voltage across them, and the charges on the plates connected to the same node add together. So the capacitances of the two capacitors also add: **C = C₁ + C₂**.

In a **series connection** of two initially uncharged capacitors, the magnitude of the charge on each is the same, and the total voltage is the sum of the voltages across them. For the same charge, a higher total voltage gives a lower capacitance. Add the reciprocals: **1/C = 1/C₁ + 1/C₂**. For two capacitors, you can use **C = C₁C₂/(C₁ + C₂)** directly.

![Capacitors connected in parallel at the top and in series at the bottom.](https://www.tezzy.kz/blog/figures/kondensator-emkost/connections.svg)

## How do you find the energy stored in a charged capacitor?

For a capacitor with constant capacitance, **W = qU/2 = CU²/2 = q²/(2C)**. All three expressions give the same energy in joules. Choose the one for which you already know both quantities. For example, if you know the capacitance and voltage, substitute them directly into CU²/2.

The factor of one-half appears because the voltage rises from zero to U as the capacitor charges. If you plot the stored charge on the horizontal axis and voltage on the vertical axis, the area under the line is a triangle with base q and height U. Its area is qU/2. In a parallel-plate capacitor, the energy is concentrated in the electric field between the plates.

![The capacitor's energy is shown as the area of the triangle under the graph of voltage against charge.](https://www.tezzy.kz/blog/figures/kondensator-emkost/energy.svg)

## Two problems on capacitance and energy

> **Example: Problem 1. Plate area and gap.**
>
> The plates have an overlapping area of 50 cm². They are 1 mm apart, and the gap is filled with a uniform dielectric with ε = 2. Find the capacitance.
>
> 1. Convert the given values to SI units: S = 50 · 10⁻⁴ m² = 5 · 10⁻³ m², d = 10⁻³ m.
> 2. The ratio S/d is 5 m. Multiply it by εε₀: C = 2 · 8.85 · 10⁻¹² · 5 F = 88.5 · 10⁻¹² F.
>
> **Answer** — 88.5 pF.

> **Example: Problem 2. A series-parallel connection.**
>
> Two uncharged capacitors of 2 and 4 μF are connected in parallel. This pair is connected in series with an uncharged 3 μF capacitor. What are the total capacitance and stored energy when the voltage across the whole arrangement is 12 V?
>
> 1. The capacitance of the parallel pair is 2 + 4 = 6 μF.
> 2. Find the equivalent capacitance of the series combination: C = (6 · 3)/(6 + 3) μF = 2 μF.
> 3. To find the energy stored in the whole arrangement, use the total capacitance and total voltage: W = (2 · 10⁻⁶ · 12²)/2 J = 144 · 10⁻⁶ J.
>
> **Answer** — 2 μF and 1.44 · 10⁻⁴ J.

## How can you remember the formulas and avoid mistakes?

> **Test trap.**
>
> In a parallel-plate capacitor problem, convert the area before substituting: 1 cm² = 10⁻⁴ m². In an energy problem, check that the voltage is squared and that you still divide by 2. If the distance between the plates changes, first work out what stays constant: the charge for a disconnected capacitor or the voltage for one connected to a power supply.

Draw two circuit diagrams side by side and label the quantity that is the same in each. Mark the same U on the parallel branches and the same q on the initially uncharged capacitors in series. The diagrams make it easier to work out the rule if you forget the formula. For comparison, see the [guide to circuits with resistors](https://www.tezzy.kz/blog/zakon-oma-formula).

## Short quiz

### Check your understanding

**1. A capacitor has a capacitance of 5 pF. What is its capacitance in farads?**

- A) 5 · 10⁻⁶ F
- B) 5 · 10⁻⁹ F
- C) 5 · 10⁻¹² F
- D) 5 · 10¹² F

<details><summary>Answer</summary>

**C) 5 · 10⁻¹² F** — One picofarad equals 10⁻¹² F, so multiply 5 by 10⁻¹².

</details>

**2. What is the total capacitance of 4 and 12 μF capacitors connected in series?**

- A) 16 μF
- B) 3 μF
- C) 4 μF
- D) 8 μF

<details><summary>Answer</summary>

**B) 3 μF** — The product 4 · 12 is 48, and the sum 4 + 12 is 16. Divide 48 by 16 to get 3 μF.

</details>

**3. By what factor does a capacitor's stored energy increase if the voltage doubles and the capacitance stays the same?**

- A) A factor of 2
- B) A factor of 8
- C) A factor of 16
- D) A factor of 4

<details><summary>Answer</summary>

**D) A factor of 4** — In CU²/2, only U² changes, and 2² = 4.

</details>

## How to study this topic in Tezzy

1. Open the [physics tests](https://www.tezzy.org/app) in Tezzy and select problems on this topic. Before calculating, write down what you know and what you need to find. In a series-parallel circuit, mark the branches connected to the same pair of points separately.
2. After the test, open the AI explanations for the questions you got wrong. Find the step where the solution differs from yours and repeat the calculation on paper. In an energy problem, double-check the unit of capacitance and whether you squared the voltage.
3. Open the [formula trainer](https://www.tezzy.org/app/drill) and play a round of true-or-false cards. After reviewing your answers, try writing the formula you mixed up from memory and saying what each letter stands for.

## What else should you know about this topic?

Energy density in an electric field, dielectric breakdown, and [LC circuits](https://www.tezzy.kz/blog/kolebatelnyy-kontur). Check your understanding with topic tests in Tezzy and use the AI explanations to review your mistakes.

> **Study notes on this topic** are available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a test right after the reading.

## Frequently asked questions

**What letter represents capacitance, and what units is it measured in?**

Capacitance is represented by the Latin letter C. One farad equals one coulomb per volt. Microfarads, nanofarads, and picofarads are used for small capacitances.

**How do you calculate the capacitance of a parallel-plate capacitor from its plate area?**

Multiply the overlapping area of the plates by εε₀ and divide by the distance between them. In this formula, use the area of the part of one plate that overlaps the other.

**Where is the energy of a charged capacitor concentrated?**

In a parallel-plate capacitor, most of the energy is in the electric field in the gap between the plates.

**How can you tell whether you calculated total capacitance correctly?**

In parallel, the total capacitance is greater than any individual capacitance. In series, it is smaller than even the smallest individual capacitance.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/elektroemkost-kondensatora-formula). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
