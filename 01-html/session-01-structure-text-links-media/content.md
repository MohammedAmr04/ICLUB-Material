# Session 1 — Structure, Text, Links & Media

**Duration**: ~4 hours — **Audience**: absolute beginners — **Goal**: build a small, valid HTML page with a clear structure, readable text, working links, images, and lists.

The session follows the slide deck. The core path teaches only what students need to build the profile-page demo. Optional details are clearly marked so they do not compete with the main lesson.

## 1. How HTML Works

- HTML describes **what a thing is**. CSS controls how it looks.
- The browser reads the file and builds a page from the elements.
- `<h1>` means “main heading”, not “large bold text”.
- A browser may recover from a typo, so validate instead of trusting the preview.

```text
.html → browser reads it → page appears
```

Use the shipping-label analogy: HTML gives content its meaning; CSS is the paint and layout. Keep browser internals brief.

## 2. Document Structure

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Page</title>
  </head>
  <body>
    <h1>Hello, HTML</h1>
    <p>This is my first page.</p>
  </body>
</html>
```

- `<!DOCTYPE html>` starts a standards-mode HTML document.
- `<html>` wraps the page. `lang` tells assistive technology the language; `dir` handles text direction.
- `<head>` stores page information that is not shown as page content.
- `<body>` stores headings, paragraphs, links, images, lists, and everything the visitor sees.
- Start with `charset`, `viewport`, and a non-empty `title` in every exercise.

Repeat the head/body rule: if the visitor sees it, it belongs in the body. Do not teach performance hints or social metadata here.

**Good to know:** descriptions, author data, icons, and social-sharing metadata belong in the head of a published site.

**Search later:** `preconnect`, `preload`, `<base>`, `<noscript>`, and script loading order.

## 3. Tags, Elements & Attributes

- A **tag** is markup such as `<p>`.
- An **element** includes its opening tag, content, and closing tag.
- Attributes add information: `name="value"`.
- Void elements such as `img`, `br`, `input`, `meta`, and `link` do not need closing tags.
- Use lowercase element names and quote attribute values.

```html
<p>Hello, world.</p>
<img src="cat.jpg" alt="A cat" />
<input type="text" name="email" />
```

**Good to know:** boolean attributes such as `checked` and `disabled` do not need a value.

## 4. Text Content

- Use one `<h1>` for the page title, then `<h2>` for sections and `<h3>` for subsections.
- Use `<p>` for paragraphs. Do not use repeated `<br>` tags to create space.
- Use `<strong>` for importance and `<em>` for stress.
- Comments are notes for developers, not a way to hide visible content.

```html
<h1>Ahmed's Coffee Guide</h1>
<h2>Brewing notes</h2>
<p>Always use a 1 to 16 ratio. <strong>This is critical.</strong></p>
<p>The cost is 80 EGP <small>including tax</small>.</p>
```

**Search later:** `<mark>`, `<pre>`, `<code>`, `<abbr>`, `<cite>`, `<q>`, and `<dfn>`.

## 5. Links and Paths

- `href` tells a link where to go.
- An absolute URL starts with `https://`.
- A relative path starts from the current file: `about.html`, `./about.html`, or `../index.html`.
- A fragment such as `#contact` jumps to an element with that `id`.
- Use a real link for navigation and a button for an action.

```html
<a href="about.html">About</a>
<a href="#contact">Jump to contact</a>
```

**Good to know:** for a link that opens a new tab, use `target="_blank"` with `rel="noopener noreferrer"`. `mailto:` and `tel:` can open email and phone apps.

**Search later:** the `download` attribute and `sms:` links.

## 6. Images

- `<img>` needs a `src` and an `alt` attribute.
- Meaningful images need a short description of what matters in the image.
- Decorative images use `alt=""`.
- `width` and `height` help the browser reserve space before the image loads.

```html
<img src="profile.jpg" alt="Nour standing beside a whiteboard" width="480" height="480" />
<img src="divider.svg" alt="" />
```

**Good to know:** `loading="lazy"` can defer images below the fold.

**Search later:** `srcset`, `sizes`, `<picture>`, modern image formats, and `decoding="async"`.

## 7. Lists

- Use `<ul>` for an unordered list.
- Use `<ol>` when order matters.
- Put each item in `<li>`.
- A nested list belongs inside the parent `<li>`.
- A navigation menu is usually a list of links inside `<nav>`.

```html
<nav>
  <ul>
    <li><a href="#about">About</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<ul>
  <li>Coffee</li>
  <li>Tea
    <ul>
      <li>Mint</li>
      <li>Black</li>
    </ul>
  </li>
</ul>
```

**Search later:** description lists (`dl`, `dt`, `dd`) and ordered-list options such as `start` and `reversed`.

## Recap

- HTML describes meaning; CSS describes appearance.
- Every exercise starts with a doctype, `html`, `head`, `body`, `lang`, `charset`, viewport, and title.
- Use semantic headings, paragraphs, links, images, and lists.
- Use relative paths that travel with the project.
- Write useful alt text and keep optional performance features for later.
