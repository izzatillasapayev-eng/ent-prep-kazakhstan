---
id: "uravnenie-garmonicheskih-kolebaniy"
title: "The Simple Harmonic Motion Equation: How to Find Amplitude, Frequency, and Phase"
description: "Write the simple harmonic motion equation from a graph by finding the amplitude, period, frequency, and initial phase. Work through two examples and check your understanding."
language: "en"
category: "physics"
published: "2026-12-10"
source_url: "https://www.tezzy.kz/blog/uravnenie-garmonicheskih-kolebaniy"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["simple harmonic motion equation", "how to write the simple harmonic motion equation from a graph", "how to find amplitude and period from a graph", "initial phase of simple harmonic motion", "angular frequency of oscillations"]
---

# The Simple Harmonic Motion Equation: How to Find Amplitude, Frequency, and Phase

Read the amplitude and period from the graph. Two examples show how to write the equation for motion starting at an extreme position and at equilibrium.

To write the simple harmonic motion equation from a graph, measure the amplitude from the equilibrium line to a peak and the period between consecutive peaks. Use the period to find the ordinary frequency ν = 1/T and the angular frequency ω = 2π/T. The start of the curve tells you which function and initial phase to use. If the curve starts at the positive extreme, use cosine with zero phase. If it rises from equilibrium, use sine with zero phase.

## What do amplitude, frequency, and phase mean?

**x = A cos(ωt + φ₀)**

- **A is the amplitude**, the greatest magnitude of the displacement from equilibrium. The SI unit is the meter.
- **T is the period**, the time for one complete oscillation. **ν = 1/T** is the frequency in hertz.
- **ω = 2π/T is the angular frequency** in radians per second. It is the coefficient of t inside the cosine function.
- **φ₀ is the initial phase** in radians. Find it from the displacement at t = 0 and the direction of motion immediately after that.

For more on what counts as one complete cycle, read the article on [mechanical oscillations](https://www.tezzy.kz/blog/mehanicheskie-kolebaniya-fizika).

## How do you write the simple harmonic motion equation from a graph?

Start by reading the axis labels. On a graph of x(t), the horizontal axis shows time and the vertical axis shows displacement. In [kinematics](https://www.tezzy.kz/blog/kinematika-formuly-po-fizike), it is also helpful to start with the axes. Mark the equilibrium line and count how many divisions there are between it and the peak.

> **Example: Starting at an extreme position.**
>
> At t = 0 the curve starts at its positive maximum, where x = 0.04 m. The next maximum occurs at t = 0.4 s. So A = 0.04 m, T = 0.4 s, ν = 1/0.4 = 2.5 Hz, and ω = 2π/0.4 = 5π rad/s.
>
> ![Amplitude and period on a displacement graph.](https://www.tezzy.kz/blog/figures/uravnenie-garmonicheskih-kolebaniy/amplitude-period.svg)
>
> The initial phase of the cosine is zero because x(0) = A at the start. **The equation is x = 0.04 cos(5πt)**, where t is in seconds and x is in meters. Check the midpoint of the period. At t = T/2 = 0.2 s, the argument equals π, so the object is at the negative extreme.

> **Example: Starting at equilibrium.**
>
> The graph crosses zero at t = 0 and rises. The amplitude A and period T are already known from the graph. A sine function with zero initial phase starts at zero and rises, so **x = A sin(2πt/T)** fits.
>
> ![Initial phases for motion from equilibrium in opposite directions.](https://www.tezzy.kz/blog/figures/uravnenie-garmonicheskih-kolebaniy/initial-phase.svg)
>
> To write it as a cosine, use sin α = cos(α − π/2). This gives **x = A cos(2πt/T − π/2)**. To check, at t = T/4 the cosine argument is zero and x reaches A.

> **Test trap: Peak-to-peak displacement and period are read from different axes.**
>
> The vertical distance from the minimum to the maximum is the peak-to-peak displacement. Half of it is the amplitude. Along the horizontal axis, consecutive crossings of the equilibrium line are T/2 apart. After a full period, the object returns to both its original displacement and its original direction of motion.

## Mini quiz

### Check your understanding

**1. Which points on the graph of x(t) are one full period apart?**

- A) Consecutive crossings of the equilibrium line
- B) Consecutive maxima
- C) A maximum and the minimum that follows it

<details><summary>Answer</summary>

**B) Consecutive maxima** — The object is at the same extreme position at consecutive maxima. Half a period passes from a maximum to the next minimum or between consecutive zero crossings.

</details>

**2. How do you find the angular frequency from the period T?**

- A) ω = 2π/T
- B) ω = π/T
- C) ω = 4π/T

<details><summary>Answer</summary>

**A) ω = 2π/T** — The formula ν = 1/T gives the frequency in hertz. Multiply it by 2π to get the angular frequency.

</details>

**3. At t = 0 the graph crosses zero heading upward. Which phase works in x = A cos(ωt + φ₀) when A > 0?**

- A) π/2
- B) π
- C) 0
- D) −π/2

<details><summary>Answer</summary>

**D) −π/2** — With a phase of −π/2, the cosine is initially zero. As its argument increases, it becomes positive. With a phase of π/2, the curve would go down.

</details>

## How to study this topic in Tezzy

1. Open the [physics quizzes](https://www.tezzy.org/app) and select oscillations. When solving problems based on graphs, write the unit of each quantity next to your answer. This makes it easier to spot where you substituted centimeters instead of meters.
2. After the quiz, read the AI explanation for each question you got wrong. If your phase was off, go back to the diagram and check which way the curve goes at the start. Then try solving the problem again.
3. Use the [formula trainer](https://www.tezzy.org/app/drill) to practice with true-or-false cards. Before choosing an answer, say which quantity is the coefficient of t and how it gives you the period. At the end of the round, review the cards you got wrong.

## What else to know about this topic

[Simple pendulums](https://www.tezzy.kz/blog/period-matematicheskogo-mayatnika), velocity and acceleration graphs, energy transformations, and damped and forced oscillations. Check your understanding with topic quizzes in Tezzy that include AI explanations.

> **Study guide for this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage aligned with the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**How can you find the period if the graph shows only one maximum?**

If you can see two consecutive crossings of the equilibrium line, double the interval between them. Those points are half a period apart.

**Does the period depend on the initial phase?**

The period stays the same for any initial phase. The phase determines where in the cycle you started measuring time.

**How do you tell frequency and angular frequency apart in the equation?**

The coefficient of time inside the sine or cosine is ω in rad/s. Divide it by 2π to get the frequency ν in hertz.

**How is the amplitude related to the peak-to-peak displacement?**

The amplitude is half the peak-to-peak displacement. On the displacement graph, divide the difference between the maximum and minimum by two.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/uravnenie-garmonicheskih-kolebaniy). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
