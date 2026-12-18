---
id: "relyacionnye-bazy-dannyh"
title: "Relational databases: tables, keys, and relationships"
description: "Relational databases explained simply: what makes a record different from a field, why you need a primary key, and how to link two tables clearly."
language: "en"
category: "informatics"
published: "2026-10-10"
source_url: "https://www.tezzy.kz/blog/relyacionnaya-baza-dannyh"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["relational database", "what is a relational database", "relational database explained", "primary key", "database management system", "relational database example", "database field"]
---

# Relational databases: tables, keys, and relationships

We use a school club to explain relational databases: tables, fields, records, primary keys, and foreign keys.

A **relational database** is a set of linked tables. Rows store individual records, columns store the properties of those records, and keys help distinguish one item from another and connect data without duplicating it.

Imagine a list of school club members. As long as it contains just names and areas of interest, one table is enough. Once you start tracking attendance, projects, and results for each member, the spreadsheet quickly fills up with the same names. The relational model lets you organize data by what it represents and connect it through precise references.

## What is a relational database made up of?

The table is the foundation of the model. Each **row** describes one object or event and is called a record. A **column**, or field, stores one property, such as a member’s name or area of interest.

Take this table of club members:

| student_id | Name | Area of interest |
| --- | --- | --- |
| 101 | Aliya | Robotics |
| 102 | Daniyar | Web development |

Here, the row for Aliya is a record, and “Name” is a field. `student_id` is another field with a special purpose: it identifies a specific member even if two people in the club have the same name.

The database holds the data. The software that creates, maintains, processes, and searches that data is called a **database management system**, or DBMS. SQL stands for Structured Query Language. You can learn the basics in the guide to [SELECT, WHERE, and sorting](https://www.tezzy.kz/blog/sql-zaprosy).

## What is a primary key, and why do you need one?

A **primary key** is a minimal set of fields that uniquely identifies a record. In the members table, `student_id` does this job: the value 101 belongs to only one row.

The word “minimal” matters. If one field answers the question “Which record is it?” precisely, there is no need to add the name or area of interest to the key. The simpler the identifier, the easier the schema is to read.

Check a possible key with two questions:

1. Could another record have the same value?
2. Could you remove part of the key and still identify the row uniquely?

If the value could appear more than once, it is a poor candidate. A name is useful to display, but risky to use as the only identifier.

> **Common test trap.**
>
> The row number on the screen can change when you sort the rows. The primary key still points to the same record.

## How are two tables linked?

Let’s add a table of projects. You can store the member’s ID here without entering their name and area of interest again.

| project_id | student_id | Project |
| --- | --- | --- |
| 501 | 101 | Smart greenhouse |
| 502 | 101 | Light sensor |
| 503 | 102 | Club website |

The `student_id` field in the second table is a **foreign key**. It refers to the primary key in the members table. From the value 101, the DBMS can tell that both projects belong to Aliya without her name appearing twice.

This is a one-to-many relationship: one member record corresponds to several projects. There are also one-to-one and many-to-many relationships. A relational database represents a many-to-many relationship using one-to-many relationships and an extra table.

> A key lets you pinpoint an object and connect it to other data. The record holds the details about the object.

## How can you remember the difference between a field, a record, and a key?

Picture a school cabinet with drawers. The table is the whole cabinet, a record is one student’s drawer, and the fields are the matching compartments inside each drawer. The primary key is the unique number on the drawer front, and the foreign key is a card with that number in another cabinet.

Draw two small grids and an arrow from the foreign key to the primary key. Then cover the labels and work out what they were. A diagram is more useful than a memorized phrase because you can see *what is stored* and *where the link leads*. A similar diagram can help when you study [how to create information objects](https://www.tezzy.kz/blog/informacionnye-obekty).

## Where will you see this topic again?

You need to understand tables and keys before writing SQL queries. First picture how the data is organized, then decide what to select from it. Thinking through the relationships also helps you get into the habit of breaking a task into precise steps, as in the topic on [types of algorithms](https://www.tezzy.kz/blog/algoritm-eto-prostymi-slovami).

> **Tip.**
>
> Before writing an SQL command, label the tables, circle the primary keys, and mark the foreign keys with arrows. This makes the query much easier to read.

## Check your understanding

### Check your understanding

**1. What is a record in a table?**

- A) One column of properties
- B) One row of data about an object
- C) The name of the whole database
- D) A relationship between tables

<details><summary>Answer</summary>

**B) One row of data about an object** — A row contains a set of values about one object or event.

</details>

**2. Which field is the best choice for the members table’s primary key?**

- A) A name that may appear more than once
- B) A unique student_id
- C) The name of an area of interest
- D) Any text field

<details><summary>Answer</summary>

**B) A unique student_id** — A primary key must identify a record uniquely using only the fields needed to do so.

</details>

**3. What does the foreign key in the projects table do?**

- A) Sorts the projects alphabetically
- B) Deletes duplicate rows
- C) Links a project to a member record
- D) Replaces all fields with one row

<details><summary>Answer</summary>

**C) Links a project to a member record** — `student_id` in the second table points to the primary key in the members table.

</details>

**4. What relationship is shown between one member and several of their projects?**

- A) One-to-one
- B) One-to-many
- C) Many-to-many
- D) The tables are unrelated

<details><summary>Answer</summary>

**B) One-to-many** — One record in the members table corresponds to several records in the projects table.

</details>

## What else is worth knowing about this topic?

Field data types, forms and queries, filtering and sorting, indexes, creating tables in MySQL, how the relational model differs from the hierarchical and network models, and big data.

In Tezzy, you can take quizzes on this topic and open an AI explanation for each question, with a hint and an explanation of the incorrect options. Before practicing, it helps to review [how software differs from hardware](https://www.tezzy.kz/blog/programmnoe-obespechenie-vidy).

> **Study notes on this topic** are available in [Tezzy](https://www.tezzy.kz/konspekty): the topic follows the UNT (ENT) specification, with audio and a quiz right after the reading.

## Frequently asked questions

**What is a relational database in simple terms?**

It is a set of linked tables. In each table, the rows hold records about objects and the columns hold their properties.

**What is a primary key in a relational database?**

A primary key is a minimal set of fields that uniquely identifies a record. That means two objects in a table must not have the same value for that key.

**What is a foreign key used for?**

A foreign key links a record in one table to a record in another. It lets you store an object once and refer to it by its ID.

**What is a DBMS?**

A DBMS is software for creating, maintaining, and processing databases. You use it to enter, search for, and link data.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/relyacionnaya-baza-dannyh). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
