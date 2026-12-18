---
id: "informatika-na-ent"
title: "UNT (ENT) informatics preparation: topics, Python, and a study plan"
description: "Prepare for the UNT informatics exam with its 40-question format, every section of the specifications, Python, a weekly study cycle, and a review of common mistakes."
language: "en"
category: "ent"
published: "2026-11-28"
source_url: "https://www.tezzy.kz/blog/podgotovka-k-ent-po-informatike"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["UNT informatics preparation", "how to study for UNT informatics", "UNT informatics topics", "complete UNT informatics syllabus", "UNT informatics practice tests", "Python for UNT informatics"]
---

# UNT informatics preparation: topics, Python, and a study plan

Learn how to prepare for the UNT informatics exam, from an initial assessment and core topics to Python, topic tests, and an error log.

Start **preparing for UNT informatics** with a short diagnostic test covering every section. Then build a routine you can repeat: study one topic → take a test on it → review each mistake → record it in your error log. The subject test has 40 questions, so first build confidence with number systems, information size and encoding, logic, and reading Python code. Take a full mock test every 2–3 weeks to see which topics give you trouble when you take the whole exam.

Start small with programming. The specifications name Python as the programming language, but for the test it is more useful to work through code line by line in your head or on paper. Notice when a variable changes, how a condition or loop works, and what result you get. Build this skill by regularly tracing code and checking your answers. Just looking at solutions will not develop it.

## How is the UNT informatics exam structured?

The National Testing Center’s specifications (for use from 2026) set out 40 questions for this elective subject:

- 25 questions with one correct answer;
- 5 questions with one correct answer based on a shared context;
- 5 questions with one or more correct answers;
- 5 matching questions.

The test has three difficulty levels: basic A — 50 %, intermediate B — 30 %, and advanced C — 20 %. The specifications give an average of 2 minutes per question. Use that as a guide and allow different amounts of time for a number conversion and a long algorithm trace.

Informatics is taken in an official pair with another elective subject. The combination depends on the degree program you choose, so check the current pairing at testcenter.kz. If you are still deciding, first learn [how to choose your elective subjects](https://www.tezzy.kz/blog/kak-vybrat-profilnye-predmety-ent), then plan study time for both.

## What topics are on the UNT informatics exam?

The table lists the sections in the specifications. It shows what is covered. The specifications do not give section weights or say which topics appear most often.

| Section | Topics |
| --- | --- |
| Computer systems | computer components; computer networks and how they are organized; information security |
| Information processes | information representation and measurement; information encoding; number systems; foundations of computer logic |
| Computational thinking | implementing algorithms in Python; algorithms and programs covering functions, recursion, strings, files, sorting, and graphs |
| Hardware and software | hardware; software |
| Information processes and systems | relational databases; database development and structured queries; current trends in information technology, IT startups, and 3D modeling |
| Creating and transforming information objects | creating and transforming information objects; web design |

Use the table as a progress tracker so you can work through the topics without memorizing the list. Mark each topic “haven’t started,” “understand with a hint,” or “can solve on my own.” Start with the walkthroughs on [computer components](https://www.tezzy.kz/blog/ustroystvo-kompyutera), [number systems](https://www.tezzy.kz/blog/sistemy-schisleniya), [information encoding](https://www.tezzy.kz/blog/kodirovanie-informacii), [logical operations](https://www.tezzy.kz/blog/tablicy-istinnosti-informatika), and [Python for the UNT](https://www.tezzy.kz/blog/python-na-ent-informatika). For web design, start with [HTML basics](https://www.tezzy.kz/blog/html-tegi).

## Where do students lose marks in informatics?

In Tezzy’s “UNT Mock Test, Fall 2026” study, the average informatics score was **48.0 % of the maximum for the subject**. The figure describes performance on the Tezzy mock test. It gives neither statistics nor a forecast for the actual UNT.

The problem was especially noticeable on questions worth 2 points. Only **20.9 % of students** earned full credit on those informatics questions. Missing one correct option or selecting one extra option can cost marks. See the [Tezzy study](https://www.tezzy.kz/issledovanie-ent-2026) for details of the sample and its limitations.

Look for the specific step that cost you marks. Calling yourself “bad at technical subjects” won’t tell you what to fix:

- You read the question as if it had one answer, even though several choices could be correct.
- You calculated the value but lost track of the number base.
- You recognized the Python code and guessed the result without tracing it.
- You mixed up elements in a database question.
- You learned a command in isolation and never checked what it does inside an algorithm.

For calculation topics such as number systems, information size, and logic, practice until you have a reliable procedure. Each step is easy to check, so a series of short practice sessions can help you pick up marks quickly. Treat a topic as mastered once you can solve the problems without hints and explain your reasoning.

## Where should you start preparing for UNT informatics?

First, take a mixed test without using a search engine. Sort your mistakes into four groups: **I don’t know the concept**, **I can’t do the calculation**, **I can’t follow the code**, and **I rushed and misread the answer format**. Then put the core topics that the others build on at the start of your plan.

1. **Number systems.** Practice working with bases, place values, and step-by-step conversions.
2. **Information measurement and encoding.** Focus on units, careful calculations, and understanding binary representation.
3. **Logic.** You will need conditions and logical operations when reading algorithms.
4. **Python basics.** Variables, branching, loops, and code tracing prepare you for functions, strings, files, recursion, sorting, and graphs.
5. **Algorithms and data structures.** Once you know the basics of code, practice running algorithms step by step. The article on [algorithms](https://www.tezzy.kz/blog/algoritm-eto-prostymi-slovami) offers a separate guide.
6. **Databases and queries.** Start by understanding relational databases, then move on to designing them and writing structured queries. See the articles on [relational databases](https://www.tezzy.kz/blog/relyacionnaya-baza-dannyh) and [SQL queries](https://www.tezzy.kz/blog/sql-zaprosy).

Keep the two directions of number conversion separate. To convert a decimal integer to another base, divide by that base and write the remainders in reverse order. To convert to decimal from another base, multiply each digit by the corresponding power of the base and add the results. Mixing up the two procedures is a common source of mistakes.

Use Python both to check your answers and to practice reading code:

```python
value = int("10110", 2)
print(value)
```

Predict the result on paper, then run the code. The `int(s, base)` function converts a string in base `base` to a decimal integer. The result here is 22. To practice tracing, make your own prediction before clicking Run.

## What does a weekly study plan look like?

Use the week to complete a full study cycle. Choose one calculation topic you struggle with and one topic in Python or databases. For each, follow the sequence “theory → topic test → review mistakes → error log.”

> **Example. A week of study.**
>
> **Monday:** Take a diagnostic test on number systems and Python and identify two weak skills.
>
> **Tuesday:** Study number systems, do a few conversions in both directions, and take a short topic test.
>
> **Wednesday:** Review your mistakes. For each one, write down the step you got wrong and the correct procedure.
>
> **Thursday:** Read short Python snippets and trace the variables on paper before running the code.
>
> **Friday:** Take a Python topic test and revisit Tuesday’s mistakes without hints.
>
> **Saturday:** Take a mixed test on the two topics and update your error log.
>
> **Sunday:** Review only the areas you struggle with and choose next week’s topics.

Take a [full UNT mock test](https://www.tezzy.org/app/unt) every 2–3 weeks. After the test, Tezzy updates which topics you need to work on, and the AI explanations show the reasoning and help you rule out incorrect choices. Keep your error log to the topic, your approach, the correct reasoning, and the reason for the mistake. See the article on [reviewing mistakes](https://www.tezzy.kz/blog/zhurnal-oshibok-ent) for a detailed template.

No one can honestly tell you in advance how many weeks you will need. It depends on your starting level, your schedule, and whether you revisit mistakes. Measure progress by whether you repeat fewer mistakes, trace code with more confidence, and score more consistently on mixed tests.

## How do you handle multiple-answer and matching questions?

For a multiple-answer question, check each choice separately. Ask, “Can I prove this is correct?” or “Can I show why this is wrong?” Keep checking after you find the first correct option, and require more than familiarity before selecting another one.

This practice example was written for study and does not come from the actual UNT: **choose all valid hexadecimal digits from the set 2, 8, A, G**. Check the set of symbols used in the number system. Hexadecimal uses 0–9 and A–F, so 2, 8, and A are valid and G is invalid.

For matching questions, start with the pairs you are sure of, then use the remaining items to check your work. For example, you might match `bin(x)` to binary notation, `oct(x)` to octal, `hex(x)` to hexadecimal, and `int(s, base)` to converting a string to a decimal integer. Once you are done, say what each function does as well as giving the answer letter.

> **Common test trap in informatics.**
>
> Code can look familiar even when you cannot predict the result. A single change to a range boundary or a variable update can change the entire answer. Make a trace table with the step, variable value, condition check, and output. Wait until the final row before comparing your result with the choices.

## Can you check the basics right now?

### Check your understanding

**1. How many questions do the specifications list for the informatics elective?**

- A) 25
- B) 30
- C) 40
- D) 50

<details><summary>Answer</summary>

**C) 40** — There are 40 in total, with 25 single-answer questions, 5 context-based single-answer questions, 5 questions with one or more answers, and 5 matching questions.

</details>

**2. How do you convert a decimal integer to a different base?**

- A) Add all the digits of the original number
- B) Divide by the new base and write the remainders in reverse order
- C) Multiply the number by the base once
- D) Replace each digit with a letter

<details><summary>Answer</summary>

**B) Divide by the new base and write the remainders in reverse order** — Keep dividing and read the remainders in reverse order.

</details>

**3. What does `print(int("10110", 2))` output?**

- A) 16
- B) 22
- C) 10110
- D) 465

<details><summary>Answer</summary>

**B) 22** — `10110₂ = 1·2⁴ + 1·2² + 1·2¹ = 22`.

</details>

**4. What is the most useful sequence after studying a topic?**

- A) Open the answers immediately and memorize them
- B) Move on to a new topic without checking your understanding
- C) Take a test, review mistakes, and record what caused them
- D) Reread the headings several times

<details><summary>Answer</summary>

**C) Take a test, review mistakes, and record what caused them** — The test reveals a gap, and the error log gives you something specific to work on in your next session.

</details>

## What should you check before your next study session?

- I know the 25 / 5 / 5 / 5 breakdown and can tell the question formats apart.
- I have listed every section of the specifications without making up weights.
- I started with number systems, encoding, logic, and basic Python tracing.
- After studying the theory, I follow up with a topic test.
- I record each mistake along with its cause and the correct step.
- Every 2–3 weeks, I take a full mock test and choose the next weak topics to work on.
- I check every choice in multiple-answer questions and every pair in matching questions.

Compare your overall study routine with the [step-by-step UNT preparation plan](https://www.tezzy.kz/podgotovka-k-ent). In informatics, you make progress by calmly working through an algorithm, tracing code, and explaining your own mistakes. Watching more solutions alone will only take you so far.

> **Study notes on this topic** — [Tezzy](https://www.tezzy.kz/konspekty) covers this topic from the UNT specifications, with audio and a test right after the reading.

## Frequently asked questions

**How many informatics questions are on the UNT?**

The elective subject has 40 questions: 25 single-answer questions, 5 context-based single-answer questions, 5 questions with one or more answers, and 5 matching questions.

**What topics are on the UNT informatics exam?**

The specifications cover computer systems and networks, information processes, Python and algorithms, hardware and software, databases, IT trends, information objects, and web design.

**Where should I start preparing for UNT informatics?**

Start with a diagnostic test, then build confidence in number systems, information measurement and encoding, logic, and basic Python tracing. Take a test after each topic and write down what caused your mistakes.

**How long does it take to prepare for UNT informatics?**

There is no fixed timeline. It depends on your starting level and how regularly you study. Take a diagnostic test, study in weekly cycles, and check your progress with a full mock test every 2–3 weeks.

**Which subject is paired with informatics on the UNT?**

Elective subjects can only be taken in official pairs, which depend on your chosen degree program. Check the current combination at testcenter.kz.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/podgotovka-k-ent-po-informatike). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
