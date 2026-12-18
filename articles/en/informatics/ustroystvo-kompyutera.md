---
id: "ustroystvo-kompyutera"
title: "How a computer works: Processor, memory, and input and output"
description: "A simple guide to how a computer works, including how the processor uses RAM and how data moves from input to output."
language: "en"
category: "informatics"
published: "2026-07-02"
source_url: "https://www.tezzy.kz/blog/ustroystvo-kompyutera"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["how a computer works", "processor and RAM", "von Neumann architecture", "computer parts inside the case", "input and output devices"]
---

# How a computer works: Processor, memory, and input and output

See how a computer works as a single system, from pressing a key to the processor carrying out an instruction and displaying the result on the screen.

It is easier to understand **how a computer works** by following the flow of information than by looking at a list of parts. You press a key, data enters the system, the processor uses memory to carry out an instruction, and the result appears on the screen. Several components work together to make this simple action possible.

Imagine a kitchen during a big family dinner. The order is the input, the cook is the processor, the worktop is RAM, the pantry is long-term storage, and the finished plate is the output. Mixing up these roles makes it harder to see why a powerful processor cannot always make up for a shortage of memory.

## What are the main parts of a computer?

A computer is an electronic device that automates the processing, storage, and transmission of information. Its architecture describes the **components and how they connect**, rather than what the case looks like.

You can break the work into four roles:

- **Input** receives data from a person or another device.
- **Processing** carries out instructions and transforms data.
- **Memory** holds programs, input data, and results.
- **Output** displays or sends the result.

Keyboards, mice, microphones, scanners, and cameras are input devices. Printers, plotters, and speakers are output devices. A monitor also lets you see the results produced by the system.

Inside the computer case are the processor, RAM, storage drives, expansion cards, ports, and the power supply. The components work together through the motherboard, which connects them, and the system bus, which carries data between them.

## How does von Neumann architecture work?

**Von Neumann architecture** includes an arithmetic logic unit, a control unit, memory for programs and data, and input and output devices. In a modern computer, the arithmetic logic unit and the control unit are inside the processor.

Follow a typical instruction. When you press a key, the input device sends a signal. The control unit fetches the instruction from memory and determines the order of operations. The arithmetic logic unit performs the required operation, and the result goes back to memory or to an output device.

Information travels between components over the system bus. It lets the processor, memory, and connected devices work as one system.

> Architecture explains how the parts of a computer coordinate their work, rather than what the computer looks like.

This is easier to see after studying [data encoding](https://www.tezzy.kz/blog/kodirovanie-informacii). The system represents instructions, images, and characters as data that it can store and transmit.

## How do the processor and RAM work together?

**Processor** functions include controlling devices, performing calculations, and processing information. It does not keep the entire program inside it. The instructions and data it is using are temporarily held in random-access memory, or RAM.

Think of the cook and the worktop. The cook can work quickly if the ingredients are already laid out. If every little thing requires a trip to a distant cupboard, the work slows down. In the same way, the processor keeps going back to memory for the next instruction and the data it needs.

Between the processor and RAM is another fast layer called **cache memory**. When looking for data, the processor checks the registers first, then the cache, then RAM, and finally the storage drive. The cache keeps frequently used data closer to the processor and cuts down on waiting.

RAM is for temporary storage. Its contents are lost when the computer is turned off. A drive serves a different purpose by keeping files for the long term. So “I have a lot of space on my drive” and “my computer is running low on RAM” refer to different types of memory.

> **Test trap.**
>
> Avoid describing RAM as permanent file storage. RAM is the processor’s workspace, while hard drives and other drives are forms of secondary storage and retain data after the computer is turned off.

## How do you remember the path data takes through a computer?

Put four verbs in order: **enter → store → process → output**. Then match them to the components: keyboard → RAM → processor → monitor. This simplified diagram helps you keep the role of each component straight.

For von Neumann architecture, draw five cards: input, memory, control, computation, and output. Draw arrows through memory and explain out loud what happens after you press a key. This follows the [Feynman technique](https://www.tezzy.kz/blog/metod-feynmana-dlya-zapominaniya). If you cannot explain a connection in simple terms, that part of the diagram needs more work.

You can turn the cards into questions for [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie). Hide the answers and ask yourself, “Where is the program stored temporarily?”, “What determines the order of instructions?”, and “How does the result reach the screen?”

## Where will you see this topic again?

Understanding the components will help when you study [hardware and software](https://www.tezzy.kz/blog/programmnoe-obespechenie-vidy), algorithms, networks, and databases. For example, an [algorithm](https://www.tezzy.kz/blog/algoritm-eto-prostymi-slovami) is useful to a computer only when its instructions are in a form the system can store and execute.

> **Tip.**
>
> In UNT (ENT) computer science questions, pay particular attention to the roles of the processor, RAM, the storage drive, and input and output devices. The wording can sound similar even though their functions are different.

## Check what you know about how computers work

### Check your understanding

**1. Which description best explains what computer architecture is?**

- A) The external design of the case and the placement of its buttons
- B) The computer’s components and the connections between them
- C) A list of installed programs
- D) Only the processor specifications

<details><summary>Answer</summary>

**B) The computer’s components and the connections between them** — Architecture describes how the system is organized, including what parts it contains and how they connect.

</details>

**2. Where are the program and data the processor is working with stored temporarily?**

- A) On the keyboard
- B) In the printer
- C) In RAM
- D) In the power supply

<details><summary>Answer</summary>

**C) In RAM** — RAM is connected to the processor and holds working data temporarily.

</details>

**3. What performs arithmetic and logical operations in a modern computer?**

- A) The keyboard
- B) The storage drive
- C) The arithmetic logic unit inside the processor
- D) The power supply

<details><summary>Answer</summary>

**C) The arithmetic logic unit inside the processor** — The arithmetic logic unit performs operations and is part of the processor.

</details>

**4. Which of these is an input device?**

- A) Printer
- B) Speakers
- C) Microphone
- D) Plotter

<details><summary>Answer</summary>

**C) Microphone** — A microphone sends sound into the computer, which makes it an input device.

</details>

## What else should you know about this topic?

Next, look at the motherboard and BIOS, processor specifications, internal and external memory, ports, expansion cards, the power supply, and mobile devices. In Tezzy, you can take quizzes on the topic and open the AI explanation for each question to see the answer and how to work it out.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty): a topic aligned with the UNT specifications, with audio and a quiz right after the reading.

## Frequently asked questions

**What are the main components of a computer?**

A computer brings together the processor, memory, storage drives, and input and output devices. The system bus carries data between the main components.

**How do the processor and RAM work together?**

RAM temporarily holds the programs and data the processor is working with. The processor accesses them as it carries out instructions.

**What is von Neumann architecture?**

It is a design that includes an arithmetic logic unit, a control unit, memory, input, and output. In modern computers, the first two units are part of the processor.

**How is RAM different from a hard drive?**

RAM holds working data temporarily and loses it when the computer is turned off. A hard drive is a form of secondary storage designed to keep data for the long term.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/ustroystvo-kompyutera). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
