---
id: "pervaya-kosmicheskaya-skorost"
title: "How would the first cosmic velocity change with a different planetary mass or radius?"
description: "How does the first cosmic velocity change when a planet’s mass or radius changes? Derive the formula for circular orbital speed and compare speeds in two problems."
language: "en"
category: "physics"
published: "2026-12-09"
source_url: "https://www.tezzy.kz/blog/kak-izmenilas-by-pervaya-kosmicheskaya-skorost"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how first cosmic velocity would change", "how planetary mass affects orbital speed", "first cosmic velocity formula", "orbital speed and planetary mass and radius", "how to find the radius of a circular orbit"]
---

# How would the first cosmic velocity change with a different planetary mass or radius?

Derive the formula for circular orbital speed and compare two pairs of planets. In one pair, only the mass changes. In the other, only the radius changes.

The greater a planet’s mass at the same radius, the higher its first cosmic velocity. The greater its radius at the same mass, the lower this speed. The relationship involves a square root. If you quadruple only the radius, the first cosmic velocity is cut in half.

## Where does the formula for the first cosmic velocity come from?

Look at a satellite at one point along its path. Its speed in a circular orbit stays constant, while its direction keeps changing. This kind of [circular motion](https://www.tezzy.kz/blog/dvizhenie-po-okruzhnosti) requires centripetal acceleration, which gravity provides. In this model, the planet is spherical and the satellite is much lighter than the planet.

According to [Newton’s second law](https://www.tezzy.kz/blog/zakony-nyutona-prostymi-slovami), the gravitational force equals the satellite’s mass times its centripetal acceleration.

GMm/r² = mv²/r

Here G is the gravitational constant, M is the planet’s mass, m is the satellite’s mass, r is the orbital radius, and v is the orbital speed. The satellite’s mass appears on both sides of the equation and cancels out. Multiplying both sides by r also cancels one factor of r in the denominator on the left. This leaves the square of the speed, so take the positive square root.

**v = √(GM/r)**

The orbital radius is measured **from the center of the planet to the satellite**. Draw this line segment on the diagram. The part inside the planet has length R, the planet’s radius, and the part outside has length h, the altitude above the surface. So **r = R + h**. This is the same distance between the centers of the two bodies that appears in the [law of universal gravitation](https://www.tezzy.kz/blog/zakon-vsemirnogo-tyagoteniya).

![The radius of a circular orbit and the direction of the satellite’s velocity.](https://www.tezzy.kz/blog/figures/pervaya-kosmicheskaya-skorost/orbita.svg)

The first cosmic velocity is the minimum speed you must give an object horizontally near the surface for it to enter a circular orbit just above the surface. In this orbit, the altitude is much smaller than the planet’s radius, so use r ≈ R in the calculation.

**v₁ = √(GM/R)**

## How does the first cosmic velocity change when mass or radius changes?

Compare two pairs of planets. In each pair, only one quantity changes. You can leave the original speed unknown and express the result as a ratio of speeds.

> **Example: Only the mass changes.**
>
> The second planet has four times the mass and the same radius. In the fraction GM/R, the numerator changes. This puts a factor of 4 under the square root, so the ratio of the new speed to the original speed is √4 = 2.
>
> **Answer.** The more massive planet has twice the first cosmic velocity.

> **Example: Only the planet’s radius changes.**
>
> The second planet has four times the radius and the same mass. The denominator of GM/R is now four times as large. The ratio of speeds is √(1/4) = 1/2.
>
> **Answer.** The larger planet has half the first cosmic velocity.

![First cosmic velocity when mass or radius is quadrupled.](https://www.tezzy.kz/blog/figures/pervaya-kosmicheskaya-skorost/sravnenie.svg)

## How can you remember the relationship and check your work?

First, circle the fraction GM/r in the formula. When the numerator increases, the fraction increases. When the denominator increases and the numerator stays the same, the fraction decreases. Work out whether the speed should increase or decrease before you calculate it, then take the square root to find the exact factor.

> **Common test trap: Three mistakes to avoid when substituting values.**
>
> - In the orbital speed formula, use the distance r from the center, even if the problem highlights the altitude h in bold.
> - When comparing planets with given values of M and R, start with √(GM/R). The acceleration g₀ = GM/R² depends on both quantities and changes whenever either one changes.
> - When using G in SI units, convert distances to meters and masses to kilograms. When comparing ratios only, express the quantities in each pair in the same units.

## Mini-quiz

### Check your understanding

**1. A planet’s mass doubles while its radius stays the same. How does its first cosmic velocity change?**

- A) It doubles
- B) It increases by a factor of √2
- C) It decreases by a factor of √2

<details><summary>Answer</summary>

**B) It increases by a factor of √2** — A factor of 2 appears in the numerator under the square root. Taking the square root gives √2.

</details>

**2. How does the speed in a circular orbit change if the altitude h equals the planet’s radius R? Compare it with the first cosmic velocity.**

- A) It increases by a factor of √2
- B) It is cut in half
- C) It decreases by a factor of √2

<details><summary>Answer</summary>

**C) It decreases by a factor of √2** — In this orbit, r = R + h = 2R. The ratio of the orbital speed to the first cosmic velocity is √(1/2) = 1/√2.

</details>

**3. The second planet has 4 times the mass and radius of the first. How do their first cosmic velocities compare?**

- A) The speeds are equal
- B) The second planet’s speed is 2 times as high
- C) The second planet’s speed is half as high

<details><summary>Answer</summary>

**A) The speeds are equal** — Both the numerator and the denominator are multiplied by 4. The ratio of speeds is √(4/4) = 1.

</details>

## How to study this topic in Tezzy

1. Open the [physics tests](https://www.tezzy.org/app) and select the topic. Before each calculation, write down which quantity changes and predict whether the speed should increase or decrease. Compare the result with your prediction.
2. After the test, open the AI explanation for your mistake. Compare the full solution with yours and find the first step where they differ. Redraw the orbit if you used the altitude instead of the radius, or recalculate the ratio under the square root if you got the factor wrong.
3. Go to the [formula trainer](https://www.tezzy.org/app/drill) and complete a round of true/false flashcards. At the end, review your mistakes and try to explain from memory why the planet’s mass appears in the speed formula while the satellite’s mass cancels out.

## What else should you know about this topic?

A satellite’s orbital period, geostationary orbit, and the second cosmic velocity. To practice calculating circular orbital speed, take the tests on this topic in Tezzy and check your working against the AI explanation.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT (ENT) specifications, audio, and a test you can take right after reading.

## Frequently asked questions

**How does the first cosmic velocity change when a planet’s mass doubles?**

At the same radius, the speed is multiplied by √2. The mass under the square root doubles.

**How do you find the orbital radius if you know the altitude above the surface?**

Add the satellite’s altitude above the surface to the planet’s radius, using the same units. The result is the distance from the planet’s center to the satellite.

**How would the first cosmic velocity change if the planet’s radius were reduced to one quarter of its original value?**

At the same mass, it would double. Under the square root, dividing by a radius that is one quarter as large gives a factor of 4.

**Does the satellite’s mass affect its speed in a circular orbit?**

In the model where the satellite is much lighter than the planet, two satellites in circular orbits of the same radius around the same planet travel at the same speed.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-izmenilas-by-pervaya-kosmicheskaya-skorost). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
