# Instant Logo Designer

A fast browser-based logo shape designer for creating custom SVG and PNG logo marks with editable colors, gradients, curves, and export options.

## Overview

Instant Logo Designer is a lightweight static web app built for designing organic logo marks quickly. It lets you generate unique SVG shapes, tune their geometry, customize brand colors, switch between fill and outline styles, and export the final result without any build step.

The current page is branded for **European Asindex** and focuses on creating logo-ready SVG assets for web, social media, product screens, presentations, and design systems.

## Features

- Generate random logo-ready SVG shapes
- Adjust angle count and curve complexity
- Customize primary and gradient colors
- Toggle filled or outlined logo styles
- Download the mark as SVG
- Download the mark as PNG
- Copy the SVG markup directly to the clipboard
- Runs as a simple static site

## Tech Stack

- HTML
- CSS
- JavaScript
- jQuery
- D3.js
- Pickr color picker

## Project Structure

```text
.
├── index.html
├── css/
│   ├── monolith.min.css
│   └── style.css
├── js/
│   ├── d3.v4.min.js
│   ├── jquery.min.js
│   ├── pickr.min.js
│   └── script.js
└── images/
    └── UI icons used by the designer
```

## Run Locally

Open `index.html` directly in your browser, or serve the folder with a local static server:

```bash
python -m http.server 4173
```

Then visit:

```text
http://127.0.0.1:4173/
```

## Deployment

Because this is a static site, it can be deployed to GitHub Pages, Netlify, Vercel, Cloudflare Pages, or any static hosting provider.

## Credits

Created for **European Asindex**.
