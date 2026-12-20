# CST Learning Hub – Lab 1

A small three-page static website built with **basic HTML and CSS**, created as the Day 1 lab task for the **Client-Side Technologies (CST)** course at the **Information Technology Institute (ITI)**.

## 📄 Pages

| Page | Description |
|------|-------------|
| [`Home.html`](Home.html) | Landing page with a banner and an "enter" image button that leads to the main page. |
| [`Main.html`](Main.html) | Main content page: table of contents with in-page anchor links, course info, ordered/unordered and nested lists, a definition list (glossary), and heading levels `h1`–`h6`. |
| [`Contact.html`](Contact.html) | Contact page with an **image map** (`rect`, `circle`, `poly` areas) linking to MDN, W3C, Can I Use, and the W3C Validator in new tabs, plus a `mailto:` link. |

All pages share a single stylesheet: [`style.css`](style.css).

## 🧠 Concepts Practiced

- Semantic HTML page structure (`header`, `nav`, `section`, `footer`)
- Hyperlinks: between pages, in-page anchors, external (`target="_blank"`), and `mailto:`
- Images and image maps (`<map>` / `<area>`)
- Lists: ordered, unordered, nested, and definition lists
- Headings and HTML entities (`&copy;`, `&lt;`, `&gt;`)
- Styling with an external CSS file (selectors, colors, fonts)

## 📁 Project Structure

```
.
├── Home.html
├── Main.html
├── Contact.html
├── style.css
├── CST-Lab1.pdf      # Lab requirements
└── images/
    ├── banner.png
    ├── enter.png
    ├── mail.png
    └── pillows.png
```

## 🚀 How to Run

No build tools needed — just clone the repo and open `Home.html` in any browser:

```bash
git clone https://github.com/alhassan04/CST-Learning-Hub
cd CST-Learning-Hub
xdg-open Home.html   # or double-click the file
```

## 🏫 About

This project is part of the **ITI Client-Side Technologies course**. The full lab requirements are in [`CST-Lab1.pdf`](CST-Lab1.pdf).
