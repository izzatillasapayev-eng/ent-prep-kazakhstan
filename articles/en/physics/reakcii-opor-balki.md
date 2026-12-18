---
id: "reakcii-opor-balki"
title: "Beam support reactions: how to write equilibrium equations"
description: "Learn to find the support reactions of a loaded beam, choose a point to take moments about, and account for the beam’s own weight. Includes two worked examples and a short quiz."
language: "en"
category: "physics"
published: "2026-12-07"
source_url: "https://www.tezzy.kz/blog/reakcii-opor-balki"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["beam support reactions", "how to calculate support reactions for a loaded beam", "beam equilibrium equations", "beam on two supports", "sum of moments", "beam reaction calculation with self-weight"]
---

# Beam support reactions: how to write equilibrium equations

How do you find the forces that the supports exert on a beam? Work through two examples and check your calculations by taking moments about the other support.

To find the support reactions of a loaded beam, write two equations. First, set the sum of moments about one support equal to zero. This gives you the reaction at the other support. Then use the sum of the vertical forces to find the remaining reaction.

Put a book in the middle of a uniform board. With a support under each end of the board, the load is shared equally. Move the book toward the right support and the reaction there increases. The sum of the reactions stays the same.

## How do you write the equilibrium equations for a beam?

Suppose a horizontal beam rests on supports A on the left and B on the right, one at each end. Draw the reactions N_A and N_B as upward arrows and the force exerted by the load as a downward arrow. If you’re including the uniform beam’s own weight, add another downward arrow at its midpoint.

![Forces on the beam and their moment arms about support A.](https://www.tezzy.kz/blog/figures/reakcii-opor-balki/forces.svg)

The first condition, for the vertical forces, is **∑ Fᵧ = 0**. Take upward as positive. The sum of the support reactions then equals the sum of the downward forces. To find how the load is shared between the supports, you need a second equation.

The second condition is **∑ M = 0**. The magnitude of a force’s moment is given by **M = Fd**, where d is the moment arm, the shortest distance from the chosen point to the line of action of the force. For vertical forces acting on a horizontal beam, measure this distance along the beam. Take counterclockwise moments as positive and clockwise moments as negative.

Choose point A. The line of action of N_A passes through it, so its moment arm is zero. The reaction N_B acts at a distance L from A and tends to turn the beam counterclockwise. The force exerted by the load tends to turn it clockwise. To see how distance affects a force’s turning effect, read about [levers and moments of force](https://www.tezzy.kz/blog/rychag-fizika-7-klass).

You can also start with support B. You’ll find N_A first because the moment arm of N_B is now zero. If you set up both sums correctly, you’ll get the same reaction values.

For a uniform beam with mass M and a load with mass m at a distance x from A, the formulas are **N_B = (Mg·(L/2) + mgx)/L** and **N_A = (M + m)g − N_B**. The numerator of the first formula adds the magnitudes of the moments due to the beam’s own weight and the load. Dividing by L gives the force that produces a moment of the same magnitude at the right support. M in the formula for the moment denotes the moment of a force, while M in Mg denotes the mass of the beam.

## How do you find support reactions in problems with a load?

> **Example: A lightweight beam.**
>
> The load pushes on the beam with force P at a distance x from support A. The distance between the supports is L. Ignore the beam’s weight.
>
> About A, the moment of reaction N_B is N_B·L, and the moment of the force from the load is −P·x. Equilibrium gives N_B = Px/L. Now use the sum of vertical forces to find N_A = P − N_B.
>
> Move the load closer to B and repeat the calculation in your head. As x increases, so does N_B. If you place the load directly above support B, x equals L and that support bears the entire load.

> **Example: A uniform beam with its own weight.**
>
> A beam 6 m long with a mass of 100 kg rests on supports at its ends. A 200 kg load sits 1.5 m from support A. With g = 10 m/s², the force from the load is 2000 N and the beam’s weight is 1000 N. The beam’s weight acts 3 m from A.
>
> Set the sum of moments about A equal to zero. This gives N_B·6 − 1000·3 − 2000·1.5 = 0. So N_B = 6000/6 = 1000 N. Then N_A = 3000 − 1000 = 2000 N.
>
> ![Forces and moment arms about both supports of the six-meter beam.](https://www.tezzy.kz/blog/figures/reakcii-opor-balki/example.svg)
>
> To check, take moments about B. The moment arm of the load is now 6 − 1.5 = 4.5 m. The sum of moments is 1000·3 + 2000·4.5 − 2000·6 = 0.
>
> **Answer — 2000 N at the left support and 1000 N at the right support.**

## How can you remember the steps and keep the moment arms straight?

On your scratch paper, write “about A” or “about B” above the diagram and draw a line segment from the chosen point to each force’s line of action. If you switch points, label the distances and directions of rotation again. To refresh the algebra, read the guide to [systems of linear equations](https://www.tezzy.kz/blog/sistemy-lineynyh-uravneniy).

> **Test trap.**
>
> A zero moment arm removes a reaction from the moment equation only. It still contributes to the sum of the vertical forces. Also check the arrow for the uniform beam’s own weight. It should be at the midpoint.

Before writing down a moment, check that you’ve measured the moment arm to the line of action of the force. In both problems, the forces are vertical, so you measure the distance along the beam.

## Test yourself

### Test yourself

**1. Which point should you take moments about to find N_A directly from the moment equation for a load between the supports?**

- A) About A
- B) About B
- C) About the midpoint of the beam

<details><summary>Answer</summary>

**B) About B** — The line of action of reaction N_B passes through B. Its moment arm is zero, and the moment arm of reaction N_A equals the distance between the supports.

</details>

**2. A load exerting a force P on a lightweight beam is closer to B. Which reaction is larger?**

- A) N_A
- B) N_B
- C) The reactions are equal

<details><summary>Answer</summary>

**B) N_B** — The magnitude of the load’s moment about A is greater than about B. Each reaction has the same moment arm about the opposite support, so N_B is larger.

</details>

**3. A uniform beam with no load rests on supports at its ends. The beam’s weight is Mg. What are the reactions?**

- A) Mg/2 at each support
- B) Mg at each support
- C) Mg at one support and zero at the other

<details><summary>Answer</summary>

**A) Mg/2 at each support** — The weight acts at the midpoint, so both supports carry an equal share. The sum of the reactions is Mg.

</details>

## How to study this topic in Tezzy

1. Open the [physics quizzes](https://www.tezzy.org/app) and choose statics problems. Start each problem with a diagram. Before you calculate, label both supports, draw the arrows, and predict which support will have the larger reaction.
2. After the quiz, open the AI feedback on your mistakes and compare it with your work. Find the first step where the calculations differ. If the issue is the moment arm, mark the point you’re taking moments about on the diagram and label the distances again.
3. Open the [formula trainer](https://www.tezzy.org/app/drill) and complete a round of true-or-false cards. After reviewing your mistakes, return to one beam problem and solve it by taking moments about a different point.

## What else should you know about this topic?

A hinged beam with a tie rod, a ladder against a wall and [friction](https://www.tezzy.kz/blog/sila-treniya-formula), and the center of gravity and stability. In Tezzy, you can practice statics with topic quizzes and AI feedback.

> **Study notes on this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) test specification, audio, and a quiz you can take right after reading.

## Frequently asked questions

**Why can the reactions at a beam’s two supports be different?**

If you move a load between the supports closer to one of them, the reaction at that support increases and the reaction at the other decreases.

**Can you take moments about the midpoint of the beam?**

Yes. With that choice, both unknown reactions usually appear in the moment equation. If you take moments about a support, only one unknown remains in the equation.

**How do you account for the weight of a uniform beam?**

Add the beam’s downward weight to the other vertical forces. To calculate its moment, measure the moment arm from the chosen point to the midpoint of the beam.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/reakcii-opor-balki). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
