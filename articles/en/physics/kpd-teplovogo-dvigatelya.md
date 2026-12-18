---
id: "kpd-teplovogo-dvigatelya"
title: "Heat Engine Efficiency and the Carnot Cycle — Formulas and Problems"
description: "Learn to calculate heat engine efficiency from heat transfers and the Carnot limit from temperatures. Includes two worked problems and explanations of common mistakes."
language: "en"
category: "physics"
published: "2026-12-02"
source_url: "https://www.tezzy.kz/blog/kpd-teplovogo-dvigatelya"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["heat engine efficiency", "Carnot cycle", "heat engine", "heat engine efficiency formula", "heat engine efficiency practice problems", "Carnot efficiency formula"]
---

# Heat Engine Efficiency and the Carnot Cycle — Formulas and Problems

Why does some heat go to the cold reservoir, and how can you find efficiency from heat transfers or the Carnot limit from temperatures? We’ll work through the formulas using two problems.

Heat engine efficiency tells you what fraction of the heat received from the hot reservoir went into useful work. If you know the heat absorbed and the heat released, use the formula η = 1 − Q₂/Q₁. If you know the temperatures of the hot and cold reservoirs, the Carnot formula gives the maximum efficiency at those temperatures.

Imagine a gas beneath a piston. The gas expands and pushes the piston. To repeat this motion, the working substance must return to its initial state. Follow one complete cycle to see what each symbol in the efficiency formula means.

## How does a heat engine work, and how do you find its efficiency?

The hot reservoir transfers heat Q₁ to the working substance. The working substance, a gas or vapor, goes through a cycle, and the cold reservoir receives heat Q₂ from it. The “cold reservoir” is the part of the system that receives the heat given off by the working substance.

![Heat flows and useful work in a heat engine.](https://www.tezzy.kz/blog/figures/kpd-teplovogo-dvigatelya/energy-flow.svg)

Over a complete cycle, the working substance returns to its initial state. Its internal energy is the same at the end as at the beginning. The net work therefore equals the difference between the heat the working substance absorbed and the heat it released.

**A_ц = Q₁ − Q₂**

To find the efficiency, divide the useful work by the total heat absorbed. If you still need to find the work, substitute the difference from the previous line for it.

**η = A_ц/Q₁ = 1 − Q₂/Q₁**

A_ц, Q₁, and Q₂ are measured in joules. In this notation, Q₁ and Q₂ are positive quantities, and the subtraction accounts for the direction of heat transfer. The ratio is dimensionless. To express it as a percentage, multiply the result by 100 %.

### Problem 1. How do you find efficiency from the heat absorbed and released?

> **Example.**
>
> During one cycle, the working substance absorbed 600 J from the hot reservoir and released 360 J to the cold reservoir. Find the useful work and the efficiency.
>
> 1. Calculate the work done in one cycle. A_ц = 600 − 360 = 240 J.
> 2. Divide the work by the heat absorbed. η = 240/600 = 0.4.
> 3. Express the fraction as a percentage. 0.4 · 100 % = 40 %.
>
> **Answer.** 240 J and 40 %. To check, add the work and the heat released. 240 + 360 = 600 J, as given in the problem.

## What are the stages of the Carnot cycle, and how do you calculate its efficiency?

The Carnot cycle consists of two isothermal processes and two adiabatic processes. During the first isothermal process, the gas expands at the temperature of the hot reservoir and absorbs heat. It then continues to expand without exchanging heat and cools to the temperature of the cold reservoir. During the second isothermal process, the gas is compressed at the temperature of the cold reservoir and releases heat. During the final compression, the gas warms up without exchanging heat and returns to its initial state.

![The Carnot cycle on a pressure–volume diagram.](https://www.tezzy.kz/blog/figures/kpd-teplovogo-dvigatelya/carnot-pv.svg)

In a reversible Carnot engine, the fraction of heat released equals the ratio of the absolute temperature of the cold reservoir to that of the hot reservoir.

**Q₂/Q₁ = T₂/T₁**

Substitute this ratio into the general efficiency formula. The result is the maximum efficiency a reversible engine can reach at these constant temperatures.

**ηₘₐₓ = 1 − T₂/T₁**

If you cool the cold reservoir while keeping the hot reservoir at the same temperature, the ratio T₂/T₁ decreases and the maximum efficiency rises. A real engine can have lower efficiency at the same temperatures.

### Problem 2. The efficiency is 40 %, and the cold reservoir is at 300 K. What is the temperature of the hot reservoir?

> **Example.**
>
> An engine operates on the Carnot cycle. Its efficiency is 40 %, and the cold reservoir is at 300 K. Find the temperature of the hot reservoir.
>
> 1. Write 40 % as the fraction 0.4. Substitute the known values into the Carnot formula. 0.4 = 1 − 300/T₁.
> 2. Isolate the temperature ratio on one side of the equation. 300/T₁ = 1 − 0.4 = 0.6.
> 3. Find T₁. Dividing 300 by 0.6 is the same as dividing 3000 by 6. The result is 500 K.
>
> **Answer.** 500 K. Substituting back gives 1 − 300/500 = 1 − 0.6 = 0.4, or 40 %.

## How can you remember the formulas and avoid mistakes?

Draw an arrow labeled Q₁ pointing into the engine and an arrow labeled Q₂ pointing from the engine to the cold reservoir. Label the input “absorbed” and the output “released.” The labels remind you which amount of heat to subtract from which. “Absorbed” tells you which amount goes in the denominator. If you want more practice dividing useful output by total input, read the [guide to work, power, and efficiency](https://www.tezzy.kz/blog/mehanicheskaya-rabota-formula).

> **Common test trap.**
>
> For the Carnot formula, convert each temperature from degrees Celsius to kelvins using the classroom rule T = t + 273. The ratio of absolute temperatures determines the maximum efficiency. For a real engine, the temperatures give you the upper limit. To calculate the actual efficiency, use the work and the heat absorbed, or use both heat transfers.

## Short quiz

### Check yourself

**1. An engine absorbs 800 J and releases 600 J to the cold reservoir in one cycle. What is its efficiency?**

- A) 20 %
- B) 75 %
- C) 25 %
- D) 40 %

<details><summary>Answer</summary>

**C) 25 %** — The work is 800 − 600 = 200 J. The ratio of work to heat absorbed is 200/800 = 0.25, or 25 %.

</details>

**2. During which stages of the Carnot cycle does the working substance exchange heat with the hot and cold reservoirs?**

- A) During the two isothermal processes
- B) During the two adiabatic processes
- C) Only during the expansion without heat exchange
- D) During all stages

<details><summary>Answer</summary>

**A) During the two isothermal processes** — The gas absorbs heat during isothermal expansion and releases it during isothermal compression. Neither adiabatic process involves heat exchange.

</details>

**3. What is the Carnot limit when the hot reservoir is at 600 K and the cold reservoir is at 300 K?**

- A) 30 %
- B) 60 %
- C) 100 %
- D) 50 %

<details><summary>Answer</summary>

**D) 50 %** — The temperature ratio is 300/600 = 0.5. Subtract it from one to get 0.5, or 50 %.

</details>

## How to study this topic in Tezzy

1. Open the [quizzes in Tezzy](https://www.tezzy.org/app) and choose the thermodynamics topic in Physics. As you solve each problem, label every number in the question. The symbols will tell you whether each value represents work done in a cycle, heat, or temperature.
2. After the quiz, open the AI feedback for the questions you got wrong. Compare your approach with the formula and the full worked solution. Then close the explanation and redo the problem from the step where your answers started to differ.
3. In the [formula practice tool](https://www.tezzy.org/app/drill), mark the cards “true” or “false.” Before answering, try to name the condition under which the formula applies. At the end of the round, review your mistakes and go over the symbols you mixed up.

## What else to know about this topic

The [article on thermodynamics](https://www.tezzy.kz/blog/pervyy-zakon-termodinamiki) covers the first law and thermodynamic processes with a constant variable. Other topics include work done by a gas on a pressure–volume diagram, [quantity of heat and specific heat capacity](https://www.tezzy.kz/blog/kolichestvo-teploty-formula), and refrigeration machines. You can check your understanding with Tezzy’s topic quizzes and AI feedback.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage aligned to the UNT (ENT) specification, audio, and a quiz right after the reading.

## Frequently asked questions

**What does heat engine efficiency tell you?**

It tells you how much useful work the engine does for the heat it absorbs from the hot reservoir. At 40 % efficiency, every 100 J of heat absorbed yields 40 J of useful work.

**What is the temperature of the hot reservoir if the efficiency is 40 % and the cold reservoir is at 300 K?**

For a Carnot engine, the hot reservoir is at 500 K. The fraction of heat released is 0.6, so divide 300 K by 0.6.

**What processes make up the Carnot cycle?**

Two isothermal processes alternate with two adiabatic processes. The gas expands and is compressed both in stages at constant temperature and in stages without heat exchange.

**How can you increase the maximum efficiency of a heat engine?**

You can raise the temperature of the hot reservoir while keeping the cold reservoir at the same temperature, or lower the temperature of the cold reservoir while keeping the hot reservoir at the same temperature. In both cases, the ratio of the cold reservoir temperature to the hot reservoir temperature decreases.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kpd-teplovogo-dvigatelya). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
