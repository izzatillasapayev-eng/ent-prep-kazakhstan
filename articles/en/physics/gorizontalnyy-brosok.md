---
id: "gorizontalnyy-brosok"
title: "Horizontal projectile motion: formulas for time, range, and speed"
description: "Explore horizontal projectile motion without air resistance. Find the range from the height and initial speed, work out the height from the flight time, and check the signs of the components."
language: "en"
category: "physics"
published: "2026-12-06"
source_url: "https://www.tezzy.kz/blog/gorizontalnyy-brosok-formuly"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["horizontal projectile motion", "how to find the range of a horizontal projectile", "horizontal projectile time of flight", "speed of a horizontally launched projectile", "projectile launch height from flight time"]
---

# Horizontal projectile motion: formulas for time, range, and speed

Learn how to find the horizontal range, launch height, and speed just before landing. Work through two examples and take a quick quiz on signs and formulas.

To find the range of a horizontally launched projectile, first calculate the fall time t = √(2h/g), then multiply it by the initial speed v₀. This gives L = v₀√(2h/g), where h is the launch height above the landing point and g is the magnitude of the acceleration due to gravity. These formulas apply when air resistance can be ignored.

Imagine two balls at the edge of a table. One rolls horizontally off the edge, and you release the other from the same height at the same moment. If you ignore air resistance, both hit the floor at the same time. Horizontal speed changes where the ball lands, and the vertical motion determines how long it takes to reach the floor in both cases.

## Why does flight time depend on height?

Point the x-axis in the launch direction and the y-axis upward. Place the origin at landing level directly below the launch point. At launch, x = 0 and y = h. At landing, y = 0.

The horizontal motion has constant speed. In equal time intervals, the ball moves equal distances horizontally. The initial vertical velocity is zero, and the acceleration points downward. This is vertical [free fall](https://www.tezzy.kz/blog/svobodnoe-padenie-formuly), with the same time t as in the horizontal calculation.

- Horizontal coordinate — **x = v₀t**.
- Vertical coordinate — **y = h − gt²/2**.
- Time to reach y = 0 — **t = √(2h/g)**.
- Horizontal range — **L = v₀√(2h/g)**.

![Positions of the ball at equal time intervals.](https://www.tezzy.kz/blog/figures/gorizontalnyy-brosok/trajectory.svg)

At landing, the distance the object has fallen is exactly equal to its starting height. So when y = 0, you get **h = gt²/2**. If you know the height, take the positive square root to find the time. If you know the time, you can calculate the height directly.

## How do you find range, height, and speed in worked examples?

The speed after time t is **v = √(v₀² + (gt)²)**. Think of the horizontal and vertical components as the legs of a right triangle. The horizontal component stays at v₀, while the vertical component points down and has magnitude gt. The hypotenuse gives the speed by the [Pythagorean theorem](https://www.tezzy.kz/blog/teorema-pifagora-formula).

> **Example of finding range and speed from launch height.**
>
> A ball is launched horizontally from a height of 20 m at a speed of 15 m/s. Find its range and its speed just before landing. Use g = 10 m/s² and ignore air resistance.
>
> First calculate the time it takes to fall vertically. You get **t = √(2 · 20 / 10) = 2 s**. In that time, the ball travels 15 · 2 = 30 m horizontally.
>
> Just before landing, the horizontal velocity component is 15 m/s and the vertical component is −20 m/s. The minus sign shows that the vertical component points downward. To calculate the speed, square both components. This gives √(15² + 20²) = 25 m/s.
>
> **Answer.** The range is 30 m and the speed is 25 m/s.

![Right triangle showing the ball's velocity components just before landing.](https://www.tezzy.kz/blog/figures/gorizontalnyy-brosok/velocity.svg)

> **Example of finding height from flight time.**
>
> A ball is launched horizontally from a platform and hits the ground after 2 s. Find the platform's height if g = 10 m/s² and air resistance can be ignored.
>
> Substitute the time into the height formula. This gives **h = 10 · 2² / 2 = 20 m**. To check, substitute this height and the same time into the equation for y. The difference 20 − 20 is zero, as it should be at ground level.

## How do you remember the steps and check the signs?

Label two arrows on a piece of scratch paper. Write “when it lands” next to the vertical arrow and “where it lands” next to the horizontal one. If the question asks for speed, add a triangle using the two components. The drawing shows how to find the time and which values go under the square root.

> **Common mistakes on horizontal projectile questions.**
>
> - If y points up, the vertical acceleration is −g and the vertical velocity component is negative after launch. The height h is positive. To check your work, plug the time into y = h − gt²/2 and make sure the result is zero at landing level.
> - To calculate the range, multiply the time by the horizontal speed v₀. The total speed also accounts for downward motion.
> - Watch the grouping under the square root in the time formula. Divide the entire numerator 2h by g before taking the square root.

## Where else is it useful to split motion into components?

The same two-axis diagram comes in handy when a ball is launched at an angle to the horizontal. Then the initial velocity has a vertical component. The [article on kinematics](https://www.tezzy.kz/blog/kinematika-formuly-po-fizike) covers the general steps for working with coordinates and components.

## Quick quiz

### Check your understanding

**1. A ball is launched horizontally from a height of 20 m at a speed of 15 m/s. What is its range if g = 10 m/s² and there is no air resistance?**

- A) 20 m
- B) 30 m
- C) 25 m

<details><summary>Answer</summary>

**B) 30 m** — The fall time is √(2 · 20 / 10) = 2 s. The range is 15 · 2 = 30 m.

</details>

**2. The vertical axis points upward. Which way does the ball accelerate after a horizontal launch if air resistance is ignored?**

- A) Forward, in the direction of the initial velocity
- B) Upward, in the positive y-direction
- C) Downward, opposite the positive y-direction

<details><summary>Answer</summary>

**C) Downward, opposite the positive y-direction** — The acceleration due to gravity points down. With the axis pointing up, its component is −g.

</details>

**3. One ball is released from rest and another is launched horizontally from the same height at the same time. Which reaches the floor first without air resistance?**

- A) The ball released from rest
- B) The ball launched horizontally
- C) Both reach the floor at the same time
- D) It depends on the horizontal speed of the second ball

<details><summary>Answer</summary>

**C) Both reach the floor at the same time** — The balls have the same initial height, initial vertical velocity, and downward acceleration. They take the same time to reach the floor.

</details>

## How to study this topic in Tezzy

1. Open the [physics quizzes](https://www.tezzy.org/app) and choose questions on this topic. On scratch paper, jot down which calculation is vertical and which is horizontal. Then finish solving the problem before looking at the answer options.
2. For each mistake, read the AI explanation for the question. Compare your first step with the full solution. If your range was wrong, first check the fall time, then check the speed you multiplied it by.
3. Open the [formula practice tool](https://www.tezzy.org/app/drill) and complete a round of true-or-false flashcards. After reviewing your mistakes, put down your phone and try writing the formulas for time, height, and range from memory.

## What else to know about this topic

Launching at an angle to the horizontal, the shape of the trajectory, and motion graphs. In Tezzy, you can take quizzes on the topic and see an AI explanation for each question.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty): coverage aligned with the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**What is the range of a horizontally launched projectile?**

It is the horizontal distance from the point directly below the launch point to the landing point.

**What happens to the range if you double the initial speed?**

At the same height and without air resistance, the range doubles. The object takes the same time to land.

**How can you check the speed just before landing?**

Without air resistance, you can find the speed using v = √(v₀² + 2gh), where h is the height of the launch point above the landing point.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/gorizontalnyy-brosok-formuly). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
