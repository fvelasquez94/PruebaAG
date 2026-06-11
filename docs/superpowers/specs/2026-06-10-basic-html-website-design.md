# Basic Two-Page HTML Website Design

**Date:** 2026-06-10

## Overview

A minimal two-page static website with an About Us page and a Contact Us page, sharing a single external stylesheet.

## Files

| File | Purpose |
|------|---------|
| `index.html` | About Us page |
| `contact.html` | Contact Us page |
| `styles.css` | Shared external stylesheet |

## Page Structure

Each page shares the same layout skeleton:

- `<nav>` — navigation bar with links to both pages (About Us, Contact Us)
- `<main>` — primary content area with a heading and body content
- `<footer>` — copyright line

### index.html (About Us)

- Heading: "About Us"
- Paragraph placeholder describing the organization/person

### contact.html (Contact Us)

- Heading: "Contact Us"
- HTML form with:
  - Name field (`<input type="text">`)
  - Email field (`<input type="email">`)
  - Message field (`<textarea>`)
  - Submit button (`<button type="submit">`)
- No backend — form structure only

## Stylesheet (styles.css)

- Centered layout with a max-width container (~800px)
- Clean typography (system font stack)
- Nav styled as a horizontal link bar
- Form fields with full width, padding, and spacing
- No external frameworks or dependencies

## Constraints

- Pure HTML and CSS — no JavaScript, no build tools
- Self-contained — no CDN or external resources
- Placeholder content — user fills in real copy after scaffolding
