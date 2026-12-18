---
id: "reaktivnoe-soprotivlenie"
title: "Reactance: formulas for inductors and capacitors"
description: "Learn how to calculate inductive and capacitive reactance, work through examples at two frequencies, and take a short quiz with explained answers."
language: "en"
category: "physics"
published: "2026-12-10"
source_url: "https://www.tezzy.kz/blog/reaktivnoe-soprotivlenie-katushki-i-kondensatora"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["reactance", "how to calculate inductive and capacitive reactance", "inductive reactance formula", "capacitive reactance vs frequency", "angular frequency of alternating current"]
---

# Reactance: formulas for inductors and capacitors

Calculate inductive and capacitive reactance at one frequency, then see what happens to each when the frequency doubles.

The reactance of an ideal inductor is **X_L = ωL = 2πνL**, and that of a capacitor is **X_C = 1/(ωC) = 1/(2πνC)**. Both quantities are measured in ohms. If you increase the frequency while keeping L and C the same, inductive reactance increases and capacitive reactance decreases.

## Why does frequency affect the two reactances differently?

In an AC circuit, an ideal inductor and a capacitor periodically store energy and return it to the circuit. The opposition to alternating current they provide is called inductive or capacitive reactance, respectively.

**Inductor.** Frequency is a factor in the product X_L = ωL. If the inductance stays the same, reactance increases with frequency. At the same RMS voltage, the current through the inductor decreases.

**Capacitor.** Frequency is in the denominator of X_C = 1/(ωC). At the same capacitance, reactance decreases as frequency rises. If the voltage stays the same, the current through the capacitor increases.

In these formulas, L is inductance in henries, C is capacitance in farads, and ω is angular frequency in radians per second. If the problem gives the frequency ν in hertz, use **ω = 2πν**. If it’s already given in radians per second, substitute that value directly for ω.

## How do you calculate inductive and capacitive reactance?

### An inductor and a capacitor at 50 Hz

> **Example.**
>
> Find the reactance of an ideal inductor with an inductance of 0.1 H and of a capacitor with a capacitance of 10 µF at a frequency of 50 Hz.
>
> 1. Write the capacitance in farads. C = 10 µF = 10⁻⁵ F.
> 2. Find the angular frequency. ω = 2π · 50 = 100π rad/s.
> 3. For the inductor, multiply ω by the inductance. X_L = 100π · 0.1 = 10π Ω ≈ 31.4 Ω.
> 4. For the capacitor, calculate the product ωC and take its reciprocal. X_C = 1/(100π · 10⁻⁵) = 1000/π Ω ≈ 318.3 Ω.
>
> At 50 Hz, capacitive reactance is greater than inductive reactance.

### The same components at twice the frequency

> **Example.**
>
> The frequency doubles to 100 Hz. Now ω = 200π rad/s. Compare the new reactances with the previous ones.
>
> For the inductor, X_L = 200π · 0.1 = 20π Ω ≈ 62.8 Ω. For the capacitor, X_C = 1/(200π · 10⁻⁵) = 500/π Ω ≈ 159.2 Ω.
>
> The inductive reactance doubles and the capacitive reactance halves. Compare the exact values. 20π = 2 · 10π, and 500/π is half of 1000/π. If you double the already rounded value of 159.2 Ω, you get 318.4 Ω. The difference from 318.3 Ω comes from rounding.

![Graph of inductive and capacitive reactance with values marked at 50 and 100 Hz.](https://www.tezzy.kz/blog/figures/reaktivnoe-soprotivlenie/reactance-frequency.svg)

## How can you remember the formulas and avoid mistakes?

Before substituting the numbers, predict which reactance should rise and which should fall. When comparing reactances at different frequencies, check that L and C stay the same in both calculations.

> **Test trap.**
>
> First convert the frequency from hertz to rad/s using ω = 2πν. If the capacitance is given in microfarads, write it in farads. On your calculator, put the entire product ωC in parentheses. Otherwise, the calculator may divide before multiplying.

## Test yourself

### Test yourself

**1. The problem gives the frequency ν in hertz. How do you write the capacitive reactance?**

- A) 1/(νC)
- B) 2πνC
- C) 1/(2πνC)
- D) 2π/(νC)

<details><summary>Answer</summary>

**C) 1/(2πνC)** — First express ω in terms of ν. The denominator of X_C then becomes the product 2πνC.

</details>

**2. The inductor’s inductance doubles while the frequency stays the same. What happens to X_L?**

- A) It halves
- B) It doubles
- C) It quadruples
- D) It stays the same

<details><summary>Answer</summary>

**B) It doubles** — One factor in the product ωL doubles, so the result doubles too.

</details>

**3. What happens to X_L and X_C if the frequency is halved while L and C stay the same?**

- A) Both are halved
- B) Both double
- C) X_L is halved and X_C doubles
- D) X_L doubles and X_C is halved

<details><summary>Answer</summary>

**C) X_L is halved and X_C doubles** — For the inductor, ω is a factor in a product. For the capacitor, it’s in the denominator. That’s why the reactances change in opposite directions.

</details>

## How to study this topic in Tezzy

1. Open the [physics quizzes](https://www.tezzy.org/app) and choose the alternating current topic. Work with a sheet of paper handy. Next to each formula, write the units the frequency is given in and the units you converted the inductance or capacitance to.
2. If the answer differs from yours, open the AI feedback. Find the step where the solutions diverged and calculate again from there. This makes it easier to spot where you dropped a factor from the denominator, for example.
3. Open the [formula trainer](https://www.tezzy.org/app/drill) and complete a round of true-or-false cards. For each formula, double ω in your head and check which way the reactance changes. At the end of the round, review the cards you got wrong.

## What else should you know about this topic?

[The RMS value of alternating current](https://www.tezzy.kz/blog/deystvuyushchee-znachenie-peremennogo-toka), [self-induction](https://www.tezzy.kz/blog/eds-samoindukcii-formula-i-zadachi), the impedance of a series circuit, and [voltage resonance](https://www.tezzy.kz/blog/rezonans-napryazheniy-v-cepi-peremennogo-toka).

You can practice calculating reactance with a Tezzy quiz on the topic and use AI feedback to review your mistakes.

> **Study notes on this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) test specification, audio, and a quiz you can take right after reading.

## Frequently asked questions

**Can you plug a frequency in hertz into the reactance formulas?**

Yes, if you use the forms with 2πν. In formulas that use ω, convert the frequency to rad/s before substituting it.

**What happens to capacitive reactance when capacitance increases?**

At a fixed frequency, it decreases. For example, doubling the capacitance halves the reactance.

**Is inductive reactance always greater than capacitive reactance?**

Inductive and capacitive reactance depend on frequency, inductance, and capacitance. To compare them, calculate both at the same frequency.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/reaktivnoe-soprotivlenie-katushki-i-kondensatora). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
