# Basic Two-Page HTML Website Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a two-page static website with an About Us page (`index.html`) and a Contact Us page (`contact.html`), sharing a single external stylesheet (`styles.css`).

**Architecture:** Three files — two HTML pages and one shared CSS file. Each page links to `styles.css` and contains a `<nav>`, `<main>`, and `<footer>`. No JavaScript, no build tools, no backend.

**Tech Stack:** HTML5, CSS3 (plain, no frameworks)

---

## File Map

| Action | File | Responsibility |
|--------|------|----------------|
| Create | `styles.css` | Shared layout, typography, nav, form, footer styles |
| Modify | `index.html` | About Us page — nav, heading, placeholder text, footer |
| Create | `contact.html` | Contact Us page — nav, heading, contact form, footer |

---

### Task 1: Create the shared stylesheet

**Files:**
- Create: `styles.css`

- [ ] **Step 1: Create `styles.css` with the following content**

```css
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  color: #333;
  background-color: #fff;
  line-height: 1.6;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

/* Nav */
nav {
  background-color: #1a1a2e;
  padding: 1rem 0;
}

nav .container {
  display: flex;
  gap: 1.5rem;
}

nav a {
  color: #e0e0e0;
  text-decoration: none;
  font-weight: 500;
}

nav a:hover,
nav a.active {
  color: #fff;
  text-decoration: underline;
}

/* Main content */
main {
  padding: 3rem 0;
}

main h1 {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: #1a1a2e;
}

main p {
  margin-bottom: 1rem;
}

/* Contact form */
form {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  margin-top: 1.5rem;
}

form label {
  font-weight: 600;
  display: block;
  margin-bottom: 0.25rem;
}

form input,
form textarea {
  width: 100%;
  padding: 0.6rem 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  font-family: inherit;
}

form textarea {
  min-height: 130px;
  resize: vertical;
}

form button {
  align-self: flex-start;
  padding: 0.65rem 1.5rem;
  background-color: #1a1a2e;
  color: #fff;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  cursor: pointer;
}

form button:hover {
  background-color: #2e2e5e;
}

/* Footer */
footer {
  background-color: #f5f5f5;
  border-top: 1px solid #ddd;
  padding: 1rem 0;
  text-align: center;
  font-size: 0.875rem;
  color: #666;
}
```

- [ ] **Step 2: Verify the file was saved**

Open `styles.css` in your editor and confirm the content is present. No browser check needed yet — the HTML files don't exist yet.

---

### Task 2: Build the About Us page

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Replace the contents of `index.html` with the following**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>About Us</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>

  <nav>
    <div class="container">
      <a href="index.html" class="active">About Us</a>
      <a href="contact.html">Contact Us</a>
    </div>
  </nav>

  <main>
    <div class="container">
      <h1>About Us</h1>
      <p>
        Welcome to our website. We are a passionate team dedicated to delivering
        high-quality products and services to our customers.
      </p>
      <p>
        Our mission is to make a positive impact in everything we do. We value
        transparency, collaboration, and continuous improvement.
      </p>
    </div>
  </main>

  <footer>
    <div class="container">
      <p>&copy; 2026 My Company. All rights reserved.</p>
    </div>
  </footer>

</body>
</html>
```

- [ ] **Step 2: Open `index.html` in a browser and verify**

- Nav bar appears at the top with "About Us" and "Contact Us" links
- "About Us" link looks visually active (underlined or highlighted)
- Heading "About Us" is visible in the main area
- Two paragraphs of placeholder text appear
- Footer shows copyright line at the bottom
- Clicking "Contact Us" shows a broken page (expected — `contact.html` doesn't exist yet)

---

### Task 3: Build the Contact Us page

**Files:**
- Create: `contact.html`

- [ ] **Step 1: Create `contact.html` with the following content**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Contact Us</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>

  <nav>
    <div class="container">
      <a href="index.html">About Us</a>
      <a href="contact.html" class="active">Contact Us</a>
    </div>
  </nav>

  <main>
    <div class="container">
      <h1>Contact Us</h1>
      <p>Have a question or want to get in touch? Fill out the form below and we'll get back to you.</p>

      <form action="#" method="post">
        <div>
          <label for="name">Name</label>
          <input type="text" id="name" name="name" placeholder="Your full name" required />
        </div>
        <div>
          <label for="email">Email</label>
          <input type="email" id="email" name="email" placeholder="your@email.com" required />
        </div>
        <div>
          <label for="message">Message</label>
          <textarea id="message" name="message" placeholder="Write your message here..." required></textarea>
        </div>
        <button type="submit">Send Message</button>
      </form>
    </div>
  </main>

  <footer>
    <div class="container">
      <p>&copy; 2026 My Company. All rights reserved.</p>
    </div>
  </footer>

</body>
</html>
```

- [ ] **Step 2: Open `contact.html` in a browser and verify**

- Nav bar appears with both links; "Contact Us" looks active
- Heading "Contact Us" is visible
- Intro paragraph appears above the form
- Form shows three fields: Name, Email, Message
- Message field is taller (textarea)
- "Send Message" button is present and styled
- Footer shows copyright line

- [ ] **Step 3: Verify navigation between both pages**

- From `contact.html`, click "About Us" → lands on `index.html` correctly
- From `index.html`, click "Contact Us" → lands on `contact.html` correctly
- Both pages share the same nav and footer styling

---

### Task 4: Final check and cleanup

- [ ] **Step 1: Review all three files are present**

Confirm the following files exist in the project root:
```
index.html
contact.html
styles.css
```

- [ ] **Step 2: Do a final visual pass on both pages**

Check at a normal desktop window width (~1200px):
- Layout is centered and readable
- No elements are overflowing or misaligned
- Nav, main content, and footer are all visually distinct

- [ ] **Step 3: Validate HTML structure (optional but recommended)**

Paste each file's contents into [validator.w3.org](https://validator.w3.org/#validate_by_input) and confirm no errors.
