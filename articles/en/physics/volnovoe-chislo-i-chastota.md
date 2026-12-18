---
id: "volnovoe-chislo-i-chastota"
title: "How angular frequency and wave number are related: the phase velocity of a wave"
description: "How are angular frequency and wave number related? Find the phase velocity from two wave equations and check your answer using frequency and wavelength."
language: "en"
category: "physics"
published: "2026-12-11"
source_url: "https://www.tezzy.kz/blog/kak-svyazany-ciklicheskaya-chastota-i-volnovoe-chislo"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["relationship between angular frequency and wave number", "relationship between wave speed and wavelength", "relationship between wave speed, frequency, and wavelength", "how to find phase velocity from a wave equation", "how to find wavelength from wave number"]
---

# How angular frequency and wave number are related: the phase velocity of a wave

Find the angular frequency and wave number in two traveling wave equations, calculate the phase velocity, and determine which way each wave travels.

How are angular frequency and wave number related? Their ratio **v = ω/k** gives the phase velocity, the speed at which a crest moves. Angular frequency ω tells you how quickly the phase changes at a single point, while wave number k tells you how quickly it changes along the wave. To get the speed in m/s, divide the value in rad/s by the value in rad/m.

Imagine marking the same wave crest in two frames of a video. The crest is farther to the right in the second frame, but it is still at the same phase. Divide the distance between the two crest positions by the time between the frames to get its speed.

## How are wave speed, frequency, and wavelength related?

In one period T, a crest travels one wavelength λ. Divide this distance by the time to get the speed. Ordinary frequency ν tells you how many complete oscillations occur in one second, so you can also use it to calculate the speed.

**v = λν = λ/T**

Picture two views. In the first, you pause the video and measure the distance between neighboring crests. In the second, you watch one point and time the interval between two crests passing it. The first gives you λ in meters and the second gives you T in seconds.

The phase changes by 2π rad over one complete cycle. At a fixed point, that cycle takes one period T. In a single frame, it spans one wavelength λ. That's why the formulas for ω and k have the same numerator.

**ω = 2πν = 2π/T**

**k = ω/v = 2π/λ**

The common factor of 2π cancels in the ratio ω/k. The result is the same as dividing the wavelength by the period. This relationship is handy for checking your answer once you have found the frequency and wavelength from the equation.

## How do you find the speed from a traveling wave equation?

A harmonic wave traveling in the +x direction can be written as **y = A sin(ωt − kx)**. Read the entire expression inside the parentheses. The coefficient of t gives ω, and the absolute value of the coefficient of x gives k. When the coefficient of t is positive, a minus sign before kx means the wave travels in the +x direction, and a plus sign means it travels in the −x direction.

Follow a single crest. In the equation with a minus sign, x must increase as t increases to keep the argument of the sine function constant. You can see that the crest moves to the right. In the equation with a plus sign, the coordinate must decrease to keep the phase constant.

> **Example: A sine equation.**
>
> Given y = 0.05 sin(10πt − 0.5πx), with all quantities in SI units, the coefficient of t gives ω = 10π rad/s, and the absolute value of the coefficient of x gives k = 0.5π rad/m. Dividing gives v = 10π/(0.5π) = 20 m/s.
>
> Check your answer using the wavelength λ = 2π/(0.5π) = 4 m and the frequency ν = 10π/(2π) = 5 Hz. Their product is 20 m/s. The minus sign before 0.5πx shows that the wave travels in the positive x direction.

> **Example: A cosine equation.**
>
> Given y = 0.040 cos(8πt − 2πx) in SI units, read ω = 8π rad/s and k = 2π rad/m from the argument of the cosine function. Then v = 8π/(2π) = 4 m/s. The sign before 2πx is also negative here, so the wave travels in the positive x direction.

![A crest shifting to the right over a quarter of a period.](https://www.tezzy.kz/blog/figures/volnovoe-chislo-i-chastota/crest-shift.svg)

## How can you remember which is k and which is λ?

Write rad/m next to k and meters next to λ. Picture a sine wave and mark two neighboring crests. The distance between them is λ. The closer the crests are together, the greater the phase change per meter and the larger k is. The article [“Waves and Sound”](https://www.tezzy.kz/blog/mehanicheskie-volny-fizika) explains the connection with the distance between crests in more detail.

> **Test trap: Common mistakes.**
>
> - Substituting k for λ in v = λν. If you are given the wave number, first find λ = 2π/k or use v = ω/k directly if you know ω.
> - Reading the coefficient of t as a frequency in hertz. If the equation gives you ω, divide it by 2π to get ν.
> - Carrying the minus sign on the x term into your answer for the magnitude of the velocity. Use the sign to determine the direction and take k as positive in your calculation.

## Check your understanding

### Check your understanding

**1. A wave has an angular frequency of 10π rad/s and a wave number of 0.5π rad/m. What is its phase velocity?**

- A) 4 m/s
- B) 5 m/s
- C) 20 m/s

<details><summary>Answer</summary>

**C) 20 m/s** — v = ω/k = 10π/(0.5π) = 20 m/s.

</details>

**2. The wave number is 2π rad/m. What is the wavelength?**

- A) 1 m
- B) 2 m
- C) 4 m

<details><summary>Answer</summary>

**A) 1 m** — λ = 2π/k. Here, 2π/(2π) = 1.

</details>

**3. Which way does the wave travel if the argument of the sine function is ωt + kx and both ω and k are positive?**

- A) In the positive x direction
- B) In the negative x direction
- C) The crests stay in place

<details><summary>Answer</summary>

**B) In the negative x direction** — For the phase to stay constant, x must decrease as t increases.

</details>

## How to study this topic in Tezzy

1. Open the [practice tests in Tezzy](https://www.tezzy.org/app), choose physics, and select questions on wave motion. Before you answer, write down the quantities you are given and their units. If you see an equation, start by writing down the coefficients of t and x.
2. If you get a question wrong, open the AI explanation. Find the step where you went wrong, whether it was reading a coefficient, converting units, or substituting values into the formula. Then close the explanation and work through the problem again to get a numerical answer.
3. Complete a round in the [formula drill](https://www.tezzy.org/app/drill). On a true-or-false card, try to justify your choice using the units. At the end of the round, review your mistakes and write down the formula you want to go over again.

## What else should you know about this topic?

[Period and frequency of mechanical oscillations](https://www.tezzy.kz/blog/mehanicheskie-kolebaniya-fizika), [standing waves on a string](https://www.tezzy.kz/blog/stoyachaya-volna-na-strune), interference, and diffraction.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**How are angular frequency and wave number related at a given wave speed?**

Their ratio equals the phase velocity: v = ω/k. When v is fixed, they change by the same factor.

**How are wave speed and wavelength related?**

Multiply the wavelength in meters by the frequency in hertz to get the speed in m/s. If you know the speed and frequency, use λ = v/ν to find the wavelength.

**How do you find the wavelength from the wave number?**

Divide 2π by k. If k is in rad/m, the result is in meters.

**How do you determine the direction of a wave from its equation?**

For positive ω and k, ωt − kx describes a wave traveling in the positive x direction, and ωt + kx describes a wave traveling in the negative x direction.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-svyazany-ciklicheskaya-chastota-i-volnovoe-chislo). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
