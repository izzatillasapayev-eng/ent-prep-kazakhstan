---
id: "termodinamika"
title: "The First Law of Thermodynamics: Work Done by a Gas and Heat Engine Efficiency"
description: "The first law of thermodynamics explained simply. Work through two problems on internal energy, work done by a gas, and heat engine efficiency."
language: "en"
category: "physics"
published: "2026-08-29"
source_url: "https://www.tezzy.kz/blog/pervyy-zakon-termodinamiki"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["first law of thermodynamics", "first law of thermodynamics formula", "first law of thermodynamics explained simply", "internal energy", "work done by a gas", "heat engine efficiency", "heat engine efficiency formula"]
---

# The First Law of Thermodynamics: Work Done by a Gas and Heat Engine Efficiency

See how heat, internal energy, and work done by a gas are related, then solve two problems on expansion under a piston and the efficiency of a cycle.

The **first law of thermodynamics** relates three quantities: the heat Q received by a system, the change in internal energy ΔU, and the work A done by the gas. For a gas, a convenient form is **Q = ΔU + A**. Energy is conserved. Part of it changes the state of the gas, and the rest becomes mechanical work.

Imagine a gas under a piston. Heating makes the particles move faster, and the piston can rise. The same amount of heat has two effects, and the first law lets you account for both in a calculation.

## What is internal energy in simple terms?

**Internal energy** is the sum of the kinetic energy of the particles’ random motion and the potential energy of their interactions. The motion of the container across the table and its height do not contribute to internal energy.

For a given amount of an ideal gas, internal energy depends only on temperature. It describes the state of the gas, while heat and work describe the transition between states. If you want to review what pressure and temperature mean at the particle level, start with the explanation of the [kinetic molecular theory](https://www.tezzy.kz/blog/molekulyarno-kineticheskaya-teoriya).

> Internal energy is the energy a system has in a given state. Heat and work are ways of transferring energy.

## How do you write the first law of thermodynamics?

There are two equivalent forms.

- ΔU = Q + A′, where A′ is the work done on the system by external forces.
- Q = ΔU + A, where A is the work done by the gas itself.

The two forms agree because **A′ = −A**. During expansion, the gas does positive work. During compression, the work it does is negative. Q is positive when the gas receives heat and negative when it releases heat.

This equation builds on the familiar [law of conservation of energy](https://www.tezzy.kz/blog/zakon-sohraneniya-impulsa). Pay attention to what does the work and where the energy goes.

> **Common test trap.**
>
> It’s easy to confuse the work A done by the gas with the work A′ done by external forces. If external forces compress the gas and do positive work on it, the work done by the gas itself is negative.

## How does the first law apply to thermodynamic processes with fixed conditions?

The condition for each process makes one quantity zero or simplifies the calculation.

| Process | What stays constant | First law |
| --- | --- | --- |
| Isochoric | V = const | A = 0, so Q = ΔU |
| Isobaric | p = const | A = pΔV, so Q = ΔU + A |
| Isothermal | T = const | ΔU = 0, so Q = A |
| Adiabatic | No heat exchange | Q = 0, so A = −ΔU |

Isothermal and adiabatic processes are particularly easy to confuse. In an isothermal process, temperature stays constant, but heat and work can have nonzero values. In an adiabatic process, there is no heat transfer, and the gas cools as it expands. Review the [gas laws](https://www.tezzy.kz/blog/gazovye-zakony-fizika) to see more clearly how these processes relate to their graphs.

## How do you find the work done by an expanding gas?

At constant pressure, the work is **A = pΔV**. On a p(V) diagram, it is the area under the graph. Before calculating, convert pressure to pascals and volume to cubic meters. A useful shortcut is 1 kPa·L = 1 J.

### Problem 1. Gas under a piston

A monatomic ideal gas expands slowly from 2 to 5 L under a vertical, frictionless piston. The piston and its load have a mass of 10 kg, its area is 0.01 m², the atmospheric pressure is 100 kPa, and g = 10 m/s². Let’s find the work done by the gas.

> **Example.**
>
> First find the pressure under the piston.
>
> p = p₀ + mg/S = 100 000 + 10 · 10 / 0.01 = 110 000 Pa.
>
> Find the change in volume.
>
> ΔV = 5 − 2 = 3 L = 3 · 10⁻³ m³.
>
> Now calculate the work.
>
> A = pΔV = 110 000 · 3 · 10⁻³ = 330 J.
>
> **Answer: 330 J.** To check, the gas expands, so the sign of the work is positive.

The gas pressure must overcome both the atmospheric pressure and the weight of the piston. Using only 100 kPa would leave out part of the information in the problem.

## How do you find the efficiency of a heat engine?

Over a full cycle, the internal energy returns to its initial value. The engine absorbs heat Q₁ from the hot reservoir, releases heat Q₂ to the cold reservoir, and converts the difference to work, **Aц = Q₁ − Q₂**. Therefore, **η = Aц/Q₁ = 1 − Q₂/Q₁**.

### Problem 2. Efficiency of a rectangular cycle

A monatomic ideal gas goes through a cycle. At a constant volume V₀, its pressure rises from p₀ to 2p₀. The gas then expands at constant pressure to 2V₀, returns to p₀ at constant volume, and is compressed at constant pressure back to V₀.

> **Example.**
>
> The work done over the cycle equals the area of the rectangle.
>
> Aц = (2p₀ − p₀)(2V₀ − V₀) = p₀V₀.
>
> The gas absorbs heat in two stages. During constant-volume heating, Q₁₂ = 1.5p₀V₀. During constant-pressure expansion, Q₂₃ = 5p₀V₀.
>
> Find the total heat absorbed.
>
> Q₁ = 1.5p₀V₀ + 5p₀V₀ = 6.5p₀V₀.
>
> η = p₀V₀ / 6.5p₀V₀ = 1/6.5 ≈ 0.154 = 15.4%.
>
> **Answer: about 15.4%.** Check the rounding by multiplying back to get 6.5 · 0.154 ≈ 1.

The denominator contains only the heat the gas absorbed. The algebraic sum of all heat transfers over the cycle would give the work done over the cycle, which is different from Q₁.

## How do you remember the formulas and get the signs right?

Remember the short phrase **“heat in = energy stored + work out.”** It follows Q = ΔU + A directly.

For these processes, remember what each condition tells you.

- Constant volume means no work.
- Constant temperature means no change in the internal energy of an ideal gas.
- No heat exchange means Q = 0.
- Constant pressure means the work equals the area of the rectangle pΔV.

> **Tip.**
>
> In UNT (ENT) problems, mark the sign of each quantity before substituting the numbers. That way, you can use the formula without guessing which signs to choose.

## Check your understanding

### Test yourself

**1. A gas absorbs 825 J of heat, and its internal energy increases by 495 J. How much work does the gas do?**

- A) 495 J
- B) 330 J
- C) 825 J
- D) 250 J

<details><summary>Answer</summary>

**B) 330 J** — By the first law, A = Q − ΔU = 825 − 495 = 330 J.

</details>

**2. How do you write the first law for an isochoric process?**

- A) Q = ΔU
- B) Q = A
- C) A = −ΔU
- D) Q = 0

<details><summary>Answer</summary>

**A) Q = ΔU** — At constant volume, ΔV = 0, so the gas does no work.

</details>

**3. What is true for an adiabatic process?**

- A) ΔU = 0
- B) A = 0
- C) Q = 0
- D) p = const

<details><summary>Answer</summary>

**C) Q = 0** — An adiabatic process involves no heat exchange with the surroundings.

</details>

**4. Over one cycle, a heat engine absorbs 500 J from the hot reservoir and releases 400 J to the cold reservoir. What is its efficiency?**

- A) 80%
- B) 25%
- C) 20%
- D) 125%

<details><summary>Answer</summary>

**C) 20%** — Aц = Q₁ − Q₂ = 500 − 400 = 100 J, and η = Aц/Q₁ = 100/500 = 0.2 = 20%.

</details>

## What else should you know about this topic?

Next come the heat capacities of an ideal gas, adiabatic equations, the Carnot cycle, the second law, entropy, and refrigeration machines. In Tezzy, you can take thermodynamics quizzes and use the AI analysis to see the formula, a hint, and the full solution. You can also connect the equilibrium of a piston under gas pressure to [statics and equilibrium](https://www.tezzy.kz/blog/rychag-fizika-7-klass).

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage aligned with the UNT specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**How is the first law of thermodynamics stated?**

The change in internal energy equals the sum of the heat transferred to the system and the work done by external forces. In terms of the work done by a gas, the same relationship is Q = ΔU + A.

**How do you write the first law of thermodynamics for an isobaric process?**

At constant pressure, the gas does work A = pΔV, so the heat it absorbs goes into both changing its internal energy and doing work, as expressed by Q = ΔU + A.

**How do you write the first law of thermodynamics for an adiabatic process?**

In an adiabatic process, there is no heat exchange, so Q = 0. The gas therefore does work by decreasing its internal energy, as expressed by A = −ΔU.

**How do you find the efficiency of a heat engine from its temperatures?**

For a reversible Carnot engine, the maximum efficiency is ηmax = 1 − T₂/T₁. Both temperatures must be in kelvins.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/pervyy-zakon-termodinamiki). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
