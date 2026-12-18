---
id: "koefficient-transformacii"
title: "Transformer Turns Ratio: How to Find Voltage and the Number of Turns"
description: "The transformer turns ratio formula with two examples. Learn to calculate output voltage and the number of turns, check the ratio, and keep the windings straight."
language: "en"
category: "physics"
published: "2026-12-03"
source_url: "https://www.tezzy.kz/blog/koefficient-transformacii-formula"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["transformer turns ratio formula", "how to calculate transformer turns", "transformer output voltage", "ideal transformer", "transformer turns ratio practice problems"]
---

# Transformer Turns Ratio: How to Find Voltage and the Number of Turns

How to find the output voltage from the number of turns and use two voltages to find the number of turns. Two problems with answer checks.

The transformer turns ratio k is the number of turns in the primary winding divided by the number of turns in the secondary winding. In an ideal transformer, the input and output voltages are related to the numbers of turns by **U₁/U₂ = N₁/N₂ = k**. To find the output voltage, divide the input voltage by k. To find the number of turns in the secondary winding, divide the number of primary turns by the same ratio.

## How do you write the transformer turns ratio formula?

The subscript ₁ refers to the primary winding, which receives the alternating voltage. The subscript ₂ refers to the secondary winding, where the output voltage is measured. U₁ and U₂ are measured in volts, and N₁ and N₂ are the numbers of turns. The turn counts and the ratio k are dimensionless. Write both voltages in the same units before dividing one by the other.

Both windings are on a common core. A transformer works by [electromagnetic induction](https://www.tezzy.kz/blog/elektromagnitnaya-indukciya).

You can equate the voltage ratio and the turns ratio for an **ideal transformer** or under **no-load conditions**, when the secondary winding is open. If a problem gives the winding resistances for a real transformer under load, the simple proportion alone is insufficient to calculate the output voltage.

## How do you find the output voltage and number of turns?

### Find the secondary voltage from a 220 V input

> **Example.**
>
> An ideal transformer has 1000 turns in its primary winding and 100 turns in its secondary winding. The primary voltage is 220 V. Find the secondary voltage.
>
> 1. Calculate the ratio from the turn counts. k = 1000/100 = 10.
> 2. Solve for the unknown using the voltage ratio. U₂ = U₁/k = 220 V/10 = 22 V.
> 3. Check the direction of the change. The secondary winding has one-tenth as many turns, so its voltage is one-tenth as large.
>
> **Answer — 22 V.** Substitute this value into the original proportion. The ratio 220/22 equals 1000/100, confirming that the input and output are in the correct order.

### Find the number of turns from two voltages

> **Example.**
>
> An ideal transformer steps up the voltage from U₁ to U₂. The primary winding has N₁ turns. How do you find the number of turns in the secondary winding?
>
> 1. Set the two fractions equal. U₁/U₂ = N₁/N₂.
> 2. Multiply both sides by U₂ and by N₂. This gives U₁ · N₂ = N₁ · U₂.
> 3. Divide both sides by U₁. This gives **N₂ = N₁ · (U₂/U₁)**.
>
> Check the answer before substituting numbers. In a step-up transformer, U₂ is greater than U₁. This means the factor U₂/U₁ is greater than one, so the secondary winding must have more turns.

![Diagram of a step-up transformer with voltage and turn-count labels.](https://www.tezzy.kz/blog/figures/koefficient-transformacii/step-up.svg)

## How can you remember the order and avoid mistakes?

Label two columns “input” and “output.” Write U₁ and N₁ in the first column and U₂ and N₂ in the second. When you write the formula on scrap paper, use the first column for the numerators and the second for the denominators.

> **Common test mistake.**
>
> If you flip only the fraction for the turn counts, a step-down transformer will look like a step-up transformer in your calculation. Compare the turn counts before calculating. If N₁ > N₂, expect U₂ < U₁ and k > 1. If the problem explicitly defines the ratio the other way around, follow that definition.

Another mistake is to use a given voltage as U₁ just because it appears first. Look for “input,” “output,” “primary,” and “secondary.” These words tell you which subscript to use, even when the output voltage is given before the input voltage.

## Where else does this formula come up?

Diagrams of power transmission put a step-up transformer after the generator and step-down substations closer to the consumer. For a step-up transformer, k < 1. For a step-down transformer, k > 1. To see how this relates to wires heating up, read about [how electric current heats a conductor](https://www.tezzy.kz/blog/zakon-dzhoulya-lenca).

## Short quiz

### Check your understanding

**1. The primary and secondary windings have the same number of turns. What is k?**

- A) Less than one
- B) Greater than one
- C) Equal to one

<details><summary>Answer</summary>

**C) Equal to one** — k = N₁/N₂. If the numerator equals the denominator, the ratio is one.

</details>

**2. In an ideal transformer, U₂ < U₁. How do the numbers of turns compare?**

- A) N₂ > N₁
- B) N₂ < N₁
- C) N₂ = N₁

<details><summary>Answer</summary>

**B) N₂ < N₁** — The ratio N₂/N₁ equals U₂/U₁. If the voltage drops, the secondary winding has fewer turns.

</details>

**3. Which formula gives N₁ in terms of k and N₂ for any number of turns?**

- A) N₁ = k · N₂
- B) N₁ = N₂/k
- C) N₁ = k/N₂

<details><summary>Answer</summary>

**A) N₁ = k · N₂** — From k = N₁/N₂, it follows that N₁ = k · N₂.

</details>

## How to study this topic in Tezzy

1. Open the [Tezzy quizzes](https://www.tezzy.org/app) and choose questions on transformers. Before choosing an answer, write down separately which quantity belongs to the input and which belongs to the output. This makes it easier to spot where you start mixing up the subscripts.
2. After the quiz, open the AI explanation for a question you got wrong. Compare your proportion with the one in the solution, then recalculate on paper. If your answer still differs, check whether the voltage and turn count change in the same direction.
3. In the [formula practice tool](https://www.tezzy.org/app/drill), go through a round of “true / false” cards. Before answering each card, say the order of the quantities in the ratio aloud. At the end of the round, review your mistakes and write the formula again from memory.

## What else to know about this topic

Transformer efficiency, transmission line losses, and the [LC circuit](https://www.tezzy.kz/blog/kolebatelnyy-kontur).

In Tezzy, you can practice this topic with quizzes and view an AI explanation of the solution after you answer.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a test right after the reading.

## Frequently asked questions

**What does a turns ratio of one mean?**

The windings have the same number of turns. In the ideal model, the input and output voltages are therefore equal.

**How do you find the number of turns in the primary winding?**

Multiply the number of turns in the secondary winding by the ratio k. If you're given the voltages of an ideal transformer, calculate k = U₁/U₂ first.

**Does the frequency change when the voltage is stepped up?**

The frequency of the alternating output voltage is the same as the input frequency.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/koefficient-transformacii-formula). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
