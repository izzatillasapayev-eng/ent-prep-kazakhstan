---
id: "natyazhenie-niti-bloki"
title: "String Tension over a Pulley: How to Solve Problems with Connected Masses"
description: "How to find the tension in a string over a pulley for two hanging masses and for a block on a frictionless table. Formulas, choice of axes, worked examples, and a mini quiz."
language: "en"
category: "physics"
published: "2026-12-07"
source_url: "https://www.tezzy.kz/blog/natyazhenie-niti-cherez-blok"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["string tension over a pulley", "how to find tension in a pulley system", "string tension formula", "Atwood machine problems", "block on a frictionless table with a hanging mass", "connected mass problems"]
---

# String Tension over a Pulley: How to Solve Problems with Connected Masses

Two examples with a fixed pulley. Learn how to choose your axes, find the acceleration of connected masses, and check the tension using both objects.

To find the tension in a string over a pulley, write Newton’s second law separately for each mass. Add the equations to cancel the tension and find the common magnitude of acceleration. Then substitute the acceleration into either mass’s equation to calculate the tension T.

With two hanging masses, the string pulls both upward. The heavier mass accelerates downward. Its weight is greater than the tension, while for the lighter mass, which accelerates upward, the tension is greater than its weight.

In both problems, the string is taut, massless, and inextensible, and the pulley is fixed, massless, and frictionless. The massless string and ideal pulley let you use the same T on both sides. Because the string cannot stretch, the accelerations have the same magnitude. When one mass moves down, the free length of string on the other side shortens by the same amount.

## How do you find the tension when both masses are hanging?

This setup is called an Atwood machine. Label the heavier mass m₁ and the lighter one m₂. If you release them from rest, m₁ moves down and m₂ moves up. Here and throughout, m is measured in kilograms, T in newtons, and a and g in m/s². Use the value of g given in the problem.

On each mass, gravity acts downward and tension acts upward. Point the axis for the heavier mass downward and the axis for the lighter one upward. The acceleration component is then +a for both. For the heavier mass, weight is positive and tension is negative. For the lighter mass, the signs are reversed.

![Forces and directions of acceleration for two hanging masses.](https://www.tezzy.kz/blog/figures/natyazhenie-niti-bloki/atwood.svg)

This gives two equations: m₁a = m₁g − T and m₂a = T − m₂g. When you add them, the same T appears with opposite signs and cancels out. The difference between the weights accelerates both masses, so the denominator is the sum of the masses. If you need a review of how to write force components, start with [Newton’s second law](https://www.tezzy.kz/blog/zakony-nyutona-prostymi-slovami).

**Acceleration** a = (m₁ − m₂)g/(m₁ + m₂).

**Tension** T = 2m₁m₂g/(m₁ + m₂).

> **Example: Checking the result using both hanging masses.**
>
> Substitute the acceleration you found into the equation for the lighter mass. You get T = m₂(g + a). To check the answer using the heavier mass, solve its equation for tension. This gives T = m₁(g − a).
>
> You can already see from these expressions that the answer must lie between m₂g and m₁g. If it falls outside that range, check the signs before a. When the masses are equal, acceleration is zero and both equations give T = mg.

## How do you find the tension when one mass is on a frictionless table?

Suppose a block of mass m₁ rests on a horizontal table and a mass m₂ hangs from a string that passes over a pulley at the edge. The table is frictionless. The block’s weight and the normal force balance, so tension is the only force acting on the block along the table.

![Forces and directions of acceleration for a block on a table and a hanging mass.](https://www.tezzy.kz/blog/figures/natyazhenie-niti-bloki/smooth-table.svg)

Point the block’s axis toward the pulley and the hanging mass’s axis downward. Now m₁a = T and m₂a = m₂g − T. Tension accelerates the block and reduces the net force pulling the hanging mass downward. When you add the equations, only the weight of the hanging mass remains, and both masses still accelerate.

**Acceleration** a = m₂g/(m₁ + m₂).

**Tension** T = m₁m₂g/(m₁ + m₂).

> **Example: A block and a hanging mass.**
>
> A 3 kg block rests on a frictionless table. A 2 kg mass hangs from the other end of the string. Take g = 10 m/s².
>
> The acceleration is a = 2 · 10/(3 + 2) = 4 m/s². The tension is T = 3 · 2 · 10/(3 + 2) = 12 N.
>
> Checking with the block gives 3 · 4 = 12 N toward the pulley. For the hanging mass, we get 20 − 12 = 8 N downward, which equals 2 · 4 = 8 N.
>
> **Answer** — 12 N.

## How do you remember the signs and check your work?

Draw an acceleration arrow next to each object in the diagram. Draw the axes in the same directions as the arrows. A force is positive if it points along its axis and negative if it points against it. If both axes in the diagram point up, the acceleration components of the two hanging masses have opposite signs.

> **Common mistakes on the test.**
>
> - Setting T equal to the weight of an accelerating mass. If the mass accelerates downward, the tension is less than its weight.
> - Using the difference in weights in the problem with the table. The block’s weight acts perpendicular to its motion.
> - Using fixed-pulley formulas when the pulley’s axle moves with the mass. In that setup, you need to write a new relationship between the accelerations.

## Mini quiz

### Test yourself

**1. Two objects of equal mass m hang from the ends of an ideal string over an ideal fixed pulley. What is the tension?**

- A) Zero
- B) mg
- C) 2mg

<details><summary>Answer</summary>

**B) mg** — The acceleration is zero. For each object, tension balances its weight mg.

</details>

**2. How do you express tension in terms of the mass m₁ of the block on a frictionless table and the common magnitude of acceleration a?**

- A) T = 0
- B) T = m₁g
- C) T = m₁a

<details><summary>Answer</summary>

**C) T = m₁a** — Tension is the only force on the block along the table. Newton’s second law gives T = m₁a.

</details>

**3. Two masses are connected by an ideal string over a fixed pulley. One accelerates upward and the other downward. How do their acceleration components compare if both axes point upward?**

- A) Both are positive
- B) Both are negative
- C) They have equal magnitudes and opposite signs
- D) They have different magnitudes

<details><summary>Answer</summary>

**C) They have equal magnitudes and opposite signs** — The string does not stretch, so the magnitudes are equal. With both axes pointing upward, the components are +a and −a.

</details>

## How to study this topic in Tezzy

1. Open the [physics tests](https://www.tezzy.org/app) and pick a topic in dynamics. Before each calculation, sketch the setup on scrap paper and mark which mass accelerates downward and where the string runs.
2. After the test, review the AI analysis of your mistakes. Compare the full solution with yours and find the first line where they differ. If it is a sign error, go back to the diagram and check the force against the direction of the axis.
3. Open the [formula practice tool](https://www.tezzy.org/app/drill). Before answering a true-or-false card, state the conditions under which the expression applies. After the round, review your mistakes and try to recall the formula you need without a hint.

## What else should you know about this topic?

Movable pulleys, [friction between a block and a table](https://www.tezzy.kz/blog/sila-treniya-formula), and [the weight of an object in an elevator](https://www.tezzy.kz/blog/ves-tela-v-lifte). You can reinforce what you learned by solving problems with AI analysis of your mistakes in Tezzy.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**Why is the string tension the same on both sides of the pulley?**

In a model with a massless string and a massless, frictionless pulley, the tension has the same magnitude throughout the string.

**How do you find the string tension if you know the mass and acceleration of the hanging object?**

If the object accelerates downward and the only forces acting on it are gravity and tension, use T = m(g − a). If it accelerates upward, add g and a inside the parentheses.

**What is the tension in an Atwood machine with equal masses?**

With an ideal string and an ideal fixed pulley, equal masses move without accelerating. The tension equals the weight of one mass, T = mg.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/natyazhenie-niti-cherez-blok). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
