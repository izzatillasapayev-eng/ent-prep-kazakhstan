---
id: "gazovye-zakony"
title: "Gas laws: Boyle–Mariotte’s law, Gay-Lussac’s law, Charles’s law, and the equation of state"
description: "Gas laws explained simply, with a table of constant-parameter processes, the Mendeleev–Clapeyron equation, graphs, and two worked problems."
language: "en"
category: "physics"
published: "2026-08-13"
source_url: "https://www.tezzy.kz/blog/gazovye-zakony-fizika"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["gas laws", "gas laws in physics", "gas law formulas", "isothermal isobaric isochoric processes", "Mendeleev–Clapeyron equation", "gas law practice problems", "gas law graphs"]
---

# Gas laws: Boyle–Mariotte’s law, Gay-Lussac’s law, Charles’s law, and the equation of state

Learn which variable stays constant in each process, how to choose the right formula, and how to avoid temperature mistakes.

**Gas laws** relate a gas’s pressure p, volume V, and absolute temperature T. When the mass of the gas is fixed and one of these variables stays constant, the process is isothermal, isobaric, or isochoric. The first question to ask when choosing a formula is “What stays constant here?”

Imagine three sealed, transparent containers. In the first, a piston slowly compresses the gas at a constant temperature. In the second, heating the gas moves a freely moving piston. The third container is rigid and keeps the gas from expanding. These are three ways the same system can behave, and they make up three rows of a table you can understand without memorizing it by rote.

## What are gas laws and constant-parameter processes?

The state of a gas is described by the macroscopic variables p, V, and T. In a **constant-parameter process**, the mass of the gas and one of these variables stay fixed. For temperature ratios, convert to kelvins using **T = t + 273**.

The [kinetic molecular theory](https://www.tezzy.kz/blog/molekulyarno-kineticheskaya-teoriya) explains the connection to molecular motion in more detail. For now, remember that compression brings particles closer together, heating changes the state of the gas, and the shape of the container can allow or prevent expansion.

## What are the formulas for the Boyle–Mariotte, Gay-Lussac, and Charles laws?

| Constant variable | Process and law | Formula | What it means |
| --- | --- | --- | --- |
| T | Isothermal, Boyle–Mariotte’s law | p₁V₁ = p₂V₂ | If the volume decreases by a factor, the pressure increases by the same factor |
| p | Isobaric, Gay-Lussac’s law | V₁/T₁ = V₂/T₂ | A hotter gas takes up more space when the piston can move freely |
| V | Isochoric, Charles’s law | p₁/T₁ = p₂/T₂ | A rigid container cannot expand, so heating raises the pressure |

Remember **T–pV, p–VT, V–pT**. Cross out the variable that stays constant and relate the other two. For an isothermal process, the product pV stays constant. In the other two processes, divide the changing pressure or volume by T.

On a p–V graph, an isotherm is a hyperbola, an isobar is a horizontal line segment, and an isochore is a vertical one. The lines change shape when you use different coordinates, so read the axis labels before identifying the process.

## What does the Mendeleev–Clapeyron equation tell you?

The Mendeleev–Clapeyron equation describes **one state** of an ideal gas:

**pV = νRT = (m/M)RT**

Here, ν is the amount of substance, m is the mass, M is the molar mass, and R = 8.31 J/(mol·K). In this equation, use pascals for pressure, cubic meters for volume, kilograms for mass, kg/mol for molar mass, and kelvins for temperature.

The combined gas law p₁V₁/T₁ = p₂V₂/T₂ compares **two states** of a fixed amount of gas. It no longer applies if gas escapes from the container or is pumped into it.

## How do you solve gas law problems?

First, write down what stays constant. Then convert the temperature to kelvins, choose the law, and solve for the unknown before plugging in the numbers. Always use SI units in the equation of state. In ratios, matching units of pressure and volume cancel out.

### Problem 1. The Mendeleev–Clapeyron equation

A 64 g sample of oxygen at 27 °C takes up 8.31 L. Find the pressure given M = 0.032 kg/mol.

> **Example.**
>
> Convert the units. m = 0.064 kg, T = 27 + 273 = 300 K, V = 8.31 · 10⁻³ m³.
>
> The amount of substance is ν = m/M = 0.064/0.032 = 2 mol.
>
> p = νRT/V = 2 · 8.31 · 300/(8.31 · 10⁻³) = 6 · 10⁵ Pa.
>
> **Answer: 6 · 10⁵ Pa.** As a check, 8.31 cancels out and 600/10⁻³ equals 600 000.

### Problem 2. Isothermal compression

A gas is compressed from 8 L to 6 L at a constant temperature. Its pressure increases by 4 kPa. Find the initial pressure.

> **Example.**
>
> By the Boyle–Mariotte law, p₁V₁ = p₂V₂. The final pressure is p₂ = p₁ + 4.
>
> 8p₁ = 6(p₁ + 4) = 6p₁ + 24.
>
> 2p₁ = 24, so p₁ = 12 kPa.
>
> **Answer: 12 kPa.** The pressure of 16 kPa is the final pressure. The question asks for the initial pressure.

> **Test trap.**
>
> The main trap is using degrees Celsius in a temperature ratio. For example, 27 °C and 327 °C are 300 K and 600 K, so the ratio is 2. The calculation 327/27 gives the wrong result. Another common mistake is treating the increase in pressure as the final pressure.

If you still lose track of the solution, practice explaining it step by step with the [Feynman technique](https://www.tezzy.kz/blog/metod-feynmana-dlya-zapominaniya) and compare your calculation steps with the [practice problems on moles, mass, and volume](https://www.tezzy.kz/blog/zadachi-po-himii).

## Where will you use this topic again?

Gas laws are the foundation for studying work done by a gas, heat transfer, and heat engines. These topics are the next step in [thermodynamics](https://www.tezzy.kz/blog/pervyy-zakon-termodinamiki).

> **Tip.**
>
> If you’re preparing for the UNT (ENT), work through a few practice tests on this topic after reviewing the table. Tezzy’s AI explanations can help you spot where you chose the wrong formula.

## Check your understanding

### Check your understanding

**1. Which law applies when the temperature and mass of a gas stay constant?**

- A) V/T = const
- B) pV = const
- C) p/T = const
- D) pV/T can vary freely

<details><summary>Answer</summary>

**B) pV = const** — T stays constant, so the process is isothermal and the Boyle–Mariotte law applies.

</details>

**2. A gas is heated from 300 K to 450 K at a constant pressure. By what factor does its volume change?**

- A) It decreases by a factor of 1.5
- B) It stays the same
- C) It increases by a factor of 1.5
- D) It increases by a factor of 150

<details><summary>Answer</summary>

**C) It increases by a factor of 1.5** — When p = const, the ratio is V₂/V₁ = T₂/T₁ = 450/300 = 1.5.

</details>

**3. Which formula describes one state of an ideal gas?**

- A) p₁V₁ = p₂V₂
- B) pV = νRT
- C) V/T = const
- D) p/T = const

<details><summary>Answer</summary>

**B) pV = νRT** — The Mendeleev–Clapeyron equation relates the variables in a single state.

</details>

**4. What should you do with the temperature 27 °C before plugging it into a gas law?**

- A) Divide it by 273
- B) Add 273 to get 300 K
- C) Leave it as 27
- D) Multiply it by 273

<details><summary>Answer</summary>

**B) Add 273 to get 300 K** — T = t + 273, so 27 + 273 = 300 K.

</details>

## What else should you know about this topic?

Study gas mixtures, problems where the mass of the gas changes, pistons and manometers, and how to redraw constant-parameter processes on p–V, p–T, and V–T graphs. Tezzy has practice tests on this topic with AI explanations that show the formula and the steps to solve each problem.

> **Study notes on this topic** — [Tezzy](https://www.tezzy.kz/konspekty) covers the topic from the UNT specification and includes audio and a quiz you can take right after reading.

## Frequently asked questions

**What are gas laws?**

They describe the relationships between the pressure, volume, and absolute temperature of a gas. In a constant-parameter process, the mass of the gas and one of these variables stay fixed.

**How do you write the Mendeleev–Clapeyron equation?**

For an ideal gas, pV = νRT, or pV = (m/M)RT. Use SI units in this equation, with temperature in kelvins.

**How can you tell Gay-Lussac’s law and Charles’s law apart?**

At constant pressure, use Gay-Lussac’s law, V/T = const. At constant volume, use Charles’s law, p/T = const.

**What do the graphs of constant-parameter processes look like?**

On a p–V graph, an isotherm is a hyperbola, an isobar is a horizontal line segment, and an isochore is a vertical line segment. Always check the axis labels first.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/gazovye-zakony-fizika). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
