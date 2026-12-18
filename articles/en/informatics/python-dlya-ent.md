---
id: "python-dlya-ent"
title: "Python on the computer science UNT (ENT): what you need to know"
description: "Learn the Python basics for the computer science UNT: data types, branching, loops and lists. Practise predicting program output."
language: "en"
category: "informatics"
published: "2026-08-31"
source_url: "https://www.tezzy.kz/blog/python-na-ent-informatika"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["Python for the computer science UNT", "Python basics practice problems", "Python for the UNT", "what will this Python program print", "Python loop practice problems", "Python lists UNT practice"]
---

# Python on the computer science UNT: what you need to know

A quick guide to Python basics for the UNT: data types, conditionals, loops, lists and two problems on predicting program output.

To solve Python questions on the computer science UNT, focus on four fundamentals: data types, branching, loops and lists. These matter more than memorising dozens of commands. The main skill is to trace the program line by line and work out exactly what changes and what gets passed to `print()`.

Six lines of code often look more complicated than they are. Read them one at a time and the program becomes a sequence of simple actions: assign a value, check a condition, repeat a step, retrieve an item from a list.

## What Python basics do you need for the UNT?

Start with a short set of basics. They will help you predict program output and find errors.

- **Data types.** `int` holds integers, `float` holds real numbers, `str` holds strings, and `True` and `False` are Boolean values. `input()` returns a string, so use `int(input())` to read an integer.
- **Branching.** `if` checks a condition, `elif` adds another option, and `else` runs if the preceding conditions are false. The statements in a block are indented.
- **Loops.** `for` is useful when you know the number of repetitions in advance, and `while` runs as long as its condition is true. In `range(k, n)`, the sequence excludes `n`.
- **Lists.** A list is an ordered collection of items. The first item has index `0`, and index `-1` refers to the last item.

If you still get conditional expressions mixed up, first review [logical operations](https://www.tezzy.kz/blog/tablicy-istinnosti-informatika). If binary numbers trip you up, practise [number systems](https://www.tezzy.kz/blog/sistemy-schisleniya) separately. It is harder to tackle two weak areas in a single problem.

## How do you work out what a program with if will print?

Let’s work through the first problem. Try executing the code by hand without running it.

> **Example: Problem 1.**
>
> ```python
> x = 3
> y = 4
> if x < y:
>     x = x + 2
> else:
>     x = x - 2
> print(x * y)
> ```
>
> At first, `x` is `3` and `y` is `4`. The condition `x < y` is true, so the indented line after `if` runs and the new value of `x` is `5`. The `else` branch is skipped, and `print()` outputs the result of `5 * 4`, which is `20`.

It is easy to see the initial `x = 3` and immediately calculate `3 * 4`. By the time the program prints the result, however, `x` has already changed. You need only two columns in a trace table: “line” and “values after that line”.

## How do you trace a loop and a list step by step?

In the second problem, you need to keep track of the index, the condition and the running total at the same time.

> **Example: Problem 2.**
>
> ```python
> numbers = [2, 5, 8]
> total = 0
> for i in range(0, 3):
>     if numbers[i] % 2 == 0:
>         total = total + numbers[i]
> print(total)
> ```
>
> `range(0, 3)` gives the indices `0`, `1`, `2`. On the first pass, take `2`. The remainder after dividing by `2` is zero, so `total` becomes `2`. The number `5` fails the test. On the last pass, the program adds `8` and prints `10`.

Keep the index and the value separate. Here `i` takes the values `0`, `1`, `2`, and `numbers[i]` takes the values `2`, `5`, `8`. Writing the two sequences side by side in your trace makes the problem easier to follow.

## How can you remember how to trace Python code?

Use the rule **“value, check, action”**.

1. Write down the initial values of all variables.
2. For each `if`, write down only the result of the check: true or false.
3. After an assignment, immediately cross out the old value and write the new one.
4. For a loop, use a separate row for each pass.

After solving the problem, compare both your answer and your reasoning. An [error log](https://www.tezzy.kz/blog/zhurnal-oshibok-ent) comes in handy here. Label the cause of each mistake “type”, “`range` boundary”, “index” or “forgot to update the variable”. After a few practice sessions, you will see which mistake keeps recurring.

## How is Python tested on the computer science UNT?

A question about output may give you a complete program. Trace it carefully without rewriting it or guessing from the options. Start by noting the inputs and their types, then track the branch taken, the loop boundaries and any changes to the list or accumulator.

> **Common test pitfall.**
>
> Watch for three common traps: `input()` returns a string, the upper bound of `range()` is excluded, and indentation determines which statements belong to an `if` block or a loop. One missing indent completely changes how the program runs.

Practise with short snippets without a timer, then include them in your [practice UNT and review of the results](https://www.tezzy.kz/blog/probnoe-ent-onlayn). Start building speed once you can trace programs accurately.

### Test yourself

**1. What happens if you read the values `4` and `12` with two calls to `input()` and then add them?**

- A) `16`
- B) `412`
- C) `8`
- D) An error occurs

<details><summary>Answer</summary>

**B) `412`** — `input()` returns strings, so they are joined into the string `412`.

</details>

**2. Which values does `range(1, 6, 2)` iterate over?**

- A) `1, 3`
- B) `1, 3, 5`
- C) `1, 3, 5, 7`
- D) `2, 4, 6`

<details><summary>Answer</summary>

**B) `1, 3, 5`** — The sequence starts at `1`, increases in steps of `2` and stops before the upper bound of `6`.

</details>

**3. What does the expression `[7, 9, 4][-1]` return?**

- A) `7`
- B) `9`
- C) `4`
- D) `-1`

<details><summary>Answer</summary>

**C) `4`** — Index `-1` refers to the last item in the list.

</details>

**4. Which construct adds an alternative branch after `if`?**

- A) `for`
- B) `while`
- C) `else`
- D) `range`

<details><summary>Answer</summary>

**C) `else`** — The `else` branch runs when the condition checked before it is false.

</details>

**What else the UNT asks about on this topic:** algorithms and flowcharts, input and output, tracing and types of errors, arrays and sorting, modules and PyGame, and the stages of creating and testing programs. Practise with the topic test in [Tezzy](https://www.tezzy.org/app). The AI explanation for each question shows the rule and the full solution.

> **Study guide for this topic** — in [Tezzy](https://www.tezzy.kz/konspekty), with content based on the UNT specification, audio and a test right after the reading.

## Frequently asked questions

**What do I need to know about Python for the computer science UNT?**

First get comfortable with data types, input and output, branching, loops and lists. Then practise tracing by executing code line by line and recording changes to the variables.

**How do I answer “What will the program print?” questions?**

Write down the initial values of the variables, check the condition and work through every iteration of the loop. A short trace table is more reliable than trying to keep track in your head.

**How is input() different from int(input())?**

input() returns a string. int(input()) converts the input to an integer, so arithmetic uses a numeric value in place of a string.

**What is a common mistake in range() problems?**

The upper bound of range() is excluded from the sequence. So range(1, 5) iterates over the values from 1 to 4.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/python-na-ent-informatika). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
