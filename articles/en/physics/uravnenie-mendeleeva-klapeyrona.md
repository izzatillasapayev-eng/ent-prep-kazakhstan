---
id: "uravnenie-mendeleeva-klapeyrona"
title: "The Mendeleev–Clapeyron Equation: Formula and Ideal Gas Problems"
description: "The Mendeleev–Clapeyron equation for an ideal gas, including the formula, units, universal gas constant, and three worked problems."
language: "en"
category: "physics"
published: "2026-12-01"
source_url: "https://www.tezzy.kz/blog/uravnenie-mendeleeva-klapeyrona"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["Mendeleev–Clapeyron equation", "ideal gas equation of state", "universal gas constant", "Mendeleev–Clapeyron equation practice problems", "Mendeleev–Clapeyron equation units"]
---

# The Mendeleev–Clapeyron Equation: Formula and Ideal Gas Problems

Learn what pV = νRT means, how to choose units, and how to find the pressure or mass of a gas. Practice using the formula with three problems.

The Mendeleev–Clapeyron equation is written as **pV = (m/M)RT = νRT**. This is the equation of state for an ideal gas. It relates absolute pressure p, volume V, absolute temperature T, and amount of substance ν in a single equilibrium state.

Imagine a cylinder with a piston and air trapped inside. If you compress the air, lock the piston in place, and wait for the temperature to return to its original value, the pressure inside will be higher than before compression. You can use the same formula to find the pressure in a sealed container if you know the volume, temperature, and amount of gas.

## How do you write the formula and choose the units?

On the left side of the equation is the product of pressure and volume. On the right, choose the form that fits the problem. If the amount of substance is given in moles, use νRT. If you are given the mass of the gas and its molar mass, use (m/M)RT.

- **p** is absolute pressure in pascals (Pa), and **V** is volume in cubic meters (m³).
- **T** is absolute temperature in kelvins (K), and **ν** is amount of substance in moles (mol).
- **m** is the mass of the gas in kilograms (kg), and **M** is its molar mass in kilograms per mole (kg/mol).

**The universal gas constant R = 8.31 J/(mol·K)** is the same for all gases. In the product νRT, moles and kelvins cancel, leaving joules. The product pV is also measured in joules. If you are left with kelvins, for example, after canceling units, check how you rearranged the equation for the quantity you are trying to find.

### Where does the ideal gas equation of state come from?

Pressure comes from molecules colliding with the walls of the container. The equation pV = NkT relates the product pV to the number of molecules N and the temperature T, where k is the Boltzmann constant. At the same temperature and volume, more molecules produce higher pressure. This mechanism is explained in more detail in the article on the [kinetic molecular theory of gases](https://www.tezzy.kz/blog/molekulyarno-kineticheskaya-teoriya).

In problems, it is more convenient to measure the amount of gas in moles. One mole contains Nₐ molecules, and the product kNₐ is denoted by R. The equation in terms of the number of molecules thus becomes pV = νRT. To use this equation when you know the mass of a sample, divide its mass by the molar mass of the same gas. This step is also useful in [chemistry calculation problems](https://www.tezzy.kz/blog/zadachi-po-himii).

## How do you get the gas laws for constant-variable processes from the equation of state?

For a fixed amount of gas, the product νR is constant. Divide the equation by T and compare two states. This gives the combined gas law **p₁V₁/T₁ = p₂V₂/T₂**. Subscript 1 refers to the initial state, and subscript 2 refers to the final state.

- At constant temperature, **pV = const**, the Boyle–Mariotte law. Pressure increases during compression.
- At constant pressure, **V/T = const**, Gay-Lussac’s law. Volume increases when the gas is heated.
- At constant volume, **p/T = const**, Charles’s law. Pressure increases when the gas is heated.

![Graphs of isothermal, isobaric, and isochoric processes.](https://www.tezzy.kz/blog/figures/uravnenie-mendeleeva-klapeyrona/isoprocesses.svg)

To recall the formula you need, write pV/T and cross out the variable that stays constant in the problem. You are left with a product or ratio of the two variables that change. Check the names of the processes and the shapes of their graphs in the explanation of the [gas laws](https://www.tezzy.kz/blog/gazovye-zakony-fizika).

## How do you solve problems using the Mendeleev–Clapeyron equation?

If the problem describes a single container in a single state, first rearrange the equation for the quantity you need and convert the given values to SI units. If you are comparing an initial and a final state, check whether the amount of gas stayed the same and identify the variable that remained constant.

> **Example: Problem 1. Finding pressure from volume and temperature.**
>
> An 8.31 L container holds 0.5 mol of an ideal gas at 27 °C. Find the absolute pressure.
>
> 1. Convert the given values: V = 8.31 · 10⁻³ m³, T = 27 + 273 = 300 K.
> 2. Solve the equation for pressure: p = νRT/V.
> 3. Cancel 8.31 in the fraction. This leaves 0.5 · 300 / 10⁻³ = 150 000 Pa.
>
> **Answer — 150 kPa.**

> **Example: Problem 2. Finding the mass of gas in a container.**
>
> Nitrogen at 300 K occupies 24.93 L. Its absolute pressure is 200 kPa and its molar mass is 0.028 kg/mol. Find the mass of nitrogen, treating it as an ideal gas.
>
> 1. Prepare the given values: p = 200 000 Pa, V = 0.02493 m³.
> 2. Find the mass with the formula m = pVM/(RT). The product pV is 4 986 J and RT is 2 493 J/mol.
> 3. Dividing gives 2 mol. Multiply by 0.028 kg/mol to get 0.056 kg.
>
> **Answer — 56 g.**

> **Example: Problem 3. Compression at constant temperature.**
>
> A sample of ideal gas is compressed from 6 to 4 L at constant temperature. Its initial absolute pressure is 120 kPa. Find the final pressure.
>
> Use p₁V₁ = p₂V₂. You can leave both volumes in liters because they form a ratio and the units cancel. The pressure after compression is 120 · 6 / 4 = 180 kPa.
>
> **Answer — 180 kPa.**

## Where do students most often make mistakes?

> **Test trap.**
>
> Substitute the temperature in kelvins using the classroom approximation T = t + 273. When substituting directly with R = 8.31, check that pressure is in pascals and volume is in cubic meters, and check the units of m and M. If the problem gives gauge pressure, add atmospheric pressure before substituting the result.

Does the problem say that some gas was released? The amount of substance has changed. Write the Mendeleev–Clapeyron equation separately for each state and use the corresponding ν in each equation.

## Mini quiz

### Check your understanding

**1. What temperature should you substitute into the equation if the problem gives 17 °C?**

- A) 17 K
- B) 256 K
- C) 290 K
- D) 273 K

<details><summary>Answer</summary>

**C) 290 K** — Using T = t + 273 gives 17 + 273 = 290 K.

</details>

**2. At constant pressure, 4 L of an ideal gas is heated from 240 to 360 K. What volume does the gas occupy if its amount stays the same?**

- A) 2.67 L
- B) 6 L
- C) 4 L
- D) 9 L

<details><summary>Answer</summary>

**B) 6 L** — At constant pressure, V/T stays constant. The temperature increased by a factor of 360/240 = 1.5, so the volume is 4 · 1.5 = 6 L.

</details>

**3. How should you write the equation if some gas was released from the container?**

- A) Write it separately for each state, using its own amount of substance
- B) Set pV/T before and after the release equal
- C) Treat the pressure as constant
- D) Assume the temperature must have dropped by half

<details><summary>Answer</summary>

**A) Write it separately for each state, using its own amount of substance** — After the release, ν changed. Use the amount of substance that corresponds to each state in its equation.

</details>

## How to study this topic in Tezzy

1. Open the [physics quizzes](https://www.tezzy.org/app) and choose the topic. Before substituting values, make a short note of whether the problem describes a single state or a transition between two states. For a transition, write down which quantity stays constant.
2. Open the AI explanation for a question you got wrong. Compare the first line of the solution with yours and find the step where they diverged. Jot down why you made the mistake. Then solve the same question again without a hint.
3. Open the [formula trainer](https://www.tezzy.org/app/drill) and play a round with true-or-false cards. When reviewing your mistakes at the end of the round, say under what conditions each formula you missed at first applies.

## What else to know about this topic

Next, you can study gas density, molecular concentration, and partial pressure. Tezzy has topic quizzes with AI explanations of the questions.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage aligned with the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**What is the formula for the Mendeleev–Clapeyron equation?**

The main form is pV = (m/M)RT = νRT. The form with m/M is useful when you know the mass and molar mass and are given no separate value for the number of moles.

**What is the value of the universal gas constant, and what are its units?**

In school problems, use R = 8.31 J/(mol·K). In the equation, express absolute pressure in pascals, volume in cubic meters, and temperature in kelvins.

**When can you leave the volume in liters when solving a problem?**

When comparing two states with the same amount of gas, you can leave both volumes in liters. The matching volume units cancel in the combined gas law.

**How is the ideal gas equation of state related to an isothermal process?**

When the temperature and amount of gas are constant, the right side of pV = νRT stays the same. For example, if the volume is halved, the absolute pressure doubles.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/uravnenie-mendeleeva-klapeyrona). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
