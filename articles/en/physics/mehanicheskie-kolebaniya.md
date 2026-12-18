---
id: "mehanicheskie-kolebaniya"
title: "Mechanical oscillations: pendulums, period, and frequency"
description: "Mechanical oscillations explained simply: period, frequency, formulas for simple pendulums and mass–spring systems, and two worked problems."
language: "en"
category: "physics"
published: "2026-10-18"
source_url: "https://www.tezzy.kz/blog/mehanicheskie-kolebaniya-fizika"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["mechanical oscillations", "oscillations in physics", "harmonic oscillations", "period of a pendulum", "pendulum period formula", "mechanical oscillation practice problems"]
---

# Mechanical oscillations: pendulums, period, and frequency

Learn what period and frequency mean, how to choose the right pendulum formula, and how to check your calculations with two problems.

**Mechanical oscillations** are motions that repeat exactly or approximately at regular intervals as an object moves away from its equilibrium position and returns to it. To describe this kind of motion, you usually need to distinguish between amplitude, period, and frequency. For a pendulum, you also need to choose the right formula for the period.

Picture a swing in a park in autumn. One complete oscillation ends when the seat returns to its original state, moving in the same direction. Its first pass through the lowest point is only part of the cycle. Half the problems hinge on this detail. Count only complete cycles.

## What are the period and frequency of an oscillation?

**The period T** is the time it takes to complete one full oscillation. If a system completes N full oscillations in time t, then:

T = t/N

**The frequency ν** is the number of full oscillations per unit of time:

ν = N/t = 1/T

Period is measured in seconds and frequency in hertz. These quantities are reciprocals. A longer period means each cycle takes longer, so there are fewer cycles in the same amount of time. Angular frequency is related to them by the formula ω = 2πν = 2π/T.

> **Common test mistake.**
>
> An object passes through its equilibrium position twice per period. So you can’t automatically substitute the number of times it passes through that position for the number of complete oscillations N.

If you’re working with motion graphs, first review how to read position, velocity, and time in [kinematics](https://www.tezzy.kz/blog/kinematika-formuly-po-fizike). The time between two consecutive peaks of the same height on a position graph gives one full period.

## What are harmonic oscillations?

**Harmonic oscillations** follow a sine or cosine function with constant amplitude and frequency. One way to write this is:

x = A cos(ωt + φ₀)

Here A is the greatest magnitude of the displacement, and ω, the coefficient of time, is the angular frequency. Read the formula literally. If the coefficient of t is 20, it represents 20 rad/s, as opposed to 20 Hz.

Imagine the shadow cast onto a straight line by a point moving at a constant speed around a circle. The shadow moves left and right, slows down near the ends, and moves fastest through the middle. So the distance traveled in this kind of problem isn’t proportional to the time elapsed.

> Amplitude answers “how far,” period answers “how long,” and frequency answers “how often.”

## What determines the period of a pendulum?

For a **simple pendulum** at small angles of displacement, use:

T = 2π√(l/g)

The period depends on the length of the string l and the acceleration due to gravity g, and is independent of the mass of the bob. Quadrupling the length doubles the period, so remember to take the square root.

For a **mass–spring system**, use a different formula:

T = 2π√(m/k)

Here m is the mass of the attached object and k is the spring constant. A larger mass makes the system oscillate more slowly, and a stiffer spring makes the period shorter. The relationship between restoring force and displacement is easier to understand after studying [Newton’s laws](https://www.tezzy.kz/blog/zakony-nyutona-prostymi-slovami).

> **Common test mistake.**
>
> Keep the two models separate. The simple pendulum formula excludes mass, and the mass–spring formula excludes the acceleration due to gravity.

## How do you solve pendulum period problems?

First identify what the problem gives you: a cycle count, a string, or a spring. Then convert the quantities to SI units, write down the formula you need, and only then substitute the numbers.

### Problem 1. Period and number of oscillations

A pendulum completes 30 full oscillations in 15 s. Let’s find the period and then check the frequency.

> **Example.**
>
> Given: N = 30, t = 15 s.
>
> T = t/N = 15/30 = 0.5 s.
>
> Check: ν = 1/T = 1/0.5 = 2 Hz. In 15 s, there are N = νt = 2 · 15 = 30 oscillations.
>
> **Answer:** T = 0.5 s.

### Problem 2. Period of a mass–spring system

An object with a mass of 400 g oscillates on a spring with a spring constant of 40 N/m. Use π = 3.14.

> **Example.**
>
> First convert the mass: 400 g = 0.4 kg.
>
> T = 2π√(m/k) = 2 · 3.14 · √(0.4/40).
>
> 0.4/40 = 0.01, and √0.01 = 0.1.
>
> T = 2 · 3.14 · 0.1 = 0.628 s ≈ 0.63 s.
>
> **Answer:** T ≈ 0.63 s.

In both problems, check whether the calculation makes sense. In the first, the answer should be shorter than the total time. In the second, converting the mass to kilograms gives the ratio under the square root the correct units.

## How can you remember the formulas without mixing them up?

Put the formulas in a short, three-line list:

- counting cycles: T = t/N;
- string: T = 2π√(l/g);
- spring: T = 2π√(m/k).

Under each line, write in words what makes the period longer. For the string, it’s the length, and for the spring, it’s the mass. The quantities in the denominators have the opposite effect. Then cover the formulas and use this reasoning to reconstruct them. This approach is similar to [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie), and you can use the [Feynman technique](https://www.tezzy.kz/blog/metod-feynmana-dlya-zapominaniya) to explain the list in your own words.

> **Tip.**
>
> In UNT (ENT) questions, it’s especially easy to forget the square root or mix up ν and ω. After calculating, check the unit of your answer and explain in words whether the system should oscillate faster or slower.

## Mini quiz: check your understanding

### Test yourself

**1. A pendulum completed 20 full oscillations in 4 s. What is its period?**

- A) 5 s
- B) 0.2 s
- C) 4 s
- D) 80 s

<details><summary>Answer</summary>

**B) 0.2 s** — T = t/N = 4/20 = 0.2 s.

</details>

**2. The period is 0.2 s. How many full oscillations will occur in 4 s?**

- A) 0.05
- B) 5
- C) 20
- D) 40

<details><summary>Answer</summary>

**C) 20** — N = t/T = 4/0.2 = 20.

</details>

**3. What happens to the period of a simple pendulum if the length of the string is quadrupled?**

- A) It becomes one-quarter as long
- B) It stays the same
- C) It doubles
- D) It quadruples

<details><summary>Answer</summary>

**C) It doubles** — In the formula T = 2π√(l/g), the length is under the square root, and √4 = 2.

</details>

**4. Which quantity has no effect on the period of a simple pendulum at small angles?**

- A) The length of the string
- B) The acceleration due to gravity
- C) The mass of the bob
- D) The ratio l/g

<details><summary>Answer</summary>

**C) The mass of the bob** — Mass does not appear in the formula T = 2π√(l/g).

</details>

## What else should you know about this topic?

Related topics include graphs of position, velocity, and acceleration, the distance traveled over a fraction of a period, energy transformations, damped and forced oscillations, resonance, and similarities between mechanical and electromagnetic oscillations. After that, move on to [waves and sound](https://www.tezzy.kz/blog/mehanicheskie-volny-fizika).

In Tezzy, you can take tests on a single topic and get an AI explanation for each question with a formula, a hint, and a full solution.

> **Study notes on this topic** — [Tezzy](https://www.tezzy.kz/konspekty) covers the topic according to the UNT exam specifications, with audio and a test right after the reading.

## Frequently asked questions

**What are mechanical oscillations?**

They are motions that repeat exactly or approximately at regular intervals. The object moves back and forth around its equilibrium position.

**How do you find the period of a pendulum?**

If you know the time and the number of full oscillations, use T = t/N. For a simple pendulum at small angles, use T = 2π√(l/g). For a mass–spring system, use T = 2π√(m/k).

**What determines the period of a simple pendulum?**

In the small-angle model, the period depends on the length of the string and the acceleration due to gravity. It is independent of the mass of the bob.

**How are period and frequency related?**

They are reciprocals: ν = 1/T. The longer the period, the fewer full oscillations the system completes per unit of time.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/mehanicheskie-kolebaniya-fizika). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
