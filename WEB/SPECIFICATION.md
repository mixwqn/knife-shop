# Project Specification: Outdoor Knife Company Landing Page (HTML Only)

## 1. Project Overview
- **Project Name:** Apex Forged Knives Landing Page
- **Company Specialty:** Outdoor, Bushcraft & Hunting Knives
- **Project Purpose:** Educational HTML-only landing page designed as a clear, clean reference for students learning core HTML tags and document hierarchy.
- **Technology Stack:** Pure HTML5 (No CSS, No JavaScript).
- **Language:** English

---

## 2. Learning Objectives for Students
This project demonstrates foundational HTML tags and concepts:
1. **Document Skeleton:** `<!DOCTYPE html>`, `<html>`, `<head>`, `<meta charset="UTF-8">`, `<title>`, `<body>`.
2. **Text & Heading Hierarchy:** Proper use of `<h1>` through `<h3>` without skipping levels.
3. **Paragraphs & Formatting:** `<p>`, `<strong>` (bold/importance), `<em>` (emphasis/italics), `<hr>` (thematic break), `<br>` (line breaks).
4. **Lists:**
   - Unordered Lists (`<ul>`, `<li>`) for feature bullet points.
   - Ordered Lists (`<ol>`, `<li>`) for sequential instructions (e.g., knife maintenance steps).
5. **Media & Hyperlinks:**
   - Image embedding (`<img>`) with accessible `alt`, `width`, and `height` attributes.
   - Links (`<a href="...">`) for in-page anchors and external references.
6. **Semantic Layout Elements:** `<header>`, `<main>`, `<section>`, `<footer>` for clean document structuring.

---

## 3. Page Structure & Content Outline

### A. Document Head
- Page title: `Apex Forged Knives | Handcrafted Outdoor & Bushcraft Blades`
- Metadata: Character set (`UTF-8`) and basic viewport settings.

### B. Header Section (`<header>`)
- Company Branding / Title.
- Introductory tagline highlighting outdoor durability and craftsmanship.
- Simple text navigation bar with anchor links jumping to page sections (`#about`, `#features`, `#uses`, `#care`, `#contact`).

### C. Hero Section (`<section id="hero">`)
- Main Page Heading (`<h1>`).
- Tagline & brief elevator pitch for hunters and bushcraft enthusiasts.
- Primary knife product image (`<img>`) with meaningful `alt` text.
- Short paragraph introducing the flagship outdoor fixed-blade knife.

### D. Knife Features Section (`<section id="features">`)
- Subheading (`<h2>`).
- Introductory sentence.
- Unordered list (`<ul>`) highlighting blade specifications:
  - Blade Steel: High-Carbon 1095 Tool Steel
  - Handle: Ergonomic Micarta / Stabilized Walnut
  - Grind: Scandi grind for bushcraft woodworking
  - Sheath: Heavy-duty Kydex or handcrafted leather sheath

### E. Practical Applications (`<section id="uses">`)
- Subheading (`<h2>`).
- Key use-cases list:
  - Wood carving & batoning firewood
  - Field dressing & game preparation
  - Camp cooking & utility tasks
  - Emergency survival fire starting

### F. Step-by-Step Blade Care Guide (`<section id="care">`)
- Subheading (`<h2>`).
- Instructional text explaining high-carbon steel maintenance.
- Ordered list (`<ol>`) detailing consecutive care steps:
  1. Clean the blade with fresh water and dry thoroughly after use.
  2. Apply a thin coat of mineral oil or blade wax.
  3. Store in a dry environment outside the leather sheath for long-term storage.

### G. Contact & Workshop Information (`<section id="contact">`)
- Subheading (`<h2>`).
- Workshop location and contact email link (`mailto:`).

### H. Footer Section (`<footer>`)
- Horizontal separator line (`<hr>`).
- Copyright notice and year.
- Back-to-top anchor link (`<a href="#top">Back to top</a>`).

---

## 4. Coding Standards & Guidelines for Students
- **Consistent Indentation:** Use 2 or 4 spaces per nesting level.
- **Educational Code Comments:** Include comments (`<!-- ... -->`) to label sections and explain the purpose of specific tags.
- **Accessibility:** Ensure every `<img>` tag contains a descriptive `alt` attribute.
- **Self-closing Tags:** Correctly format void elements such as `<img>`, `<hr>`, `<br>`, and `<meta>`.

---

## 5. Next Steps
1. Review and approve this specification.
2. Create `index.html` implementing the full structure in pure, beginner-friendly HTML.
