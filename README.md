# Practicum Week 1 — Broc 'N Roll Website

A front-end training exercise: the same website is built twice — once by hand, once with AI assistance — in order to compare the two approaches and learn from the differences.

**Broc 'N Roll** is a pop culture and vintage shop in Olliergues, mixing brand-new collectibles with second-hand treasures. The site is a simple three-page static website (Home, About, Contact) built with plain, semantic HTML only — no CSS, JavaScript, frameworks, or libraries.

## Structure

```
practicum-week1/
├── manual_dev/          # Website coded by hand
│   ├── index.html
│   ├── about.html
│   ├── contact.html
│   ├── work_log.md      # Problems encountered and how they were solved
│   └── assets/images/
└── ai_assisted_dev/      # Same website, built with AI assistance
    ├── index.html
    ├── about.html
    ├── contact.html
    ├── work_log_ai.md    # Prompt used, differences vs. the manual version, Q&A
    └── assets/images/
```

## Goal

Compare a manually written implementation with an AI-assisted one on the exact same content (text, images, links, opening hours), and analyze the structural and semantic choices made in each — for example, list vs. description list for opening hours, `<b>`/`<i>` vs. `<strong>`/`<em>`, form markup, and security attributes like `rel="noopener"`.

See [`manual_dev/work_log.md`](manual_dev/work_log.md) and [`ai_assisted_dev/work_log_ai.md`](ai_assisted_dev/work_log_ai.md) for the detailed reasoning behind each version.

## Live demo

- Manual version: https://kenza12.github.io/practicum-week1/manual_dev/
- AI-assisted version: https://kenza12.github.io/practicum-week1/ai_assisted_dev/
