---
id: "kolichestvo-teploty"
title: "Heat and specific heat capacity: formulas and practice problems"
description: "The formula for heat transfer, the specific heat capacity of water, and the heat balance equation. Work through three problems on heating, melting, and mixing."
language: "en"
category: "physics"
published: "2026-12-02"
source_url: "https://www.tezzy.kz/blog/kolichestvo-teploty-formula"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["heat transfer formula", "specific heat capacity", "specific heat capacity of water", "heat balance equation", "heat required for melting", "heat required for boiling formula"]
---

# Heat and specific heat capacity: formulas and practice problems

How to choose the right formula for heat transfer and use the correct sign in the heat balance equation. Includes three worked problems and a short quiz.

**Heat Q** is the energy an object gains or loses through heat transfer. It is measured in joules (J). If a substance heats up or cools down without changing state, use **Q = cmΔt**, where c is the specific heat capacity, m is the mass, and Δt is the change in temperature.

Imagine two mugs with equally cold water. One is half full, and the other is filled to the brim. To heat both amounts of water to the same temperature, the full mug needs more heat. If you put ice in the water, some of the heat will go into melting it. That stage needs its own formula.

## How do you calculate the heat needed to raise the temperature?

The full formula is **Q = cm(t₂ − t₁) = cmΔt**. First subtract the initial temperature t₁ from the final temperature t₂. You can express the difference in kelvins or degrees Celsius. The numerical value is the same. Use kilograms for the mass m.

**Specific heat capacity** tells you how much heat is needed to raise the temperature of 1 kg of a substance by 1 K. Its unit is J/(kg·K). For water, c = 4200 J/(kg·K). This is the energy needed per kilogram per degree. If you double the amount of water or raise the temperature of the same amount by twice as much, you will need twice as much heat.

> **Example: Heating water.**
>
> How much heat does 250 g of water gain when heated from 20 to 60 °C? The mass is 0.25 kg, and the temperature change is 60 − 20 = 40 K.
>
> Q = 4200 · 0.25 · 40 = 42 000 J.
>
> **Answer — 42 kJ.** To check, start by multiplying the mass by the temperature difference. You get 10 kg·K, so the number of joules is ten times the numerical value of c.

## Which formulas do you need for melting and vaporization?

For melting, **Q = λm**, and for boiling, **Q = rm**. Here, λ is the specific latent heat of fusion, and r is the specific latent heat of vaporization. Both quantities are measured in J/kg. Each tells you how much energy is required to change the state of one kilogram of a substance at the temperature of that transition.

While ice melts or water boils at constant pressure, the energy goes into changing the state of the substance, and the temperature stays constant. If you heat the resulting water after the ice melts, that is a separate stage with its own heat transfer. During the reverse transitions, the substance releases energy, so **Q = −λm** for freezing and **Q = −rm** for condensation.

![Temperature as ice melts and the resulting water is heated.](https://www.tezzy.kz/blog/figures/kolichestvo-teploty/plavlenie.svg)

> **Example: Melting ice and heating water.**
>
> You have 100 g of ice at 0 °C. It is completely melted, and the resulting water is heated to 20 °C. Use λ = 3.3 · 10⁵ J/kg and c for water = 4200 J/(kg·K).
>
> 1. Melting 0.1 kg of ice takes 330 000 · 0.1 = 33 000 J.
> 2. Heating the resulting 0.1 kg of water takes 4200 · 0.1 · 20 = 8400 J.
> 3. The two stages together require 33 000 + 8400 = 41 400 J.
>
> **Answer — 41.4 kJ.**

## How do you write a heat balance equation?

If the system is thermally insulated and no work is done, **Q₁ + Q₂ + … + Qₙ = 0**. Think of it as recording the same energy transfer from both sides. Q is negative for the object that loses heat and positive for the one that gains it. The sum is zero by the [law of conservation of energy](https://www.tezzy.kz/blog/zakon-sohraneniya-impulsa).

![Heat transfer from hot water to cold water during mixing.](https://www.tezzy.kz/blog/figures/kolichestvo-teploty/teplovoy-balans.svg)

> **Example: Mixing water.**
>
> Mix 0.2 kg of water at 70 °C with 0.3 kg at 20 °C. There is no heat loss, and we can ignore the heat capacity of the container. Let t be the final temperature of the mixture. Both portions are water, so the common factor c cancels out.
>
> 0.2(t − 70) + 0.3(t − 20) = 0.
>
> Expanding the brackets gives 0.5t = 20, so t = 40 °C. Check the answer by calculating the heat transferred. The hot water loses 4200 · 0.2 · 30 = 25 200 J, and the cold water gains 4200 · 0.3 · 20 = 25 200 J.
>
> **Answer — 40 °C.**

## How can you remember the formulas and avoid mistakes?

Before calculating, write down what happens at each stage. For heating and cooling problems, ask yourself how many degrees the temperature changed. For melting and boiling, ask what mass changed state. This approach also helps with problems on the [first law of thermodynamics](https://www.tezzy.kz/blog/pervyy-zakon-termodinamiki).

> **Test trap: What to check before answering.**
>
> For heating, use the temperature difference and the mass in kilograms. In a mixing problem, include the container in the heat balance if its heat capacity is given. For a mixture of hot and cold water with no heat loss and with the container ignored, the simple average works when the two masses are equal.

## Check your understanding

### Check your understanding

**1. What are the sign and value of Q for 100 g of water that cooled from 35 to 25 °C?**

- A) 4.2 kJ
- B) −4.2 kJ
- C) −42 kJ
- D) 0 J

<details><summary>Answer</summary>

**B) −4.2 kJ** — The temperature change is negative. Substituting gives 4200 · 0.1 · (25 − 35) = −4200 J.

</details>

**2. How much heat is needed to turn 20 g of water that is already boiling into steam if r = 2.3 · 10⁶ J/kg?**

- A) 4.6 kJ
- B) 23 kJ
- C) 46 kJ
- D) 460 kJ

<details><summary>Answer</summary>

**C) 46 kJ** — The mass in kilograms is 0.02. For boiling, Q = rm = 2 300 000 · 0.02 = 46 000 J.

</details>

**3. What will the temperature be when equal masses of water at 20 and 50 °C are mixed, assuming no heat loss and ignoring the container?**

- A) 35 °C
- B) 30 °C
- C) 40 °C
- D) 70 °C

<details><summary>Answer</summary>

**A) 35 °C** — For equal masses of water, the temperature changes have equal magnitudes. The average of the two initial temperatures is (20 + 50) / 2 = 35 °C.

</details>

## How to study this topic in Tezzy

1. Open the [Tezzy physics tests](https://www.tezzy.org/app) and select this topic. Before answering each question, write down what is happening to the substance on scrap paper. For mixing, note which portion gains heat and which loses it.
2. If you get a question wrong, open its AI explanation. Compare the solution with your work and find where they differ. Check that you chose the right formula, converted the mass correctly, and used the right sign for Q.
3. Play a round of true-or-false cards in the [formula trainer](https://www.tezzy.org/app/drill). After reviewing your mistakes, solve a similar problem again. Try saying aloud when your chosen formula applies.

## What else should you know about this topic?

Next, it helps to know about conduction, convection, radiation, and [heat engine efficiency](https://www.tezzy.kz/blog/kpd-teplovogo-dvigatelya). You can practice calculating heat transfer in Tezzy with topic tests and AI explanations.

> **Study notes on this topic** are available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a test right after the reading.

## Frequently asked questions

**What is the formula for heat transfer during heating?**

Multiply the substance's specific heat capacity by its mass and the change in temperature. This gives Q = cmΔt if the substance does not change state.

**What is the specific heat capacity of water?**

Use 4200 J/(kg·K) in problems. That is the amount of energy needed to warm one kilogram of water by one kelvin.

**What units is heat measured in?**

In SI, heat is measured in joules. One kilojoule equals 1000 joules.

**When can you use the heat balance equation?**

The heat transfers of all objects involved add up to zero when the system is thermally insulated and no work is done. If the container gains or loses heat, include it in the equation as well.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kolichestvo-teploty-formula). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
