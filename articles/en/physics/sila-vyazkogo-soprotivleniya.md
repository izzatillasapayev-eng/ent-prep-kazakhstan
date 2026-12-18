---
id: "sila-vyazkogo-soprotivleniya"
title: "Viscous drag: Stokes' law and the speed of a falling sphere"
description: "Stokes' law for a sphere: when it applies and how to calculate viscous drag and terminal velocity in a liquid. Two worked problems."
language: "en"
category: "physics"
published: "2026-12-04"
source_url: "https://www.tezzy.kz/blog/sila-vyazkogo-soprotivleniya"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["Stokes' law for a sphere", "how to find terminal velocity of a sphere in a liquid", "viscous drag force", "speed of a falling sphere in a liquid", "conditions for Stokes' law"]
---

# Viscous drag: Stokes' law and the speed of a falling sphere

How to calculate drag in a liquid using Stokes' law and find the speed at which a sphere falls steadily. Two worked problems and a short quiz.

Stokes' law gives the viscous drag on a sphere as F_сопр = 6πηrv. It applies when a small sphere moves slowly through a viscous liquid far from the container walls. To find the terminal velocity of a falling sphere, set the force of gravity equal to the sum of buoyancy and drag.

Imagine filming a sphere falling through a liquid through the glass wall of its container in a school experiment. Just after you release it, the sphere speeds up. Later, it covers roughly equal distances in equal time intervals. This part of the recording shows that the speed has nearly levelled off.

## How do you calculate viscous drag using Stokes' law?

**F_сопр = 6πηrv**

Here F_сопр is the magnitude of the drag force in newtons, η is the dynamic viscosity in Pa·s, r is the radius of the sphere in metres, and v is its speed relative to the liquid in m/s. If the liquid is at rest, you can measure v relative to the container. If the sphere moves downward relative to the liquid, drag acts upward.

As the sphere moves, layers of liquid near it shift relative to one another. Viscosity measures how strongly the liquid resists this movement. In the Stokes flow regime, doubling the speed of the same sphere also doubles the drag force. At a fixed speed and viscosity, drag is proportional to the radius.

![Graph of drag force versus speed at constant radius and viscosity.](https://www.tezzy.kz/blog/figures/sila-vyazkogo-soprotivleniya/stokes-graph.svg)

> **Example: Calculating the force at a given speed.**
>
> A small sphere with a radius of 1 mm falls at 4 mm/s through a stationary liquid with a dynamic viscosity of 1 Pa·s. The sphere moves slowly and far from the walls. Find the magnitude and direction of the drag force.
>
> 1. Convert the radius and speed to SI units. This gives r = 10⁻³ m, v = 0.004 m/s.
> 2. Substitute them into Stokes' law. F_сопр = 6π · 1 · 10⁻³ · 0.004 N = 24π · 10⁻⁶ N ≈ 7.54 · 10⁻⁵ N.
>
> **Answer.** About 7.54 · 10⁻⁵ N, upward.

## How do you find the terminal velocity of a sphere in a liquid?

Three forces act on a sinking sphere. Gravity mg acts downward, while buoyancy F_A and drag act upward. If you release the sphere from rest, it speeds up at first. As it speeds up, drag increases and acceleration approaches zero.

At terminal velocity, **mg = F_A + 6πηrv**. The sphere keeps falling at a constant speed. To review where the upward buoyant force comes from, reread the explanation of [Archimedes' principle](https://www.tezzy.kz/blog/zakon-arhimeda). To review when acceleration is zero, revisit the condition for [balanced forces](https://www.tezzy.kz/blog/zakony-nyutona-prostymi-slovami).

![Directions of the forces and velocity when a sphere falls at terminal velocity.](https://www.tezzy.kz/blog/figures/sila-vyazkogo-soprotivleniya/force-balance.svg)

If the sphere is fully submerged, the same volume appears in the expressions for gravity and buoyancy. Subtract buoyancy from gravity to get the difference in densities multiplied by the sphere's volume and g. Volume is proportional to r³, and the drag formula has a factor of r, so r² remains in the velocity formula.

**v_уст = 2r²(ρ_т − ρ_ж)g / (9η)**

Here ρ_т is the density of the sphere and ρ_ж is the density of the liquid, both in kg/m³. Substitute g from the problem in m/s² to get the speed in m/s. In this form, the formula applies to a sphere denser than the liquid as it falls under the same Stokes flow conditions.

> **Example: Calculating terminal velocity.**
>
> Suppose the same sphere, with a radius of 1 mm and a density of 2700 kg/m³, is fully submerged in a liquid with a density of 900 kg/m³. The liquid has a dynamic viscosity of 1 Pa·s. The sphere moves in the Stokes flow regime. Find its terminal velocity when g = 10 m/s².
>
> 1. Square the radius in metres. This gives r² = 10⁻⁶ m².
> 2. Find the difference in densities. It is 2700 − 900 = 1800 kg/m³.
> 3. Substitute the values. v_уст = (2 · 10⁻⁶ · 1800 · 10) / (9 · 1) = 0.004 m/s.
>
> **Answer.** 0.004 m/s, or 4 mm/s, downward.

## How can you remember the formulas and avoid mistakes?

Write “speed is given” next to the force formula and “forces are balanced” next to the terminal velocity formula. If two problems compare spheres at the same given speed, pay attention to the factor r. If they compare terminal velocities, look for r² and check that both spheres are still moving in the Stokes flow regime.

> **Common test trap.**
>
> - If the problem gives the diameter, halve it first. Then convert the radius to metres and the speed to m/s.
> - When calculating terminal velocity, include both upward forces. The numerator should contain the difference between the densities of the sphere and the liquid.
> - Use the arrows in your diagram to check which way the sphere moves and which way drag acts. During a steady fall, drag still acts upward.

## Where is terminal velocity useful?

In a falling-sphere viscometer, you measure how long the sphere takes to travel between marks, then use the terminal velocity to find the liquid's viscosity. If you watch a recording of the experiment, compare frames at equal time intervals after the sphere has finished speeding up. You can review the relationship between displacement, time, and speed in the guide to [kinematics](https://www.tezzy.kz/blog/kinematika-formuly-po-fizike).

## Short quiz

### Check your understanding

**1. The sphere's speed relative to the liquid doubled. The radius and viscosity stayed the same, and Stokes' law still applies. How did the drag force change?**

- A) It stayed the same
- B) It doubled
- C) It quadrupled
- D) It halved

<details><summary>Answer</summary>

**B) It doubled** — In F_сопр = 6πηrv, speed is raised to the first power.

</details>

**2. How do you find the magnitude of drag when a sphere is falling at terminal velocity?**

- A) Subtract buoyancy from gravity
- B) Add gravity and buoyancy
- C) Subtract gravity from buoyancy
- D) Set drag equal to gravity

<details><summary>Answer</summary>

**A) Subtract buoyancy from gravity** — Buoyancy and drag act upward. Together they balance gravity.

</details>

**3. How does terminal velocity change if the sphere's radius doubles while the densities and viscosity stay the same? The motion is still in the Stokes flow regime.**

- A) It doubles
- B) It halves
- C) It quadruples
- D) It stays the same

<details><summary>Answer</summary>

**C) It quadruples** — Terminal velocity is proportional to r². The factor is 2² = 4.

</details>

## How to study this topic in Tezzy

1. Open the [Tezzy tests](https://www.tezzy.org/app), select physics, and choose a topic in fluid mechanics. Before answering, write down what you need to find. For a force calculation, check the units of radius and speed first. For motion at terminal velocity, draw arrows for the forces.
2. When you get a question wrong, open its AI explanation. Find the first step where your result differed and redo that step. Then close the explanation and try to work through the whole problem in your own words.
3. Open the [formula trainer](https://www.tezzy.org/app/drill) and go through a round of true-or-false cards. Before choosing an answer, say what each symbol in the formula means. At the end, revisit your mistakes from the round and review the relevant rule.

## What else should you know about this topic?

Laminar and turbulent flow, the continuity equation, and Bernoulli's equation.

In Tezzy, you can take a test on this topic and open AI explanations for the questions you got wrong.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specification, audio, and a test to take right after reading.

## Frequently asked questions

**When can you use Stokes' law?**

It applies when a small sphere moves slowly through a viscous liquid far from the container walls. Use the speed relative to the liquid.

**What do you put into Stokes' law if you know the diameter?**

Halve the diameter and convert the resulting radius to metres.

**Why does a sphere falling through a liquid reach a constant speed?**

Drag increases as the sphere speeds up. When drag and buoyancy together balance gravity, acceleration becomes zero.

**How does viscosity affect the terminal velocity of the sphere?**

With everything else held constant and the motion still in the Stokes flow regime, increasing dynamic viscosity reduces the speed. Viscosity is in the denominator of the velocity formula.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/sila-vyazkogo-soprotivleniya). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
