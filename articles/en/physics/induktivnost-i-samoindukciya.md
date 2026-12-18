---
id: "induktivnost-i-samoindukciya"
title: "Self-induced EMF: the formula using inductance and current change"
description: "Use inductance and current change to calculate self-induced EMF. Learn how to find the sign of the EMF and determine inductance from the slope of a graph."
language: "en"
category: "physics"
published: "2026-12-03"
source_url: "https://www.tezzy.kz/blog/eds-samoindukcii-formula-i-zadachi"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["self-induced EMF formula", "self-induced EMF practice problems", "coil inductance from a graph", "sign of self-induced EMF", "how to calculate self-induced EMF"]
---

# Self-induced EMF: the formula using inductance and current change

Find the EMF from the change in current, determine the inductance from a graph, and check the sign of your answer as the current rises and falls.

When inductance is constant, calculate the self-induced EMF using the formula ℰₛᵢ = −LΔI/Δt. Divide the change in current by the time, multiply by the inductance, and reverse the sign. If the direction of the current is taken as positive, the EMF is negative as the current rises and positive as it falls.

## Where does the formula for self-induced EMF come from?

**Self-induction** occurs when a change in current in a circuit induces an EMF in that same circuit. The current in a coil produces magnetic flux through its turns. When inductance is constant, the total flux linkage is given by **Φ = LI**, where Φ is the sum of the flux through all the turns.

Faraday’s law says that EMF depends on how quickly the flux changes. In a coil with constant inductance, the change in total flux linkage is proportional to the change in current. That is why the self-induction formula multiplies the rate of change of current by L, with the minus sign expressing Lenz’s law. Read more about the link between flux and EMF in the article on [electromagnetic induction](https://www.tezzy.kz/blog/elektromagnitnaya-indukciya).

- **L** is inductance, measured in henries (H).
- **ΔI** is the change in current, measured in amperes (A). Subtract the initial value from the final value.
- **Δt** is the duration of the chosen interval, measured in seconds (s).
- **ℰₛᵢ** is the self-induced EMF, measured in volts (V).

If the current changes at a steady rate, the EMF is constant throughout the interval. If the rate varies, calculating from two current values gives the average EMF over the chosen interval.

## How do you solve self-induced EMF problems?

### Find the EMF from the change in current

> **Example.**
>
> In a coil with an inductance of 0.2 H, the current falls steadily from 5 to 1 A in 0.1 s. Find the self-induced EMF. Take the direction of the current as positive.
>
> Subtract the initial current from the final current. ΔI = 1 − 5 = −4 A. Divide the change in current by the time. ΔI/Δt = −4/0.1 = −40 A/s. Now multiply the slope by −L. This gives ℰₛᵢ = −0.2 · (−40) = +8 V.
>
> **Answer — +8 V.** The EMF points in the same direction as the decreasing current.

### Find inductance from the slope of a current graph

On an I(t) graph, time is on the horizontal axis and current is on the vertical axis. Choose two points on the same sloping segment. You can read the slope in the same way on [kinematics graphs](https://www.tezzy.kz/blog/kinematika-formuly-po-fizike).

![Graph of a rising current with the changes in current and time marked.](https://www.tezzy.kz/blog/figures/induktivnost-i-samoindukciya/tok-naklon.svg)

> **Example.**
>
> The graph shows that the current rises steadily from 0 to 4 A in 0.2 s. The magnitude of the self-induced EMF on this segment is 2 V. Find the coil’s inductance.
>
> | Time t, s | 0 | 0.2 |
> | --- | --- | --- |
> | Current I, A | 0 | 4 |
>
> The slope of the segment is (4 − 0)/0.2 = 20 A/s. Divide the magnitude of the EMF by the magnitude of the slope. This gives L = 2/20 = 0.1 H. To check the sign, substitute the result into the original formula. With the direction of the current taken as positive, ℰₛᵢ = −0.1 · 20 = −2 V.
>
> **Answer — 0.1 H.**

## How do you remember the sign and avoid mistakes?

Trace the graph with your finger from left to right. An upward slope means negative EMF, a downward slope means positive EMF, and a horizontal line means zero EMF. This shortcut works when the direction of the current is taken as positive.

![The sign of the EMF on three segments of a current graph.](https://www.tezzy.kz/blog/figures/induktivnost-i-samoindukciya/znak-eds.svg)

> **Common test trap.**
>
> Subtract the current values in the order “final minus initial.” A falling current gives a negative change, so the minus sign in the formula makes the EMF positive. If the question asks for the magnitude of the EMF, write |ℰₛᵢ|. Before substituting, check that time is in seconds and inductance is in henries.

## Where else does self-induction come up?

Imagine two identical lamps in parallel branches with equal resistances. One lamp is connected in series with a coil and the other with a rheostat. When the circuit is switched on, the coil’s EMF opposes the rising current, so the lamp in that branch lights up later. To review how current creates a field around a conductor, read the article on [magnetic fields](https://www.tezzy.kz/blog/sila-lorenca-formula).

## Can you solve these without a hint?

### Check your understanding

**1. The current in a coil rises steadily, and its direction is taken as positive. What is the sign of the self-induced EMF?**

- A) Positive
- B) Negative
- C) The EMF is zero

<details><summary>Answer</summary>

**B) Negative** — As the current rises, ΔI > 0. The minus sign in the formula makes the EMF negative.

</details>

**2. What is the self-induced EMF on a horizontal segment of an I(t) graph where the current is nonzero?**

- A) It equals the current on that segment
- B) It is zero
- C) It depends on the duration of the segment

<details><summary>Answer</summary>

**B) It is zero** — The current is constant, so ΔI = 0 and the EMF is zero.

</details>

**3. In the formula ℰₛᵢ = −LΔI/Δt, the slope ΔI/Δt is nonzero. How do you find L from the magnitudes of the EMF and the slope?**

- A) Divide the magnitude of the EMF by the magnitude of the slope
- B) Divide the magnitude of the slope by the magnitude of the EMF
- C) Multiply the magnitude of the EMF by the magnitude of the slope

<details><summary>Answer</summary>

**A) Divide the magnitude of the EMF by the magnitude of the slope** — The magnitude of the EMF equals L times the magnitude of the slope. To find L, divide that product by the magnitude of the slope.

</details>

## How to study this topic in Tezzy

1. Open the [tests in Tezzy](https://www.tezzy.org/app) and choose a physics topic. Before looking at the choices, write down the change in current and the duration of the interval. Predict the sign of the EMF so you can check it after calculating.
2. After the test, open the AI explanations for the questions you got wrong. Check which two points were taken from the graph and the order in which their values were subtracted.
3. Practice writing the formula in the [formula drill](https://www.tezzy.org/app/drill) with true-or-false cards. As you check each card, say where the minus sign comes from. After the round, go back to the problem where you mixed up the sign and check the direction of the EMF yourself.

## What else is worth knowing about this topic?

Energy stored in a magnetic field, the inductance of a long solenoid, and mutual induction. To practice self-induction, take topic tests with AI explanations in Tezzy.

> **Study notes on this topic** — [Tezzy](https://www.tezzy.kz/konspekty) covers this topic from the UNT (ENT) specifications, with audio and a test right after the reading.

## Frequently asked questions

**What formula gives the self-induced EMF?**

For constant inductance, use ℰₛᵢ = −LΔI/Δt. Here L is the inductance, and ΔI is the change in current over time Δt.

**How do you determine the sign of the self-induced EMF?**

If the positive direction is the direction of the current, the sign of the EMF is opposite to the sign of the change in current. It is negative when the current rises and positive when it falls.

**How do you find inductance from a current graph?**

On a straight sloping segment, divide the change in current by the duration of that segment. Divide the known magnitude of the self-induced EMF by the magnitude of the slope you found.

**What is the self-induced EMF when the current is constant?**

When the current stays constant, the EMF is zero because ΔI = 0.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/eds-samoindukcii-formula-i-zadachi). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
