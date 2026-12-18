---
id: "posledovatelnoe-i-parallelnoe-soedinenie"
title: "Series and parallel connections: formulas"
description: "Series and parallel connections: a table of formulas for current, voltage, and resistance, three problems on mixed circuits, and a short quiz."
language: "en"
category: "physics"
published: "2026-12-02"
source_url: "https://www.tezzy.kz/blog/posledovatelnoe-i-parallelnoe-soedinenie"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["series and parallel connections", "resistors in parallel", "conductors in series", "series and parallel circuit formulas", "how to calculate parallel resistance", "series-parallel resistor practice problems"]
---

# Series and parallel connections: formulas

Compare the formulas for connecting resistors in series and in parallel, then find the currents and voltages in three mixed circuits.

Series and parallel connections differ in the paths the current takes. In a series connection, the current is the same through every resistor, and the resistances add together. In a parallel connection, the voltage is the same across the branches, and you add the reciprocals to calculate the total resistance.

Think of two light bulbs in a school lab circuit. If the current has only one path through both bulbs, breaking that path turns both off. If each bulb is on its own branch between the same two nodes, current keeps flowing through the other branch when one breaks.

## Formulas for series and parallel connections

| Quantity | Series connection | Parallel connection |
| --- | --- | --- |
| Current | I = I₁ = I₂ | I = I₁ + I₂ |
| Voltage | U = U₁ + U₂ | U = U₁ = U₂ |
| Resistance | R = R₁ + R₂ | 1/R = 1/R₁ + 1/R₂ |

I is measured in amperes (A), U in volts (V), and R in ohms (Ω). In the table, the subscripts ₁ and ₂ label the individual resistors. Letters without subscripts refer to the whole section of the circuit. For two resistors in parallel, you can use R = R₁R₂/(R₁ + R₂) directly.

### Why do resistances add in series?

With no branches, the same amount of charge passes through both resistors in the same amount of time, so the current is the same. The voltage between the two ends is the sum of the voltage drops across the resistors. When the current is the same, a higher resistance gives a larger voltage drop. The two drops together give the same result as a single resistor whose resistance is the sum of the two. This relationship follows from [Ohm's law for a section of a circuit](https://www.tezzy.kz/blog/zakon-oma-formula).

![Series circuit with the same current through each resistor and a voltage drop across each](https://www.tezzy.kz/blog/figures/posledovatelnoe-i-parallelnoe-soedinenie/series.svg)

### How do you calculate resistance for resistors in parallel?

The branches start and end at the same nodes, so the potential difference across each branch is the same. By Ohm's law, I = U/R. At the same voltage, more current flows through the branch with lower resistance. The branch currents add together, so to calculate the total resistance you add the 1/R values, which tell you how much current flows per unit of voltage.

![Current splitting between branches with the same voltage across them](https://www.tezzy.kz/blog/figures/posledovatelnoe-i-parallelnoe-soedinenie/parallel.svg)

## How do you solve problems with series and parallel connections?

Identify the nodes that each resistor connects. Find a section where you can already see resistors in series or in parallel and replace it with a single equivalent resistance. Once you have the total resistance and current, go back to the original diagram to calculate the voltage across the group and the currents in the branches you need.

> **Example: Problem 1. A resistor followed by a parallel pair.**
>
> A 3 Ω resistor is in series with a parallel pair of 4 Ω and 12 Ω resistors. The voltage across the whole section is 18 V. Find the current in each branch.
>
> The resistance of the pair is (4 · 12)/(4 + 12) = 48/16 = 3 Ω. The total resistance of the section is 3 + 3 = 6 Ω, and the total current is 18/6 = 3 A. The voltage across the parallel pair is 3 · 3 = 9 V.
>
> **Answer.** The current through the 4 Ω resistor is 9/4 = 2.25 A, and through the 12 Ω resistor it is 9/12 = 0.75 A. They add up to 3 A, which matches the total current.

> **Example: Problem 2. Two resistors in one branch.**
>
> The first branch contains a 2 Ω and a 4 Ω resistor in series, and the second contains one 3 Ω resistor. The voltage between the shared nodes is 12 V. Find the total resistance and the voltage across the 4 Ω resistor.
>
> The resistance of the first branch is 2 + 4 = 6 Ω. The two branches together give (6 · 3)/(6 + 3) = 18/9 = 2 Ω. The voltage across the whole first branch is 12 V, so the current through both of its resistors is 12/6 = 2 A.
>
> **Answer.** The total resistance is 2 Ω, and the voltage across the 4 Ω resistor is 2 · 4 = 8 V. The remaining 4 V is across the 2 Ω resistor, giving 12 V in total.

> **Example: Problem 3. Two branches between two resistors.**
>
> The circuit splits into two branches after a 2 Ω resistor. One branch has two 3 Ω resistors in series, and the other has a 6 Ω resistor. The branches meet again before a 1 Ω resistor. The voltage across the whole section is 12 V. Find the current in each branch.
>
> The two 3 Ω resistors give 6 Ω. The equivalent resistance of the parallel section is (6 · 6)/(6 + 6) = 3 Ω. The whole section gives 2 + 3 + 1 = 6 Ω. The total current of 12/6 = 2 A gives a voltage of 2 · 3 = 6 V across the parallel section.
>
> **Answer.** The current in each branch is 6/6 = 1 A. The voltage drops across the resistors at the two ends are 4 V and 2 V. Together with the 6 V across the parallel section, they add up to 12 V.

## How do you remember the formulas and avoid mistakes?

On scrap paper, draw a single line through two resistors and mark the same current I along it. Then draw two branches and circle the two nodes they share. Label the voltage between those nodes U for both branches.

> **Common test trap: Checking the total resistance.**
>
> Adding 1/R₁ and 1/R₂ gives 1/R. Take one more step and find the reciprocal. With positive resistances, the result for a parallel group is smaller than the smallest resistance in the group, and the result for a series group is greater than the largest.

In a mixed circuit, label the total current and the current in the branch you're working on separately. If you've already simplified the circuit, return to the original diagram and label the voltage between that branch's nodes.

## When do you need to analyze a mixed circuit?

When a problem asks about the heating of a resistor in a parallel branch, start by finding the current in that branch. For example, in the first problem the current through the full circuit is 3 A, while the current through the 12 Ω resistor is 0.75 A. Use 0.75 A to calculate its heating.

## Short quiz

### Test yourself

**1. Two 8 Ω resistors are connected in parallel. What is the total resistance?**

- A) 16 Ω
- B) 8 Ω
- C) 4 Ω
- D) 2 Ω

<details><summary>Answer</summary>

**C) 4 Ω** — 1/8 + 1/8 = 1/4. Taking the reciprocal gives 4 Ω.

</details>

**2. A 4 Ω resistor and a 5 Ω resistor are connected in series. The voltage across the whole section is 18 V. What current flows through the 5 Ω resistor?**

- A) 2 A
- B) 3 A
- C) 3.6 A
- D) 4.5 A

<details><summary>Answer</summary>

**A) 2 A** — The total resistance is 4 + 5 = 9 Ω. A current of 18/9 = 2 A flows through both resistors.

</details>

**3. A 2 Ω resistor is in series with a parallel pair of 6 Ω and 3 Ω resistors. The voltage across the whole section is 16 V. What is the voltage across the 6 Ω resistor?**

- A) 2 V
- B) 8 V
- C) 12 V
- D) 16 V

<details><summary>Answer</summary>

**B) 8 V** — The resistance of the pair is 18/9 = 2 Ω. The whole section gives 4 Ω, and the total current is 16/4 = 4 A. The voltage across both parallel branches is 4 · 2 = 8 V.

</details>

## How to study this topic in Tezzy

1. Open the [physics practice tests](https://www.tezzy.org/app) and select questions on this topic. Before plugging in numbers, label the nodes and circle the first group you can replace with a single resistance. This makes it easier to see where a branch starts.
2. After solving a problem, open the AI explanation and compare the steps with your diagram. If the answers differ, find the first line where you got a different result, such as the voltage across a parallel group, and redo the calculations from that point onward.
3. Do a round of “true / false” cards in the [formula drill](https://www.tezzy.org/app/drill) and review your mistakes at the end. Then cover the table and write down from memory which quantity stays the same for each of the two types of connection. You can practice this technique again with [flashcards](https://www.tezzy.kz/blog/kartochki-dlya-zapominaniya).

## What else to know about this topic

The next topics are [electric current in different media](https://www.tezzy.kz/blog/elektricheskiy-tok-v-razlichnyh-sredah), the heating effect of current, electromotive force, and measuring instruments. In Tezzy, you can take a quiz on how conductors are connected and open the AI explanations for the questions.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty): the topic as covered by the UNT (ENT) specifications, with audio and a quiz right after the reading.

## Frequently asked questions

**How can you tell whether conductors are connected in series or in parallel?**

Look at the connection points. Parallel resistors have both ends connected to the same pair of nodes. For resistors in series, the current follows a single path between them with no branches.

**How do you calculate the resistance of two resistors in parallel?**

Divide the product of the resistances by their sum. For example, with 3 Ω and 6 Ω, you get (3 · 6)/(3 + 6) = 2 Ω.

**What happens to the bulbs when a series or parallel circuit is broken?**

In a series circuit, a break stops current from flowing through both bulbs. With a parallel connection, the bulb in the intact branch stays on.

**Where do you start when calculating resistance in a mixed circuit?**

If two resistors are in series on one of the parallel branches, add their resistances first. Then treat that branch as a single resistor between the shared nodes.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/posledovatelnoe-i-parallelnoe-soedinenie). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
