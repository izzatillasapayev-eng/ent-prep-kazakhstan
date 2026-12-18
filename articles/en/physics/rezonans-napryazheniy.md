---
id: "rezonans-napryazheniy"
title: "Voltage resonance in an AC circuit: condition and frequency"
description: "Learn how to find the resonant frequency in an AC circuit, calculate the reactances of the inductor and capacitor, and check your answers with practice problems."
language: "en"
category: "physics"
published: "2026-12-10"
source_url: "https://www.tezzy.kz/blog/rezonans-napryazheniy-v-cepi-peremennogo-toka"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["voltage resonance in an AC circuit", "series RLC voltage resonance formula", "condition for voltage resonance", "how to find resonant frequency", "impedance at resonance"]
---

# Voltage resonance in an AC circuit: condition and frequency

Find the resonant frequency from the inductance and capacitance, and see why the impedance of a series circuit is lowest at that frequency.

**Voltage resonance in an AC circuit** occurs when the inductive reactance of the inductor equals the capacitive reactance of the capacitor (X_L = X_C). In a series circuit with a resistor, an ideal inductor, and a capacitor, this happens at the frequency ν₀ = 1/(2π√(LC)). At this frequency, the impedance equals the resistance R and is at its minimum. If the source voltage stays constant, the RMS current reaches its maximum.

Imagine a circuit diagram in a school problem where the voltmeters across the inductor and capacitor read higher than the voltmeter across the source. This can happen at resonance. To see why, look at when each of these voltages reaches its maximum.

## How do you write the resonance condition for a series RLC circuit?

The inductor's reactance is **X_L = ωL**, and the capacitor's reactance is **X_C = 1/(ωC)**. Both are measured in ohms. Here L is inductance in henries, C is capacitance in farads, and ω is angular frequency in rad/s. As frequency increases, the first reactance increases and the second decreases. Both relationships follow from the [reactance formulas](https://www.tezzy.kz/blog/reaktivnoe-soprotivlenie-katushki-i-kondensatora).

If you plot both curves on the same frequency axis, resonance occurs where they intersect. Set the two reactance expressions equal: ωL = 1/(ωC). Multiply both sides by ωC. This gives ω²LC = 1, which you can use to find the frequency.

![The inductive and capacitive reactance curves intersect at the resonant frequency.](https://www.tezzy.kz/blog/figures/rezonans-napryazheniy/reactance.svg)

- **ω₀ = 1/√(LC)** is the resonant angular frequency in rad/s.
- **ν₀ = 1/(2π√(LC))** is the resonant frequency in hertz.

Divide the value in rad/s by 2π to get the value in hertz. The same dependence on L and C appears when calculating the natural frequency of an [LC circuit](https://www.tezzy.kz/blog/kolebatelnyy-kontur).

## What happens to the reactive part of the impedance?

The voltages across the inductor and capacitor oscillate out of phase with each other. At resonance, their amplitudes are equal. At any instant, the two voltages have equal magnitudes and opposite signs, so they add to zero.

In the formula **Z = √(R² + (X_L − X_C)²)**, this corresponds to a zero difference between the reactances. Only the positive resistance remains, so **Z_min = R**. With a fixed source voltage, the current reaches **I_max = U/R**. This is the maximum RMS current as the frequency varies.

## How do you find the resonant frequency and check your calculation?

> **Example: Frequency and reactances.**
>
> In a series circuit, L = 0.1 H and C = 10 μF. Find the resonant frequency and both reactances at that frequency.
>
> 1. Express the capacitance in farads. C = 10⁻⁵ F. Then √(LC) = √(0.1 · 10⁻⁵) s = 10⁻³ s.
> 2. Calculate the angular frequency ω₀ = 1/10⁻³ = 1000 rad/s. In hertz, ν₀ = 1000/(2π) ≈ 159.2 Hz.
> 3. Substitute 1000 rad/s into both formulas. X_L = 1000 · 0.1 = 100 Ω. X_C = 1/(1000 · 10⁻⁵) = 100 Ω.
>
> **Answer** — about 159.2 Hz. Both reactances are 100 Ω.

> **Example: Voltages across the inductor and capacitor.**
>
> In the same circuit, suppose the resistance is 30 Ω and the RMS source voltage is 120 V. Find the RMS voltages across the inductor and capacitor at resonance.
>
> With equal reactances, Z = R = 30 Ω. So I_max = 120/30 = 4 A. The RMS voltages are U_L = U_C = I_max · X_L = 4 · 100 = 400 V.
>
> **Answer** — 400 V each. The voltmeters read higher than the source voltage, but the instantaneous voltages across these components add to zero.

![The voltage vectors for the inductor and capacitor point in opposite directions.](https://www.tezzy.kz/blog/figures/rezonans-napryazheniy/phasors.svg)

## How can you remember the steps and avoid mistakes?

> **Tip.**
>
> Draw two arrows of equal length pointing in opposite directions to represent the inductor and capacitor voltages. These vectors add to zero. At resonance, the source voltage equals the voltage across the resistor.

> **Common test pitfall.**
>
> Write down the units before substituting values. If C is in microfarads and L is in millihenries, first express them in farads and henries. After calculating the frequency, check which units the question asks for, then check X_L and X_C separately using the unrounded value of ω₀.

## Can you solve these without a hint?

### Check your understanding

**1. The reactances of the inductor and capacitor in a series circuit are equal. What is the impedance?**

- A) Zero
- B) The sum of the reactances
- C) The resistance
- D) The sum of the resistance and both reactances

<details><summary>Answer</summary>

**C) The resistance** — X_L − X_C = 0. Only R² remains under the square root, so Z = R.

</details>

**2. The angular frequency is 100π rad/s. What is this in hertz?**

- A) 50 Hz
- B) 100 Hz
- C) 100π Hz
- D) 2π Hz

<details><summary>Answer</summary>

**A) 50 Hz** — Divide 100π by 2π to get 50 Hz.

</details>

**3. How does the resonant frequency change if you quadruple the capacitance and keep the inductance the same?**

- A) It doubles
- B) It drops to one quarter
- C) It halves
- D) It stays the same

<details><summary>Answer</summary>

**C) It halves** — The product LC quadruples, so its square root doubles. The frequency is inversely proportional to that square root.

</details>

## How to study this topic in Tezzy

1. Open the [practice tests](https://www.tezzy.org/app), select physics, and find questions on this topic. On your first attempt, work them out on paper. Write a line next to each answer so you can retrace your reasoning.
2. After the test, open the AI review of your mistakes. Compare your solution with the full explanation and mark the step where they diverged. Then redo the calculation from that point and check the units of your result.
3. Open the [formula trainer](https://www.tezzy.org/app/drill) and complete a round of true-or-false cards. When the explanation appears, cover the formula with your hand and try to recall it. Check whether you can explain why the expression for Z uses the difference between the reactances.

## What else should you know about this topic?

Circuit quality factor, radio tuning, electrical filters, and [capacitor capacitance](https://www.tezzy.kz/blog/elektroemkost-kondensatora-formula). In Tezzy, you can take practice tests on this topic and get AI explanations of the answers.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a quiz right after reading.

## Frequently asked questions

**How can you tell whether voltage resonance has occurred?**

Calculate the inductive and capacitive reactances at the given frequency. If they are equal in a series circuit, the circuit is at voltage resonance.

**How do you find the resonant frequency in hertz?**

Convert the inductance to henries and the capacitance to farads. Substitute them into ν₀ = 1/(2π√(LC)).

**What is the circuit's impedance at resonance?**

It equals the resistance R. The inductor and capacitor contributions to the reactive part cancel each other out.

**Can the voltage across the capacitor exceed the source voltage?**

Yes, at resonance the capacitor voltage can exceed the source voltage. The inductor voltage has the same magnitude, and the two voltages are out of phase with each other.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/rezonans-napryazheniy-v-cepi-peremennogo-toka). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
