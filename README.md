# Cupertino.css

**Apple-inspired Classless CSS Framework**

Cupertino.css is a lightweight, classless CSS framework inspired by Apple’s design language. It provides beautiful, modern, and responsive default styles for HTML elements, allowing you to create elegant web pages with minimal effort and no custom classes.

## Features

- 🍏 **Apple-inspired Design:** Clean, modern aesthetic with SF Pro-like typography.
- 🎨 **Classless:** Styles default HTML tags directly.
- 🌫️ **Glassmorphism:** Native support for frosted glass effects (backdrop blur + saturation) in navigation and modals.
- 🌙 **Dark Mode:** Automatic support based on system preferences (`color-scheme` aware native controls).
- 🎚️ **iOS Controls:** Custom styles for Switches, Sliders, Selects, Checkboxes, and Radios.
- 🧩 **Rich Defaults:** Styled tables, messages/alerts, accordions, cards, badges, blockquotes, code blocks, and pagination.
- ♿ **Accessible:** Visible `:focus-visible` rings on all interactive elements; respects `prefers-reduced-motion`.
- 📱 **Responsive:** Mobile-first approach with balanced typography.

## Installation

### 1. Using CDN (Recommended)
The easiest way to use Cupertino.css is to include it via jsDelivr CDN. Just add this line to your `<head>`:

```html
<!-- Always get the latest version (not recommended for production) -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/darangonaut/Cupertino.css/cupertino.css">

<!-- Or use a specific version (recommended) -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/darangonaut/Cupertino.css@v1.0.3/cupertino.css">
```

### 2. Manual Installation
Download the `cupertino.css` file and include it in your project:

```html
<link rel="stylesheet" href="cupertino.css" />
```

## Usage & Components

Just add the stylesheet to your HTML file. Most elements work automatically, but here are some specific iOS-style components:

### 1. Toggle Switch
To create an iOS-style toggle switch, simply add `role="switch"` to a checkbox:

```html
<label>
  <input type="checkbox" role="switch" checked>
  Wi-Fi
</label>
```

### 2. Glassmorphism Dialog
Use the native `<dialog>` element. It automatically gets the frosted glass backdrop and rounded corners.

```html
<dialog id="my-dialog">
  <h3>System Alert</h3>
  <p>This dialog features a glassmorphism backdrop.</p>
  <form method="dialog">
    <button>Close</button>
  </form>
</dialog>

<button onclick="document.getElementById('my-dialog').showModal()">Open Dialog</button>
```

### 3. Navigation Bar
 The `<nav>` element automatically applies a sticky, semi-transparent frosted glass effect to the top of the page.

```html
<nav>
  <ul>
    <li><a href="#home">Home</a></li>
    <li><a href="#about">About</a></li>
  </ul>
</nav>
```

### 4. Messages & Alerts
Use the `<aside>` element. The `role` attribute switches the accent color (default → blue/gray, `status` → green, `alert` → red).

```html
<aside><strong>Info:</strong> A general message.</aside>
<aside role="status"><strong>Success:</strong> Saved!</aside>
<aside role="alert"><strong>Error:</strong> Something went wrong.</aside>
```

### 5. Range Slider
A plain range input gets an iOS-style track and thumb automatically.

```html
<input type="range" min="0" max="100" value="50">
```

### 6. Loading Button
Add the `loading` class to a button to show a spinner.

> **Required:** always use `.loading` together with `disabled` and `aria-busy="true"`. The class alone only blocks mouse/touch input (`pointer-events: none`) — CSS cannot stop keyboard focus or <kbd>Enter</kbd>/<kbd>Space</kbd>, so a button with just `.loading` can still be activated (and a form submitted again) from the keyboard. `disabled` blocks clicks, keyboard and form submission; `aria-busy="true"` tells assistive tech the action is in progress.

The button keeps its normal color while loading, even when disabled.

```html
<button class="loading" disabled aria-busy="true">Saving…</button>
```

Set and remove all three together:

```js
// start
btn.classList.add('loading');
btn.disabled = true;
btn.setAttribute('aria-busy', 'true');

// finished
btn.classList.remove('loading');
btn.disabled = false;
btn.removeAttribute('aria-busy');
```

Other styled elements work out of the box with semantic markup: `<table>`, `<blockquote>`, `<details>`/`<summary>` (accordion), `<mark>` (badge), `<kbd>`, `<progress>`, and a `.pagination` container.

**Form fields:** text-like inputs (`text`, `email`, `password`, `search`, `tel`, `url`, `number`…), `<textarea>` and `<select>` get the rounded field style at full width. Date and time inputs (`date`, `time`, `datetime-local`, `month`, `week`) get the same field style at their natural width. `type="image"`, `color` and `file` inputs intentionally keep the browser's default look — an image submit button is an image, not a text field, so style it yourself if needed.

### 7. Pagination
Wrap links in a `.pagination` container. Mark the current page with `.current`, an unavailable link with `.disabled` (use a `<span>` so it can't be focused) and an ellipsis with `.dots`.

```html
<div class="pagination" role="navigation" aria-label="Pagination">
  <span class="disabled">‹</span>
  <a href="?page=1" class="current" aria-current="page">1</a>
  <a href="?page=2">2</a>
  <span class="dots">…</span>
  <a href="?page=9">9</a>
  <a href="?page=2" aria-label="Next page">›</a>
</div>
```

### 8. Utility Classes
A handful of optional helpers: `.text-center`, `.text-right`, `.text-muted`, `.text-success`, `.text-danger`.

## Standard HTML Example

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Cupertino.css Page</title>
    <link rel="stylesheet" href="cupertino.css" />
  </head>
  <body>
    <nav>...</nav>
    <main>
      <h1>Hello, Cupertino.css!</h1>
      <p>This page uses Apple-inspired classless styles.</p>
      <button>Button</button>
      <button class="secondary">Secondary</button>
    </main>
  </body>
</html>
```

## Browser Support

Cupertino.css ships as a single file with no build step and uses modern CSS — native nesting (`&`), `:has()`, `color-mix()`, and `@supports`. It targets evergreen browsers (Chrome/Edge 120+, Safari 17.2+, Firefox 121+). On older engines styling degrades gracefully to readable defaults.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request on GitHub.

## License

This project is licensed under the MIT License.