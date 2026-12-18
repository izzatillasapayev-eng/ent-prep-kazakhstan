---
id: "sistemy-schisleniya"
title: "Number Systems: Converting Between Binary and Decimal"
description: "Understand place value and learn to convert numbers from binary to decimal and back without memorizing the steps by rote."
language: "en"
category: "informatics"
published: "2026-07-21"
source_url: "https://www.tezzy.kz/blog/sistemy-schisleniya"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["number systems", "binary to decimal conversion", "binary number system", "number system conversion", "how to convert between number systems", "number system conversion practice problems", "number system conversion calculator"]
---

# Number Systems: Converting Between Binary and Decimal

Two clear algorithms, worked examples, and common mistakes that lead to incorrect conversions.

Number systems are rules for writing numbers and performing arithmetic with them. To convert between binary and decimal, you need two ideas. **A digit’s position determines its weight**, and the direction of conversion tells you which method to use: powers of the base or division with remainders.

Picture a row of switches. Each switch has only two states, but its place in the row changes how much it contributes to the final number. So the binary numeral 10110₂ represents a sum of digits with different weights, where each zero or one has a purpose.

## What are number systems, and what types are there?

Number systems are either **positional** or **non-positional**. In a positional system, the value a digit represents depends on where it appears. That position is called its place.

In a non-positional system, the value of a symbol stays the same wherever it appears. Conversion problems here rely on the positional principle.

Binary is a positional system with base 2. It uses only the digits 0 and 1.

## How does a positional number system work?

Count the places from right to left, starting at zero. In binary, their weights go **1, 2, 4, 8, 16…** Each weight is twice the one before it.

Here is how the places line up for 10110₂:

| Digit | 1 | 0 | 1 | 1 | 0 |
| --- | --- | --- | --- | --- | --- |
| Power | 2⁴ | 2³ | 2² | 2¹ | 2⁰ |

The zero power belongs to the rightmost digit. It is easy to skip this place by starting at one, which shifts the entire answer.

> **Tip.**
>
> Write a small staircase of exponents above the digits: 4, 3, 2, 1, 0. Until the order becomes automatic, writing it down is more reliable than trying to remember it all.

## How do you convert binary to decimal?

Build up the sum in three steps:

1. Label the places with powers of base 2 from right to left, starting with exponent 0.
2. Multiply each binary digit by its corresponding power.
3. Add the resulting values.

> **Example.**
>
> Let’s convert 10110₂ to decimal:
>
> 10110₂ = 1 · 2⁴ + 0 · 2³ + 1 · 2² + 1 · 2¹ + 0 · 2⁰
>
> = 16 + 0 + 4 + 2 + 0 = 22₁₀.
>
> **Answer: 10110₂ = 22₁₀.**

You can skip the zeros when adding, but while you are learning, keep them in the expanded form. That way, you can see that you have accounted for every place.

## How do you convert a decimal number to binary?

This time, use repeated division. Divide the number by the base of the new system, which is 2, and record the remainder each time.

> **Example.**
>
> Let’s convert 37₁₀ to binary:
>
> - 37 : 2 = 18, remainder 1;
> - 18 : 2 = 9, remainder 0;
> - 9 : 2 = 4, remainder 1;
> - 4 : 2 = 2, remainder 0;
> - 2 : 2 = 1, remainder 0;
> - 1 : 2 = 0, remainder 1.
>
> Read the remainders **from bottom to top**: 100101₂.
>
> **Answer: 37₁₀ = 100101₂.**

The trickiest part is the direction in which you read the remainders. They appear from the least significant place to the most significant, so reading from top to bottom gives the wrong answer.

> **Common Test Mistake.**
>
> A common mistake on the UNT (ENT) is mixing up the two algorithms. To convert binary to decimal, expand the number using powers of the base. To convert decimal to binary, divide by 2 and read the remainders in reverse order.

## Do you need an online number system converter?

A calculator is useful for checking, but it cannot tell you *where* an error occurred. Work it out by hand first, then compare your result. If the numbers differ, check the first power on the right, look for missing zeros, and make sure you reversed the order of the remainders.

Another way to check is to convert your answer back to the original system. After 37₁₀ → 100101₂, expand the binary numeral using powers of the base and see if you get 37 again. Converting back helps you use the calculator to verify your work instead of just getting an answer.

The topic [Python on the UNT](https://www.tezzy.kz/blog/python-na-ent-informatika) is useful for checking your work with code. First, learn to recognize the algorithm without code. You will use a similar skill to choose the right rule in [logical operations](https://www.tezzy.kz/blog/tablicy-istinnosti-informatika).

## How do you solve number system problems on the UNT?

Before calculating, write **from → to**. Then state the algorithm in one sentence. This short pause helps you avoid plugging numbers in mechanically.

To practice, solve one example, cover the solution, and repeat it from memory. This technique is called [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie). If you still read the remainders from top to bottom, record the exact cause in your [error log](https://www.tezzy.kz/blog/zhurnal-oshibok-ent) instead of the whole topic: “Forgot to reverse the order.”

### Check Your Understanding

**1. What exponent do you start with at the rightmost place of a binary integer?**

- A) Start at 2
- B) Start at 1
- C) Start at 0
- D) Start at the base

<details><summary>Answer</summary>

**C) Start at 0** — Multiply the rightmost digit by 2⁰.

</details>

**2. What is 10110₂ in decimal?**

- A) 18
- B) 22
- C) 24
- D) 26

<details><summary>Answer</summary>

**B) 22** — Add the weights of the places that contain a 1: 16 + 4 + 2 = 22.

</details>

**3. How should you read the remainders after repeatedly dividing a decimal number by 2?**

- A) From top to bottom
- B) Read only the 1s
- C) From bottom to top
- D) In any order

<details><summary>Answer</summary>

**C) From bottom to top** — The least significant digit comes first, so write the remainders in reverse order.

</details>

**4. What is a useful first step in any conversion problem?**

- A) Open a calculator right away
- B) Label the original and target number systems
- C) Remove all zeros
- D) Start the exponents at one

<details><summary>Answer</summary>

**B) Label the original and target number systems** — The direction of conversion determines which algorithm you need.

</details>

**What else the UNT asks about on this topic:** octal and hexadecimal, grouping binary digits, fractional numbers, binary arithmetic, and character encoding. Practice with a quiz on this topic in [Tezzy](https://www.tezzy.org/app). The AI explanation for each question shows the rule and the full solution.

> **Study notes on this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with content aligned to the UNT specifications, audio, and a quiz right after the reading.

## Frequently Asked Questions

**What is a number system?**

It is a set of rules for writing numbers and performing arithmetic on them. In a positional system, a digit’s value also depends on its place.

**What types of number systems are there?**

Number systems are classified as positional or non-positional. In a positional system, a digit’s value depends on its place. In a non-positional system, the value of a symbol stays the same wherever it appears.

**How do you convert a number from binary to decimal?**

Number the places from right to left, starting at zero. Multiply each digit by the corresponding power of base 2 and add the results.

**How do you convert a number from decimal to binary?**

Divide the number repeatedly by 2 until the quotient is zero, recording each remainder. Then read the remainders from bottom to top, in reverse order.

**Can you check your conversion with a number system calculator?**

Yes, but it is best to use the calculator after solving by hand. If the answers differ, check the direction of conversion, the place numbers, and the order of the remainders.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/sistemy-schisleniya). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
