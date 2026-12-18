---
id: "algoritmy"
title: "What Is an Algorithm? Types, Flowcharts, and Tracing"
description: "An algorithm gives clear, step-by-step instructions. Learn about types of algorithms, read flowcharts, and trace an algorithm by hand."
language: "en"
category: "informatics"
published: "2026-08-30"
source_url: "https://www.tezzy.kz/blog/algoritm-eto-prostymi-slovami"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["what is an algorithm", "what is an algorithm in programming", "algorithm explained simply", "types of algorithms", "algorithm flowchart", "how to trace an algorithm"]
---

# What Is an Algorithm? Types, Flowcharts, and Tracing

Learn what algorithms do, how to read a flowchart, and how to check each step by tracing it.

An algorithm is a set of instructions that someone or something follows in a specified order. In simple terms, you take the input, go through the steps one at a time, and get a result. In programming, you can write the steps in words or code, or draw them as a flowchart, then check them by tracing the algorithm.

Imagine cards with numbers scattered across your desk. The instruction “put them in ascending order” tells you the goal but leaves out how to get there. The algorithm begins when you specify the exact steps, including which cards to compare, when to swap them, and when to stop.

## What Is an Algorithm in Simple Terms?

Think of an algorithm as a set of instructions for someone who takes everything literally. If the instruction says “compare neighboring elements,” they will not look for the smallest element in the whole list. If there is no stopping condition, they will not know when the task is done.

A good way to check an algorithm is to follow it by hand using a small data set. At each step, you should know:

1. what data you have now;
2. what action to take;
3. what changed;
4. which step comes next.

This habit also helps when reading code. In [Python](https://www.tezzy.kz/blog/python-na-ent-informatika), for example, one wrong loop boundary can spoil an otherwise correct idea. Checking the code step by step shows where the error occurs.

## What Types of Algorithms Are Used in Computer Science?

One way to group algorithms is by the task they solve.

| Task | What the Algorithm Does | Example |
| --- | --- | --- |
| Sorting | Puts elements in ascending or descending order | Bubble sort |
| Searching | Checks elements one by one until it finds the target | Linear search |
| Graph traversal | Systematically visits vertices or edges | Depth-first search and breadth-first search |

Each type takes a different approach. Linear search goes through an array one element at a time. Depth-first search explores one branch first and backtracks from a dead end. Breadth-first search goes layer by layer, starting with the closest vertices and moving on to those farther away. It keeps temporary data in a queue.

There are many other algorithms, but these examples illustrate the main idea: **the goal determines the steps**. Converting a number from one number system to another also takes a specific sequence of steps. You can compare it with the algorithms in the article on [number systems](https://www.tezzy.kz/blog/sistemy-schisleniya).

## How Do You Read an Algorithm Flowchart?

Avoid trying to take in the whole chart at once. Put your finger at the start and follow one connection at a time. For each block, ask one question: “What needs to happen now?”

Mark the path with three short notes:

- **action** — what changes;
- **check** — what determines the next step;
- **repeat** — which earlier step the path returns to.

If the chart branches, use specific input and follow only the path that matches the result of the check. If a line loops back, make a tally mark beside it each time the step repeats. This turns the diagram into a sequence you can check.

> **Tip.**
>
> First, describe the flowchart using verbs: “take, compare, swap, repeat, finish.” If you cannot tell how one verb leads to the next, look for a missing condition there.

## How Do You Trace an Algorithm Step by Step?

Let's use bubble sort on the list `[6, 12, 4, 3, 8]`. It compares neighboring elements and swaps them if they are out of order. After each full pass, write down the whole list so your trace shows more than the last swap.

> **Example.**
>
> **Start:** `[6, 12, 4, 3, 8]`
>
> **Pass 1** (4 comparisons). The pair 6 and 12 stays in place, then 12 swaps with 4, 3, and 8 in turn. The result is `[6, 4, 3, 8, 12]`.
>
> **Pass 2** (3 comparisons). The 6 swaps with 4, then with 3. The pair 6 and 8 stays in place. The result is `[4, 3, 6, 8, 12]`.
>
> **Pass 3** (2 comparisons). The 4 and 3 swap, while 4 and 6 stay in place: `[3, 4, 6, 8, 12]`.
>
> **Pass 4** (1 comparison). The pair 3 and 4 is already in order, so there is no swap: `[3, 4, 6, 8, 12]`.
>
> **Answer:** `[3, 4, 6, 8, 12]`.

Check the result independently. The numbers 3, 4, 6, 8, 12 are in ascending order, and every element from the original list appears once. That means nothing was lost or added during the swaps.

## How Can You Remember the Steps in a Trace?

Use this short formula: **state → action → new state**. For sorting, that means “list before the comparison → compare the pair → list after any swap.” For searching, it means “current index → compare with the target → next index or stop.”

Keep the previous line. The error usually shows up at the first point where a pair of consecutive entries no longer follows the rule, even when it is hard to spot in the final answer. This is like [working with a truth table](https://www.tezzy.kz/blog/tablicy-istinnosti-informatika). Writing down intermediate values gives you a more reliable result than keeping them in your head.

> **Common test trap.**
>
> It is easy to record only the swaps and miss the comparisons that leave the list unchanged. When tracing, mark every pair you check. No swap is also a result.

## Where Does This Topic Come Up Again?

You will need to follow steps in order when working with loops, functions, sorting, array searches, and graph traversal. It also helps you explain why a program gave a particular result, so you can work out the output from the code without guessing.

> **Tip.**
>
> On the computer science UNT (ENT), write down the intermediate values before choosing an answer. That makes it easier to catch every iteration and swap.

### Check Yourself

**1. What is the best way to check whether an algorithm can be followed unambiguously?**

- A) Format the instructions neatly
- B) Follow the steps using specific input
- C) Use a large number of commands
- D) Check the length of its name

<details><summary>Answer</summary>

**B) Follow the steps using specific input** — Working through the algorithm by hand shows whether it has enough steps and whether the transitions between them are clear.

</details>

**2. How does bubble sort work?**

- A) It immediately picks a ready-made answer
- B) It checks only the first and last elements
- C) It compares neighboring elements and swaps them if necessary
- D) It removes elements that are out of order

<details><summary>Answer</summary>

**C) It compares neighboring elements and swaps them if necessary** — In the trace above, these comparisons gradually moved 12 to the end of the list.

</details>

**3. What is the result of sorting `[6, 12, 4, 3, 8]` in ascending order?**

- A) `[12, 8, 6, 4, 3]`
- B) `[3, 4, 8, 6, 12]`
- C) `[3, 4, 6, 8, 12]`
- D) `[6, 4, 3, 8, 12]`

<details><summary>Answer</summary>

**C) `[3, 4, 6, 8, 12]`** — After four passes, the elements are in ascending order: 3, 4, 6, 8, 12.

</details>

**4. Which algorithm visits the closest vertices in a graph first, then those farther away?**

- A) Linear search
- B) Bubble sort
- C) Depth-first search
- D) Breadth-first search

<details><summary>Answer</summary>

**D) Breadth-first search** — Breadth-first search works layer by layer and uses a queue for temporary data.

</details>

**What else to know about this topic:** functions and procedures, recursion, working with strings and files, quicksort, and graph representation. Practice algorithms with a topic quiz in [Tezzy](https://www.tezzy.org/app). The AI review gives you the reasoning and full solution for each question.

> **Study notes on this topic** — available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage aligned to the UNT syllabus, audio, and a quiz to take right after reading.

## Frequently Asked Questions

**What is an algorithm in simple terms?**

An algorithm is a set of instructions to follow in a specified order. To check the instructions, work through them step by step with specific input.

**What types of algorithms are used in computer science?**

Algorithms can be grouped by task. For example, sorting puts elements in order, searching finds the target element, and graph traversal systematically visits the vertices or edges of a graph.

**What does a flowchart show?**

A flowchart shows the order of actions and how one leads to the next. It makes it easy to see where execution continues straight ahead, where a path is chosen, and where a step repeats.

**What is algorithm tracing?**

Algorithm tracing means following an algorithm by hand, step by step, and recording the intermediate states. It helps you find the point where a value or the order of elements became incorrect.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/algoritm-eto-prostymi-slovami). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
