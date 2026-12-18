---
id: "zamedlenie-vremeni-sto"
title: "Relativistic Time Dilation: Formula and Calculations"
description: "Learn the time dilation formula with two worked problems. Find out which clock measures proper time and how to calculate speed from the ratio of time intervals."
language: "en"
category: "physics"
published: "2026-12-05"
source_url: "https://www.tezzy.kz/blog/zamedlenie-vremeni-formula"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["time dilation formula", "relativistic time dilation practice problems", "proper time in special relativity", "Lorentz factor", "how to calculate speed from the ratio of time intervals"]
---

# Relativistic Time Dilation: Formula and Calculations

Which clock measures proper time? Compare the intervals on a spacecraft and on Earth, then use the two measurements to find the speed.

The formula **τ = γτ₀** describes relativistic time dilation. If two signals are sent from the same point on a spacecraft, the clock at that point measures the proper time τ₀ between them. In Earth's frame, the interval τ between the same events is longer because the spacecraft is moving relative to Earth and the factor γ is greater than one.

## How does the time dilation formula work?

**Proper time** is the interval between two events that occur at the same point in a reference frame. A single clock at rest at that point measures it. In the spacecraft example, both events happen at the same transmitter. As the spacecraft flies, the transmitter changes position relative to Earth, so the events have different coordinates in Earth's frame.

τ = γτ₀

γ = 1/√(1 − v²/c²)

Here v is the speed of the clock relative to the frame in which τ is measured, c is the speed of light in a vacuum, and γ is the dimensionless Lorentz factor. The formulas apply in inertial reference frames when 0 ≤ v < c. At v = 0, the denominator equals one, so the intervals are equal. At a nonzero speed, the denominator is less than one and τ is greater than τ₀.

![Lorentz factor as a function of speed expressed as a fraction of the speed of light.](https://www.tezzy.kz/blog/figures/zamedlenie-vremeni-sto/lorentz-factor.svg)

### Where does the difference come from?

Imagine a light clock. A pulse travels from one mirror to the other, reflects, and returns to the first mirror. One tick is the time it takes the pulse to return to the starting mirror. Next to the clock, you see the light travel straight between the mirrors and back.

If the clock is moving sideways relative to you, perpendicular to the beam, the mirrors shift while the pulse is in flight. In your frame, the beam travels along diagonal segments. Each segment is longer than the straight path between the mirrors in the clock's frame. You can see why from the [Pythagorean theorem](https://www.tezzy.kz/blog/teorema-pifagora-formula). The speed of light in a vacuum is the same in both frames, so the longer path takes more time.

![Path of a light pulse in two reference frames.](https://www.tezzy.kz/blog/figures/zamedlenie-vremeni-sto/light-clock.svg)

## How do you solve time dilation problems?

In a direct problem, the speed is given and you can use it to find γ. In an inverse problem, divide the observer's interval by the proper time interval to find γ, then use it to calculate the speed. The speed is constant in both problems below, as in [uniform motion](https://www.tezzy.kz/blog/kinematika-formuly-po-fizike).

### Direct problem: How much time passed on board and on Earth?

> **Example.**
>
> A spacecraft is flying at 0,8c relative to Earth. A transmitter sends two signals from the same point in the cabin. The onboard clock next to the transmitter measures 12 ns. What interval between the two transmissions is measured in Earth's frame?
>
> Both transmissions took place next to the onboard clock, so 12 ns is the proper time τ₀. At a speed of 0,8c, the square root √(1 − 0,8²) equals 0,6, and the factor is γ = 1/0,6 = 5/3.
>
> τ = (5/3) · 12 ns = 20 ns.
>
> **Answer.** On the spacecraft, 12 ns passed. In Earth's frame, 20 ns passed.

### Inverse problem: How do you find speed from two time intervals?

> **Example.**
>
> A spacecraft traveled from Earth to a star at a constant speed. From departure to arrival, 3 years passed on the onboard clock and 5 years passed in Earth's frame. Find the spacecraft's speed relative to Earth.
>
> A single onboard clock records departure and arrival, so 3 years is the proper time interval. Divide the interval in Earth's frame by the onboard interval to get γ = τ/τ₀ = 5/3.
>
> Rearranging the Lorentz factor formula gives v = c√(1 − 1/γ²). Substitute the ratio of the intervals.
>
> **v = c√(1 − (3/5)²) = (4/5)c = 0,8c.**

## How can you remember which interval is longer?

Next to τ₀, write a short reminder: “both events at the same clock.” If the problem mentions Earth, a spacecraft, and a laboratory, check the coordinates of the events in each frame in turn. That will show you which interval to multiply by γ and which to divide by it.

> **Test trap: Common calculation mistakes.**
>
> - Swapping the intervals. If you get γ less than one at a nonzero speed, check the order of division.
> - Substituting v/c for the entire square root. At v = 0,8c, first square 0,8, subtract the result from one, and then take the square root.
> - Using the time when the signal arrives. In problems about flashes, make sure both intervals refer to the same pair of events, such as two transmissions.

## Where does this topic come up next?

You'll need to make the same choice of reference frame in problems about traveling to a star. To see how the formula relates to the constant speed of light, read about the [postulates of special relativity](https://www.tezzy.kz/blog/teoriya-otnositelnosti).

## Check your understanding

### Check your understanding

**1. Two flashes occur at the same lamp on a moving cart. Which clock measures the proper time between the flashes?**

- A) A clock at the first position marker in the lab
- B) A single clock next to the lamp on the cart
- C) Two synchronized clocks at different points in the lab
- D) All the clock readings give the proper time

<details><summary>Answer</summary>

**B) A single clock next to the lamp on the cart** — In the cart's frame, both flashes happen at the same lamp. A clock at rest next to it measures τ₀.

</details>

**2. How do the intervals compare if the clock is at rest relative to the observer?**

- A) The proper time interval is shorter than the observer's interval
- B) The proper time interval is longer than the observer's interval
- C) The two intervals are equal
- D) Both intervals are zero

<details><summary>Answer</summary>

**C) The two intervals are equal** — At v = 0, the Lorentz factor is γ = 1. The intervals are equal.

</details>

**3. The lab interval is twice the proper time interval. What is the speed of the moving clock?**

- A) (√3/2)c
- B) 0,5c
- C) 0,8c
- D) 2c

<details><summary>Answer</summary>

**A) (√3/2)c** — Since γ = 2, the expression under the square root in the speed formula is 1 − 1/4 = 3/4. Its square root is √3/2.

</details>

## How to study this topic in Tezzy

1. Open the [physics tests](https://www.tezzy.org/app) and select the topic on the basics of relativity. Next to each solution, write down where the two events took place and which clock measures the proper time interval.
2. After the test, open the AI explanations for the questions you got wrong. Compare the formula and the full solution with your notes. If the mistake happened before you plugged in the numbers, check which interval you put in the numerator.
3. Do a round in the [formula trainer](https://www.tezzy.org/app/drill). Before choosing “true” or “false,” try to explain how each symbol relates to the problem. At the end of the round, revisit your mistakes and check the rule using the numbers from any example above.

## What else should you know about this topic?

Length contraction, the relativity of simultaneity, and relativistic velocity addition. You can practice calculating time intervals in a Tezzy topic test with AI explanations.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage aligned with the UNT (ENT) specifications, audio, and a test right after the reading.

## Frequently asked questions

**What is proper time in special relativity?**

It is the interval between two events in the frame where they happen at the same point. A single clock at rest at that point measures it.

**When is the proper time interval equal to the observer's interval?**

The intervals are equal if the clock is at rest relative to the observer. The Lorentz factor is then equal to one.

**How do you find speed from the ratio of time intervals?**

Divide the observer's interval by the proper time interval to get γ. Then calculate the speed using v = c√(1 − 1/γ²).

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/zamedlenie-vremeni-formula). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
