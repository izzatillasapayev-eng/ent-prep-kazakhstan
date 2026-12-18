---
id: "html-osnovy"
title: "HTML Tags for Beginners: Page Structure and Links"
description: "HTML tags in simple terms: build the structure of an HTML page, add a heading, a list, and a link, then check your understanding with a short quiz."
language: "en"
category: "informatics"
published: "2026-11-22"
source_url: "https://www.tezzy.kz/blog/html-tegi"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["HTML tags", "HTML basics", "HTML page structure", "HTML tags and attributes", "basic HTML tags", "HTML tag list with explanations"]
---

# HTML Tags for Beginners: Page Structure and Links

Use one simple example to learn how an HTML page is structured and how paired tags, unpaired tags, attributes, and links work.

HTML tags are markup instructions that turn plain text into a structured web page. Some tags mark headings and paragraphs, others create lists or links, and the overall structure tells the browser where to find information about the document and where to find the content users see.

Imagine an empty file as an unfurnished room. HTML works by labeling areas such as “heading,” “main text,” and “navigation.” CSS will handle how the page looks later. For now, your job is to give the page a clear structure.

## What Are HTML Tags and How Do They Work?

HTML is HyperText Markup Language. It uses tags to describe the logical structure of a document. It is like organizing a school project: as you write, you mark which line is the title, which text is a paragraph, and which text should take the reader to another page.

Tags can be **paired** or **unpaired**. A paired tag has an opening and a closing part: `<p>Text</p>`. The slash marks the end of the element. An unpaired tag needs no closing tag. For example, `<img>` adds an image, and `src` specifies the file path.

A setting on a tag is called an **attribute**. In `<a href="page.html">Open</a>`, the `a` tag creates a link, `href` supplies the address, and “Open” is the visible link text. Get in the habit of asking “Which element do I need?” and then “Which settings does it need?” This helps you tell tags and attributes apart.

> **Test trap.**
>
> Keep closing tags and attributes distinct. In `</a>`, the slash closes the link, and `href` inside `<a>` specifies its address.

## What Makes Up the Structure of an HTML Page?

A web page has three main parts: `<html>`, `<head>`, and `<body>`. The outer `<html>` container wraps the document. The `<head>` contains information about the document, including the page title inside `<title>`. Everything the user sees goes between `<body>` and `</body>`.

Remember how the elements are nested:

1. `<html>` — the entire document.
2. `<head>` — information about the document, including `<title>`.
3. `<body>` — the visible content, including headings, paragraphs, lists, and links.

If nested code is hard to read at first, follow an imaginary vertical line from each opening tag to its closing tag. That makes it easier to see which block is inside which. The same skill will help when you move on to [algorithms and step-by-step execution](https://www.tezzy.kz/blog/algoritm-eto-prostymi-slovami).

## What Does a Complete HTML Page Look Like?

Here is a complete example. Copy it into a text file, save it with the `.html` extension, and open it in a browser.

```html
<html>
<head>
  <title>My Page</title>
</head>
<body>
  <h1>My Learning Goals</h1>
  <p>This week I want to:</p>
  <ul>
    <li>understand HTML structure;</li>
    <li>learn how to create links;</li>
    <li>build my first page.</li>
  </ul>
  <p><a href="plan.html">Open the detailed plan</a></p>
</body>
</html>
```

In this example, `<h1>` marks a first-level heading, `<p>` a paragraph, `<ul>` an unordered list, and `<li>` an item in that list. The link points to `plan.html`. If that file is missing from the same folder, the link still has an address, but the browser cannot open the page. That is why links are checked separately.

> **Example.**
>
> Read the code from top to bottom. Find the overall structure first, then the contents of `<body>`, then the nested list items and the link. Learn the tags a few at a time.

## Which HTML Tags Do You Need for Text, Lists, and Links?

A small set of tags is enough for your first exercise. Headings use the tags `<h1>` through `<h6>`: the first level is the largest, and the sixth is the smallest. A paragraph goes between `<p>` and `</p>`.

An ordered list goes between `<ol>` and `</ol>`, an unordered list goes between `<ul>` and `</ul>`, and each item begins with `<li>`. A definition list uses three related tags: `<dl>` contains the whole list, `<dt>` marks a term, and `<dd>` marks its description. The tags `dl`, `dt`, and `dd` follow a simple pattern: list → term → description.

A hyperlink is written as `<a href="URL">link text</a>`. A full address can point to another website, while a filename can point to another page in the same project. Hyperlinks connect web pages to form a website. To see how different digital materials come together in one project, read the article on [creating information objects](https://www.tezzy.kz/blog/informacionnye-obekty).

## How Can You Quickly Remember the Main Tags and Attributes?

Make four flashcards for common tasks instead of a cheat sheet of “all HTML tags”:

- **page structure** — `html`, `head`, `title`, `body`;
- **text** — `h1`, `p`;
- **list** — `ul` or `ol`, then `li`;
- **link** — `a` and its `href` attribute.

Write the task “create a link” on the front and the code on the back. Then open an empty file and recreate the example from memory. Recalling it yourself is more useful than simply rereading it. The article on [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie) explains the technique in detail.

> **Tip.**
>
> A question on the UNT (ENT) may ask what a specific tag or attribute does instead of asking about the entire code example. Work out what the element does first, then choose the notation for it.

## Check Your Understanding of HTML Structure

### Check Your Understanding

**1. Where does the visible content of a web page go?**

- A) Between `<head>` and `</head>`
- B) Between `<body>` and `</body>`
- C) Between `<title>` and `</title>`
- D) In the `href` attribute

<details><summary>Answer</summary>

**B) Between `<body>` and `</body>`** — `<body>` contains what appears on the page.

</details>

**2. Which part of `<a href="page.html">Plan</a>` stores the address?**

- A) The text `Plan`
- B) The closing tag `</a>`
- C) The `href` attribute
- D) The `<p>` tag

<details><summary>Answer</summary>

**C) The `href` attribute** — `a` creates the link, and `href` specifies where the link goes.

</details>

**3. Which tag marks a list item?**

- A) `<ul>`
- B) `<ol>`
- C) `<li>`
- D) `<title>`

<details><summary>Answer</summary>

**C) `<li>`** — `<ul>` and `<ol>` specify the type of list, and `<li>` marks an individual item.

</details>

**4. Which sequence correctly describes a definition list?**

- A) table → row → cell
- B) list → term → description
- C) document → heading → link
- D) address → image → paragraph

<details><summary>Answer</summary>

**B) list → term → description** — The tags `<dl>`, `<dt>`, and `<dd>` follow this pattern.

</details>

## What Else Should You Learn About This Topic?

Next, learn about images, HTML tables, forms, CSS, multimedia, JavaScript, web design, and publishing a website. Take it one step at a time: first build the example page, then replace the text, list items, and link address with your own.

In Tezzy, you can take quizzes on this topic and open an AI explanation after each question. It will tell you the rule and explain why the other options are wrong. Once you are comfortable with HTML, compare markup with a programming language in the article on [Python](https://www.tezzy.kz/blog/python-na-ent-informatika).

> **Study notes on this topic** — on [Tezzy](https://www.tezzy.kz/konspekty): coverage aligned with the UNT specifications, audio, and a quiz right after the reading.

## Frequently Asked Questions

**What are HTML tags?**

HTML tags are markup instructions that describe the structure of a web page, including headings, paragraphs, links, lists, and other elements.

**How is an HTML page structured?**

The basic structure consists of HTML, HEAD, and BODY. HEAD contains information about the document and the TITLE, while BODY contains the visible content of the page.

**What is the difference between a tag and an attribute?**

A tag creates an element, and an attribute specifies one of its settings. For example, the a tag creates a link, and the href attribute stores its address.

**Which HTML tags create lists?**

Use OL for an ordered list, UL for an unordered list, and LI for list items. Use DL, DT, and DD for a definition list.

**Which HTML tags do you need for a table?**

TABLE creates a table, TR creates a row, TD creates a regular cell, and TH creates a header cell. CAPTION gives the entire table a title.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/html-tegi). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
