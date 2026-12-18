---
id: "srednyaya-skorost-dvizheniya"
title: "Average speed: the formula for a trip with multiple segments"
description: "Learn to calculate average speed when speeds vary. Explore formulas and problems for two equal distances, equal time intervals, and a trip with a stop."
language: "en"
category: "physics"
published: "2026-12-06"
source_url: "https://www.tezzy.kz/blog/srednyaya-skorost-dvizheniya"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["average speed", "how to calculate average speed at different speeds", "average speed formula", "average speed over equal distances", "average speed including stops"]
---

# Average speed: the formula for a trip with multiple segments

Compare average speed over equal distances and equal time intervals. See how a stop affects the result.

To find **average speed**, divide the total distance travelled by the time from start to finish. This includes any stops. If you know the speeds on individual segments, first work out the missing distances or times.

Imagine two trips. On both trips, a car travels at 60 km/h for one segment and 40 km/h for the other. On the first trip, the distance is split evenly. On the second, the time is split evenly. The speeds are the same, but the averages differ.

## How do you find the average speed when the speeds vary?

Average speed gives the distance travelled per unit of time on average. Let s₁, s₂, … be the lengths of the segments, t₁, t₂, … their durations, and v₁, v₂, … the constant speeds on those segments. This gives the following formula.

**v₍ср₎ = (s₁ + s₂ + …) / (t₁ + t₂ + …) = (v₁t₁ + v₂t₂ + …) / (t₁ + t₂ + …)**

If you know the distance and speed, find the time spent travelling on that segment using **tᵢ = sᵢ/vᵢ**. If you know the time and speed, find the distance using **sᵢ = vᵢtᵢ**. Then add the distances, add the durations, and divide the first sum by the second.

## Why do equal distances and equal time intervals use different formulas?

### Two segments of equal length

When the speed is constant on each of two segments of equal length and there are no stops, use **v₍ср₎ = 2v₁v₂ / (v₁ + v₂)**. The slower segment takes longer, so it has a greater effect on the result. To see this, work out how long each half takes.

> **Example.**
>
> A car travels the first half of its journey at 60 km/h and the second half at 40 km/h. Let each half be s km long. The trip takes s/60 + s/40 hours, and the total distance is 2s km. The length s cancels when you divide. The shorter formula gives the same answer.
>
> **v₍ср₎ = 2 · 60 · 40 / (60 + 40) = 48 km/h.**

### Two equal time intervals

If the total time consists of two equal intervals with constant speeds, **v₍ср₎ = (v₁ + v₂) / 2**. Each speed is multiplied by the same amount of time, and the denominator contains two of those intervals. The duration of one interval cancels in the division, leaving half the sum of the speeds.

> **Example.**
>
> Use the same speeds, with the car now spending the same amount of time at 60 km/h and 40 km/h. If each segment took t hours, the car travelled 60t + 40t kilometres in 2t hours. Divide distance by time to get **(60 + 40) / 2 = 50 km/h**.

![Distance graphs for equal distances and equal time intervals.](https://www.tezzy.kz/blog/figures/srednyaya-skorost-dvizheniya/equal-segments.svg)

## How do you account for a stop and check your work before dividing?

While the car is stopped, the distance travelled stays the same and time keeps passing. Treat the stop as a separate interval with zero distance. The total trip time begins at departure and ends at arrival.

![Distance graph with a horizontal section during a stop.](https://www.tezzy.kz/blog/figures/srednyaya-skorost-dvizheniya/stop.svg)

> **Example.**
>
> A bus reaches a stop, waits, and continues on its route. In the numerator, write the distances travelled before and after the stop. The denominator includes the time for both segments and the stop itself. Check the wording of the problem. If it asks for the average speed for the whole trip, use the time from departure to arrival. If it asks for the average while the bus was moving, add up only those intervals. The distance is the same in both fractions, so including the stop gives a lower result.

> **Test trap: Common mistakes.**
>
> Before averaging two speeds, check that “half” refers to time. If you are calculating average speed for the whole trip, include stops in the denominator. Use consistent units before adding. For example, for an answer in km/h, write distances in kilometres and times in hours.

If you turn around, add the length of the return segment to the total distance. If the problem asks for average velocity based on **displacement**, look at the starting and ending points. Review the difference between distance and displacement in the [kinematics](https://www.tezzy.kz/blog/kinematika-formuly-po-fizike) section.

## Quick quiz

### Check your understanding

**1. A car travelled without stopping at 60 km/h and 40 km/h. Its average speed was 50 km/h. What was the same on both segments?**

- A) Time spent travelling
- B) Distance travelled
- C) Both time and distance travelled

<details><summary>Answer</summary>

**A) Time spent travelling** — Half the sum of the speeds is 50 km/h. For equal distances, the longer time on the slower segment would give 48 km/h.

</details>

**2. A car travelled half the distance at 60 km/h and the other half at 40 km/h. On which segment did it spend more time?**

- A) The segment at 60 km/h
- B) The segment at 40 km/h
- C) Both segments took the same amount of time

<details><summary>Answer</summary>

**B) The segment at 40 km/h** — The distances are equal. Dividing the distance by the lower speed gives a longer time.

</details>

**3. A bus waited at a stop along the way. What does this pause change when you calculate average speed for the whole trip?**

- A) It only increases the distance travelled
- B) It increases both distance and time
- C) It only increases the total time

<details><summary>Answer</summary>

**C) It only increases the total time** — At the stop, time keeps passing while the distance stays the same.

</details>

## How to study this topic in Tezzy

1. Open the [topic quizzes](https://www.tezzy.org/app) and choose kinematics questions. Write down the distance and the time separately before choosing an answer. If there is a stop, write it alongside the other intervals so you include it in the total.
2. After the quiz, open the AI review for each question you got wrong. Compare the steps with your own and find the first line where the numbers differ. If the error was in the time, recalculate the denominator and check your answer again.
3. Open the [formula practice tool](https://www.tezzy.org/app/drill) and complete a round of true-or-false cards. Before judging a formula, say when it applies. At the end of the round, review your mistakes and go over the formulas you were unsure about.

## What else should you know about this topic?

Motion graphs, [free fall](https://www.tezzy.kz/blog/svobodnoe-padenie-formuly), and [circular motion](https://www.tezzy.kz/blog/dvizhenie-po-okruzhnosti). You can practice these problems in Tezzy quizzes with AI feedback on your answers.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage aligned to the UNT (ENT) specification, audio, and a quiz right after the reading.

## Frequently asked questions

**How do you find average speed over several segments?**

Add the lengths of the segments and divide by the total time. If you know the length of a segment and the constant speed on it, divide the length by the speed to find the time.

**Can you add two speeds and divide by two?**

Yes, if the total time consists of two intervals of equal duration and the speed on each interval is constant.

**Does time spent stopped count towards the average speed for the whole trip?**

Yes. Use the elapsed time between departure and arrival. The distance stays the same during a stop, so for the same trip length, a pause lowers the average speed.

**What units should you use for average speed?**

Dividing metres by seconds gives m/s, and dividing kilometres by hours gives km/h. Convert all distances and time intervals to consistent units before calculating.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/srednyaya-skorost-dvizheniya). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
