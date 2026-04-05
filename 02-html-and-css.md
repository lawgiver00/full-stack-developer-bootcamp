# 02 — HTML & CSS

> **Phase:** 1 — Foundations | **Before this:** [[01-internet-fundamentals]] | **After this:** [[03-javascript-fundamentals]]

---

## What It Is

**HTML (HyperText Markup Language)** is the structure of every web page. It defines what elements exist — headings, paragraphs, forms, images, buttons — and gives them semantic meaning. Think of it as the skeleton.

**CSS (Cascading Style Sheets)** controls how those elements look — colors, fonts, spacing, layout, animations. Think of it as skin and clothing.

Key HTML concepts:
- Semantic tags (`<nav>`, `<main>`, `<article>`, `<section>`, `<header>`, `<footer>`)
- Forms and inputs — how data gets from the user to your server
- Accessibility (`alt` attributes, ARIA roles, tab order)
- SEO basics — `<title>`, `<meta>` description, heading hierarchy

Key CSS concepts:
- The Box Model (margin, border, padding, content)
- Flexbox — one-dimensional layout (rows OR columns)
- CSS Grid — two-dimensional layout (rows AND columns)
- Responsive design and media queries
- CSS custom properties (variables)
- Specificity and cascade

---

## Why We Learn It

Even though Vue components abstract most HTML/CSS, you still write it every day — inside `<template>` blocks in `.vue` files. When a layout breaks or a Tailwind class doesn't do what you expect, you debug it by understanding the Box Model and CSS specificity. You also can't do accessibility or SEO correctly without understanding semantic HTML. Every Blade template in Laravel is HTML with PHP mixed in.

---

## Resources

### 1. HTML Crash Course for Absolute Beginners (YouTube · Free)
[![Traversy Media — HTML Crash Course](images/yt-traversy-html.png)](https://www.youtube.com/watch?v=UB1O30fR-EE)
Brad Traversy's 1-hour HTML crash course covers semantic tags, forms, tables, and document structure. The go-to free starting point used by thousands of developers.

### 2. CSS Tutorial — Full Course for Beginners (YouTube · Free)
[![Dave Gray — CSS Full Course](images/yt-kevin-css.png)](https://www.youtube.com/watch?v=OXGznpKZ_sA)
Dave Gray's 11-hour CSS course is comprehensive without being overwhelming. Covers the Box Model, Flexbox, Grid, and responsive design with real projects. Skip around by section.

### 3. Build Responsive Real-World Websites with HTML and CSS (Udemy · Subscription)
[![Udemy — HTML & CSS Bootcamp](images/ud-html-css-bootcamp.png)](https://www.udemy.com/course/design-and-develop-a-killer-website-with-html5-and-css3/)
Jonas Schmedtmann's course is the gold standard. 58 hours building multiple real websites. The Flexbox and Grid sections are the best structured explanations available anywhere.

---

## Real-Life / Project Examples

1. **Vue component layouts** — every `.vue` file's `<template>` is HTML. When a card component is misaligned in a Flexbox row, fixing it requires knowing `align-items` vs `justify-content`. See: [CSS Tricks — A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

2. **Laravel Blade templates in the Forum project** — [Build a Forum With Laravel](https://laracasts.com/series/build-a-forum-with-laravel) uses Blade templates for threads, replies, and user avatars. Reading these teaches you how semantic HTML maps to real product UI.

3. **Accessible forms** — labels, ARIA attributes, and `tabindex` determine screen reader behavior. Reference: [MDN — Web Accessibility](https://developer.mozilla.org/en-US/docs/Learn/Accessibility/HTML)

4. **Responsive nav that collapses to hamburger** — a practical demo with just CSS (no JS): [Kevin Powell — Responsive Navigation Tutorial](https://www.youtube.com/watch?v=8QKOaTYvYUA)

**Skill check:** Build a static HTML page with a header, two-column Flexbox main area, and a footer. Make it stack vertically on mobile with one media query. No frameworks.

---

---

## ✅ Knowledge Checklist

### ☐ Write a semantic HTML5 page with `<header>`, `<nav>`, `<main>`, `<article>`, `<footer>`

Semantic HTML means using tags that describe *what* the content is, not just how it looks. `<header>` wraps your site's top section, `<nav>` holds navigation links, `<main>` is your primary content, `<article>` wraps self-contained content like a blog post or forum thread, and `<footer>` goes at the bottom. Screen readers and search engines understand this structure, which makes your site accessible and SEO-friendly. Most modern websites (and Vue components) follow this pattern.

**End goal:** You can create a properly structured page from scratch where semantic tags accurately reflect the content hierarchy, and you understand why `<article>` isn't just a styled div.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Post listing page for my forum">
  <title>Forum Posts</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav>
      <a href="/">Home</a>
      <a href="/posts">Posts</a>
      <a href="/login">Login</a>
    </nav>
  </header>

  <main>
    <article class="post-card">
      <h2>My First Post</h2>
      <p>Posted by <strong>Matthew</strong> on <time datetime="2026-04-05">April 5, 2026</time></p>
      <p>Post content goes here...</p>
    </article>
  </main>

  <footer>
    <p>&copy; 2026 My Forum</p>
  </footer>
</body>
</html>
```

---

### ☐ Explain the CSS Box Model (content, padding, border, margin) and draw it from memory

Every element on the web is a box. Starting from the inside: `content` is the actual text or image, `padding` is space inside the box (between content and edge), `border` is the line around the padding, and `margin` is space outside the box (between this element and its neighbors). When a layout breaks, it's almost always a Box Model misunderstanding — confusing whether to use `margin` or `padding`, or not knowing that `width: 100%` doesn't include margin. This is the most-used concept when debugging CSS.

**End goal:** You can explain the four layers from memory, predict how changing margin/padding affects layout, and use `box-sizing: border-box` correctly.

```html
<!DOCTYPE html>
<html>
<head>
<style>
  .box {
    width: 200px;
    padding: 20px;      /* Space inside, between content and border */
    border: 3px solid #333;
    margin: 20px;       /* Space outside, between border and neighbors */
    box-sizing: border-box; /* Include padding & border in width calculation */
  }
</style>
</head>
<body>
  <div class="box">
    This content is 200px wide including padding and border.
  </div>
</body>
</html>
```

---

### ☐ Build a two-column layout with Flexbox; make it stack on mobile with a media query

Flexbox is one-dimensional layout: you pick a direction (row or column) and let the browser handle spacing and alignment. The pattern "stack on mobile, side-by-side on desktop" is the most common responsive pattern in production. You control this with `flex-direction: column` (mobile) inside a media query that switches to `flex-direction: row` (desktop). Understanding this pattern means you can build responsive layouts without a framework.

**End goal:** You can build a layout that reflows automatically at breakpoints, use `gap` to control spacing, and explain why `flex: 1` makes an element fill remaining space.

```css
/* Mobile first */
.layout {
  display: flex;
  flex-direction: column;    /* Stack vertically on mobile */
  gap: 1rem;
}

.sidebar {
  width: 100%;
}

.main-content {
  width: 100%;
}

/* Desktop: switch to side-by-side */
@media (min-width: 768px) {
  .layout {
    flex-direction: row;
  }

  .sidebar {
    width: 260px;
    flex-shrink: 0;
  }

  .main-content {
    flex: 1;               /* Fill remaining space */
  }
}
```

---

### ☐ Build a 3-column card grid with CSS Grid

CSS Grid is two-dimensional layout: you can control both rows and columns. A 3-column card grid is the classic pattern for product listings, team pages, and dashboards. `grid-template-columns: repeat(3, 1fr)` divides the space into 3 equal columns; `gap` controls spacing between cards. For responsive grids, `auto-fit` or `auto-fill` with `minmax()` makes columns adjust without media queries.

**End goal:** You can build a responsive card grid that automatically reflows when the viewport shrinks, and understand the difference between `repeat()`, `auto-fit`, and `minmax()`.

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  padding: 2rem;
}

.card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.card h3 {
  margin-top: 0;
}
```

---

### ☐ Explain CSS specificity: which rule wins when multiple rules target the same element?

When multiple CSS rules target the same element, the one with the highest specificity wins. Inline styles (`style=""`) are most specific, then `#id` selectors, then `.class` selectors, then element selectors (`p`, `div`). If specificity is equal, the rule that appears later wins. This is why overriding a third-party library's CSS often requires `!important` — you're fighting higher specificity. Understanding specificity prevents the frustration of "I added a rule but it's not working."

**End goal:** You can predict which rule applies in a specificity conflict, avoid `!important` by using higher-specificity selectors, and explain why a class selector beats an element selector.

```css
p { color: blue; }                  /* Specificity: 1 (element) */
.highlight { color: green; }        /* Specificity: 10 (class) */
#intro { color: red; }              /* Specificity: 100 (id) */
<p id="intro" class="highlight">This is red (id wins)</p>
```

---

### ☐ Explain the difference between `inline`, `block`, and `inline-block`

`block` elements (div, p, h1) take up the full width and start on a new line. `inline` elements (span, a, strong) only take up as much width as needed and sit side-by-side. `inline-block` is a hybrid: it flows inline like text but respects width, height, and margin properties. This is fundamental: buttons need to be `inline-block` to have padding and margin, and nav items are typically `inline-block` to sit side-by-side horizontally.

**End goal:** You can predict how an element will flow on the page based on its `display` value, and know when to switch between them.

```css
span { display: inline; }           /* No width/height, flows with text */
div { display: block; }             /* Full width, new line */
button { display: inline-block; }   /* Flows inline but respects dimensions */

.nav-item {
  display: inline-block;
  padding: 0.5rem 1rem;
  margin: 0 0.25rem;
}
```

---

### ☐ Write a working HTML form with labels, required validation, and proper input types

HTML forms are how users send data to your server. Proper forms use `<label>` associated with `<input>` (via `for` and `id`), semantic input types (`type="email"`, `type="password"`, `type="date"`), and the `required` attribute. Browser validation catches mistakes before the form is submitted. Accessible forms have labels that are clickable and screen-reader friendly. Every Laravel project uses forms like this in Blade templates.

**End goal:** You can build a form that's accessible, validates on the client side, and submits cleanly to a server endpoint.

```html
<form method="POST" action="/register">
  <div class="form-group">
    <label for="email">Email:</label>
    <input
      id="email"
      type="email"
      name="email"
      required
      placeholder="you@example.com"
    />
  </div>

  <div class="form-group">
    <label for="password">Password:</label>
    <input
      id="password"
      type="password"
      name="password"
      required
      minlength="8"
    />
  </div>

  <div class="form-group">
    <label for="agree">
      <input
        id="agree"
        type="checkbox"
        name="agree"
        required
      />
      I agree to the terms
    </label>
  </div>

  <button type="submit">Register</button>
</form>
```

---

> 📖 Reference: [CSS Tricks — Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

*Related: [[07-vue-js]] | [[08-css-frameworks-tailwind]] | [[10-laravel-framework]]*
