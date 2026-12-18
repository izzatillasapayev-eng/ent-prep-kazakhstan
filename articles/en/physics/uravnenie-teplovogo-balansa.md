---
id: "uravnenie-teplovogo-balansa"
title: "Final temperature of a mixture: How to find it using heat balance"
description: "Learn how to find the final temperature of a mixture using heat balance. Work through a calculation for water and a heated object, and learn when to include the container's heat capacity."
language: "en"
category: "physics"
published: "2026-12-08"
source_url: "https://www.tezzy.kz/blog/konechnaya-temperatura-smesi"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["calculate final mixture temperature using heat balance", "how to find water temperature after mixing", "heat balance equation", "final temperature of water and a hot object", "including calorimeter heat capacity"]
---

# Final temperature of a mixture: How to find it using heat balance

Calculate the final temperature when you mix two portions of water or put a heated object in water. See how the answer changes if the container absorbs some heat.

To find the final temperature of a mixture, write the heat balance equation and solve for the common temperature t. When mixing two portions of water with no heat loss and with the container ignored, multiply the temperature of each portion by its mass, add the products, and divide by the total mass. If water and a heated object exchange heat, include the heat capacity of each.

## Where does the heat balance equation come from?

When heat is exchanged spontaneously, it flows from the warmer object to the cooler one. At thermal equilibrium, they share the same temperature. If the objects exchange heat only with one another and no work is done, the energy some objects lose equals the energy the others gain.

**Q₁ + Q₂ + … + Qₙ = 0**

Q is positive for an object that warms up and negative for an object that cools down. As long as there is no change of state, the same formula gives the amount of heat transferred during heating and cooling.

**Q = cm(t₂ − t₁) = cmΔt = CΔt, C = cm**

Here m is mass in kilograms, c is specific heat capacity in J/(kg·K), C is the heat capacity of the whole object in J/K, and Q is the amount of heat transferred in joules. The final temperature comes first in the parentheses, followed by the initial temperature. A temperature difference has the same numerical value in degrees Celsius and in kelvins.

The term CΔt is handy when the problem already gives the heat capacity of the whole object. If you are given the specific heat capacity c, first multiply it by the mass. Read more about these quantities in the guide to [heat transfer calculations](https://www.tezzy.kz/blog/kolichestvo-teploty-formula).

## How do you find the temperature of water after mixing?

When mixing two portions of the same substance without phase changes or heat loss, you can use a simplified formula. It applies if the container's heat capacity can be ignored.

**t = (m₁t₁ + m₂t₂) / (m₁ + m₂)**

Here t₁ and t₂ are the initial temperatures of the two portions, and t is their common final temperature. The specific heat capacity of water appears in both terms of the heat balance equation and cancels out. The masses remain in the formula, so the temperature of the larger portion has more influence on the result.

If the two portions have equal masses, both factors of m cancel, leaving the arithmetic mean. If there is more cold water, the final temperature will be closer to its initial temperature.

## How do you find the final temperature when a heated object is placed in water?

> **Example — a heated object in water.**
>
> Suppose the water has heat capacity C₁ and temperature t₁, and the heated object has heat capacity C₂ and temperature t₂. Wait until thermal equilibrium is reached. Ignore the container and any heat loss, and assume the water and the object stay in the same states.
>
> Write C₁(t − t₁) for the water and C₂(t − t₂) for the object. Their sum is zero. Collect the terms containing t on the left and divide both sides by C₁ + C₂. You get **t = (C₁t₁ + C₂t₂) / (C₁ + C₂)**.
>
> In this result, the initial temperatures are weighted by the heat capacities. If the problem gives the mass and specific heat capacity in place of C, substitute C = cm for each object.

### When should you include the container and heat loss?

If the container exchanges heat and its heat capacity is significant, add a term for it, Cₖ(t − tₖ). Here Cₖ is the heat capacity of the calorimeter and tₖ is its initial temperature.

> **Example — water in a calorimeter.**
>
> A calorimeter with a heat capacity of 420 J/K is filled with 0.3 kg of water at 20 °C. The container and the cold water are at the same temperature when mixing begins. Then 0.2 kg of water at 80 °C is poured in. There is no heat loss or evaporation, and the specific heat capacity of water is 4200 J/(kg·K).
>
> The container and the cold water warm up from the same initial temperature. Their combined heat capacity is 0.3 · 4200 + 420 = 1680 J/K. The heat capacity of the hot water is 0.2 · 4200 = 840 J/K.
>
> Set the heat lost by the hot water equal to the heat gained by the cold water and the container. From 840(80 − t) = 1680(t − 20), you get **t = 40 °C**.

![Temperature changes and heat exchange as water is mixed in a calorimeter.](https://www.tezzy.kz/blog/figures/uravnenie-teplovogo-balansa/calorimeter.svg)

The container can absorb heat even in a thermally insulated system. If some heat escapes into the surroundings, include that heat exchange in the calculation too. The article on the [first law of thermodynamics](https://www.tezzy.kz/blog/pervyy-zakon-termodinamiki) explains how heat transfer relates to changes in energy.

## How can you remember the signs and check your answer?

Draw an arrow from hot to cold. Put a minus sign at the start of the arrow and a plus sign at its tip. Then write the temperature difference in the same order in every term, “final minus initial.” For the hot object, the difference will come out negative on its own.

> **Common test mistake.**
>
> Check the masses and units before substituting. A simple average of the two temperatures works for equal masses of the same substance under the conditions of the simplified formula. In a problem with no heat loss, check that your answer lies between the lowest and highest initial temperatures of all the objects you included.

## Short quiz

### Check your understanding

**1. When can you use the arithmetic mean of the initial temperatures as the temperature of a water mixture?**

- A) For any masses if the container's heat capacity is ignored
- B) For equal masses if there are no phase changes or heat loss and the container does not warm up
- C) For equal volumes in any problem, even with heat loss
- D) Whenever the two portions are water

<details><summary>Answer</summary>

**B) For equal masses if there are no phase changes or heat loss and the container does not warm up** — When you mix water with no heat loss and ignore the container, equal masses cancel in the formula.

</details>

**2. In a thermally insulated system where no work is done, water gains Q₁. What is Q₂ for the heated object if the container's heat capacity is ignored?**

- A) Q₁
- B) 0
- C) −Q₁

<details><summary>Answer</summary>

**C) −Q₁** — The object lost as much heat as the water gained. So Q₁ + Q₂ = 0.

</details>

**3. How do you write the amount of heat gained by the container if you know its heat capacity Cₖ, initial temperature tₖ, and final temperature t?**

- A) Cₖt
- B) Cₖ(tₖ − t)
- C) Cₖ(t − tₖ)

<details><summary>Answer</summary>

**C) Cₖ(t − tₖ)** — Multiply the container's heat capacity by its temperature change. When it warms up, t is greater than tₖ, so Q is positive.

</details>

## How to study this topic in Tezzy

1. Open [practice tests in Tezzy](https://www.tezzy.org/app) and choose problems on this topic. Before each calculation, list the objects exchanging heat and circle their initial temperatures. If the problem includes a calorimeter, give it a line of its own.
2. Open the AI explanation for each question you got wrong and compare your work with the full solution. Find the first line where the calculations differ. Rewrite that line and try to finish the problem on your own to see if you fixed the cause of the mistake.
3. In [formula practice](https://www.tezzy.org/app/drill), work through the true-or-false cards. Before answering, say aloud the conditions under which the formula applies. After the round, review the explanations for your mistakes and redo the problem in which you mixed up the conditions.

## What else to learn about this topic

Thermal conduction, convection, radiation, melting, and crystallization. A related topic is the [properties of liquids and solids](https://www.tezzy.kz/blog/vlazhnost-vozduha-formula).

You can practice heat balance in Tezzy's topic tests with AI explanations.

> **Study guide for this topic** — on [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a quiz you can take right after reading.

## Frequently asked questions

**Can you find the final temperature of water using only the initial temperatures?**

In general, you also need the masses of both portions. If the masses are equal, there is no heat loss, and the container's heat capacity can be ignored, add the temperatures and divide by two.

**What if the problem gives an object's heat capacity in J/K?**

Multiply it by the temperature change. You can calculate this term without substituting the mass.

**Do you need to convert degrees Celsius to kelvins for a heat balance calculation?**

You can substitute temperatures in degrees Celsius and get the answer on the same scale. The heat balance terms use temperature differences, which have the same numerical value on both scales.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/konechnaya-temperatura-smesi). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
