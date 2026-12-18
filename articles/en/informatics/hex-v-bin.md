---
id: "hex-v-bin"
title: "How to convert hexadecimal to binary four bits at a time"
description: "Learn how to convert hexadecimal to binary four bits at a time. Two worked examples explain bit weights and show which zeros you can drop."
language: "en"
category: "informatics"
published: "2026-12-09"
source_url: "https://www.tezzy.kz/blog/kak-perevesti-shestnadcaterichnoe-chislo-v-dvoichnoe"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how to convert hexadecimal to binary", "how to convert a number from base 16 to base 2", "how the hexadecimal number system works", "hex to binary conversion in four-bit groups", "how to convert binary to hexadecimal"]
---

# How to convert hexadecimal to binary four bits at a time

Replace each digit with four bits. Two examples show where you can drop leading zeros and why zeros inside the number stay in place.

To convert a hexadecimal number to binary, replace each digit with a group of four bits and write the groups in the original order. For an integer, you can drop the zeros before the first 1 in the entire number. Keep all zeros after the first 1, even if they come at the start of another group.

## Why does one hexadecimal digit correspond to four bits?

Hexadecimal uses the digits 0 through 9 and the Latin letters A through F. These letters stand for the values 10 through 15. Binary has only two symbols, 0 and 1, but four places can represent every value from 0000 to 1111.

The weights of the four bits from left to right are **8, 4, 2, 1**. To find the value of a group, add the weights of the places that contain a 1. For example, 1011₂ = 11₁₀ because the 1s are in the places with weights 8, 2 and 1. In hexadecimal, this value is B. The [guide to number systems](https://www.tezzy.kz/blog/sistemy-schisleniya) shows how to find the weights of the other places.

Why group the bits this way? Moving one place to the left in binary doubles the weight. Moving four places multiplies it by 16. That is also the factor between adjacent places in hexadecimal, so each hexadecimal digit gets its own group of four bits, called a **nibble**.

## How do you convert a hexadecimal number to binary?

1. Write the four-bit group under each digit. Write four bits for 0 as well.
2. Copy the groups from left to right. On your scratch paper, leave spaces so you can see which group goes with each digit.
3. Remove the spaces. If you want the shortest form of an integer, drop only the zeros before the first 1. If the whole number is zero, leave one zero.

### Example 1. Converting 2F₁₆

> **Example.**
>
> For the digit 2, the 1 goes in the place with weight 2, so its group is 0010. The value of F is 15, the sum of all four weights, so its group is 1111.
>
> Together they give **0010 1111**. Drop the two zeros before the first 1 to get **101111₂**. The zero right after the first 1 stays. Check the value with 2 · 16 + 15 = 47.

### Example 2. Converting 16B₁₆

> **Example.**
>
> Write the groups under the digits. Use 0001 for 1, 0110 for 6 and 1011 for B. This gives **0001 0110 1011**.
>
> Remove the three zeros on the left of the first group. Copy the whole group 0110, including its initial zero. Removing the spaces gives **101101011₂**.

## Which zeros can you remove, and where do mistakes happen most often?

> **Test trap.**
>
> A zero at the start of a group can come after the first 1 in the whole number. In that case, it holds its place. If you replace the middle group 0110 with 110 in the second example, you lose a place between 1s and get a different number.

Watch the order of the digits. When converting to binary, the first hexadecimal digit gives the first group, and the last digit gives the last group. The rule “start from the right” applies to the reverse conversion, when you need to split a binary integer into nibbles.

> **Tip: How to remember the weights.**
>
> Write the weights 8, 4, 2, 1 above four boxes. Cover the example and try to reconstruct the group for B, then read the group back as a hexadecimal digit. This [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie) technique helps you connect the letter with the weights even if you forget the row in the table.

## How can you check by converting binary back to hexadecimal?

Split off four bits at a time **from right to left**. If the leftmost group is shorter, fill it out with zeros on the left. Add the weights of the 1s in each group and read the resulting hexadecimal digits from left to right. This helps you pinpoint the group where a bit went missing during the conversion to binary.

### Check your understanding

**1. Which four-bit group corresponds to the digit 3?**

- A) 0110
- B) 0010
- C) 0011
- D) 0101

<details><summary>Answer</summary>

**C) 0011** — The digit 3 needs the weights 2 and 1. These are the two rightmost places in the nibble.

</details>

**2. What is the shortest binary representation of 1D5₁₆?**

- A) 11101101₂
- B) 111010101₂
- C) 110110101₂

<details><summary>Answer</summary>

**B) 111010101₂** — The groups go in this order: 0001, 1101, 0101. Drop zeros only from the first group.

</details>

**3. What hexadecimal number do you get from 101111₂?**

- A) 5F₁₆
- B) F2₁₆
- C) 2F₁₆

<details><summary>Answer</summary>

**C) 2F₁₆** — Split from right to left and fill in zeros on the left to get 0010 1111. The first group corresponds to 2 and the second to F.

</details>

## How to study this topic with Tezzy

1. Open the [Tezzy tests](https://www.tezzy.org/app), choose computer science, then select number systems. Work on paper first. Write the nibble under each digit so you can retrace your steps after answering.
2. If you make a mistake, open the AI explanation for the question and find the first step where your work differs from the solution. Check each digit against its group, the order of the groups, and where you started removing zeros.
3. Redo the problem you got wrong from memory. Then check by converting back: split off the groups from the right, recover the original digits and compare them with the question. Write down which step you got wrong so you can start there in your next practice session.

## What else is worth studying?

The octal system, converting fractional numbers and [data encoding](https://www.tezzy.kz/blog/kodirovanie-informacii) will come in handy next. In Tezzy, you can take tests on the topic and read AI explanations for each question.

> **Study notes on this topic** — [Tezzy](https://www.tezzy.kz/konspekty) covers the topic from the UNT (ENT) exam specification, with audio and a test you can take right after reading.

## Frequently asked questions

**How do you convert a number from hexadecimal to binary?**

Write a four-bit nibble for each digit. Join the nibbles in the order of the original digits.

**Why is a hexadecimal digit replaced with four bits?**

Four bits give 16 combinations, one for each value from 0 to F. Moving to the next nibble changes the place value by a factor of 16, just as in hexadecimal.

**Can you remove zeros when converting from hexadecimal to binary?**

In the shortest representation of an integer, remove zeros before the leftmost 1. Keep all zeros after it. Write zero itself as a single 0.

**How do you convert a binary number to hexadecimal?**

For an integer, split off nibbles starting from the right. Fill out an incomplete leftmost group with zeros on the left, then add the weights of the 1s in each group and write the corresponding digit from 0 to F.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kak-perevesti-shestnadcaterichnoe-chislo-v-dvoichnoe). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
