---
id: "relyativistskoe-slozhenie-skorostey"
title: "Relativistic velocity addition: the formula for motion along a straight line"
description: "Learn how to add relativistic velocities along a straight line. Choose a reference frame and check the signs in problems involving motion in the same or opposite directions."
language: "en"
category: "physics"
published: "2026-12-11"
source_url: "https://www.tezzy.kz/blog/relyativistskoe-slozhenie-skorostey"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["relativistic velocity addition", "how to add velocities in special relativity", "special relativity velocity addition formula", "relativistic velocity in opposite directions", "relativistic velocity addition problems"]
---

# Relativistic velocity addition: the formula for motion along a straight line

How to find an object’s velocity in another reference frame, and why the closing speed of two objects moving toward each other can exceed the speed of light.

If a rocket is flying forward and a particle shoots out of it in the same direction, its velocity relative to Earth along that line is given by the relativistic velocity addition formula v = (v′ + u)/(1 + v′u/c²). Here v′ is the component of the particle’s velocity in the rocket frame, u is the component of the rocket’s velocity relative to Earth, and c is the speed of light in a vacuum. The sign of each component depends on the direction chosen for the axis.

## How do you add velocities in special relativity?

Let S denote Earth’s inertial reference frame and S′ the rocket’s frame. Point the axes of both frames in the same direction. Then u is the velocity component of S′ relative to S, v′ is the particle’s velocity component in S′, and v is the same particle’s velocity component in S. You can express velocities in m/s or as fractions of c. Use the same units when substituting values.

**From the rocket frame to Earth’s frame** — v = (v′ + u)/(1 + v′u/c²).

**From Earth’s frame to the rocket frame** — v′ = (v − u)/(1 − vu/c²).

In classical mechanics, the two observers share the same time interval, so for motion along the axis you get v = v′ + u. In special relativity, both the coordinates and the time interval change when you switch frames. In the Lorentz transformations, the conversion of time also takes into account the displacement along the axis. Velocity is displacement divided by time, so the time correction appears in the denominator.

If both velocities are small compared with c, the term v′u/c² is close to zero, the denominator is close to one, and you get the familiar sum of the components. When v′ = c, the numerator of the forward formula is c + u and the denominator is 1 + u/c. Dividing gives c again. For more on why the speed of light in a vacuum is constant, read the article on the [postulates of relativity](https://www.tezzy.kz/blog/teoriya-otnositelnosti).

## How do you calculate velocity for motion in the same or opposite directions?

### A particle travels in the same direction as the rocket

> **Example.**
>
> A rocket moves to the right relative to Earth at 0,75c. An electron travels forward relative to the rocket at 0,8c. Find its velocity in Earth’s frame.
>
> Take the positive direction to be to the right. Then u = +0,75c and v′ = +0,8c. The numerator is 1,55c, and the denominator is 1 + 0,8 · 0,75 = 1,60.
>
> v = 1,55c/1,60 ≈ 0,969c.
>
> **Answer** — about 0,969c to the right relative to Earth.

### Two particles travel toward each other

> **Example.**
>
> In the laboratory frame, particle A travels to the right at 0,75c, and particle B travels toward it at 0,8c. Find the velocity of B in particle A’s reference frame.
>
> Take the laboratory frame as S and the frame in which A is at rest as S′. Right is still positive, so u = +0,75c and v = −0,8c. Substitute into the inverse formula.
>
> v′ = (−0,8 − 0,75)c/[1 − (−0,8) · 0,75] = −1,55c/1,60 ≈ −0,969c.
>
> **Answer** — about 0,969c to the left in A’s frame. Laboratory observers get 1,55c if they add the magnitudes of the velocities. This is the rate at which the distance between the particles decreases in the laboratory frame.

![Directions of the particles’ velocities in the laboratory frame and in particle A’s frame.](https://www.tezzy.kz/blog/figures/relyativistskoe-slozhenie-skorostey/opposite-directions.svg)

## How can you remember the formulas and avoid mistakes?

Before substituting, label each arrow with “what is moving” and “relative to what”. The prime on v′ reminds you that this is the velocity in frame S′. Then choose which frame you are switching to and check the signs against the axis. If you want a quick warm-up with arrows and components, review [vector coordinates](https://www.tezzy.kz/blog/vektory-formuly-koordinaty).

> **Common test trap.**
>
> In a problem where particles move toward each other and both velocities are given in the laboratory frame, use one particle’s reference frame and substitute the other particle’s velocity component into the inverse formula. Check the sign of the product in the denominator separately. In the example with A and B, the product is negative, so subtracting it gives an increase.

## Check your understanding

### Check your understanding

**1. A rocket moves away from Earth at 0,6c and sends a light signal toward it. What is the signal’s velocity component relative to Earth if the axis points away from Earth?**

- A) +c
- B) −0,6c
- C) −c

<details><summary>Answer</summary>

**C) −c** — Substitute v′ = −c and u = +0,6c. You get (−c + 0,6c)/(1 − 0,6) = −c. The minus sign shows that the signal travels toward Earth.

</details>

**2. In the laboratory frame, an object moves with the same velocity component v = u as frame S′. What is its velocity v′?**

- A) u
- B) 0
- C) −u

<details><summary>Answer</summary>

**B) 0** — The numerator in the inverse formula is u − u = 0. The object is at rest in frame S′.

</details>

**3. What happens to the denominator of the forward formula when both velocities are much smaller than c?**

- A) It approaches one
- B) It approaches zero
- C) It grows without limit

<details><summary>Answer</summary>

**A) It approaches one** — The product v′u divided by c² becomes negligibly small. The formula gives approximately the classical sum of the velocity components.

</details>

## How to study this topic in Tezzy

1. Open the [quizzes in Tezzy](https://www.tezzy.org/app) and choose a physics topic. Before each calculation, write down which observer measures each velocity. If two velocities are given relative to the laboratory, use a separate line for the frame you need to switch to.
2. After the quiz, open the AI explanation for a mistake. Compare the signs in the numerator and in the product in the denominator with your own solution. Then close the explanation and solve the problem again using your arrows.
3. In the [formula practice tool](https://www.tezzy.org/app/drill), complete a round of true-or-false flashcards. When you review your mistakes at the end, try to explain which change of frame each formula you mixed up describes.

## What else is worth knowing about this topic?

[Relativistic time dilation](https://www.tezzy.kz/blog/zamedlenie-vremeni-formula), length contraction, and the relativity of simultaneity. In Tezzy you can reinforce what you have learned with quizzes and AI explanations.

> **Study notes on this topic** are available in [Tezzy](https://www.tezzy.kz/konspekty): the topic follows the UNT (ENT) specification, with audio and a quiz right after the reading.

## Frequently asked questions

**Which formula should you use if both velocities are given relative to Earth?**

Take the first object’s frame as S′ and denote its velocity component in Earth’s frame by u. Substitute the second object’s velocity component in Earth’s frame for v in the formula v′ = (v − u)/(1 − vu/c²).

**Can the closing speed of two objects exceed the speed of light?**

Yes. It is the sum of the magnitudes of the velocities of the two approaching objects in the laboratory frame. When you measure the velocity of an object with nonzero rest mass in the other object’s frame, the magnitude of the result is less than c.

**What does a negative velocity mean in the answer?**

In a one-dimensional problem, the formula gives a component. A negative component shows that the object is moving opposite the positive direction of the axis in the chosen frame.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/relyativistskoe-slozhenie-skorostey). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
