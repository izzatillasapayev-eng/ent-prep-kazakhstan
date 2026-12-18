---
id: "pravila-kirhgofa"
title: "Kirchhoff’s rules: how to write equations for a branched circuit"
description: "Kirchhoff’s junction and loop rules: how to write equations, assign signs, and find the currents in a branched circuit with two sources."
language: "en"
category: "physics"
published: "2026-12-07"
source_url: "https://www.tezzy.kz/blog/pravila-kirhgofa-dlya-cepi"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["Kirchhoff’s rules", "Kirchhoff’s junction and loop rule examples", "branched circuit calculations", "Kirchhoff’s loop rule sign convention", "circuit loop with two voltage sources"]
---

# Kirchhoff’s rules: how to write equations for a branched circuit

Write a junction equation and calculate the currents in a circuit with two sources. The examples show where the signs come from as you trace a loop and what a negative current means.

Kirchhoff’s rules relate the currents in a branched circuit. At a junction, the sum of the currents entering equals the sum of the currents leaving. Around a closed loop, the algebraic sum of voltage drops equals the algebraic sum of electromotive forces (emfs). To assign the signs, choose the current direction in each branch and the direction in which you’ll trace the loop.

Imagine a circuit with two rechargeable batteries and a resistor. Draw an arrow at each battery pointing from the negative terminal to the positive terminal. The calculation will show that one of the currents flows in the opposite direction.

## How do you write a junction equation?

A **junction** is a point where three or more conductors meet. A **branch** is a section between two junctions where the current is the same throughout. Look for connections on the diagram. Lines that simply cross without connecting do not form a junction.

Kirchhoff’s first rule is written as follows:

**∑ I_in = ∑ I_out**

Current is measured in amperes. Over the same period of time, as much charge enters the junction as leaves it. If the sums of the currents differed, charge would build up or decrease at the junction.

> **Example.**
>
> Two branches containing batteries and a branch containing a resistor meet at junction A. Point the currents I₁ and I₂ from the battery branches toward junction A and I₃ through the resistor away from it. Then **I₁ + I₂ = I₃**. You’ll need this equation when you also write the loop equations.

## How do you write a loop equation with two sources?

A **loop** is a closed path through the branches. You return to your starting point at the same potential. So the rises in potential balance the drops as you go around the loop.

Kirchhoff’s second rule:

**∑ IₖRₖ = ∑ εₖ**

Add the voltage drops across the resistances with their signs on the left and the source emfs with their signs on the right. Here Iₖ is the current through the corresponding resistance in amperes, Rₖ is the resistance in ohms, and εₖ is the emf in volts. You can get the product IR from the formula I = U/R. If you need a reminder of the symbols, see the explanation of [Ohm’s law](https://www.tezzy.kz/blog/zakon-oma-formula).

| Component you pass | Direction | Term |
| --- | --- | --- |
| Resistance | With the current arrow | +IR on the left |
| Resistance | Against the current arrow | −IR on the left |
| Source | From “−” to “+” | +ε on the right |
| Source | From “+” to “−” | −ε on the right |

> **Example.**
>
> The circuit has two junctions, A and B, with three branches between them. The left branch contains a battery with an emf of 12 V, and the right branch contains one with an emf of 6 V. Both have an internal resistance of 1 Ω, and their positive terminals face A. The middle branch contains a 2 Ω resistor. Find the currents in all branches.
>
> ![Three circuit branches with arrows showing the currents and the directions around two loops.](https://www.tezzy.kz/blog/figures/pravila-kirhgofa/three-branches.svg)
>
> The arrows for I₁ and I₂ point from B to A, and the arrow for I₃ points from A to B. For junction A, we already have **I₁ + I₂ = I₃**.
>
> Trace the outer loop from B to A along the left branch and back along the right branch. On the left, you follow the arrow for I₁ and pass through the source from negative to positive. On the right, you go against I₂ and pass from positive to negative. So **(1 Ω) · I₁ − (1 Ω) · I₂ = 12 V − 6 V**.
>
> For the other loop, go up the left branch and return through the middle branch. You pass through both resistances in the direction of the current arrows. This gives **(1 Ω) · I₁ + (2 Ω) · I₃ = 12 V**.
>
> Write these equations for the numerical values of the currents in amperes. From the first loop, I₁ − I₂ = 6, so I₁ = 6 + I₂. The junction equation then gives I₃ = 6 + 2I₂. Substitute both expressions into the second loop equation. This gives 6 + I₂ + 2 · (6 + 2I₂) = 12, so 5I₂ = −6.
>
> **Answer.** I₁ = 4.8 A, I₂ = −1.2 A, I₃ = 3.6 A. In the right branch, a current of 1.2 A flows from A to B, against the original arrow. The second battery is charging.
>
> Check the numerical values in all three equations. For the junction, 4.8 − 1.2 = 3.6. For the loops, 4.8 − (−1.2) = 6 and 4.8 + 2 · 3.6 = 12.

## How do you remember the signs and avoid mistakes?

Draw the current arrows directly on the branches and put the loop direction arrow beside the diagram. At a resistance, check whether the arrows point the same way before writing the term. At a source, note which terminal you reach first.

> **Test trap.**
>
> At a resistance, compare the loop direction with the current arrow. At a source, look at the terminals. If you reverse the loop direction, change every sign in the loop equation. When substituting a calculated current, keep its sign until you finish checking.

## Where will you use Kirchhoff’s rules next?

Try recalculating the currents after replacing one resistor. If you’re having trouble spotting the branches, start with the guide to [series and parallel connections](https://www.tezzy.kz/blog/posledovatelnoe-i-parallelnoe-soedinenie). If you’ve written the equations and still need to find the currents, review [solving systems by substitution and elimination](https://www.tezzy.kz/blog/sistemy-lineynyh-uravneniy).

## Mini quiz

### Check your understanding

**1. The arrows for I₁ and I₂ point toward a junction, and the arrow for I₃ points away from it. Your calculations give I₁ = 4.8 A and I₂ = −1.2 A. What is I₃?**

- A) 1.2 A
- B) 3.6 A
- C) 4.8 A

<details><summary>Answer</summary>

**B) 3.6 A** — Keep the sign of I₂ when you substitute it into the junction equation. You get I₃ = 4.8 + (−1.2) = 3.6 A.

</details>

**2. As you trace a loop, you pass through a source with an emf of 12 V from “−” to “+” and through a source with an emf of 6 V from “+” to “−”. What is the algebraic sum of the emfs?**

- A) 6 V
- B) −6 V
- C) 18 V

<details><summary>Answer</summary>

**A) 6 V** — The first source contributes +12 V and the second −6 V. The sum is 12 − 6 = 6 V.

</details>

**3. On the circuit diagram, the current arrow points from B to A. Your solution gives I = −1.2 A. How does the current flow?**

- A) From B to A, 1.2 A
- B) The current is zero
- C) From A to B, 1.2 A

<details><summary>Answer</summary>

**C) From A to B, 1.2 A** — The magnitude of the current is 1.2 A, and the minus sign indicates that it flows against the arrow.

</details>

## How to study this topic in Tezzy

1. Open the [physics practice tests](https://www.tezzy.org/app) and choose questions on this topic. Before calculating, redraw the circuit and put arrows on each branch. On paper, it’s easier to see where each current enters or leaves a junction.
2. Open the AI explanation for a question you got wrong. Compare your equation with the solution and find the first line where you used a different sign or missed a term. Redo the calculation from that point.
3. Go to the [formula trainer](https://www.tezzy.org/app/drill). On each true-or-false card, first explain to yourself which quantities the formula relates and where you would use it. At the end of the round, review your mistakes and try writing both rules again from memory.

## What else should you know about this topic?

Internal resistance of a source, terminal voltage, and capacitors in DC circuits. In Tezzy, you can take practice tests on the topic and review your mistakes with AI.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) exam specification, audio, and a quiz right after the reading.

## Frequently asked questions

**Can you trace the loop anticlockwise?**

Yes. Reversing the loop direction changes the sign of every term on both sides of the equation, so the calculated currents stay the same.

**Which current do you use for a resistance in the equation?**

Use the current in the branch that contains the resistance. In a branch shared by two loops, the same current arrow can point along one loop’s direction and against the other’s.

**Why did the current in a branch come out negative?**

The sign shows that the current flows against the arrow you chose before calculating. Substitute the value with its sign when checking the original equations.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/pravila-kirhgofa-dlya-cepi). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
