---
id: "dvizhenie-po-okruzhnosti"
title: "Circular Motion: Centripetal Acceleration, Period, and Frequency"
description: "Learn how period, frequency, and speed are related in circular motion and which formula gives centripetal acceleration. Includes two worked problems."
language: "en"
category: "physics"
published: "2026-11-29"
source_url: "https://www.tezzy.kz/blog/dvizhenie-po-okruzhnosti"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["circular motion", "centripetal acceleration formula", "period and frequency of rotation", "circular motion practice problems", "circular motion formulas"]
---

# Circular Motion: Centripetal Acceleration, Period, and Frequency

Why an object can accelerate at constant speed and how to calculate its acceleration from its linear speed, angular velocity, or period.

Circular motion is uniform if the speed stays constant. At any instant, the velocity points along the tangent, and the centripetal acceleration points toward the center of the circle. Its magnitude is given by **a_ц = v²/R**, where v is the speed and R is the radius. The period tells you how long one revolution takes, and the frequency tells you how many revolutions occur per unit of time.

Imagine a bicycle wheel spinning on a fixed axle. Put a mark on the rim and picture following it from above. The mark moves in different directions at different points on the circle, even though it travels along arcs of equal length in equal amounts of time.

## Period and frequency of rotation: How are T, ν, ω, and v related?

Suppose an object makes N revolutions in time t. To find the time for one revolution, divide the total time by the number of revolutions. To find the number of revolutions per second, swap the numerator and denominator.

- **Period T:** T = t/N. It is measured in seconds.
- **Frequency ν:** ν = N/t = 1/T. It is measured in hertz (Hz), or s⁻¹.
- **Angular velocity ω:** ω = φ/t = 2π/T = 2πν. Enter the angle of rotation φ in radians to get the answer in rad/s.
- **Linear speed v:** v = 2πR/T = 2πRν = ωR. Enter the radius R in meters to get the speed in m/s.

Where do the last two lines come from? In one revolution, the radius turns through 2π radians, and the point travels a distance of 2πR. Divide both quantities by the same time T. To review why the distance traveled in one revolution is 2πR, see the guide to [circumference and arc length](https://www.tezzy.kz/blog/ploshchad-kruga-formula).

![The distance a point travels and the angle through which the radius turns in one revolution.](https://www.tezzy.kz/blog/figures/dvizhenie-po-okruzhnosti/odin-oborot.svg)

## Centripetal acceleration in terms of speed, radius, and period

Draw a circle and mark two nearby points on it. At each point, draw a velocity arrow tangent to the circle and pointing in the direction of motion. Move both arrows so their tails meet. The arrow from the tip of the first velocity vector to the tip of the second shows the change in velocity. As the points get very close, this difference vector points more and more directly toward the center. The guide to [vectors](https://www.tezzy.kz/blog/vektory-formuly-koordinaty) can help with the diagram.

![Velocity vectors at two points and their difference.](https://www.tezzy.kz/blog/figures/dvizhenie-po-okruzhnosti/izmenenie-skorosti.svg)

**a_ц = v²/R = ω²R = vω = 4π²R/T²**

All these expressions give the magnitude of the same acceleration in m/s². If you know v and R, use the first fraction. If you know ω and R, use ω²R. If you know the period and radius, use the last fraction. You can get these expressions from v²/R by substituting the relationships from the previous section. For example, replace one of the two factors of v with ωR and cancel R to get vω.

The two arrows help explain why speed is squared. With the same radius and over the same short time interval, a faster point travels along a longer arc, so its velocity turns through a larger angle. Its velocity arrow is also longer. One factor of v accounts for the length of the arrow, and the other accounts for how fast it turns at that radius.

## Worked problems on circular motion

Before calculating, write down what you know about the revolutions and which quantity you need to find. In the first problem, it is easier to start with frequency because the number of revolutions is given for a specific amount of time. In the second problem, you already know the period, so you can calculate the acceleration directly and state its direction separately.

> **Example.**
>
> **1. Frequency, period, and speed of a mark.** A wheel with a radius of 25 cm spins steadily at 120 rpm. Find ν, T, ω, and v for a mark on the rim.
>
> Convert the units. You get 25 cm = 0.25 m and 120 rpm = 120/60 rev/s = 2 Hz. Then T = 1/2 = 0.5 s, and ω = 2π · 2 = 4π rad/s. For the mark on the rim, v = 4π · 0.25 = π m/s.
>
> **Answer:** 2 Hz, 0.5 s, 4π rad/s, π m/s.

> **Example.**
>
> **2. Acceleration from a given period.** A point moves at constant speed around a circle of radius 1 m and completes one revolution in 2 s. Find the magnitude and direction of its acceleration.
>
> Substitute the period and radius directly to get a_ц = 4π² · 1/2² = π² m/s². Check it another way. Since ω = 2π/2 = π rad/s, you get ω²R = π² · 1 m/s².
>
> **Answer:** π² m/s², toward the center of the circle.

## How do you remember the formulas and avoid mistakes?

Write two questions in the margin: “How many seconds per revolution?” and “How many revolutions per second?” The first will remind you of T and the second of ν. For v and ω, picture one revolution. The point travels the circumference in meters, and the radius sweeps through one full turn in radians.

Try reconstructing both speed formulas from a diagram. Label the distance traveled in one revolution along the circle and the angle swept by the radius near the center. Mark the shared time T next to them so you can see what to divide by the period.

> **Test pitfall.**
>
> In questions about a change in radius, first underline which speed stays constant. If v stays the same, a larger radius decreases a_ц because R is in the denominator of v²/R. If ω stays the same, a larger radius increases a_ц according to ω²R. Check the units before substituting. Convert revolutions per minute to revolutions per second, and halve the diameter to get the radius.

## Check your understanding

### Check your understanding

**1. A point makes 10 revolutions in 5 s. What is the period?**

- A) 2 s
- B) 0.5 s
- C) 5 s
- D) 10 s

<details><summary>Answer</summary>

**B) 0.5 s** — Divide the total time by the number of revolutions to get 5/10 = 0.5 s.

</details>

**2. The circle has a radius of 4 m and the speed is 6 m/s. What is the magnitude of the centripetal acceleration?**

- A) 1.5 m/s²
- B) 6 m/s²
- C) 9 m/s²
- D) 24 m/s²

<details><summary>Answer</summary>

**C) 9 m/s²** — The square of the speed is 36. Divide it by 4 to get 9 m/s².

</details>

**3. By what factor does the acceleration change if the linear speed doubles and the radius stays the same?**

- A) It doubles
- B) It halves
- C) It stays the same
- D) It quadruples

<details><summary>Answer</summary>

**D) It quadruples** — The numerator of v²/R gains a factor of 2² = 4, and the denominator stays the same.

</details>

## How to study this topic in Tezzy

1. Open the [physics quizzes](https://www.tezzy.org/app) and choose problems on this topic. Before calculating, write down the given information and mark what you need to find. If the problem gives a number of revolutions, check the time interval over which they were counted.
2. Open the AI explanation for each mistake and compare it with your solution. Find the first line where the two differ. Check whether the confusion came from converting units, choosing a formula, or doing the calculation.
3. Do a round in the [formula trainer](https://www.tezzy.org/app/drill). Before answering “true” or “false,” try to explain to yourself where the radius goes and which quantity should be squared. At the end of the round, revisit the cards you got wrong.

## What else should you know about this topic?

Useful topics to study next include distance and displacement on a circle, nonuniform rotation, and the rolling motion of a wheel. These build on [kinematics](https://www.tezzy.kz/blog/kinematika-formuly-po-fizike), and the quizzes in Tezzy let you practice problems with AI explanations of your mistakes.

> **Study notes on this topic** — [Tezzy](https://www.tezzy.kz/konspekty) covers the topic according to the UNT (ENT) specifications, with audio and a quiz right after the reading.

## Frequently asked questions

**What is uniform circular motion?**

It is motion along a circular path in which an object covers arcs of equal length in equal amounts of time. The velocity vector keeps turning throughout the motion.

**How do you find centripetal acceleration from the period?**

Use a_ц = 4π²R/T². With the period in seconds and the radius in meters, the acceleration is in m/s².

**How do you find centripetal acceleration from angular velocity?**

Square the angular velocity and multiply by the radius to get a_ц = ω²R. Enter the angular velocity in rad/s.

**How do you convert frequency from revolutions per minute to hertz?**

Divide the number of revolutions per minute by 60. One hertz corresponds to one revolution per second.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/dvizhenie-po-okruzhnosti). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
