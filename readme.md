# Cursor Landing Page Clone

A pixel-faithful recreation of the [Cursor](https://cursor.com) landing page built with plain HTML and CSS as part of the **ChaiCode Web Dev Cohort 2.0** assignment.

---

## Sections Recreated

| Section                             | Description                                                             |
| ----------------------------------- | ----------------------------------------------------------------------- |
| **Navigation / Header**             | Logo, nav links, Sign In & Download buttons                             |
| **Hero**                            | Headline, CTA download button, hero screenshot                          |
| **Trusted Companies**               | Logo strip — OpenAI, Shopify, Midjourney, Perplexity, Nvidia, etc.      |
| **Agents turn ideas into code**     | Left-image feature section                                              |
| **Magically accurate autocomplete** | Right-image feature section                                             |
| **In every tool, at every step**    | Left-image feature section                                              |
| **Testimonials**                    | Grid of user quote cards with avatars                                   |
| **More Features**                   | "Use any model", "Complete codebase context", "Enduring software" cards |
| **Changelog**                       | Recent release highlights                                               |
| **Join Us**                         | Team photo + careers CTA                                                |
| **Recent Highlights**               | Press / blog highlight cards                                            |
| **Try Cursor Now (CTA)**            | Final call-to-action banner                                             |
| **Footer**                          | Multi-column links — Product, Resources, Company, Legal, Connect        |

---

## Fonts Used

| Font                      | Weights / Variants                            | Usage                                    |
| ------------------------- | --------------------------------------------- | ---------------------------------------- |
| **CursorGothic** (custom) | Regular, Bold, Italic, Bold Italic (`.woff2`) | All body text, headings, and UI elements |

The font files are self-hosted under `assets/fonts/`.

---

## Colors Used

| Role                      | Hex / Value                 |
| ------------------------- | --------------------------- |
| Page background           | `#13120a`                   |
| Card / section background | `#1b1913`                   |
| Subtle card background    | `#201e18`                   |
| Primary text              | `#ffffff`                   |
| Muted text                | `rgba(255, 255, 255, 0.6)`  |
| Secondary text            | `#a3a3a3` / `#d4d4d4`       |
| Accent / highlight        | `#f54e00` (orange)          |
| Download button           | White background, dark text |

---

## Screenshots

![Screenshot 1](assets/images/screenshots/1.png)

![Screenshot 2](assets/images/screenshots/2.png)

![Screenshot 3](assets/images/screenshots/3.png)

---

## Project Structure

```text
Cursor/
├── index.html
├── style.css
├── readme.md
└── assets/
    ├── fonts/
    │   ├── CursorGothic-Regular.woff2
    │   ├── CursorGothic-Bold.woff2
    │   ├── CursorGothic-Italic.woff2
    │   └── CursorGothic-BoldItalic.woff2
    └── images/
        ├── header-logo.svg
        ├── logos/
        └── sections/
```

---

## How to Run Locally

```bash
git clone https://github.com/thatsmanmeet/Cursor-landing-page-clone.git
cd Cursor-landing-page-clone
open index.html   # macOS
# or just double-click index.html in your file explorer
```

No build tools or dependencies required — pure HTML & CSS.

---

## About

Assignment submission for ChaiCode Web Dev Cohort 2.0
