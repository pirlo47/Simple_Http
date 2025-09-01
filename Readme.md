# Simple_Http — Basics of Web Development

This mini‑project demonstrates how HTML, CSS, and JavaScript work together to create a simple interactive web page. It’s organized to teach best practices like separation of concerns and incremental enhancement.

## Folder Structure

- `index.html` — The main web page that loads styles and scripts.
- `css/`
  - `styles-1.css` — Basic styling (typography, spacing, borders).
  - `styles-2.css` — A “dark theme” with hover effects and a horizontal nav-style list.
- `js/`
  - `simple.js` — Shows an alert when you click a list item (intro to events).
  - `update.js` — Updates text on the page when you click a list item (intro to DOM updates).
- `Readme.md` — This file.

## How the pieces fit together

### HTML (`index.html`) provides the content and structure

- A heading and a short paragraph with some emphasized text.
- An unordered list of programming languages (Java, Ruby, Python).
- An empty paragraph with the id `selection` that JavaScript will update when you click a language.

### CSS (in `css/`)

#### `styles-1.css` teaches fundamentals

- Setting fonts and colors for headings and paragraphs.
- Using margins, padding, borders, and widths (the CSS box model).
- Styling lists and emphasized text.

#### `styles-2.css` goes further

- Dark theme (dark background, high‑contrast green text).
- Monospace font for a “code” look.
- Turns the list into a horizontal nav-like bar using `list-style: none`, `float`, and spacing.
- Adds hover effects that change colors to show interactivity.
- `index.html` currently links to `css/styles-2.css`. You can switch to `styles-1.css` to compare.

### JavaScript (in `js/`)

#### `simple.js`

- Listens for clicks on the language list and shows a popup alert with the clicked item’s text. This demonstrates basic event handling and reading from the DOM.

#### `update.js`

- Listens for clicks and updates the paragraph with id `selection` to say “You chose <language>”. This demonstrates selecting elements and modifying their content (DOM manipulation).
- `index.html` includes `js/update.js` with the `defer` attribute so the script runs after the HTML is parsed.

## Try it out

1. Open `index.html` in your browser.
2. Click any language in the list:
   - With `update.js` included, the message under the list updates to reflect your choice.

To experiment:

- Swap the stylesheet in `<link rel="stylesheet" href="css/styles-2.css">` to `styles-1.css` to see the visual differences.
- Swap the script in `<script defer src="js/update.js"></script>` to `js/simple.js` to see the alert‑based behavior.

## What you’ll learn

- HTML: Page structure, semantic tags, and how to link CSS and JS.
- CSS: Fonts, colors, spacing, box model, hover states, and simple layout with floats.
- JavaScript: Event listeners, reading clicked content, and updating the DOM.
- Organization: Keeping HTML, CSS, and JS in separate folders for clarity and maintainability.

## Next steps

- Add more list items and ensure both scripts still work.
- Replace floats with modern layout (Flexbox or Grid).
- Add keyboard accessibility (e.g., make list items focusable and respond to Enter/Space).
- Use classes to toggle styles instead of inline updates for more scalable JS/CSS.