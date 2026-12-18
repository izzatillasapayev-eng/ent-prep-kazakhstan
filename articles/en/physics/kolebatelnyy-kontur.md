---
id: "kolebatelnyy-kontur"
title: "LC circuits: electromagnetic oscillations and Thomson's formula"
description: "LC circuits in simple terms: what they contain, how energy changes form, and how to use Thomson's formula to solve problems about the period."
language: "en"
category: "physics"
published: "2026-08-22"
source_url: "https://www.tezzy.kz/blog/kolebatelnyy-kontur"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["LC circuit", "Thomson's formula", "LC circuits grade 11 physics", "how an LC circuit works", "alternating current", "Thomson's formula practice problems"]
---

# LC circuits: electromagnetic oscillations and Thomson's formula

See how the inductor and capacitor exchange energy, what Thomson's formula tells you, and how to get the units right.

An LC circuit is a closed circuit made up of a capacitor and an inductor, in which energy alternates between electric and magnetic forms. In the ideal model, there are no losses, so the process repeats. The charge decreases, the current increases, and then the process reverses.

Imagine two piggy banks. The capacitor stores energy in its electric field, and the inductor stores energy in its magnetic field. The circuit transfers the energy it already has between these two forms without creating new energy.

## What is an LC circuit and what is it made of?

The simplest LC circuit consists of a capacitor with capacitance C and an inductor with inductance L. When the capacitor is charged, the system already has an initial store of energy. Once the circuit is closed, the capacitor discharges through the inductor, but self-induction keeps the current from rising instantly.

When the capacitor is fully discharged, the magnitude of the current is at its maximum. The current then charges the capacitor again with the opposite polarity, and the cycle repeats. This is similar to [mechanical oscillations](https://www.tezzy.kz/blog/mehanicheskie-kolebaniya-fizika), where energy also keeps changing form.

**An ideal LC circuit** has R = 0. No energy is lost, and radiation is neglected. A real circuit has resistance, so the amplitude gradually decreases and some of the energy becomes internal energy in the wires.

> **Tip: Draw the circuit in three frames.**
>
> Draw three states: “capacitor charged, current zero,” “capacitor discharged, current at its maximum,” and “capacitor charged with the opposite polarity, current zero again.” This sequence shows how the circuit works better than a single still drawing.

## How does Thomson's formula work for an LC circuit?

The period of free oscillations in an ideal LC circuit is given by **Thomson's formula**:

**T = 2π√(LC)**

Here T is the period in seconds, L is the inductance in henries, and C is the capacitance in farads. The natural frequency is:

**ν₀ = 1/(2π√(LC)) = 1/T**

You can see the relationship without doing any calculations. Increasing L or C makes the period longer and the frequency lower. The relationship involves a square root. For example, quadrupling the capacitance doubles the period instead of quadrupling it.

Convert your values to SI units before plugging them in. Watch out especially for microfarads and millihenries: 1 µF = 10⁻⁶ F, 1 mH = 10⁻³ H.

> **Example: Problem 1, finding the period.**
>
> A circuit has an inductor with L = 0.1 H and a capacitor with C = 10 µF. Find the period.
>
> Convert the capacitance: C = 10 · 10⁻⁶ F = 10⁻⁵ F.
>
> Substitute: T = 2π√(0.1 · 10⁻⁵) = 2π√(10⁻⁶) = 2π · 10⁻³ s.
>
> Using π ≈ 3.14 gives T ≈ 6.28 · 10⁻³ s = 6.28 ms.
>
> **Answer: 6.28 ms.**

> **Example: Problem 2, how the period changes.**
>
> The capacitance increases by a factor of 9, and the inductance decreases by a factor of 4.
>
> Compare the products: (L₂C₂)/(L₁C₁) = 9/4.
>
> Take the square root: T₂/T₁ = √(9/4) = 3/2 = 1.5.
>
> **Answer: The period increases by a factor of 1.5.** The frequency decreases by a factor of 1.5.

## How do you remember Thomson's formula and keep track of the square root?

Remember the short phrase **“two pi, square root, L and C.”** Then draw two arrows from the product LC:

- to the period T, which increases with LC
- to the frequency ν₀, which decreases as LC increases

Another way to remember is to think of a mass on a spring. The inductance L is like the mass. The greater the inductance, the more the circuit resists changes in current. If oscillations still feel unclear, review [period and frequency](https://www.tezzy.kz/blog/mehanicheskie-volny-fizika) first, then come back to the circuit.

> **Test trap: A common mistake.**
>
> Don't plug in 10 µF as the number 10, and remember the square root. First convert the quantities to henries and farads, then calculate LC, take the square root, and only then multiply by 2π.

## Where does this topic come up later?

Free oscillations explain the circuit's natural rhythm, while **alternating current** is linked to forced electromagnetic oscillations driven by an external periodic electromotive force (EMF). You'll use this idea when studying resonance, generators, and transformers. Review how EMF arises in the article on [electromagnetic induction](https://www.tezzy.kz/blog/elektromagnitnaya-indukciya) and how to do circuit calculations in the guide to [Ohm's law](https://www.tezzy.kz/blog/zakon-oma-formula).

> **Tip.**
>
> In Tezzy, you can take tests on this topic and open the AI explanation when your answer doesn't match. It shows the formula, how to plug in the values, and how to rule out incorrect choices.

## Mini-quiz

### Check your understanding

**1. What components make up the simplest LC circuit?**

- A) Two resistors
- B) A capacitor and an inductor
- C) A generator and a transformer
- D) An ammeter and a voltmeter

<details><summary>Answer</summary>

**B) A capacitor and an inductor** — The capacitor has capacitance C, and the inductor has inductance L.

</details>

**2. What happens to the period if the capacitance is quadrupled and L stays the same?**

- A) It decreases by a factor of 4
- B) It increases by a factor of 4
- C) It doubles
- D) It stays the same

<details><summary>Answer</summary>

**C) It doubles** — T₂/T₁ = √(C₂/C₁) = √4 = 2.

</details>

**3. A circuit has L = 0.1 H and C = 10 µF. What is its period?**

- A) 0.628 ms
- B) 6.28 ms
- C) 62.8 ms
- D) 628 ms

<details><summary>Answer</summary>

**B) 6.28 ms** — C = 10⁻⁵ F, so T = 2π√(0.1 · 10⁻⁵) = 2π · 10⁻³ s ≈ 6.28 ms.

</details>

## What else should you know about this topic?

Next, study charge and current graphs, conservation of energy, RMS values in alternating-current circuits, opposition to current in an RLC circuit, voltage resonance, generators, transformers, and electrical power transmission.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) exam specification, audio, and a test you can take right after reading.

## Frequently asked questions

**What is an LC circuit?**

It's a closed circuit made up of a capacitor with capacitance C and an inductor with inductance L, in which free electromagnetic oscillations can occur.

**What is an LC circuit made of?**

The simplest LC circuit consists of a capacitor and an inductor connected in a closed circuit.

**How do you write Thomson's formula?**

The period of free oscillations in an ideal LC circuit is T = 2π√(LC), where L is measured in henries, C in farads, and T in seconds.

**How do you find the frequency of an LC circuit?**

Use ν₀ = 1/(2π√(LC)) to find the natural frequency, or take the reciprocal of the period: ν₀ = 1/T.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kolebatelnyy-kontur). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
