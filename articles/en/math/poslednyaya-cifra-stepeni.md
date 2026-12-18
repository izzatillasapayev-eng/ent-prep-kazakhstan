---
id: "poslednyaya-cifra-stepeni"
title: "How to find the last digit of a power: the cycle rule"
description: "How do you use a cycle to find the last digit of a power? Compare cycles of different lengths, see which digit to pick when the remainder is zero, and solve practice problems."
language: "en"
category: "math"
published: "2026-12-07"
source_url: "https://www.tezzy.kz/blog/kak-nayti-poslednyuyu-cifru-stepeni"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to find the last digit of a power", "how to find the last digit of a large power", "last digit cycles of powers", "last digit of a power when the remainder is zero", "last digit of a power practice problems"]
---

# How to find the last digit of a power: the cycle rule

You can use the last digit of the base to quickly find the last digit of a large power. Work through two cycles and see which digit to choose when the remainder is zero.

To find the last digit of a power of a natural number, use the cycle for the last digit of the base. Divide the exponent by the length of the cycle. The remainder gives you the position in the cycle, counting from one. If the remainder is zero, take the last digit of the cycle.

## Why do the last digits repeat?

When you multiply two numbers, only the product of their ones digits contributes to the ones place. So to get to the next power, multiply the current last digit by the last digit of the base and keep only the ones digit again.

For a natural-number exponent, start with the first power. Its last digit is the same as the last digit of the base. The powers of seven end in 7, 9, 3, 1. After 1, you get 7 again because 1 · 7 = 7. From there, the same digits repeat in the same order.

## How do you use the remainder to choose the digit?

1. Write out the cycle, starting with the last digit of the base. Stop just before that digit repeats.
2. Divide the exponent by the length of the cycle. The remainder tells you how many positions to count after the complete cycles.
3. If the remainder is nonzero, count that many positions from the start of the cycle. If the remainder is zero, stop at the last position.

> **Example: A cycle of length four.**
>
> Find the last digit of 7²⁰²⁶. The cycle for 7 is 7, 9, 3, 1.
>
> 2026 = 4 · 506 + 2.
>
> After the complete cycles, count two more positions. The digit in the second position is **9**.

![The second position in the cycle for powers of seven.](https://www.tezzy.kz/blog/figures/poslednyaya-cifra-stepeni/cycle.svg)

> **Example: A cycle of length two.**
>
> Find the last digit of 4⁴. The powers of four follow the cycle 4, 6. The first power ends in 4. The next multiplication gives 4 · 4 = 16, so the last digit is 6. The following multiplication gives 6 · 4 = 24, bringing the cycle back to the 4 you started with.
>
> The exponent 4 is divisible by the cycle length, 2, with no remainder. Two complete cycles end in **6**.

## How do you avoid mistakes when the remainder is zero?

Label the positions under the digits in the cycle. Under the last digit, mark that it's the one to choose when the remainder is 0. This shows why 6 is the right digit in the cycle 4, 6 when the remainder is 0. It's in the second position, and the exponent is divisible by two. If you pick 4 instead of 6, you start the next cycle one step too early.

![The ends of complete cycles for powers of four and nine.](https://www.tezzy.kz/blog/figures/poslednyaya-cifra-stepeni/zero.svg)

> **Common test trap.**
>
> A zero remainder means the last cycle has ended. Its first digit appears on the next step. Use the base to find the cycle length before dividing the exponent.

## How do you find the last digit of a sum of powers?

Use the cycle for each power to find its last digit. Even when the exponents are the same, the bases can end in different digits, so write out each cycle separately. Write the positions you find next to the powers, keeping the final answer line separate. Add those digits and keep the ones digit of the sum. For a product, multiply the last digits and keep the ones digit of the result. If you need to simplify the powers first, review the [rules for powers and roots](https://www.tezzy.kz/blog/svoystva-stepeney).

## Check your understanding

### Test yourself

**1. What digit does 7⁴ end in?**

- A) 7
- B) 3
- C) 1

<details><summary>Answer</summary>

**C) 1** — The exponent 4 is divisible by the cycle length with no remainder. Take the last digit in the cycle 7, 9, 3, 1.

</details>

**2. What digit does 4⁵ end in?**

- A) 6
- B) 4
- C) 0

<details><summary>Answer</summary>

**B) 4** — Dividing 5 by 2 leaves a remainder of 1. Pick the first digit in the cycle 4, 6.

</details>

**3. What is the last digit of the sum 7²⁰²⁶ + 3²⁰²⁶?**

- A) 9
- B) 8
- C) 1

<details><summary>Answer</summary>

**B) 8** — The remainder is 2 for both cycles. The second digit in the cycles for seven and three is 9. Add 9 + 9 = 18 and take 8.

</details>

## How to study this topic in Tezzy

1. Open [“Study Guides”](https://www.tezzy.org/app/conspects), choose mathematics, and select “Operations with Powers.” Go to the chapter on last digits. If you get confused by the notation, check the “Key Points” section. After solving a problem, check how you wrote the powers against the reference sheet.
2. Listen to the audio while you're on the go. The current paragraph is highlighted, and you can increase playback speed to 2×. When you can look at the formulas, open the video explanations and try pausing to write down the next step yourself.
3. The topic ends with about 30 questions to test yourself. Solve several in a row and see where you go wrong. You can review the rules for powers separately using the “true / false” cards in the [formula drill](https://www.tezzy.org/app/drill).

## What else the study guide covers

[Powers with negative exponents](https://www.tezzy.kz/blog/stepen-s-otricatelnym-pokazatelem), fractional exponents, scientific notation, comparing powers, and perfect squares.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty/math): the topic as covered by the UNT (ENT) specifications, with audio and a quiz right after the reading.

## Frequently asked questions

**Which power starts the last-digit cycle?**

The first power. That's why the first digit in the cycle is the digit the base ends in.

**How do you choose the digit when the exponent is divisible by the cycle length with no remainder?**

Take the digit at the end of the complete cycle. For a base ending in 7, that's 1, and for a base ending in 4, it's 6.

**Why do you only need the ones digit of the base to find the last digit?**

At each multiplication, the ones digit of the result depends on the ones digits of the two factors. That's why you can keep only the ones digit after each step.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-nayti-poslednyuyu-cifru-stepeni). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
