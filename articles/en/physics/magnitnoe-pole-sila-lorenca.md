---
id: "magnitnoe-pole-sila-lorenca"
title: "Lorentz Force and Ampère Force: Formulas and the Left-Hand Rule"
description: "Learn how to tell the Lorentz force and Ampère force apart. See the formulas, use the left-hand rule to find the direction, and work through two problems by hand with step-by-step solutions."
language: "en"
category: "physics"
published: "2026-09-21"
source_url: "https://www.tezzy.kz/blog/sila-lorenca-formula"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["Lorentz force", "Lorentz force formula", "Ampère force", "left-hand rule", "Ampère force and Lorentz force", "Ampère and Lorentz force practice problems"]
---

# Lorentz Force and Ampère Force: Formulas and the Left-Hand Rule

Learn how these two magnetic forces work, find their directions with your left hand, and practice using the formulas.

**Lorentz force** acts on a single moving charged particle, while **Ampère force** acts on a current-carrying conductor. Their formulas are similar, and the left-hand rule gives the direction of both forces. Start by identifying what's in the magnetic field: a charge or a conductor.

Picture two situations. In the first, a wire carrying a current sits between the poles of a magnet, and the whole wire deflects. In the second, a single charged particle travels through the same field and changes direction. The field is the same, but it acts on a different object, so there are two formulas.

## How Does the Lorentz Force Differ From the Ampère Force?

**Ampère force** is the force a magnetic field exerts on a current-carrying conductor. For a straight segment in a uniform field, its magnitude is:

**Fₐ = IBl sin α**

Here, I is the current, B is the magnetic flux density, l is the length of the conductor in the field, and α is the angle between the current and the magnetic field. The force is measured in newtons.

**Lorentz force** is the force a magnetic field exerts on a moving charged particle:

**Fл = |q|vB sin α**

Here, |q| is the magnitude of the charge, v is the speed, and α is the angle between the velocity and the magnetic field. If the particle moves along the field lines, sin 0° = 0 and the magnetic force is zero. If it moves perpendicular to the field, sin 90° = 1, so the force is at its maximum.

| What's in the field | Formula | Where to point your fingers |
| --- | --- | --- |
| Current-carrying conductor | Fₐ = IBl sin α | In the direction of conventional current |
| Charged particle | Fл = magnitude of q · vB sin α | In the direction of the positive charge's velocity |

The two forces are related. You can think of the Ampère force as the sum of the Lorentz forces on the charge carriers. The relationship between force and motion will also come up when you study [kinematics](https://www.tezzy.kz/blog/kinematika-formuly-po-fizike) and [Newton's laws](https://www.tezzy.kz/blog/zakony-nyutona-prostymi-slovami).

## How Does the Left-Hand Rule Work?

Turn your left hand so that **the magnetic field lines enter your palm**. Then:

1. For a conductor, point your four fingers in the direction of conventional current.
2. For a positively charged particle, point your four fingers in the direction of its velocity.
3. Stick your thumb out at 90° to your fingers. It points in the direction of the force.

For a negatively charged particle, there's one extra step: reverse the direction you found. You can also point your four fingers opposite to the velocity, but the first method is usually more reliable. Work it out as if the charge were positive, then reverse the direction.

> **Test Trap.**
>
> If you're finding the Ampère force, don't point your fingers in the direction the electrons move. In a metal, electrons move opposite to conventional current. For the Lorentz force, remember the sign of the charge. Use |q| to calculate the force's magnitude, and use the sign to determine whether to reverse its direction.

## How Do You Solve Problems on the Ampère Force and Lorentz Force?

The steps are almost the same for both formulas:

1. Identify the object: a conductor or a single particle.
2. Convert the length to meters, the charge to coulombs, and the magnetic flux density to teslas.
3. Find the angle between the current or velocity and the field.
4. Calculate the magnitude, then find the direction separately.
5. Check the limiting case: at α = 0°, the answer should be zero.

> **Example: Problem 1. Ampère Force.**
>
> A 50 cm conductor carrying a current of 4 A is in a 0.2 T field at an angle of 30° to the field lines. Find the Ampère force.
>
> 1. Convert the length: l = 50 cm = 0,5 m.
> 2. Substitute: Fₐ = 4 · 0,2 · 0,5 · sin 30°.
> 3. sin 30° = 0,5. Multiply in steps: 4 · 0,2 = 0,8, then 0,8 · 0,5 = 0,4, and finally 0,4 · 0,5 = 0,2.
>
> **Answer: 0.2 N.** The units check out: A · T · m = N.

> **Example: Problem 2. Lorentz Force.**
>
> A proton travels at 10⁶ m/s perpendicular to a 0.5 T field. The magnitude of its charge is 1.6 · 10⁻¹⁹ C. Find the Lorentz force.
>
> 1. The angle is 90°, so sin 90° = 1.
> 2. Substitute: Fл = 1,6 · 10⁻¹⁹ · 10⁶ · 0,5.
> 3. First, 1,6 · 0,5 = 0,8. For the powers of ten, 10⁻¹⁹ · 10⁶ = 10⁻¹³.
> 4. We get 0,8 · 10⁻¹³ = 8 · 10⁻¹⁴.
>
> **Answer: 8 · 10⁻¹⁴ N.**

## Why Doesn't the Lorentz Force Speed Up the Particle?

The magnetic Lorentz force is perpendicular to the velocity, so it does zero work. It can change the direction of the velocity vector while keeping its magnitude and the particle's kinetic energy the same. Think of turning on a bicycle: your direction changes even though the speedometer reading can stay the same.

This idea leads to circular or helical motion of a charge. A changing magnetic field leads to another topic, [electromagnetic induction](https://www.tezzy.kz/blog/elektromagnitnaya-indukciya).

## How Can You Remember the Two Formulas?

Keep the shared part **B sin α** and choose the first part based on the object:

- conductor: **I · l**;
- particle: **|q| · v**.

That gives you a simple pair: “current and length” versus “charge and speed.” Only one thing changes in the hand rule, too. Your fingers point either along the current or along the velocity of a positive charge.

> **Tip.**
>
> On the UNT (ENT), label the arrows I, v, and B before plugging in numbers. In Tezzy, you can take quizzes on this topic and see an AI explanation for each answer.

## Short Quiz: Check the Directions and Formulas

### Check Your Understanding

**1. A conductor is parallel to the magnetic field lines. What is the Ampère force?**

- A) IBl
- B) IB/l
- C) 0
- D) Bl/I

<details><summary>Answer</summary>

**C) 0** — The angle between the current and the field is 0°, and sin 0° = 0.

</details>

**2. A 2 C charge moves at 3 m/s perpendicular to a 0.5 T field. What is the magnitude of the Lorentz force?**

- A) 1 N
- B) 2 N
- C) 3 N
- D) 6 N

<details><summary>Answer</summary>

**C) 3 N** — Fл = |q|vB = 2 · 3 · 0,5 = 3 N.

</details>

**3. A positive particle and a negative particle with the same |q| and v travel in the same direction perpendicular to the same field. How do the forces compare?**

- A) The force on the negative particle is zero
- B) The force on the positive particle is greater
- C) The magnitudes are equal and the directions are opposite
- D) Both the magnitudes and the directions are the same

<details><summary>Answer</summary>

**C) The magnitudes are equal and the directions are opposite** — The magnitude formula uses |q|, and changing the sign of the charge reverses the direction of the force.

</details>

## What Else Should You Know About This Topic?

Next, study the circular motion of charges, the radius and period of that motion, current-carrying loops, magnetic moment, and the properties of magnetic materials. Tezzy has quizzes on this topic with AI explanations of the formula, the reason for choosing an answer, and the full solution.

> **Study notes on this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT specifications, audio, and a quiz right after the reading.

## Frequently Asked Questions

**What is the Lorentz force?**

The Lorentz force is the force a magnetic field exerts on a moving charged particle. It is perpendicular to both the particle's velocity and the magnetic field.

**What is the formula for the Lorentz force?**

The magnitude of the magnetic Lorentz force is given by Fл = |q|vB sin α, where α is the angle between the velocity and the magnetic field.

**What units is the Lorentz force measured in?**

The Lorentz force is measured in newtons, like any other force in SI. Use coulombs for charge, m/s for speed, and teslas for magnetic flux density.

**How do you find the direction of the Lorentz force?**

For a positive charge, point the four fingers of your left hand in the direction of its velocity and turn your palm so the field lines enter it. Your thumb points in the direction of the force. For a negative charge, the force points in the opposite direction.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/sila-lorenca-formula). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
