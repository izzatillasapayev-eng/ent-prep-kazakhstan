---
id: "zakon-oma"
title: "Ohm’s law and direct current: formulas and problems for the UNT (ENT)"
description: "Ohm’s law explained simply, with formulas for a circuit section and a complete circuit, resistor connections, electrical work and power, and two UNT problems."
language: "en"
category: "physics"
published: "2026-09-12"
source_url: "https://www.tezzy.kz/blog/zakon-oma-formula"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["Ohm’s law", "Ohm’s law formula", "Ohm’s law explained simply", "Ohm’s law for a circuit section", "Ohm’s law for a complete circuit", "series and parallel circuits", "direct current formulas", "Ohm’s law practice problems"]
---

# Ohm’s law and direct current: formulas and problems for the UNT

Explore Ohm’s law, resistor connections, electrical work, and power with two step-by-step worked problems.

Ohm’s law relates current, voltage, and resistance through **I = U/R**. For the UNT, you need to remember this formula, distinguish a circuit section from a complete circuit, recognize series and parallel connections, and choose the right formula for work or power.

Picture a laptop charging in a café. Voltage pushes the charges along, resistance hinders their movement, and current shows the result. This picture helps more than rote memorization. A stronger “push” means more current, and a bigger “obstacle” means less current.

## What is Ohm’s law in simple terms?

For a circuit section without a current source, Ohm’s law says that **current is directly proportional to voltage and inversely proportional to resistance**. It applies to metals and electrolytes at a constant temperature.

You can write the same relationship in three ways:

- I = U/R to find current
- U = IR to find voltage
- R = U/I to find resistance

Avoid choosing a formula just because the letters look familiar. First write down what you’re given and what you need to find, convert the quantities to SI units, and check the unit of your answer after calculating. If you regularly mix up division and multiplication, record that mistake in your [error log](https://www.tezzy.kz/blog/zhurnal-oshibok-ent).

## How does Ohm’s law for a circuit section differ from Ohm’s law for a complete circuit?

The formula I = U/R applies to a section without a galvanic cell. If the problem gives a source with electromotive force (EMF) ε and internal resistance r, use the formula for a complete circuit, **I = ε/(R + r)**. Here R is the resistance of the external load.

Before solving, ask yourself one question. *Does the circuit you’re analyzing contain a current source?* If the answer is no, use U and R. If there is one source and its internal resistance is given, the denominator must be R + r.

> **Test trap.**
>
> On the UNT, it’s easy to plug in the EMF for voltage in I = U/R without thinking. When current flows, part of the voltage drops across the source’s internal resistance, so first decide whether you’re working with a section or a complete circuit.

## How do you calculate resistance in series and parallel?

In a **series connection**, resistors are placed one after another with no branches. The current through them is the same, their voltages add up, and the total resistance is R = R₁ + R₂.

In a **parallel connection**, the resistors share the same pair of nodes. The voltage across each branch is the same, the currents add up, and the resistance comes from 1/R = 1/R₁ + 1/R₂. For two resistors, it’s convenient to use R = R₁R₂/(R₁ + R₂) directly.

As a quick check, the total resistance in series should be greater than each individual resistance, and the total resistance in parallel should be less than the smallest one. In a mixed circuit, simplify one group that’s easy to identify, then move on to the next. This is like working through parentheses in math.

## Which formulas do you need for work and power in direct-current circuits?

The work done by the current over time t is **A = UIt**, and the power is **P = UI**. Work is measured in joules and power in watts. In problems involving a resistor, it’s also useful to substitute Ohm’s law and choose the form of the power equation that fits the quantities you know.

Remember what the letters mean. Work tells you how much energy was transferred over a period of time, and power tells you how fast it was transferred. When practicing, cover the formula and reconstruct it from the units. This is a form of [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie).

## Problem 1: How do you analyze a mixed circuit?

> **Example.**
>
> A 4 Ω resistor is connected in series with a parallel group of 6 Ω and 12 Ω resistors. The voltage across the whole circuit is 24 V. Find the current through the 12 Ω resistor.
>
> 1. Simplify the parallel group using R₂₃ = 6 · 12/(6 + 12) = 4 Ω.
> 2. Find the total resistance using R = 4 + 4 = 8 Ω.
> 3. Find the total current using I = 24/8 = 3 A.
> 4. Find the voltage across the parallel group using U₂₃ = 3 · 4 = 12 V.
> 5. Find the current through the branch you need using I₃ = 12/12 = 1 A.
>
> **Answer:** 1 A.

Work from the outside in. Find the equivalent resistance and the total current first, then return to the branch you’re interested in.

## Problem 2: How do you find the power of bulbs connected in series?

> **Example.**
>
> Two bulbs rated “220 V, 40 W” and “220 V, 100 W” are connected in series to a 220 V supply. Assume their resistances are constant. Which bulb shines brighter?
>
> First find the resistances using R₁ = 220²/40 = 1210 Ω and R₂ = 220²/100 = 484 Ω. The total current is I = 220/(1210 + 484) ≈ 0.130 A.
>
> The actual power of each bulb is P₁ = I²R₁ ≈ 20.4 W and P₂ = I²R₂ ≈ 8.2 W.
>
> **Answer:** The 40 W bulb is brighter. Its actual power is about 20 W.

The label gives the bulb’s rating under specified operating conditions. Its power can change depending on how it is connected. Compare the bulbs’ brightness using their actual power.

## How can you remember this topic and avoid losing points on the UNT?

Ask yourself four questions in order: **which part of the circuit → what kind of connection → what is given → what do I need to find**. Then solve one mixed-circuit problem and one power problem without hints. Alternate these formulas with mechanics topics such as [Newton’s laws](https://www.tezzy.kz/blog/zakony-nyutona-prostymi-slovami) to practice choosing a method instead of repeating the same procedure.

### Check your understanding

**1. Which quantity is the same for all resistors in series, even if their resistances differ?**

- A) Voltage
- B) Current
- C) Resistance
- D) Power

<details><summary>Answer</summary>

**B) Current** — In a series circuit with no branches, the same current flows through every component.

</details>

**2. What must be true of the total resistance of a parallel group?**

- A) It is greater than the largest individual resistance
- B) It equals the sum of the resistances
- C) It is less than the smallest individual resistance
- D) It is always zero

<details><summary>Answer</summary>

**C) It is less than the smallest individual resistance** — Parallel branches give current extra paths to flow through, so the equivalent resistance decreases.

</details>

**3. Which power formula can you use if you know the voltage and current?**

- A) A = UIt
- B) P = UI
- C) I = U/R
- D) R = R₁ + R₂

<details><summary>Answer</summary>

**B) P = UI** — Power is work per unit time. For a circuit section, it is given by P = UI.

</details>

Before a practice test, decide what to check and in what order: the circuit diagram, the units, the formula, and what your answer means. Find more tips in this article on [UNT strategy](https://www.tezzy.kz/blog/kak-raspredelit-vremya-na-ent).

**What else does the UNT ask about on this topic?** Charge and current graphs, conductor resistance and temperature, the Joule–Lenz law, EMF and batteries, Kirchhoff’s rules, capacitors, measuring instruments, and circuit protection. Try the topic quiz in [Tezzy](https://www.tezzy.org/app), where each question has an AI explanation with the formula and a full solution.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT syllabus, audio, and a quiz right after reading.

## Frequently asked questions

**What is Ohm’s law in simple terms?**

It shows how current through a circuit section depends on voltage and resistance. Higher voltage gives a larger current. Higher resistance gives a smaller current.

**What is the formula for Ohm’s law?**

For a circuit section without a current source, use I = U/R. Rearrange it to find voltage with U = IR or resistance with R = U/I.

**How does Ohm’s law for a complete circuit differ from Ohm’s law for a section?**

For a complete circuit, I = ε/(R + r) accounts for the source’s EMF and internal resistance. For an ordinary section without a source, use I = U/R.

**How do you tell a series connection from a parallel connection?**

In series, components follow one another with no branches, and the same current flows through them. In parallel, they share the same pair of nodes, so the voltage across them is the same.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/zakon-oma-formula). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
