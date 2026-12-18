---
id: "elektromagnitnaya-indukciya"
title: "Electromagnetic induction: Faraday’s law and Lenz’s law"
description: "Electromagnetic induction explained simply: Faraday’s experiment, magnetic flux, Lenz’s law, and two problems with step-by-step solutions."
language: "en"
category: "physics"
published: "2026-10-02"
source_url: "https://www.tezzy.kz/blog/elektromagnitnaya-indukciya"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["electromagnetic induction", "Faraday’s law", "Lenz’s law", "electromagnetic induction formula", "electromagnetic induction explained", "electromagnetic induction in generators"]
---

# Electromagnetic induction: Faraday’s law and Lenz’s law

Why does a moving magnet create a current in a coil? Explore Faraday’s law and Lenz’s law, then work through two problems.

Move a magnet toward a coil connected to a galvanometer and the needle deflects. Stop the magnet and the needle returns to zero. **Electromagnetic induction** occurs when the magnetic flux through the circuit changes. Having a magnet nearby is not enough.

This is how Michael Faraday saw that moving a magnet could produce an electrical effect without direct contact. In 1831, he discovered the phenomenon that makes generators work by converting mechanical motion into electrical energy.

## What is electromagnetic induction in simple terms?

Electromagnetic induction is the appearance of an induced current in a closed conducting circuit when the magnetic flux through it changes. An induced electromotive force (EMF) appears in an open circuit, but no current flows because charges need a closed path.

Magnetic flux measures how much of the magnetic field passes through the area of the loop:

**Φ = BS cos α**

Here B is the magnetic flux density, S is the area of the loop, and α is the angle between the field and the normal, the line perpendicular to the plane of the loop. Flux Φ is measured in webers, Wb.

You can change the flux in three ways: change the field, the area within the field, or the position of the loop. That is why the galvanometer needle deflects when the magnet moves relative to the coil and stays at zero when everything is stationary.

To review the direction of the magnetic field first, see the guide to the [Ampère force and Lorentz force](https://www.tezzy.kz/blog/sila-lorenca-formula).

## How does Faraday’s law work?

For a coil, Faraday’s law is written as:

**ℰᵢ = −NΔΦ/Δt**

N is the number of turns, ΔΦ is the change in flux through one turn, and Δt is the time over which the change occurs. A faster change in flux and a greater number of turns both increase the magnitude of the EMF.

The minus sign in the formula does not mean “negative voltage” in every problem. It indicates direction: the induced current opposes the change that produced it. This is how Faraday’s law relates to Lenz’s law.

> **Example.**
>
> **Problem 1.** The flux through each turn of a 400-turn coil increases from 0 to 6 mWb in 2 s. Find the magnitude of the EMF.
>
> Convert the flux: 6 mWb = 6 · 10⁻³ Wb.
>
> Magnitude of the EMF: |ℰᵢ| = N|ΔΦ|/Δt = 400 · 6 · 10⁻³ / 2 = 1.2 V.
>
> **Answer: 1.2 V.** Check: 400 · 0.006 = 2.4, and 2.4 / 2 = 1.2.

A common mistake here is to look for the highest flux. The EMF depends on the slope of the Φ(t) graph. A horizontal segment gives zero EMF even when the flux is high.

## How do you use Lenz’s law to find the direction of the current?

**Lenz’s law:** the magnetic field of the induced current opposes the change in magnetic flux that caused the current. The important word is *change*: the induced field does not necessarily oppose the external field itself.

Follow three steps:

1. Identify the direction of the external field through the loop.
2. Decide whether the flux is increasing or decreasing.
3. If the flux is increasing, the induced field points opposite to the external field. If it is decreasing, the induced field points in the same direction. Then use the right-hand screw rule to find the direction of the current.

When the north pole of a magnet approaches a closed ring, the flux increases. The ring produces a field that opposes this increase, so the side facing the magnet also becomes a north pole and the ring is repelled. As the magnet moves away, the current reverses direction.

> **Common test trap.**
>
> The field of the induced current does not “always oppose the magnet.” It opposes the **change in flux**. When the flux decreases, the induced field reinforces the existing field.

## How do you solve problems using Faraday’s law?

First, write down whether the given flux is for one turn or the whole coil. Then convert mWb to Wb, find the change in flux, and only then multiply by the number of turns.

> **Example.**
>
> **Problem 2.** The same 400-turn coil has a flux of 6 mWb through each turn. The flux then decreases uniformly to zero in 1 s. Find the magnitude of the EMF.
>
> Change in flux: |ΔΦ| = |0 − 6 · 10⁻³| = 6 · 10⁻³ Wb.
>
> Magnitude of the EMF: |ℰᵢ| = 400 · 6 · 10⁻³ / 1 = 2.4 V.
>
> **Answer: 2.4 V.** The change in flux is the same, but it takes half as long, so the EMF is twice as large as in the first problem.

If the problem asks for the current after you find the EMF, use the resistance of the closed circuit. [Ohm’s law](https://www.tezzy.kz/blog/zakon-oma-formula) will help here.

## How can you remember Faraday’s law and Lenz’s law?

Remember this short sequence: **flux changes → EMF appears → circuit is closed → current flows → its field opposes the change**. Faraday’s law answers “How large is the EMF?” and Lenz’s law answers “Which way does the current flow?”

You can think of the coil as stubborn: it tries to keep the flux as it was instead of cancelling out the magnetic field. This idea connects the topic to the [law of conservation of energy](https://www.tezzy.kz/blog/zakon-sohraneniya-impulsa).

## Where will you encounter electromagnetic induction next?

Generators and transformers work on this principle, which also relates to self-induction and mutual induction.

> **Tip.**
>
> On the UNT (ENT), pay particular attention to the units of flux, the number of turns, and the sign of the change in problems on this topic. In Tezzy, you can take a test on a single topic and get an AI explanation for each answer.

## Mini-quiz: check your understanding

### Test yourself

**1. When does an induced EMF appear in a stationary coil?**

- A) When the magnetic flux is constant
- B) When the magnetic flux through the coil changes
- C) Only when the coil is heated
- D) Whenever there is a magnet nearby

<details><summary>Answer</summary>

**B) When the magnetic flux through the coil changes** — Faraday’s law relates EMF to the rate of change of flux.

</details>

**2. The flux through a turn stays constant. What is the induced EMF?**

- A) Zero
- B) The maximum flux
- C) The number of turns
- D) The resistance of the circuit

<details><summary>Answer</summary>

**A) Zero** — When ΔΦ = 0, the formula gives ℰᵢ = 0.

</details>

**3. The external magnetic flux through a ring is decreasing. Which way does the field of the induced current point?**

- A) Always opposite to the external field
- B) In the same direction as the external field, to oppose the decrease in flux
- C) Perpendicular to the external field
- D) It is impossible to determine the direction

<details><summary>Answer</summary>

**B) In the same direction as the external field, to oppose the decrease in flux** — Lenz’s law says the field opposes the change, which in this case is a decrease.

</details>

**4. A flux of 6 mWb through each of 400 turns decreases to zero in 1 s. What is the magnitude of the EMF?**

- A) 0.4 V
- B) 1.2 V
- C) 2.4 V
- D) 6 V

<details><summary>Answer</summary>

**C) 2.4 V** — 400 · 6 · 10⁻³ / 1 = 2.4 V.

</details>

## What else should you know about this topic?

Moving conductors, self-induction and inductance, magnetic field energy, eddy currents, generators, motors, and transformers. Tezzy offers tests on the topic with AI explanations of the solutions.

> **Study notes** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT specification, audio, and a test right after the reading.

## Frequently asked questions

**What is electromagnetic induction in simple terms?**

It is the appearance of an induced current in a closed conducting circuit when the magnetic flux through it changes. If the circuit is open, an EMF appears but no current flows.

**Who discovered electromagnetic induction?**

Michael Faraday discovered it in 1831. His experiment showed that a current appears while the magnetic flux is changing. The magnet’s presence alone is not enough.

**How is Faraday’s law written?**

For a coil, the law is written as ℰᵢ = −NΔΦ/Δt. The magnitude of the EMF depends on the number of turns and the rate of change of magnetic flux.

**What does Lenz’s law determine?**

It determines the direction of the induced current. The magnetic field created by the current opposes the change in flux that caused it.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/elektromagnitnaya-indukciya). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
