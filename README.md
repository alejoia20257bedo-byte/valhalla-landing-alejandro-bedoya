# Valhalla — Software Auditing Landing Page

A responsive, single-page landing website for Valhalla, a Medellín-based startup that audits software quality and security for Latin American businesses.

This project was developed for the Junior Frontend Developer technical assessment. Its objective is to translate a reference design into a website using semantic HTML5, vanilla CSS, mobile-first design and a Git/GitHub workflow.

## Author

- **Full name:** Alejandro Bedoya
- **Clan:** Ubunto
- **Cohort:** Cohorte 8

## Project links

- **GitHub repository:** https://github.com/alejoia20257bedo-byte/valhalla-landing-alejandro-bedoya
- **Live website (GitHub Pages):** https://alejoia20257bedo-byte.github.io/valhalla-landing-alejandro-bedoya/

## Features

- Single-page navigation using internal anchor links.
- Hero section with an email subscription form.
- About Us and Services sections.
- Expandable FAQ and newsletter form.
- Testimonial cards with horizontal scrolling and anchor navigation.
- Responsive navigation and layouts using HTML and CSS.
- Native email validation, visible keyboard focus and reduced-motion support.

The subscription forms are demonstrations of native HTML validation. They do not register users or store email addresses because the project has no backend.

## Technologies

| Technology | Purpose |
| --- | --- |
| HTML5 | Semantic structure, accessibility and native interactions |
| Vanilla CSS | Design tokens, styling and responsive layouts |
| Flexbox | Alignment of navigation, icons and component content |
| CSS Grid | Responsive columns and layout structure |
| Google Fonts (Inter) | Typography |
| Git and GitHub | Version control, branches and Pull Requests |
| GitHub Pages | Static website hosting |

The core website does not require JavaScript, npm or build tools.

## Project structure

```text
valhalla-landing-alejandro-bedoya/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── img/
│   └── icons/
├── README.md
├── PROMPTS.md
└── .gitignore
```

## Running the project locally

Clone the repository using its public URL:

```bash
git clone <repository-url>
cd valhalla-landing-<name>-<surname>
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser. Press `Ctrl + C` to stop the server.

## Technical decisions

> Review these explanations against your actual implementation and rewrite them in your own words before submitting.

### 1. Semantic HTML and native interactions

I used elements such as `header`, `nav`, `main`, `section`, `article` and `footer` to describe the purpose of each part of the page. The FAQ and mobile navigation use `details` and `summary`, which provide native expandable content without custom JavaScript. The forms use `type="email"`, `required` and associated labels for native validation and accessibility.

### 2. Flexbox, Grid and design tokens

I used Flexbox for one-dimensional alignment, such as navigation and service items, and CSS Grid for layouts with multiple columns, such as the About Us, Services and FAQ sections. I defined reusable CSS custom properties for colors, typography, spacing and border radii to reduce repetition and maintain consistency.

### 3. Mobile-first design and testimonial navigation

I started with a single-column mobile layout and used `min-width` media queries to adapt it to larger screens. The testimonials use horizontal overflow, CSS Scroll Snap and internal links to the card IDs. This provides navigation without JavaScript. On wide screens, the cards can be displayed together.

## Responsive design and accessibility

The target viewport range is 320px to 1440px and beyond. The proposed layout uses breakpoints of `48rem` and `64rem`, equivalent to 768px and 1024px with the default 16px initial font size.


## Challenges and solutions

> Complete these with challenges you actually encountered. The following are suggested topics, not verified test results.

| Challenge | Solution and result |
| --- | --- |
| Responsive layouts on narrow screens | [Describe the actual overflow or layout issue, your fix and how you tested it.] |
| Mobile navigation without JavaScript | [Explain how you implemented and tested the native disclosure menu.] |
| Testimonial navigation without JavaScript | [Explain how you implemented Scroll Snap and anchor navigation, and any limitations you observed.] |

## Optional challenges

| Challenge | Status |
| --- | --- |
| Plus A — Pricing section with Tailwind CSS v3 or Bootstrap 5.3 via CDN | Pending; framework not yet selected |
| Plus B — AI prompting documentation | Draft prepared in [PROMPTS.md](PROMPTS.md); personal review pending |

Update this table after completing the optional challenges. If Plus A is implemented, document the actual framework, version, CDN approach and reason for choosing it.

## AI usage declaration

**AI used: Yes — ChatGPT.**

ChatGPT assisted with interpreting the assessment, project setup and Git commands, English content and a full HTML template, CSS design tokens and global styles, component styling, responsive layouts, HTML/CSS-only interactions, and documentation drafts. Its responses included substantial implementation code, not only conceptual explanations.

The main prompts, response summaries and review notes are recorded in [PROMPTS.md](PROMPTS.md). The actual code adopted, modifications, verification results and personal decisions must be documented accurately by the author before submission.

## Credits

- Typography: [Inter / Google Fonts](https://fonts.google.com/specimen/Inter).
- Images: [Add the actual sources and credits for the images used.]
- Icons: [Add the actual icon library or sources used.]

© 2026 Valhalla. All rights reserved (landing page content).
