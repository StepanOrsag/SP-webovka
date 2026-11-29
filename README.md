# SP-webovka – Architectural Office Website

## Overview

**SP-webovka** is a modern, responsive website for the architectural office **Stavební projekce s.r.o.**. The site showcases the company's services, portfolio of projects, and contact information. It has been redesigned with a clean, professional look using a **Slate & Terracotta** color palette, smooth micro‑interactions, and the **Plus Jakarta Sans** font.

## Features

- **Responsive design** – works on desktop, tablet and mobile devices.
- **Project portfolio** with filterable categories (citizen buildings, industrial buildings, houses).
- **Dynamic project detail pages** powered by a lightweight JavaScript data file (`js/projects.js`).
- **Lightbox gallery** for high‑resolution project images.
- **Contact form** integrated with Formspree.
- **Accessible color contrast** and readable typography.
- **SCSS architecture** split into modular partials (`_variables.scss`, `_header.scss`, `_home.scss`, `_references.scss`, `_detail.scss`).

## Tech Stack

- **HTML5**
- **SCSS**
- **JavaScript (ES6)**
- **Node.js**
- **Live Server**

## Getting Started

### Prerequisites

- **Node.js** (v14+ recommended). Make sure `node` and `npm` are available in your terminal.
- **Git** – to clone the repository (optional).

### Installation

```bash
# Clone the repository (if you haven't already)
git clone <repository-url>
cd SP-webovka

# Install dependencies (only Sass is required)
npm install -g sass   # or use npx without installing globally
```

### Build CSS

The SCSS files are located in the `css/` folder. To compile them to `css/style.css` run:

```bash
# One‑time compile
npx sass css/style.scss css/style.css

# Or watch for changes during development
npx sass --watch css/style.scss:css/style.css
```

### Run a local development server

```bash
# Using Live Server (install globally if needed)
npm install -g live-server
live-server --port=5501
```

Open your browser at `http://127.0.0.1:5501` – the site will automatically reload on file changes.

## Project Structure

```
SP-webovka/
├─ assets/            # images, icons, logo
├─ css/               # SCSS source files + compiled style.css
│   ├─ _variables.scss
│   ├─ _header.scss
│   ├─ _home.scss
│   ├─ _references.scss
│   ├─ _detail.scss
│   ├─ style.scss      # entry point for Sass
│   └─ style.css       # compiled output (committed for simplicity)
├─ js/                # JavaScript modules (projects data & UI logic)
│   └─ projects.js
├─ index.html         # Home page
├─ reference.html     # Portfolio overview page
├─ detail.html        # Dynamic project detail page
├─ .vscode/          # VS Code configuration (liveServer settings)
└─ README.md          # ← this file
```

## Design Decisions

- **Color palette**: Slate (`#1e293b`, `#0f172a`) for backgrounds and text, Terracotta (`#c2410c`) for accent and interactive elements. Provides high contrast and a professional, architectural feel.
- **Typography**: `Plus Jakarta Sans` (Google Fonts) for a clean, geometric look. Fallbacks include system fonts.
- **Accessibility**: All interactive elements meet WCAG AA contrast ratios. Hover/focus states are clearly indicated.
- **Modular SCSS**: Variables, layout, and component styles are split for easier maintenance.
- **No heavy dependencies**: The site uses vanilla JavaScript and plain SCSS – easy to host on any static‑site service.