---
id: "deystvuyushchee-znachenie-toka"
title: "RMS Value of Alternating Current: How to Find It from the Amplitude"
description: "How to find the RMS value of sinusoidal current and voltage. Use formulas with √2 to convert amplitude to RMS and back."
language: "en"
category: "physics"
published: "2026-12-03"
source_url: "https://www.tezzy.kz/blog/deystvuyushchee-znachenie-peremennogo-toka"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["RMS alternating current formula", "how to calculate RMS voltage from peak voltage", "peak voltage from RMS voltage", "RMS current", "RMS value of sinusoidal current"]
---

# RMS Value of Alternating Current: How to Find It from the Amplitude

How can you compare the heating of a resistor by alternating and direct current? Work through the formulas and learn to convert between amplitude and RMS value.

To find the root mean square (RMS) value of a sinusoidal alternating current or voltage, divide the amplitude by √2. For current, use **I = Iₘ/√2**, and for voltage, use **U = Uₘ/√2**. If you know the RMS voltage and need the amplitude, multiply the RMS value by √2.

In physics class, you can view the same signal on an oscilloscope and measure it with an AC voltmeter. The graph shows the voltage amplitude, while the voltmeter shows the RMS value. To see where the difference comes from, imagine how the signal heats a resistor.

## What Does the RMS Value Mean, and Where Does √2 Come From?

The RMS value of an alternating current equals the direct current that would produce the same amount of heat in the same resistor over the same length of time. The comparison uses a whole number of cycles.

Over one cycle of a sine wave, the positive and negative current values cancel, so the average current is zero. Heating depends on **the square of the current**. When the current changes direction, its square is still positive for any nonzero value. Both halves of the wave therefore contribute to heating. The article on [heating a conductor with electric current](https://www.tezzy.kz/blog/zakon-dzhoulya-lenca) explains the relationship between current and heat in more detail.

![Sinusoidal current and the mean of its square over one cycle.](https://www.tezzy.kz/blog/figures/deystvuyushchee-znachenie-toka/tok-i-kvadrat.svg)

To find the RMS current, average the square of the instantaneous current over one cycle and take the square root. For a sine wave, the mean square is Iₘ²/2. Taking the square root gives Iₘ/√2. The same factor applies to sinusoidal voltage.

## How Do You Convert Between Amplitude and RMS Current or Voltage?

Start by labeling the quantities. The subscript ₘ denotes the signal’s amplitude, its largest absolute value. Uppercase I and U without subscripts denote RMS values, while lowercase i and u denote values at a particular instant. Current is measured in amperes and voltage in volts.

> **Example.**
>
> **Find the RMS current.** In an [ideal oscillating circuit](https://www.tezzy.kz/blog/kolebatelnyy-kontur), the current varies sinusoidally with an amplitude of 1 A. Calculate the RMS value.
>
> Substitute Iₘ = 1 A into the formula. I = (1/√2) A. Check the result by reversing the calculation. Multiplying it by √2 gives the amplitude of 1 A again. To check it against the definition, square the result. The square is half the square of the amplitude, just like the mean of i² over one cycle.

> **Example.**
>
> **Find the voltage amplitude.** An AC voltmeter reads 220 V. The voltage is sinusoidal. The meter reading is the RMS value U.
>
> Uₘ = U · √2 = 220√2 V ≈ 311 V.
>
> **Answer — about 311 V.** To check, divide the rounded amplitude by √2. You’ll get about 220 V. The equality is approximate because of rounding. If you need an exact answer for the original 220 V, leave √2 in the expression.

## How Can You Remember When to Divide and When to Multiply?

Draw a sine wave and mark its peak. Label the peak as the amplitude and draw a line below it for the RMS value. Moving down from the peak reminds you to divide by √2. Moving up from the line reminds you to multiply. Before calculating, predict whether the number you’re looking for should be larger or smaller.

![Amplitude and RMS value of a sinusoidal current.](https://www.tezzy.kz/blog/figures/deystvuyushchee-znachenie-toka/amplituda.svg)

> **Test trap.**
>
> Check the shape of the signal first. Dividing the amplitude by √2 works only for a sine wave. For a periodic current with a different waveform, average the squares of the instantaneous values over one cycle and take the square root. If the question already gives the RMS value, use it directly as I or U. On a voltage-versus-time graph, measure the amplitude from zero to the peak of the sine wave.

## Check Your Understanding

### Check Your Understanding

**1. What does an AC ammeter show in a circuit with a sinusoidal current?**

- A) The current amplitude
- B) The RMS current
- C) The average current over one cycle

<details><summary>Answer</summary>

**B) The RMS current** — The ammeter shows I. For a sine wave, this equals Iₘ/√2.

</details>

**2. How do you find the amplitude of a sinusoidal voltage if you know its RMS value U?**

- A) Uₘ = U/√2
- B) Uₘ = U
- C) Uₘ = U · √2

<details><summary>Answer</summary>

**C) Uₘ = U · √2** — Multiply both sides of U = Uₘ/√2 by √2.

</details>

**3. What quantity do you average over one cycle before taking the square root to find the RMS current?**

- A) The square of the instantaneous current
- B) The instantaneous current
- C) The current amplitude
- D) The instantaneous voltage

<details><summary>Answer</summary>

**A) The square of the instantaneous current** — Heating depends on the square of the current. For a sine wave, the ordinary average of the instantaneous values over one cycle is zero.

</details>

## How to Study This Topic in Tezzy

1. Open the [physics practice tests](https://www.tezzy.org/app) and choose alternating current. Before substituting values in each problem, write down what you’re given and what you need to find. Try to predict whether the number will increase or decrease when you convert it.
2. After checking your answers, open the AI explanation for a problem you got wrong. Compare what you wrote with the formula in the solution. If you mixed up the meter reading and the amplitude, rewrite your solution and explain to yourself why you chose that operation.
3. Reinforce the formulas in the [formula trainer](https://www.tezzy.org/app/drill). Before answering a true-or-false card, say out loud that the rule assumes a sine wave. At the end of the round, go back to your mistakes and repeat the relevant conversion on paper.

## What Else Should You Know About This Topic?

AC generators and [electromagnetic induction](https://www.tezzy.kz/blog/elektromagnitnaya-indukciya), current and voltage phases, and voltage resonance.

In Tezzy, you can take quizzes on the topic and review your mistakes with AI.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty): a topic aligned with the UNT (ENT) specifications, with audio and a quiz right after the reading.

## Frequently Asked Questions

**What voltage does an AC voltmeter show?**

The voltmeter reading is the RMS voltage U. For a sine wave, the height of the peak above zero is √2 times the reading.

**How can you check an RMS current calculation?**

Multiply your calculated value of I by √2. For a sinusoidal current, you should get the original amplitude Iₘ.

**Can you divide the amplitude by √2 for any current waveform?**

This rule applies to sine waves. For a periodic signal with a different waveform, find the mean of the squares of the instantaneous current values and take its square root.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/deystvuyushchee-znachenie-peremennogo-toka). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
