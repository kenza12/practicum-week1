# Broc 'N Roll Website — Manual Version

## Work Log

### Entry 1

**Problem:** I forgot to put the header image and the navigation inside a `<header>` element. They were placed directly in the body.

**Solution:** I wrapped the shop image and the `<nav>` element together in a `<header>` element, so the page structure is more semantic.

### Entry 2

**Problem:** My images were very large and looked pixelated. A big size was not needed for the website.

**Solution:** I resized the images before using them. I chose JPG for the header photo and PNG for the logo, because I did not have an SVG version available.

### Entry 3

**Problem:** I had an error on the `meta charset` line because of wrong quotation marks.

**Solution:** An HTML validator (VS Code extension) detected the error and helped me correct it.

### Entry 4

**Problem:** The navigation links between pages were broken when I opened the files directly on my computer, because the browser did not recognize root paths like `/about.html`.

**Solution:** I started a local development server with Python inside the project folder, and the links worked correctly:

```
python3 -m http.server 8000
```

### Entry 5

**Task:** Check that my HTML is valid.

**Decision:** I used the W3C validator. It helped me validate my HTML and reminded me to add a heading to one of my sections.

### Entry 6

**Task:** Improve how the website appears in search results.

**Decision:** Thanks to the documentation, I added a `<meta name="description">` tag, so a description of the site can be shown in Google search results, for example.

### Entry 7

**Task:** Structure the content better.

**Decision:** I added subsections with `<h3>` headings to organize the code and the content more clearly.

### Entry 8

**Task:** Open external links (Facebook, Google Maps) without leaving the website.

**Decision:** I added `target="_blank"` to the external links on the Contact page, so they open in a new tab.

### Entry 9# Broc 'N Roll Website — Manual Version

## Work Log

### Entry 1

**Problem:** I forgot to put the header image and the navigation inside a `<header>` element. They were placed directly in the body.

**Solution:** I wrapped the shop image and the `<nav>` element together in a `<header>` element, so the page structure is more semantic.

### Entry 2

**Problem:** My images were very large and looked pixelated. A big size was not needed for the website.

**Solution:** I resized the images before using them. I chose JPG for the header photo and PNG for the logo, because I did not have an SVG version available.

### Entry 3

**Problem:** I had an error on the `meta charset` line because of wrong quotation marks.

**Solution:** An HTML validator (VS Code extension) detected the error and helped me correct it.

### Entry 4

**Problem:** The navigation links between pages were broken when I opened the files directly on my computer, because the browser did not recognize root paths like `/about.html`.

**Solution:** I started a local development server with Python inside the project folder, and the links worked correctly:

```
python3 -m http.server 8000
```

### Entry 5

**Task:** Make the pages accessible and understandable for tools, not only for humans.

**Decision:** I added `lang="en"` to the `<html>` element. It helps screen readers, search engines, and spell checkers know the language of the page.

### Entry 6

**Task:** Check that my HTML is valid.

**Decision:** I used the W3C validator. It helped me validate my HTML and reminded me to add a heading to one of my sections.

### Entry 7

**Task:** Improve how the website appears in search results.

**Decision:** Thanks to the documentation, I added a `<meta name="description">` tag, so a description of the site can be shown in Google search results, for example.

### Entry 8

**Task:** Structure the content better.

**Decision:** I added subsections with `<h3>` headings to organize the code and the content more clearly.

### Entry 9

**Task:** Open external links (Facebook, Google Maps) without leaving the website.

**Decision:** I added `target="_blank"` to the external links on the Contact page, so they open in a new tab.

### Entry 10

**Task:** Highlight some words in the text.

**Decision:** I used `<strong>` or `<em>` depending on the use case: `<strong>` for important content and `<em>` for emphasis.

**Task:** Highlight some words in the text.

**Decision:** I used `<strong>` or `<em>` depending on the use case: `<strong>` for important content and `<em>` for emphasis.