---
id: "radiolokaciya-rasstoyanie"
title: "Radar: How to Find Distance from Echo Delay"
description: "Learn the radar distance formula, why you halve the signal’s total travel distance, and how to calculate the echo return time from the range to an object."
language: "en"
category: "physics"
published: "2026-12-01"
source_url: "https://www.tezzy.kz/blog/radiolokaciya-formula-rasstoyaniya"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["radar distance formula", "radar signal travel time problems", "distance to an object from echo delay", "radio signal return time", "how radar measures distance to an object", "worked radar distance problems"]
---

# Radar: How to Find Distance from Echo Delay

Calculate distance from echo delay and signal return time from a known range. The examples show how to convert time to seconds.

In radar, the distance to an object is calculated using **s = ct/2**. Multiply the speed of the radio wave by the time from sending the pulse to receiving the echo, then divide the result by two. To get the answer in meters, use speed in meters per second and time in seconds.

Imagine that an antenna sent a pulse toward an airplane. The airplane reflected the signal, and the antenna received the echo. The antenna switches from transmitting to receiving, and the radar measures the echo delay.

## Why do you divide by two in the distance formula?

Draw two dots on a piece of paper to represent the radar and the object, and connect them with arrows pointing in both directions. Each arrow has length s. While the radar waits for the echo, the signal travels both segments, so the product ct gives the total distance, 2s. Divide that distance in half to find the length of one arrow.

![The path of the pulse from the antenna to the object and back.](https://www.tezzy.kz/blog/figures/radiolokaciya-rasstoyanie/signal-path.svg)

- **s** is the distance from the radar to the object, in meters.
- **t** is the time from sending the pulse to receiving its echo, in seconds.
- **c** is the speed of light in a vacuum. In problems where the radio wave travels through air, use **c = 3 · 10⁸ m/s**.

You can use the same diagram to solve the reverse problem. If you already know the distance to the object, double it to get the total distance and divide by the speed. Rearranging s = ct/2 gives **t = 2s/c**.

## How do you solve radar problems?

For both problems, take the speed of the radio wave in air to be approximately equal to the speed of light in a vacuum.

> **Example. Finding range from echo delay.**
>
> An antenna received an echo from an airplane 200 μs after sending a pulse. How far away is the airplane?
>
> Convert the time to seconds to get 200 μs = 2 · 10⁻⁴ s. This is the travel time to the airplane and back. Using s = ct/2 gives (3 · 10⁸ · 2 · 10⁻⁴)/2 m = 3 · 10⁴ m, or **30 km**.

> **Example. Signal return time.**
>
> An object is 300 m from a radar. What echo delay will the radar show?
>
> Double the distance and divide by the speed. t = (2 · 300)/(3 · 10⁸) s = 2 · 10⁻⁶ s, or **2 μs**. That is the time from sending the pulse to receiving its echo.

![Graph of the distance from the radar to the pulse over time.](https://www.tezzy.kz/blog/figures/radiolokaciya-rasstoyanie/echo-time.svg)

## What should you check before substituting values?

> **Test trap.**
>
> Label three events on your diagram in order: transmission → reflection → reception. The echo delay covers both legs of the trip. If the problem gives only the time up to reflection, multiplying the speed by that time already gives the one-way distance.
>
> Watch the prefixes. 1 μs = 10⁻⁶ s, and 1 ms = 10⁻³ s. Review [scientific notation](https://www.tezzy.kz/blog/standartnyy-vid-chisla) to check the powers of ten. The echo must arrive after transmission ends and before the next pulse is sent.

## Check your understanding

### Check your understanding

**1. How do you find the total distance traveled by a radio wave if the radar receives the echo t seconds after sending it?**

- A) ct/2
- B) ct
- C) 2ct
- D) c/t

<details><summary>Answer</summary>

**B) ct** — In t seconds, the signal travels to the object and back. The total distance is the speed c multiplied by the time t.

</details>

**2. How does the echo delay change if the distance to the object doubles and the signal speed stays the same?**

- A) It halves
- B) It stays the same
- C) It doubles
- D) It quadruples

<details><summary>Answer</summary>

**C) It doubles** — The formula t = 2s/c shows that the delay is directly proportional to the distance s.

</details>

**3. What time interval does t represent in the formula s = ct/2?**

- A) From sending the pulse to receiving its echo
- B) From sending the pulse to its reflection from the object
- C) From the start to the end of transmission of one pulse
- D) Between the transmissions of consecutive pulses

<details><summary>Answer</summary>

**A) From sending the pulse to receiving its echo** — The formula uses the travel time to the object and back.

</details>

## How to study this topic in Tezzy

1. Open the [physics tests](https://www.tezzy.org/app) and choose electromagnetic waves. Before calculating, write down which time interval you are given and its units. If the problem involves reflection, sketch the signal path next to your notes.
2. After answering, open the AI explanation and compare your solution with the full solution. If your result differs, find the first step where the calculations diverge. Check your unit conversion and where your calculation accounts for the return trip.
3. Open the [formula trainer](https://www.tezzy.org/app/drill) and do a round of true/false cards. Before choosing an answer, say what the letters stand for. After the round, review your mistakes and then find the echo delay from a distance again.

## What else should you know about this topic?

Radio communication, antenna tuning, and the [electromagnetic spectrum](https://www.tezzy.kz/blog/elektromagnitnye-volny-shkala). In Tezzy, you can take tests on the topic and review your mistakes with AI.

> **Study notes for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a test right after the reading.

## Frequently asked questions

**How do you find the distance to an object from the signal return time?**

Substitute the echo delay in seconds into s = ct/2. With a speed of c = 3 · 10⁸ m/s, the answer will be in meters.

**Why do you divide by two in the radar formula?**

The radio wave covers the same distance twice. Half the distance from the antenna to the object and back gives the range you are looking for.

**How do you find the signal return time if you know the distance?**

Use t = 2s/c. Enter the distance in meters and the speed in meters per second to get the echo delay in seconds.

**How do you convert microseconds to seconds for a radar problem?**

Multiply the number of microseconds by 10⁻⁶. For milliseconds, the multiplier is 10⁻³.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/radiolokaciya-formula-rasstoyaniya). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
