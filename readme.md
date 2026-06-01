# CSS Responsiveness Course

Beginner-friendly, experiment-driven notes for learning how responsive CSS works.

The goal is not to memorize random media queries. The goal is to understand how browsers size elements, why layouts break, and how to design layouts that adapt naturally across phones, tablets, laptops, and large screens.

---

## Table Of Contents

1. [What Responsiveness Means](#what-responsiveness-means)
2. [The Mental Model](#the-mental-model)
3. [Starter HTML Template](#starter-html-template)
4. [The Viewport Meta Tag](#the-viewport-meta-tag)
5. [Box Sizing](#box-sizing)
6. [Fixed Width Vs Flexible Width](#fixed-width-vs-flexible-width)
7. [Core Responsive Units](#core-responsive-units)
8. [Responsive Containers](#responsive-containers)
9. [Responsive Images](#responsive-images)
10. [Flexbox Responsiveness](#flexbox-responsiveness)
11. [Grid Responsiveness](#grid-responsiveness)
12. [Media Queries](#media-queries)
13. [Mobile-First CSS](#mobile-first-css)
14. [Fluid Typography](#fluid-typography)
15. [Common Responsive Patterns](#common-responsive-patterns)
16. [Debugging Responsive Layouts](#debugging-responsive-layouts)
17. [Practice Challenges](#practice-challenges)
18. [Final Project](#final-project)
19. [Cheat Sheet](#cheat-sheet)

---

## What Responsiveness Means

A responsive website changes its layout depending on the available space.

It should work on:

- Small phones
- Large phones
- Tablets
- Laptops
- Desktop monitors

Responsive design does not mean "make everything smaller on mobile." It means the design adapts.

For example, a desktop layout might look like this:

```txt
[ Card ] [ Card ] [ Card ]
```

On a phone, the same content should probably become:

```txt
[ Card ]
[ Card ]
[ Card ]
```

The content is the same. The layout changes.

---

## The Mental Model

Every responsive CSS decision is about answering these questions:

1. How much space does this element have?
2. Should it grow?
3. Should it shrink?
4. Should it wrap to the next line?
5. Should the layout change at a certain width?
6. Is the size based on the viewport, parent, content, or fixed pixels?

Most broken responsive layouts come from one of these problems:

- A fixed width is too large for the screen.
- Children are wider than their parent.
- Text has no room to wrap.
- Images keep their original size.
- A row layout is forced on a small screen.
- Padding and borders make elements wider than expected.
- Media queries are used before understanding the base layout.

The important idea:

```txt
Good responsive CSS starts flexible, then adds constraints.
```

---

## Starter HTML Template

Create an `index.html` file when experimenting:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Responsive CSS Lab</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <main class="page">
      <h1>Responsive CSS Lab</h1>
      <p>Resize the browser and watch how the layout changes.</p>
    </main>
  </body>
</html>
```

Create a `style.css` file:

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  line-height: 1.5;
}

.page {
  width: min(90%, 1100px);
  margin: 0 auto;
  padding: 24px 0;
}
```

What this starter CSS does:

- `* { box-sizing: border-box; }` makes element sizing easier to reason about.
- `body { margin: 0; }` removes the browser's default empty space around the page.
- `font-family: Arial, sans-serif;` chooses a simple readable font.
- `line-height: 1.5;` gives text more vertical breathing room.
- `.page` styles the main content area.
- `width: min(90%, 1100px);` makes the page flexible on small screens and prevents it from becoming too wide on large screens.
- `margin: 0 auto;` centers the `.page` horizontally.
- `padding: 24px 0;` adds space above and below the content.

How to try it:

1. Open `index.html` in the browser.
2. Make the browser window narrow, like a phone.
3. Make the browser window wide, like a desktop monitor.
4. Watch the content area shrink and grow.

The important thing to notice:

```txt
The content does not stay one fixed size.
It adapts to the browser width.
```

This is the beginning of responsive design.

---

## The Viewport Meta Tag

Always include this in the `<head>`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

Without it, mobile browsers may pretend the page is wider than the physical screen. Your CSS can look correct on desktop but strange on mobile.

This part:

```txt
width=device-width
```

tells the browser:

```txt
Use the real device width as the layout width.
```

This part:

```txt
initial-scale=1.0
```

tells the browser:

```txt
Start at normal zoom.
```

Beginner rule:

```txt
If you are building responsive pages, include the viewport meta tag.
```

---

## Box Sizing

By default, CSS uses `content-box`.

That means:

```css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid black;
}
```

The real rendered width is:

```txt
300px content
+ 40px horizontal padding
+ 10px horizontal border
= 350px total width
```

This surprises beginners and can break responsive layouts.

Use this reset:

```css
* {
  box-sizing: border-box;
}
```

Now:

```css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid black;
}
```

The total width stays `300px`.

The content area becomes smaller, but the element does not overflow unexpectedly.

Experiment:

```html
<div class="box">Box</div>
```

```css
.box {
  width: 300px;
  padding: 40px;
  border: 8px solid crimson;
  background: peachpuff;
}
```

Try with and without:

```css
* {
  box-sizing: border-box;
}
```

Watch how the size changes.

---

## Fixed Width Vs Flexible Width

This is one of the most important responsive CSS lessons.

Bad:

```css
.card {
  width: 600px;
}
```

Why it is risky:

- A phone screen may be only `360px` wide.
- The card will overflow horizontally.
- The user may need to scroll sideways.

Better:

```css
.card {
  width: 100%;
  max-width: 600px;
}
```

Meaning:

- Use all available width on small screens.
- Stop growing after `600px`.

Experiment:

```html
<article class="card">
  <h2>Responsive Card</h2>
  <p>
    This card should fit on small screens and not become too wide on large
    screens.
  </p>
</article>
```

```css
body {
  margin: 0;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.card {
  width: 100%;
  max-width: 600px;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
}
```

Resize the browser.

You should see:

- Small screen: card fills the screen width.
- Large screen: card stops at `600px`.

---

## Core Responsive Units

CSS has many units. These are the important ones for responsiveness.

### `px`

Fixed size.

```css
.button {
  padding: 12px 16px;
}
```

Useful for borders, small spacing, icons, and controlled UI details.

But fixed widths can be dangerous:

```css
.layout {
  width: 1200px;
}
```

This breaks on small screens.

### `%`

Relative to the parent.

```css
.child {
  width: 50%;
}
```

If the parent is `800px`, the child becomes `400px`.

If the parent is `300px`, the child becomes `150px`.

### `rem`

Relative to the root font size.

Most browsers default to:

```txt
1rem = 16px
```

Example:

```css
h1 {
  font-size: 2rem;
}
```

Usually:

```txt
2rem = 32px
```

`rem` is good for typography and spacing because it respects user font settings better than hardcoded pixels.

### `vw`

Relative to viewport width.

```css
.hero {
  width: 100vw;
}
```

`1vw` is 1 percent of the viewport width.

Be careful with text:

```css
h1 {
  font-size: 8vw;
}
```

This can become too tiny on phones and too huge on large screens.

Use `clamp()` for safer fluid text.

### `vh`

Relative to viewport height.

```css
.hero {
  min-height: 100vh;
}
```

Useful for full-screen sections, but be careful on mobile because browser address bars can change the visible height.

### `ch`

Relative to the width of the `0` character in the current font.

Useful for readable text width:

```css
.article {
  max-width: 70ch;
}
```

This means:

```txt
Keep text lines around 70 characters wide.
```

That usually improves readability.

---

## Responsive Containers

A container is an element that holds the main page content.

Think of a container like a readable content box inside the browser window.

Without a container, content can stretch from the far left edge of the screen to the far right edge. That can be uncomfortable to read on large screens.

With a container, you can say:

```txt
Keep the content flexible, but do not let it become too wide.
```

Common pattern:

```css
.container {
  width: min(90%, 1100px);
  margin: 0 auto;
}
```

Beginner translation:

```txt
Make the container 90% wide on smaller screens.
But if the screen is very large, stop the container at 1100px.
Then center it.
```

### Understanding `width`

This part:

```css
width: ...;
```

sets how wide the element should be.

Example:

```css
.box {
  width: 300px;
}
```

This means:

```txt
Make the box exactly 300 pixels wide.
```

That is easy to understand, but it is not always responsive.

If a phone screen is only `360px` wide and your element is `1100px` wide, the element will not fit.

### Understanding `90%`

This:

```css
width: 90%;
```

means:

```txt
Use 90% of the available width.
```

If the browser is `400px` wide:

```txt
90% of 400px = 360px
```

If the browser is `1000px` wide:

```txt
90% of 1000px = 900px
```

So `%` is flexible. It changes when the available space changes.

### Understanding `1100px`

This:

```css
width: 1100px;
```

means:

```txt
Use exactly 1100 pixels.
```

This can look good on a large laptop or monitor, but it is too wide for a phone.

So we do not want the container to always be `1100px`.

We want this instead:

```txt
Use 1100px only as the largest allowed size.
```

### Understanding `min()`

This is the important part:

```css
min(90%, 1100px)
```

`min()` means:

```txt
Look at both values.
Choose the smaller one.
```

So this:

```css
width: min(90%, 1100px);
```

means:

```txt
The width should be the smaller value between 90% and 1100px.
```

Example 1: small screen

```txt
Browser width: 400px

90% of 400px = 360px
1100px = 1100px

The smaller value is 360px.
The container becomes 360px wide.
```

Example 2: medium screen

```txt
Browser width: 1000px

90% of 1000px = 900px
1100px = 1100px

The smaller value is 900px.
The container becomes 900px wide.
```

Example 3: large screen

```txt
Browser width: 1600px

90% of 1600px = 1440px
1100px = 1100px

The smaller value is 1100px.
The container becomes 1100px wide.
```

That is why this code is useful:

```css
width: min(90%, 1100px);
```

It behaves like this:

```txt
Small screen: shrink to fit.
Large screen: stop growing at 1100px.
```

### Understanding `margin: 0 auto`

This line:

```css
margin: 0 auto;
```

centers the container horizontally.

Breakdown:

```txt
0    = top and bottom margin
auto = left and right margin
```

When left and right margin are `auto`, the browser splits the leftover space equally on both sides.

So the container appears centered.

### Full Beginner Experiment

Create this HTML:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Container Experiment</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <main class="container">
      <h1>Responsive Container</h1>
      <p>
        Resize the browser window. This container should shrink on small screens
        and stop growing on large screens.
      </p>
    </main>
  </body>
</html>
```

Create this CSS:

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f2f2f2;
}

.container {
  width: min(90%, 1100px);
  margin: 40px auto;
  padding: 24px;
  border: 4px solid #2563eb;
  background: white;
}
```

Now try this:

1. Open the HTML file in your browser.
2. Slowly make the browser window narrower.
3. The blue box should shrink.
4. Slowly make the browser window wider.
5. The blue box should grow, but it should stop getting wider at `1100px`.

Now change this:

```css
width: min(90%, 1100px);
```

to this:

```css
width: 1100px;
```

Make the browser narrow again.

You will probably see horizontal scrolling. That happens because the box is too wide for the screen.

Change it back:

```css
width: min(90%, 1100px);
```

The layout becomes flexible again.

This experiment teaches one of the most important responsive design lessons:

```txt
Avoid forcing large fixed widths on small screens.
Use flexible widths with maximum limits.
```

Equivalent older style:

```css
.container {
  width: 90%;
  max-width: 1100px;
  margin: 0 auto;
}
```

This older style means almost the same thing:

```txt
width: 90%;
```

Use 90% of the available space.

```txt
max-width: 1100px;
```

Do not go wider than 1100px.

Both versions are common.

This version:

```css
width: min(90%, 1100px);
```

is shorter.

This version:

```css
width: 90%;
max-width: 1100px;
```

may be easier for beginners to read at first.

Example:

```html
<main class="container">
  <h1>Dashboard</h1>
  <p>This content stays readable on large screens and fits on small screens.</p>
</main>
```

```css
.container {
  width: min(92%, 1100px);
  margin: 0 auto;
  padding: 32px 0;
}
```

Important:

```css
width: 100%;
```

means:

```txt
Fill the parent.
```

But:

```css
max-width: 1100px;
```

means:

```txt
Do not get wider than this.
```

Responsive layouts often combine both.

---

## Responsive Images

Images are naturally their own size. A large image can overflow a small screen.

Use this global rule:

```css
img {
  max-width: 100%;
  height: auto;
  display: block;
}
```

Meaning:

- `max-width: 100%`: image cannot be wider than its parent.
- `height: auto`: keeps the image ratio correct.
- `display: block`: removes small inline spacing behavior under images.

Example:

```html
<div class="image-card">
  <img src="https://picsum.photos/900/500" alt="Random landscape" />
  <h2>Responsive Image</h2>
  <p>The image scales with the card.</p>
</div>
```

```css
img {
  max-width: 100%;
  height: auto;
  display: block;
}

.image-card {
  max-width: 600px;
  border: 1px solid #ddd;
}

.image-card h2,
.image-card p {
  padding-inline: 16px;
}
```

### `object-fit`

Sometimes you need an image to fill a fixed area without distortion.

```html
<div class="media">
  <img src="https://picsum.photos/900/500" alt="Random landscape" />
</div>
```

```css
.media {
  aspect-ratio: 16 / 9;
  overflow: hidden;
}

.media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

Meaning:

- `aspect-ratio: 16 / 9` keeps the box in a video-like shape.
- `object-fit: cover` fills the box and crops if needed.
- The image does not stretch.

---

## Flexbox Responsiveness

Flexbox is best for one-dimensional layouts:

- A row
- A column
- A navbar
- A toolbar
- A group of cards that can wrap

Basic flex:

```css
.row {
  display: flex;
  gap: 16px;
}
```

HTML:

```html
<section class="row">
  <div class="item">One</div>
  <div class="item">Two</div>
  <div class="item">Three</div>
</section>
```

CSS:

```css
.row {
  display: flex;
  gap: 16px;
}

.item {
  padding: 20px;
  background: #e8f0fe;
  border: 1px solid #b8c7e6;
}
```

Problem:

On small screens, the items may become squeezed.

Add wrapping:

```css
.row {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.item {
  flex: 1 1 220px;
}
```

This line is very important:

```css
flex: 1 1 220px;
```

It means:

```txt
flex-grow: 1;
flex-shrink: 1;
flex-basis: 220px;
```

In plain language:

- The item can grow.
- The item can shrink.
- The item would like to start around `220px`.

### Flex Experiment

```html
<section class="cards">
  <article class="card">
    <h2>Basic</h2>
    <p>Good for learning the fundamentals.</p>
  </article>

  <article class="card">
    <h2>Pro</h2>
    <p>Good for working on real projects.</p>
  </article>

  <article class="card">
    <h2>Team</h2>
    <p>Good for collaboration.</p>
  </article>
</section>
```

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.card {
  flex: 1 1 240px;
  padding: 20px;
  border: 1px solid #d0d7de;
  border-radius: 8px;
}
```

Resize the browser.

Observe:

- On wide screens, cards sit in a row.
- On medium screens, maybe two cards fit.
- On small screens, cards stack.

No media query is required for this pattern.

---

## Grid Responsiveness

CSS Grid is best for two-dimensional layouts:

- Rows and columns
- Card galleries
- Dashboards
- Page sections
- Layouts with sidebars

Basic grid:

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 20px;
}
```

This creates three equal columns.

Problem:

On phones, three columns may be too narrow.

Better responsive grid:

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
}
```

This is one of the most useful responsive CSS patterns.

Breakdown:

```css
repeat(auto-fit, minmax(240px, 1fr))
```

Means:

- Create as many columns as can fit.
- Each column must be at least `240px`.
- If there is extra space, columns can grow equally.

Example:

```html
<section class="product-grid">
  <article class="product">Product 1</article>
  <article class="product">Product 2</article>
  <article class="product">Product 3</article>
  <article class="product">Product 4</article>
</section>
```

```css
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 16px;
}

.product {
  min-height: 120px;
  padding: 20px;
  border: 1px solid #d0d7de;
  border-radius: 8px;
  background: #fff;
}
```

Try changing:

```css
minmax(220px, 1fr)
```

to:

```css
minmax(300px, 1fr)
```

Question:

What happens?

Expected answer:

Fewer columns fit because each column needs more minimum space.

---

## Media Queries

Media queries apply CSS only when a condition is true.

Example:

```css
@media (min-width: 768px) {
  .layout {
    display: grid;
    grid-template-columns: 240px 1fr;
  }
}
```

Meaning:

```txt
When the viewport is at least 768px wide, use this layout.
```

### `min-width`

Used for mobile-first CSS.

```css
.layout {
  display: block;
}

@media (min-width: 768px) {
  .layout {
    display: grid;
    grid-template-columns: 240px 1fr;
  }
}
```

Meaning:

- Default: simple mobile layout.
- At `768px` and above: use desktop-like layout.

### `max-width`

Used when writing desktop-first CSS.

```css
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;
}

@media (max-width: 767px) {
  .layout {
    display: block;
  }
}
```

Meaning:

- Default: desktop layout.
- At `767px` and below: switch to mobile layout.

### Which One Should Beginners Prefer?

Prefer mobile-first with `min-width`.

Why:

- Mobile layouts are usually simpler.
- You start with the smallest constraints.
- Then you enhance the layout when more space is available.

---

## Mobile-First CSS

Mobile-first means:

```txt
Write the small-screen style first.
Then add larger-screen styles using min-width media queries.
```

Example:

```html
<section class="split">
  <div>
    <h1>Learn CSS Responsiveness</h1>
    <p>Start with flexible layouts, then add breakpoints only when needed.</p>
  </div>

  <div class="panel">
    <p>Example panel</p>
  </div>
</section>
```

```css
.split {
  display: grid;
  gap: 24px;
}

.panel {
  padding: 24px;
  background: #f6f8fa;
  border: 1px solid #d0d7de;
  border-radius: 8px;
}

@media (min-width: 768px) {
  .split {
    grid-template-columns: 1fr 1fr;
    align-items: center;
  }
}
```

On mobile:

```txt
[ Text  ]
[ Panel ]
```

On desktop:

```txt
[ Text ] [ Panel ]
```

This pattern is common for:

- Hero sections
- Feature sections
- Forms with previews
- Checkout pages

---

## Fluid Typography

Text should be readable on small screens and not ridiculous on large screens.

Bad:

```css
h1 {
  font-size: 8vw;
}
```

Problem:

- On small screens it may be too small or awkward.
- On huge screens it may become enormous.

Better:

```css
h1 {
  font-size: clamp(2rem, 5vw, 4rem);
}
```

Breakdown:

```txt
clamp(minimum, preferred, maximum)
```

So:

```css
clamp(2rem, 5vw, 4rem)
```

Means:

- Never smaller than `2rem`.
- Prefer `5vw`.
- Never larger than `4rem`.

Example:

```css
h1 {
  font-size: clamp(2rem, 6vw, 4.5rem);
  line-height: 1.1;
}

p {
  font-size: clamp(1rem, 2vw, 1.25rem);
}
```

Use this carefully. Not every text element needs fluid sizing.

Good candidates:

- Hero headings
- Large section headings
- Marketing headlines

Poor candidates:

- Buttons
- Small labels
- Navigation items
- Dense dashboard text

---

## Common Responsive Patterns

### Pattern 1: Centered Page Container

```html
<main class="container">
  <h1>Page Title</h1>
  <p>Page content goes here.</p>
</main>
```

```css
.container {
  width: min(92%, 1100px);
  margin: 0 auto;
}
```

Use for:

- Pages
- Articles
- Dashboards
- Forms

### Pattern 2: Responsive Card Grid

```html
<section class="grid">
  <article class="card">One</article>
  <article class="card">Two</article>
  <article class="card">Three</article>
  <article class="card">Four</article>
</section>
```

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
}

.card {
  padding: 20px;
  border: 1px solid #d0d7de;
  border-radius: 8px;
}
```

Use for:

- Products
- Blog cards
- Pricing cards
- Feature lists

### Pattern 3: Sidebar Layout

```html
<div class="app-layout">
  <aside class="sidebar">Sidebar</aside>
  <main class="content">Main content</main>
</div>
```

```css
.app-layout {
  display: grid;
  gap: 24px;
}

.sidebar,
.content {
  padding: 20px;
  border: 1px solid #d0d7de;
}

@media (min-width: 900px) {
  .app-layout {
    grid-template-columns: 260px 1fr;
  }
}
```

Mobile:

```txt
[ Sidebar ]
[ Content ]
```

Desktop:

```txt
[ Sidebar ] [ Content ]
```

### Pattern 4: Responsive Navbar

Simple beginner version:

```html
<header class="site-header">
  <a class="logo" href="#">Brand</a>
  <nav class="nav">
    <a href="#">Home</a>
    <a href="#">Projects</a>
    <a href="#">Contact</a>
  </nav>
</header>
```

```css
.site-header {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 16px;
  border-bottom: 1px solid #d0d7de;
}

.logo {
  font-weight: 700;
  color: #111;
  text-decoration: none;
}

.nav {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.nav a {
  color: #333;
  text-decoration: none;
}

@media (min-width: 700px) {
  .site-header {
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
  }
}
```

This is not a full mobile hamburger menu. It is a simple responsive navigation pattern.

### Pattern 5: Form Layout

```html
<form class="form">
  <label>
    First name
    <input type="text" />
  </label>

  <label>
    Last name
    <input type="text" />
  </label>

  <label class="full">
    Email
    <input type="email" />
  </label>

  <button class="full">Submit</button>
</form>
```

```css
.form {
  display: grid;
  gap: 16px;
}

.form label {
  display: grid;
  gap: 6px;
}

.form input {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #b8c0cc;
  border-radius: 6px;
}

.form button {
  padding: 12px 16px;
  border: 0;
  border-radius: 6px;
  color: white;
  background: #2563eb;
}

@media (min-width: 700px) {
  .form {
    grid-template-columns: 1fr 1fr;
  }

  .full {
    grid-column: 1 / -1;
  }
}
```

Mobile:

```txt
[ First name ]
[ Last name  ]
[ Email      ]
[ Submit     ]
```

Desktop:

```txt
[ First name ] [ Last name ]
[ Email                  ]
[ Submit                 ]
```

### Pattern 6: Media Object

Good for comments, user rows, posts, and notifications.

```html
<article class="media-object">
  <img src="https://picsum.photos/120" alt="Avatar" />
  <div>
    <h2>Student Question</h2>
    <p>How do I make this layout responsive?</p>
  </div>
</article>
```

```css
.media-object {
  display: flex;
  gap: 16px;
  align-items: flex-start;
}

.media-object img {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  object-fit: cover;
  flex: 0 0 auto;
}

@media (max-width: 420px) {
  .media-object {
    flex-direction: column;
  }
}
```

This example uses `max-width` because it is a small exception for a very narrow screen fix.

---

## Debugging Responsive Layouts

When a layout breaks, do not randomly add media queries.

Use this checklist.

### 1. Is Something Too Wide?

Look for:

```css
width: 600px;
min-width: 600px;
grid-template-columns: 300px 300px 300px;
```

Ask:

```txt
Can this fit on a 360px phone?
```

If no, use:

```css
width: 100%;
max-width: 600px;
```

or:

```css
grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
```

### 2. Is An Image Overflowing?

Add:

```css
img {
  max-width: 100%;
  height: auto;
}
```

### 3. Is Flexbox Refusing To Wrap?

If you have:

```css
.row {
  display: flex;
}
```

Try:

```css
.row {
  display: flex;
  flex-wrap: wrap;
}
```

### 4. Is Text Causing Overflow?

Long words or URLs can overflow.

Try:

```css
.text {
  overflow-wrap: break-word;
}
```

### 5. Are You Using Too Many Breakpoints?

If your CSS has many media queries, the base layout may be too rigid.

First try:

- `%`
- `max-width`
- `flex-wrap`
- `auto-fit`
- `minmax()`
- `clamp()`

Then add media queries when layout structure truly needs to change.

---

## Practice Challenges

Each challenge should be tested at these viewport widths:

- `360px`
- `480px`
- `768px`
- `1024px`
- `1280px`

Use browser DevTools responsive mode.

### Challenge 1: Fix The Broken Card

Broken CSS:

```css
.card {
  width: 700px;
  padding: 40px;
  border: 1px solid #ccc;
}
```

Requirement:

- The card must fit on a `360px` screen.
- The card must not become wider than `700px`.
- The card should be centered on large screens.

Suggested solution:

```css
.card {
  width: 100%;
  max-width: 700px;
  margin: 0 auto;
  padding: 24px;
  border: 1px solid #ccc;
}
```

### Challenge 2: Responsive Pricing Cards

Build this:

Desktop:

```txt
[ Basic ] [ Pro ] [ Team ]
```

Mobile:

```txt
[ Basic ]
[ Pro   ]
[ Team  ]
```

Requirement:

- Use CSS Grid.
- Use no media query if possible.

Suggested CSS:

```css
.pricing {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
}
```

### Challenge 3: Sidebar Layout

Build:

Desktop:

```txt
[ Sidebar ] [ Main Content ]
```

Mobile:

```txt
[ Sidebar      ]
[ Main Content ]
```

Requirement:

- Mobile layout first.
- Add desktop layout at `900px`.

Suggested CSS:

```css
.layout {
  display: grid;
  gap: 24px;
}

@media (min-width: 900px) {
  .layout {
    grid-template-columns: 260px 1fr;
  }
}
```

### Challenge 4: Responsive Article Page

Build an article page with:

- A readable text column
- A title
- An image
- Paragraphs

Requirements:

- Text should not be too wide on desktop.
- Image should never overflow.
- Use `ch` for text width.

Suggested CSS:

```css
.article {
  width: min(92%, 70ch);
  margin: 0 auto;
}

.article img {
  max-width: 100%;
  height: auto;
}
```

### Challenge 5: Dashboard Cards

Build:

- Header
- Four statistic cards
- Main content section
- Side panel

Requirements:

- Cards should auto-wrap.
- Main content and side panel should stack on mobile.
- Main content and side panel should sit side by side on desktop.

Suggested CSS:

```css
.stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 16px;
}

.dashboard-body {
  display: grid;
  gap: 24px;
}

@media (min-width: 1000px) {
  .dashboard-body {
    grid-template-columns: 1fr 320px;
  }
}
```

---

## Final Project

Build a responsive course landing page.

### Requirements

The page should include:

- Header with logo and navigation
- Hero section
- Feature card grid
- Instructor/profile section
- Signup form
- Footer

### Responsiveness Rules

At mobile widths:

- Content should be stacked.
- Navigation should wrap or stack cleanly.
- Cards should be one column.
- Forms should be one column.
- No horizontal scrolling.

At tablet and desktop widths:

- Hero can become two columns.
- Cards can become multiple columns.
- Form fields can become two columns.
- Content should have a max width.

### Suggested Structure

```html
<header class="site-header">...</header>

<main>
  <section class="hero">...</section>
  <section class="features">...</section>
  <section class="instructor">...</section>
  <section class="signup">...</section>
</main>

<footer class="site-footer">...</footer>
```

### Suggested CSS Foundation

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  line-height: 1.5;
  color: #172033;
}

img {
  max-width: 100%;
  height: auto;
  display: block;
}

.container {
  width: min(92%, 1120px);
  margin: 0 auto;
}

.hero {
  display: grid;
  gap: 32px;
  padding: 48px 0;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
}

@media (min-width: 850px) {
  .hero {
    grid-template-columns: 1fr 1fr;
    align-items: center;
  }
}
```

### Acceptance Criteria

Your final project is successful when:

- There is no horizontal scroll at `360px`.
- Text is readable without zooming.
- Images scale correctly.
- Layout changes are intentional, not accidental.
- CSS is understandable and not overloaded with unnecessary breakpoints.

---

## Cheat Sheet

### Must-Have Base CSS

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
}

img {
  max-width: 100%;
  height: auto;
  display: block;
}
```

### Responsive Container

```css
.container {
  width: min(92%, 1100px);
  margin: 0 auto;
}
```

### Responsive Grid

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
}
```

### Responsive Flex Cards

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.card {
  flex: 1 1 240px;
}
```

### Mobile-First Media Query

```css
@media (min-width: 768px) {
  .layout {
    grid-template-columns: 1fr 1fr;
  }
}
```

### Fluid Heading

```css
h1 {
  font-size: clamp(2rem, 6vw, 4rem);
}
```

### Debug Rule

If the page scrolls sideways, search for:

```css
width: 600px;
min-width: 600px;
grid-template-columns: 300px 300px 300px;
```

Then replace rigid sizing with flexible sizing:

```css
width: 100%;
max-width: 600px;
```

or:

```css
grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
```

---

## Teaching Notes

When teaching this topic, do not start with many breakpoints.

A better order is:

1. Show a broken fixed-width layout.
2. Fix it with `width: 100%` and `max-width`.
3. Show images overflowing.
4. Fix images with `max-width: 100%`.
5. Show a row that becomes cramped.
6. Fix it with `flex-wrap`.
7. Show a card grid.
8. Fix it with `auto-fit` and `minmax()`.
9. Only then introduce media queries.

This order helps students understand that responsiveness is mostly about flexible layout systems, not just screen-size conditions.
