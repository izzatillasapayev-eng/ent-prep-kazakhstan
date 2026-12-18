---
id: "sql-zaprosy"
title: "SQL queries: SELECT, WHERE, and sorting in simple terms"
description: "SQL queries for beginners. Walk through SELECT, FROM, WHERE, and ORDER BY with two examples, their results, and a manual check in plain language."
language: "en"
category: "informatics"
published: "2026-10-23"
source_url: "https://www.tezzy.kz/blog/sql-zaprosy"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["SQL queries", "SQL queries for beginners", "SELECT WHERE", "database queries", "SQL query examples", "SQL queries cheat sheet"]
---

# SQL queries: SELECT, WHERE, and sorting in simple terms

How to read a SQL query line by line, filter records with WHERE, and sort the results with ORDER BY.

**SQL queries** are commands you use to ask a database to show the information you need. `SELECT` chooses the columns, `FROM` specifies the table, `WHERE` keeps matching rows, and `ORDER BY` puts the results in the desired order. Read these parts one at a time and even a long query becomes easier to understand.

Imagine a digital gradebook with hundreds of students, subjects, and grades. You might only need the last names of participants from one city, sorted alphabetically. The query describes **what to show, where to get it from, which conditions it must meet, and in what order to show it**.

## What is a SQL query, and what are its parts?

A query is a request for specific information from a database. The server's response is called a result set. It contains a new selection of rows and leaves the original table intact.

You can read the basic structure as a single sentence:

```sql
SELECT desired_columns
FROM table_name
WHERE condition
ORDER BY column_name;
```

- `SELECT` answers “Which columns should I show?”
- `FROM` answers “Which table should I get the data from?”
- `WHERE` answers “Which rows should I keep?”
- `ORDER BY` answers “How should I arrange the selected rows?”

SQL keywords are usually written in uppercase. What matters here is the order of the clauses, regardless of letter case. If you still mix up rows, columns, and keys, first read about [how relational databases work](https://www.tezzy.kz/blog/relyacionnaya-baza-dannyh).

## How do SELECT, FROM, and WHERE work together?

Take the `employee` table. It contains an employee ID, first name, last name, start date, and job title. We want to show only employees with the title `Head Teller`.

```sql
SELECT emp_id, fname, lname, start_date, title
FROM employee
WHERE title = 'Head Teller';
```

Work through the query without running it. First, `FROM employee` specifies the source. Then the condition `title = 'Head Teller'` keeps the rows with that exact job title. Finally, `SELECT` specifies the five columns that will appear in the result.

**Result of the manual check:** Helen Fleming, Paula Roberts, John Blake, and Theresa Markham meet the condition, giving four records. If the result includes a different job title, the condition is wrong. If you see extra columns, check the list after `SELECT`.

> **Common test trap: Keep column selection and row filtering straight.**
>
> `SELECT` decides which columns to show. `WHERE` filters the employee rows. Mixing up these two jobs is the most common logical mistake in beginners' queries.

## How do you sort results with ORDER BY?

Sorting applies to the rows already selected. `ASC` means ascending order and is the default, while `DESC` means descending order.

The query below shows accounts and puts the largest available balance first:

```sql
SELECT account_id, product_cd, open_date, avail_balance
FROM account
ORDER BY avail_balance DESC;
```

Check the start of the result by hand. The balances are 50000.00, 38552.05, 23575.12, 10000.00, 9345.55, 9345.55, 5487.09. Each value is no greater than the one before it, so the order is descending. Two equal values next to each other are still in sorted order.

If you replace `DESC` with `ASC`, the sort direction changes. The result still contains the same rows because `ORDER BY` only rearranges them.

## How can you read SQL queries without memorizing them?

Use the short phrase **“show — from — where — in order”**:

1. **Show:** write down the columns after `SELECT`.
2. **From:** find the table after `FROM`.
3. **Where:** apply the `WHERE` condition to each row individually.
4. **In order:** once you've selected the rows, arrange them using `ORDER BY`.

This is like following an [algorithm step by step](https://www.tezzy.kz/blog/algoritm-eto-prostymi-slovami). Write down the result at each step instead of guessing the whole answer at once. For a cheat sheet, make four cards with these questions and fill them in for any new query.

> **Tip: Predict the result before using an online practice tool.**
>
> Before running the query, write down the columns, rows, and order you expect. Copying ready-made SQL only gives you typing practice. Predicting the result helps you understand the query.

## Where does this topic come up later?

After basic queries come grouping with `GROUP BY`, filtering groups with `HAVING`, joining tables with `INNER JOIN ... ON`, using the `SUM` and `CONCAT` functions, and adding, changing, and deleting data. It's also helpful to understand how programs run queries. You can start with the article on [Python and basic programming constructs](https://www.tezzy.kz/blog/python-na-ent-informatika).

In Tezzy, you can take tests on a single topic and get AI analysis for each question, including a brief explanation and why the wrong options can be ruled out.

## Check your understanding of SELECT and WHERE

### Check your understanding

**1. Which clause determines the columns of the result set?**

- A) WHERE
- B) SELECT
- C) ORDER BY
- D) FROM

<details><summary>Answer</summary>

**B) SELECT** — SELECT lists the columns that should appear in the result.

</details>

**2. What happens with `WHERE title = 'Head Teller'`?**

- A) The rows are sorted by job title
- B) All job titles appear
- C) Only rows with the title Head Teller remain
- D) The original table changes

<details><summary>Answer</summary>

**C) Only rows with the title Head Teller remain** — WHERE filters out rows that don't meet the condition. Checking the example by hand gives four records.

</details>

**3. Which balance will appear first when the example data is sorted with `ORDER BY avail_balance DESC`?**

- A) 5487.09
- B) 9345.55
- C) 38552.05
- D) 50000.00

<details><summary>Answer</summary>

**D) 50000.00** — DESC specifies descending order, and 50000.00 is the largest value listed.

</details>

**4. How does WHERE differ from ORDER BY?**

- A) Both clauses only sort rows
- B) WHERE filters rows, and ORDER BY changes their order
- C) WHERE selects the table, and ORDER BY selects the columns
- D) There is no difference

<details><summary>Answer</summary>

**B) WHERE filters rows, and ORDER BY changes their order** — WHERE affects which rows appear in the result, and ORDER BY affects how the remaining rows are arranged.

</details>

## What else is worth knowing about this topic?

Data types, table creation, primary and foreign keys, forms, reports, grouping, table joins, changes to data, locking, and connecting a database to a web page.

> **Study notes on this topic** are available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage aligned to the UNT (ENT) specifications, audio, and a test right after the reading.

## Frequently asked questions

**What are SQL queries?**

A SQL query is a request for specific information from a database. In a SELECT query, you specify the columns you need, the table, the filtering conditions, and the order of the rows.

**What's the difference between SELECT and WHERE?**

SELECT determines which columns appear in the result, and WHERE filters out rows that don't meet the condition. They do different jobs and are often used together.

**How does ORDER BY work in SQL?**

ORDER BY sorts the resulting set of rows by the selected column. ASC specifies ascending order, and DESC specifies descending order. If neither is specified, the default is ascending order.

**Where can a beginner practice SQL queries?**

Start with a small table and write down what you expect each query to return before running it. Then check the selected columns, the number of rows, and their order.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/sql-zaprosy). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
