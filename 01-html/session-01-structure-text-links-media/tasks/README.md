# Session 1 — Tasks

Exercises for **HTML Session 1 — Structure, Text, Links & Media**. They follow the beginner path in `../content.md` and build toward the profile-page demo.

| # | Task | Topic | Type |
| --- | --- | --- | --- |
| 01 | Pick the right element | Meaning and semantics | Written |
| 02 | Minimal document from memory | Document structure | Code |
| 03 | Fix the syntax | Tags, elements, attributes | Code |
| 04 | Mark up plain text | Headings and paragraphs | Code |
| 05 | Build a navigation list | Links and fragments | Code |
| 06 | Resolve the paths | File structure | Written / Code |
| 07 | Add useful images | Images and alt text | Code |
| 08 | Build basic lists | Lists and navigation | Code |
| 09 | Fix three broken documents | Whole session | Debugging |

Reference solutions live in [`solutions/`](./solutions/).

## Submission rules

- Put each task in its own file.
- Every HTML file must include `<!DOCTYPE html>`, `lang`, UTF-8, viewport, and a non-empty `<title>`.
- Use semantic HTML before adding styling.
- Run code tasks through the [W3C validator](https://validator.w3.org/#validate_by_input).

## Task 01 — Pick the right element

Write the element you would use and one short reason:

1. The page name.
2. A paragraph of body copy.
3. The main navigation links.
4. A customer quote.
5. An important word inside a sentence.
6. A clickable phone number.

Acceptance: do not use `div` for a meaning that already has a semantic element.

## Task 02 — Minimal document from memory

Write a valid page with doctype, `html lang="en" dir="ltr"`, UTF-8, viewport, title `My First Page`, one `h1` saying `Hello, HTML`, and one paragraph. Then explain the difference between `head` and `body` in two sentences.

Deliverable: `task-02.html`.

## Task 03 — Fix the syntax

Fix this beginner-sized snippet:

```html
<html>
  <body>
    <img src="cat.jpg"></img>
    <input type=text name=email>
    <p>This is <b>bold</b> and <I>italic</I>
  </body>
</html>
```

Acceptance: add the document head, remove the void-element closing tag, quote attributes, use lowercase tags, close the paragraph, and use meaningful emphasis tags.

## Task 04 — Mark up plain text

Turn the following into HTML using one `h1`, one `h2`, paragraphs, `strong`, and `small`:

```text
Ahmed's Coffee Guide

Ahmed has been roasting coffee since 2010.

Brewing notes

Always use a 1 to 16 ratio. This is critical, not optional.
The cost is 80 EGP per bag, including tax.
```

Deliverable: `task-04.html`.

## Task 05 — Build a navigation list

Create a page with a `<nav>` containing three fragment links, then add the matching sections with `id` values. Add one external link to MDN.

Good to know: if the external link opens in a new tab, pair `_blank` with `noopener noreferrer`.

Deliverable: `task-05.html`.

## Task 06 — Resolve the paths

Given:

```text
shop/
├── index.html
├── contact/index.html
└── assets/img/logo.png
```

Write the correct paths from `shop/index.html` and `shop/contact/index.html` to the logo and homepage. Explain why a leading `/` points to the domain root.

Deliverable: `task-06.md`.

## Task 07 — Add useful images

Create a page with one meaningful image with descriptive alt text, width, and height, plus one decorative image with `alt=""`.

Good to know: add lazy loading to a third image below the fold. Search later: responsive images with `srcset` and `sizes`.

Deliverable: `task-07.html`.

## Task 08 — Build basic lists

Create an unordered list of five groceries, a nested list inside one grocery item, and a navigation list inside `<nav>`.

Good to know: ordered-list countdowns and description lists (`dl`) are useful later, but are not required here.

Deliverable: `task-08.html`.

## Task 09 — Fix three broken documents

Fix the heading order in A, add useful alt text and a safe link in B, and replace repeated breaks plus the incorrectly nested list in C.

Deliverables: `task-09-a.html`, `task-09-b.html`, and `task-09-c.html`.
