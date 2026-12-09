# AI Usage and Prompt Documentation

## Project information

- **Project:** Valhalla — Software Auditing Landing Page
- **Author:** Alejandro Bedoya
- **AI tool:** ChatGPT
- **Purpose:** Understand the technical assessment, learn frontend concepts, obtain implementation examples and prepare project documentation.

## Scope of AI assistance

AI was used throughout several development phases. It supplied explanations, terminal commands, a complete semantic HTML template and substantial CSS examples for global styling, components, responsive layouts and native interactions. It also drafted this documentation. This assistance went beyond conceptual explanations alone.

The five records below contain actual prompts from the conversation. The response summaries describe what the AI supplied, not proof that the code was adopted, tested or modified. Complete the personal review fields with what you actually did before submitting.

---

## Prompt 1 — Project setup and Git workflow

### Objective

Create the project structure on Linux, initialize Git and prepare a public GitHub repository with a branch-based workflow.

### Exact prompt

> **Project setup, send me the commands to start with this point, I am working on LInux**

### Prompting technique

- **Context:** The first phase of the frontend assessment and a Linux environment.
- **Task:** Provide terminal commands for project setup.
- **Output format:** Commands, with explanations supplied by the assistant.

### AI response summary

ChatGPT provided commands to verify Git, create folders and files, initialize the repository, make a Conventional Commit, create a public GitHub repository, push the main branch and create a feature branch. It also explained the role of `.gitignore` and `.gitkeep`.

### What I kept or changed and why

[Complete with the commands you actually executed, your real repository and branch naming decisions, and any commands you changed or skipped. Explain why.]

---

## Prompt 2 — Semantic HTML structure

### Objective

Understand and prepare the single-page HTML structure in English, with readable code and without implementing the CSS phases yet.

### Exact prompt

> Write a basic template with the html code and its content, easy to understand and explain, also do not write the Design tokens and mobile-first CSS and Responsive design and interactions yet. I asked and I have permission to write the code and its content in English

### Prompting technique

- **Context:** The assessment reference and the existing project structure.
- **Task:** Generate a basic HTML template and explain the content.
- **Constraints:** English content, readable code, no CSS or responsive implementation at this stage.
- **Output format:** HTML code and conceptual explanations.

### AI response summary

ChatGPT supplied a complete `index.html` template with seven mandatory sections, translated official text, semantic elements, accessible form labels, native email validation, image paths, FAQ disclosures and internal navigation links. It explained heading hierarchy, containers, image alternatives and testimonial markup.

### What I kept or changed and why

[Complete with the actual HTML you retained, translated or modified. Mention any changes to class names, headings, image paths, forms or accessibility attributes and your reasons.]

---

## Prompt 3 — Design tokens and global CSS

### Objective

Understand how to create a consistent foundation for the stylesheet before styling individual components.

### Exact prompt

> we can continue with Design tokens and global CSS, write the code for that, the same way that u did before, easy to understand and explain. Then explain the important concepts

### Prompting technique

- **Context:** The existing HTML template and mandatory design system.
- **Task:** Generate the foundational CSS and explain its concepts.
- **Constraints:** Simple, readable code consistent with the previous phase.
- **Output format:** CSS code followed by explanations.

### AI response summary

ChatGPT provided a `:root` block with color, typography, spacing and radius tokens; a basic CSS reset; global element styles; reusable classes; image sizing rules; and visible keyboard focus styling. It explained custom properties, `rem`, the box model, inheritance and container sizing.

### What I kept or changed and why

[Complete with the mandatory tokens you applied, any additional spacing or typography decisions you adopted or changed, and why those choices fit your implementation.]

---

## Prompt 4 — Mobile-first styling and responsive design

### Objective

Continue the development process by styling the components for mobile screens and adapting them to tablet and desktop widths.

### Exact prompt

> we can continue, same dynamic

The same wording was used twice in separate messages: first to request mobile-first component styling and then to request responsive design. The preceding assistant messages established the meaning of each request.

### Prompting technique

- **Context:** Continuation of the previously defined development roadmap.
- **Task:** Provide the next phase of CSS implementation.
- **Constraints:** Carry forward the prior preference for understandable code and explanations, and the assessment's vanilla CSS requirements.
- **Output format:** Inherited from the earlier interaction: code examples followed by explanations.

### AI response summary

For mobile styling, ChatGPT supplied CSS examples for shared buttons and forms, navigation, hero, About Us, Services, FAQ, testimonials and footer. For responsive design, it provided media queries, two- and three-column Grid layouts, fluid typography with `clamp()`, and explanations of `fr`, `repeat()` and `minmax()`.

### What I kept or changed and why

[Complete with the mobile component styles, layouts and breakpoints you actually used. Explain any visual or responsive adjustments you made and the device widths you actually tested.]

---

## Prompt 5 — HTML and CSS-only interactions

### Objective

Implement and understand interactive features without custom JavaScript.

### Exact prompt

> we can continue

In this message, the immediately preceding discussion identified the next phase as CSS-only interactions.

### Prompting technique

- **Context:** Existing HTML, mobile-first CSS and responsive layouts.
- **Task:** Continue with the interaction phase.
- **Constraints:** No custom JavaScript; maintain accessibility and compatibility with the existing structure.
- **Output format:** Targeted HTML changes, CSS examples and conceptual explanations, following the established conversation format.

### AI response summary

ChatGPT supplied examples of a native mobile menu using `details` and `summary`, hamburger transformations, CSS Scroll Snap and anchor-based testimonial navigation, FAQ open-state styling, native email validation states, hover and active states, and reduced-motion media queries. It also explained the limitations of CSS-only interaction patterns.

### What I kept or changed and why

[Complete with the interaction techniques you actually implemented, any changes you made after testing, and the limitations you observed.]

---

## Additional AI assistance

Other exchanges included the initial explanation of the PDF assessment, a continuation of the semantic HTML phase, and preparation of the README and this prompt documentation. These are disclosed here rather than treated as additional detailed prompt records. If AI is used for the optional pricing section, update the scope and, if needed, replace one of the five detailed records with that prompt while retaining an accurate disclosure of the other assistance.

## Final reflection — Detecting an AI error

One candidate issue to investigate is the difference between the AI's illustrative email-validation demo and real native HTML validation. The demo used a regular expression that required a period in the email domain, whereas `type="email"` does not necessarily require that period. This means the demonstration and the actual form can disagree for an address such as `name@localhost`.

To verify this, enter `name@localhost` into the actual HTML form, submit it, and observe the browser's native validation behavior. Compare it with the demo. This is a suggested verification exercise, not a claim that I have already performed it.

**My reflection:** [After testing, describe an actual incorrect or misleading AI suggestion, how you detected it, what evidence you used, what you changed or decided not to change, and what you learned. If you use a different real example, replace the candidate issue above.]

## Responsibility and verification

The assessment limits AI to punctual assistance and disallows delegating the entire test to AI. The extent of assistance above must be disclosed accurately; permission to use English does not by itself establish permission to delegate implementation.

[Before submission, describe your actual independent contributions, verification steps and any clarification obtained from the instructor regarding the permitted scope of AI assistance. Do not claim independent authorship of AI-generated code or testing that you did not perform.]
