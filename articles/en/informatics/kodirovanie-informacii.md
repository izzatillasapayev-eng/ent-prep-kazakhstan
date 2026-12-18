---
id: "kodirovanie-informacii"
title: "Data Encoding: Bits, Bytes, and File Size"
description: "A clear guide to data encoding: learn the difference between bits and bytes, use formulas to calculate text and image sizes, and check your answers."
language: "en"
category: "informatics"
published: "2026-08-11"
source_url: "https://www.tezzy.kz/blog/kodirovanie-informacii"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["data encoding", "how to calculate data size", "bits and bytes", "data encoding in computer science", "text encoding", "data encoding examples", "file size"]
---

# Data Encoding: Bits, Bytes, and File Size

Learn how computers encode data and work through two problems on the size of text and raster images, step by step.

**Data encoding** means converting data into a form that a computer can store and process. In computer memory, text, numbers, and images are represented by sequences of 0s and 1s. You can calculate their size from the number of elements and the number of bits each element uses.

A photograph looks like a single image to you, but a computer sees a collection of individual colored dots. Likewise, you read a phrase as a series of words, but you count its characters when calculating its size. Once you can spot these building blocks, problems about bits and bytes become a short series of steps.

## What is data encoding in simple terms?

A **code** sets the rules for translating information from one language into another. Encoding maps symbols to machine code and lets you convert information back and forth between computer language and a form people can understand.

A computer distinguishes between two states: a signal is present or absent. These are represented by 1 and 0, which is why this representation is called binary encoding. To learn more about writing numbers using zeros and ones, see the article on [number systems](https://www.tezzy.kz/blog/sistemy-schisleniya).

Keep these two questions separate:

- **How is the data encoded?** — Which rules and symbols are used?
- **How much space does it take up?** — How many elements are stored, and how many bits does each use?

## What's the difference between a bit and a byte?

A **bit** is the smallest unit of information. It can have one of two values: 0 or 1. A **byte** consists of 8 bits.

School problems use binary conversions: 1 KB = 1024 bytes and 1 MB = 1024 KB. Think of conversions between adjacent units as steps on a ladder. Multiply by 1024 to move to the smaller unit and divide by 1024 to move to the larger one. Converting between bytes and bits is a separate step that uses multiplication or division by 8.

> **Common test mistake.**
>
> A common mistake is to divide the number of bits by 1024 right away. First convert bits to bytes by dividing by 8, then convert to kilobytes.

## How do you calculate the size of text?

When you calculate size based on the alphabet, you need two formulas:

- N = 2ⁱ, where N is the number of symbols in the alphabet and i is the number of bits per character;
- I = K · i, where K is the number of characters and I is the size of the message.

First count the characters, then find the number of bits per character and multiply. Spaces and punctuation marks also count as characters if the problem includes them.

> **Example.**
>
> **Problem 1.** A digital text contains 150 pages, with 40 lines of 60 characters on each page. The alphabet size is N = 256. Find the size of the text.
>
> 1. Bits per character: 256 = 2⁸, so i = 8 bits.
> 2. Number of characters: K = 150 · 40 · 60 = 360 000.
> 3. Size in bits: I = 360 000 · 8 = 2 880 000 bits.
> 4. In bytes: 2 880 000 : 8 = 360 000 bytes.
> 5. In kilobytes: 360 000 : 1024 = 351.5625 KB.
>
> **Answer: 351.56 KB** after rounding to the nearest hundredth.

Check the answer by working backward: 351.5625 · 1024 = 360 000 bytes, which is one byte for each of the 360 000 characters.

## How do you calculate the size of a raster image?

A raster image consists of pixels, or dots, each with its own color. First find the number of pixels by multiplying the width by the height. Then multiply that result by the number of bits used to store one pixel's color.

In a monochrome image, each pixel has two possible states. Using N = 2ⁱ, you get 2 = 2¹, so each pixel needs 1 bit.

> **Example.**
>
> **Problem 2.** A monochrome image has a resolution of 800 × 600 pixels. How much data does it contain, ignoring compression and metadata?
>
> 1. Number of pixels: 800 · 600 = 480 000.
> 2. Bits per pixel: 1 bit.
> 3. Size: 480 000 · 1 = 480 000 bits.
> 4. In bytes: 480 000 : 8 = 60 000 bytes.
> 5. In kilobytes: 60 000 : 1024 = 58.59375 KB.
>
> **Answer: 58.59 KB** after rounding to the nearest hundredth.

This calculation gives the size of the original raster data. The actual file size can differ because the file format and compression affect the result.

## How can you remember the order of the calculation?

Remember the sequence **elements → bits per element → size → units**. For text, an element is a character. For a raster image, it's a pixel. First find the number of elements, then the number of bits per element, and save the unit conversion for last.

Draw four boxes and say the steps aloud without looking. This is [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie): you're practicing choosing the next step instead of just recognizing a formula.

> **Tip.**
>
> On the UNT (ENT), write the unit next to each number before calculating. This helps you spot where you still need to convert bits to bytes.

## Check your understanding

### Check your understanding

**1. How many bits are in one byte?**

- A) 2
- B) 4
- C) 8
- D) 1024

<details><summary>Answer</summary>

**C) 8** — By definition, 1 byte = 8 bits.

</details>

**2. An alphabet contains 256 symbols. How many bits does one character use?**

- A) 1 bit
- B) 4 bits
- C) 8 bits
- D) 256 bits

<details><summary>Answer</summary>

**C) 8 bits** — Since 256 = 2⁸, the formula N = 2ⁱ gives i = 8 bits.

</details>

**3. How many pixels are in an 800 × 600 image?**

- A) 48 000
- B) 480 000
- C) 600 800
- D) 4 800 000

<details><summary>Answer</summary>

**B) 480 000** — 800 · 600 = 480 000 pixels.

</details>

**4. How much space does an 800 × 600 monochrome image take up without compression or metadata?**

- A) 7.32 KB
- B) 58.59 KB
- C) 60 000 KB
- D) 480 000 KB

<details><summary>Answer</summary>

**B) 58.59 KB** — 800 · 600 · 1 = 480 000 bits, and 480 000 : 8 : 1024 = 58.59375 KB.

</details>

**What else to know about this topic:** text encoding, raster and vector graphics, data transfer rates, files, compression, and encryption. The article on [how a computer works](https://www.tezzy.kz/blog/ustroystvo-kompyutera) explains how files relate to memory and other components. You can practice with quizzes in [Tezzy](https://www.tezzy.org/app), where AI explanations show the rule and full solution for each question.

> **Study notes on this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT specifications, audio, and a test right after the reading.

## Frequently asked questions

**What is data encoding?**

It means mapping symbols to machine code and converting information back and forth between computer language and a form people can understand. In computer memory, data is represented by sequences of zeros and ones.

**What's the difference between a bit and a byte?**

A bit is the smallest unit of information. It can have a value of 0 or 1. One byte equals 8 bits.

**How do you calculate the size of text?**

Find the number of characters K and the number of bits per character i, then calculate I = K · i. If you know the alphabet size N, use N = 2ⁱ to find i.

**How do you calculate the size of a raster image?**

First multiply the image width by its height to get the number of pixels. Then multiply by the number of bits used to store one pixel's color and convert the result to the required units.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kodirovanie-informacii). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
