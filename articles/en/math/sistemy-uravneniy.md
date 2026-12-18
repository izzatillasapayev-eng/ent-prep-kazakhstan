---
id: "sistemy-uravneniy"
title: "Systems of linear equations: substitution and elimination with examples"
description: "Systems of linear equations in two variables: steps for substitution and elimination, two examples checked by hand, and common mistakes."
language: "en"
category: "math"
published: "2026-08-14"
source_url: "https://www.tezzy.kz/blog/sistemy-lineynyh-uravneniy"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["systems of linear equations", "systems of linear equations in two variables", "substitution method", "elimination method", "systems of linear equations examples", "how to solve systems of linear equations"]
---

# Systems of linear equations: substitution and elimination with examples

There are two ways to solve a system in two variables. Isolate one variable or eliminate it by adding the equations. In both examples, we check the answer by hand.

To solve a system of linear equations in two variables, rewrite the equations to remove one variable, solve for the remaining variable, then go back to find the second coordinate. The most common approaches are the **substitution method** and the **elimination method**. Below are two examples where we work out each answer and check it in both original equations.

Imagine two straight lines drawn with different markers. If they cross, the coordinates of the intersection must satisfy both lines at once. Algebra lets you find that point exactly, even when a sketch gives you only an approximate answer.

## What is a system of linear equations in two variables?

A linear equation in two variables has the form **ax + by = c**, where a and b cannot both be zero. Its graph is a straight line. In a system, you need to find a common pair **(x; y)** that makes every equation true.

That is what makes a system different from a single equation. Finding a value for x or checking just one equation is insufficient. Always write the solution as an ordered pair, with x first.

Both methods reduce two unknowns to one. Here is how each works.

- In substitution, you express one variable in terms of the other.
- In elimination, you remove one variable by adding the rewritten equations.

## How does the substitution method work?

Substitution is especially handy when the coefficient of x or y is already 1 or −1. You can then isolate that variable without introducing fractions.

Follow these steps.

1. Isolate whichever variable is easiest to work with in one equation.
2. Substitute the resulting expression into the other equation, keeping the parentheses.
3. Solve the equation in one variable.
4. Substitute that value back into the original relationship to find the second coordinate.
5. Check the pair in both equations.

> **Example: Example 1. Solving by substitution.**
>
> Solve the system.
>
> 3x + 8y = −43
>
> 4x − y = −34
>
> The second equation makes it easy to isolate y.
>
> 4x − y = −34
>
> y = 4x + 34
>
> Substitute this expression into the first equation.
>
> 3x + 8(4x + 34) = −43
>
> 3x + 32x + 272 = −43
>
> 35x = −315
>
> x = −9
>
> Now y = 4 · (−9) + 34 = −36 + 34 = −2.
>
> Check by hand.
>
> - 3 · (−9) + 8 · (−2) = −27 − 16 = −43;
> - 4 · (−9) − (−2) = −36 + 2 = −34.
>
> **Answer: (−9; −2).**

The main mistake to watch for here is expanding 8(4x + 34) as 32x + 34. The factor outside the parentheses multiplies every term inside.

## How do you solve a system by elimination?

Elimination works well when the coefficients of one variable are already opposites or can easily be made into opposites. Adding the equations makes that variable cancel out.

> **Example: Example 2. Solving by elimination.**
>
> Solve the system.
>
> 2x + 3y = 12
>
> 4x − 3y = 6
>
> The coefficients of y are opposites, so add the left sides and the right sides straight away.
>
> 6x = 18
>
> x = 3
>
> Substitute x into the first original equation.
>
> 2 · 3 + 3y = 12
>
> 6 + 3y = 12
>
> 3y = 6
>
> y = 2
>
> Check both equations.
>
> - 2 · 3 + 3 · 2 = 6 + 6 = 12;
> - 4 · 3 − 3 · 2 = 12 − 6 = 6.
>
> **Answer: (3; 2).**

If the coefficients are not opposites, first multiply one or both equations by a suitable number. Multiply both sides of the equation, including the right-hand side.

## How do you choose between substitution and elimination?

You can make a quick choice before doing any calculations.

| What you see in the system | Handy method |
| --- | --- |
| A coefficient of 1 or −1 | Substitution |
| Opposite coefficients | Elimination |
| Coefficients that are easy to match | Elimination |
| A variable that is already isolated | Substitution |

These are guidelines. You can often solve the same system either way. Choose the method that gives you fewer fractions and less work expanding parentheses. The same habit of looking for a convenient rewrite is useful when working with [special product formulas](https://www.tezzy.kz/blog/formuly-sokrashchennogo-umnozheniya).

## How can you remember the steps and avoid mistakes?

Remember this short sequence. **Remove, solve, go back, check**.

1. Remove one variable.
2. Solve for the remaining variable.
3. Go back to an original equation to find the second coordinate.
4. Check the pair in both equations.

For practice, solve one example using both methods. Then cover the solution and reconstruct the steps from memory using the same principle as [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie). Focus on what each step does instead of memorizing where the numbers go.

> **Common test trap.**
>
> After adding the equations, you cannot stop at 6x = 18 and give x as the answer. The system asks for a pair (x; y). Two other common mistakes are multiplying only the left side of an equation and checking the pair in only one equation.

## Where will you use systems of equations next?

Systems connect algebra with graphs. The solution to a linear system is the point the two lines share. Later, the same approach helps you find where a line and a parabola meet, work with circles, and solve problems involving parameters.

Care with signs also matters in inequalities, so after studying systems, it is worth reviewing the [interval method](https://www.tezzy.kz/blog/metod-intervalov). You will build on the geometric meaning of coordinates when you study [vectors](https://www.tezzy.kz/blog/vektory-formuly-koordinaty).

## Check your understanding

### Test yourself

**1. What is the most convenient first step for the system 5x + y = 7 and 2x − 3y = 4?**

- A) Isolate y in the first equation
- B) Add the equations as they are
- C) Swap x and y
- D) Check only the first equation

<details><summary>Answer</summary>

**A) Isolate y in the first equation** — The coefficient of y is 1, so you can start substituting without introducing fractions.

</details>

**2. What do you get when you add 2x + 3y = 12 and 4x − 3y = 6?**

- A) 6y = 18
- B) 6x = 18
- C) 2x = 6
- D) 6x = 6

<details><summary>Answer</summary>

**B) 6x = 18** — The terms 3y and −3y cancel, and the right sides add up to 12 + 6 = 18.

</details>

**3. What should you do after finding x?**

- A) Write x as the final answer right away
- B) Change the sign of x
- C) Find y and check the pair in both equations
- D) Add x to the right-hand side

<details><summary>Answer</summary>

**C) Find y and check the pair in both equations** — The solution to the system is an ordered pair that satisfies all the original equations.

</details>

## What else does the study guide cover?

The full [math study guide](https://www.tezzy.kz/konspekty/math) covers the graphical method, the number of solutions to a linear system, parameters, word problems, nonlinear systems, symmetric systems, changes of variables, fractions, absolute values, and a formula reference sheet.

> **Study guide for this topic** — on [Tezzy](https://www.tezzy.kz/konspekty/math), with coverage based on the UNT (ENT) specifications, audio, and a quiz right after the reading.

## Frequently asked questions

**How do you solve systems of linear equations in two variables?**

Choose substitution or elimination, reduce the system to one equation in one variable, then find the second coordinate. Be sure to substitute the resulting pair into both original equations.

**When is the substitution method easier to use?**

Substitution is especially handy when the coefficient of a variable in one equation is 1 or −1. That makes it easy to isolate the variable without introducing fractions.

**How do you solve a system by elimination?**

Make the coefficients of one variable opposites and add the equations. Once that variable cancels, solve for the remaining one, then use an original equation to find the other one.

**How do you check the solution to a system of equations?**

Substitute the values you found for x and y into each original equation. The pair is a solution only if both resulting numerical equalities are true.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/sistemy-lineynyh-uravneniy). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
