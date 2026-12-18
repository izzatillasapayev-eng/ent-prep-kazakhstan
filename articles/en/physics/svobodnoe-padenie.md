---
id: "svobodnoe-padenie"
title: "Free Fall Formulas, Gravitational Acceleration g, and Practice Problems"
description: "Learn the formulas for free fall and vertical throws, the units of gravitational acceleration g, and how to find speed and fall time. Work through problems with solutions."
language: "en"
category: "physics"
published: "2026-11-29"
source_url: "https://www.tezzy.kz/blog/svobodnoe-padenie-formuly"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["free fall formulas", "acceleration due to gravity", "free fall motion", "units of acceleration due to gravity", "free fall practice problems", "vertical upward throw"]
---

# Free Fall Formulas, Gravitational Acceleration g, and Practice Problems

Learn how to find the speed and duration of free fall, choose the sign of acceleration, and calculate how high a vertically thrown object rises. Includes three worked problems.

An object in free fall moves under the influence of gravity alone. If the object is released from rest, its speed after time t is **v = gt**, and the distance it falls is **h = gt²/2**. The acceleration due to gravity is vertically downward, with a magnitude near Earth’s surface of g ≈ 9.8 m/s².

Imagine filming a falling ball and saving frames at equal time intervals. In the first few frames, the ball moves only a little. As it falls, the distances between successive positions grow. This is what motion with constant acceleration looks like.

## What is acceleration due to gravity, and what units is it measured in?

Acceleration due to gravity g is measured in **m/s²**. When g = 10 m/s², the velocity component along a downward-pointing axis increases by 10 m/s every second. In problems, use the value of g given in the question.

At the same location, all objects in free fall have the same acceleration. If you release two objects of different masses from the same height at the same time and neglect air resistance, they reach the ground together. You can describe this motion using the general formulas for constant acceleration from the [guide to kinematics](https://www.tezzy.kz/blog/kinematika-formuly-po-fizike).

## Which free fall formulas do you need to solve problems?

### An object released from rest

Choose downward as the positive direction. Here, t is the time since the object was released, h is the distance it has fallen, and v is its speed at the end of that interval. Enter time in seconds and distance in meters to get speed in meters per second.

- **v = gt** — find speed from fall time.
- **h = gt²/2** — find distance traveled from time.
- **v = √(2gh)** — find speed from distance when the time is unknown.
- **t = √(2h/g)** — find fall time from distance.

The speed increases at a constant rate from zero to v. The average speed over that time is half the final speed. To find the distance, multiply that average by the time. Speed already contains one factor of t, so t² appears in the distance formula. The square-root formulas come from the same relationship when you solve for time given the height or substitute that time into the speed formula.

![A triangle of area h is highlighted under the speed graph.](https://www.tezzy.kz/blog/figures/svobodnoe-padenie/fall-speed.svg)

### An object thrown vertically upward

Choose upward as the positive direction and set zero at the launch point. Then v₀ is the initial upward speed, vᵧ is the velocity component along that axis, and y is the position relative to the launch point.

- **vᵧ = v₀ − gt** — velocity component at time t.
- **y = v₀t − gt²/2** — position at time t.
- **hₘₐₓ = v₀²/(2g)** — maximum height above the launch point.

Think of v₀t as how high the ball would rise if its initial velocity stayed constant. Subtract the correction for gravity from that distance. At the highest point, vᵧ = 0, so you can find the time to reach the top directly from the velocity equation. If the ball returns to its launch height, the ascent and descent take the same amount of time.

![Graph of the velocity component for an upward throw that returns to its starting height.](https://www.tezzy.kz/blog/figures/svobodnoe-padenie/throw-speed.svg)

## How do you solve these three free fall problems?

> **Example. A ball is dropped from a height of 20 m.**
>
> Find the fall time and the speed just before it hits the ground, given g = 10 m/s². Choose downward as the positive direction.
>
> t = √(2 · 20/10) = √4 = 2 s.
>
> v = 10 · 2 = 20 m/s. Check the result using the formula that does not require time. With a height of 20 m, you get v = √(2 · 10 · 20) = √400 = 20 m/s.
>
> **Answer** — 2 s and 20 m/s.

> **Example. An object falls 25 m in its final second.**
>
> The object is released from rest, and g = 10 m/s². Let t be the total fall time in seconds. To isolate the final second, subtract the distance traveled before it began from the total distance.
>
> 5t² − 5(t − 1)² = 25. Expanding the brackets gives 10t − 5 = 25, so t = 3 s.
>
> In three seconds, the object fell 5 · 3² = 45 m, and in the first two it fell 5 · 2² = 20 m. The difference is 25 m, as stated in the problem.
>
> **Answer** — 45 m.

> **Example. A ball is thrown vertically upward at 20 m/s.**
>
> Find the maximum height and the time it takes to return to its launch height, given g = 10 m/s².
>
> At the highest point, 20 − 10t = 0, so t = 2 s. The position equation gives y = 20 · 2 − 10 · 2²/2 = 40 − 20 = 20 m.
>
> The descent to the launch height also takes 2 s. To check the position after 4 s, calculate y = 20 · 4 − 10 · 4²/2 = 80 − 80 = 0 m.
>
> **Answer** — 20 m above the launch point, returning after 4 s.

## How can you remember the signs and avoid common mistakes?

Before plugging in values, draw one arrow for the positive direction of the axis and another for the downward acceleration. If the arrows point in opposite directions, the acceleration term in the velocity component is negative. To review the formulas for falling from rest, try reconstructing them from two clues. Speed increases at a constant rate, and distance equals average speed times time. This way of reviewing is described in the article on [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie).

> **Common test trap. Where mistakes happen most often.**
>
> At the highest point of an upward throw, the velocity is momentarily zero and the acceleration still points downward. With upward chosen as positive, a negative vᵧ during descent shows the direction of motion. Speed is taken as positive. You can double the ascent time when the ball returns to its starting height.

## Check your understanding

### Check your understanding

**1. An object is released from rest. How many meters does it fall in the first 5 s if g = 10 m/s²?**

- A) 25 m
- B) 50 m
- C) 125 m
- D) 250 m

<details><summary>Answer</summary>

**C) 125 m** — Plugging in the time gives h = 10 · 5²/2 = 125 m.

</details>

**2. What units is acceleration due to gravity measured in?**

- A) m
- B) m/s
- C) m/s²
- D) s

<details><summary>Answer</summary>

**C) m/s²** — Acceleration describes the change in velocity, measured in m/s, per unit of time in seconds.

</details>

**3. A ball is thrown upward at 15 m/s. What is its velocity component after 2 s if upward is positive and g = 10 m/s²? The ball is still in the air.**

- A) −5 m/s
- B) 5 m/s
- C) 0 m/s
- D) 35 m/s

<details><summary>Answer</summary>

**A) −5 m/s** — vᵧ = 15 − 10 · 2 = −5 m/s. The ball is already moving downward.

</details>

## How to study this topic in Tezzy

1. Open the [Tezzy tests](https://www.tezzy.org/app), select Physics, and take a test on this topic. Before each calculation, mark the direction of the axis on your scratch paper and write down the quantity you need to find. After answering, check that the units match what the question asks for.
2. If you make a mistake, open the AI explanation for the question and find the step where a sign changed or an extra exponent appeared. Then close the solution and work through that step again on your own.
3. In the [formula trainer](https://www.tezzy.org/app/drill), complete a round of “True / False” cards. Say aloud when each formula applies, especially when you see an initial velocity or a return time. You can review your mistakes at the end of the round.

## What else is worth knowing about this topic?

Horizontal launches, launches at an angle to the horizontal, and [Newton’s laws](https://www.tezzy.kz/blog/zakony-nyutona-prostymi-slovami). Tezzy tests on this topic let you practice with different conditions and check your solution steps against the AI explanations.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty): a topic based on the UNT (ENT) exam specifications, with audio and a quiz right after reading.

## Frequently asked questions

**What units is acceleration due to gravity measured in?**

In meters per second squared (m/s²). This tells you how many meters per second the velocity component changes in one second.

**How do you find an object’s free fall speed after 3 seconds?**

If the initial velocity is zero, multiply g by the time. With g = 10 m/s², the speed after 3 s is 30 m/s.

**How do you find the free fall time from a known height?**

For a fall from rest, double the height h, divide by g, and take the square root. If h is in meters and g is in m/s², the time will be in seconds.

**What is the acceleration at the highest point of an upward throw?**

The acceleration still has magnitude g and points downward. If upward is the positive direction, its component is −g.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/svobodnoe-padenie-formuly). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
