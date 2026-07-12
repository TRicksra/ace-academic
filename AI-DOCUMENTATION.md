# AI Documentation Report
### Ace Academic Solutions — AI-Assisted Design & Development

> **How to use this document:** This report reflects the AI-assisted workflow used to build the project. Edit the bracketed `[ ]` fields and adjust any wording so it accurately matches *your own* process, tools, and decisions before submitting. Your instructor requires that the log honestly represent what you did.

**Student:** [Your Name]
**Course:** Advanced Graphic Design & Front-End Web Development (HACC)
**Project:** AI-Assisted Design and Development of an Educational Technology Website
**Date:** [Date]

---

## 1. AI Tool(s) Used

| Tool | Provider | How it was used |
|------|----------|-----------------|
| **Claude** | Anthropic | Primary assistant. Generated logo/ad SVGs, scaffolded HTML/CSS/JS, wrote the interactive features, and drafted documentation. |
| [Adobe Firefly / Microsoft Designer / other] | [ ] | [If used — e.g., refining imagery or exploring concepts. Remove if not used.] |

All AI output was reviewed, tested, and edited before inclusion.

---

## 2. Prompt Log

Each entry lists **what** was asked, **why**, **what the AI generated**, and **what was modified by the student**.

### Prompt 1 — Brand mark / logo
- **What I asked:** Create an original SVG logo for "Ace Academic Solutions" combining a graduation cap, a gear, and a digital-learning theme, using the required palette (navy, charcoal, white, electric cyan, bright orange).
- **Why:** The brief requires an original logo with those three motifs and specifies the color palette.
- **AI generated:** A vector logo with a gear ring, a graduation cap and tassel inside a white circle, a cyan-to-navy gradient, and a two-line wordmark. Also an icon-only version for the favicon.
- **What I modified myself:** [e.g., adjusted the tassel color / tweaked letter-spacing on the wordmark / resized the mark for the nav bar]. Verify colors match the brand and edit as desired.

### Prompt 2 — Social media advertisement (1080 × 1080)
- **What I asked:** Build a 1080 × 1080 social ad using the headline "STUCK? WE CAN HELP.", the supporting line "Tutoring • Study Coaching • Practice Exams • Academic Success Resources", and a "Start Learning Today" CTA button.
- **Why:** These are the exact copy and dimensions required in Part I.
- **AI generated:** A navy-gradient composition with the logo lockup, large bold headline (orange emphasis on "HELP."), a cyan underline accent, the service line, and an orange pill CTA.
- **What I modified myself:** [e.g., repositioned the CTA / changed the eyebrow text / exported at final resolution]. 

### Prompt 3 — Web banner advertisement (728 × 90)
- **What I asked:** Create a 728 × 90 leaderboard banner reusing the brand, headline, and CTA in a tight horizontal layout.
- **Why:** Required second ad format in Part I.
- **AI generated:** A compact banner with the logo mark, two-tone headline, a short services line, and the CTA button on the right.
- **What I modified myself:** [e.g., tightened spacing so text didn't crowd the CTA].

### Prompt 4 — Website scaffold & required sections
- **What I asked:** Generate a responsive single-page site with Navigation, Hero, About, Services grid, Testimonials, Pricing, Contact, and Footer, using HTML5/CSS3/JS and the brand palette.
- **Why:** These are the required sections in Part II.
- **AI generated:** A semantic HTML structure with a CSS custom-property design system, Grid/Flexbox layout, and fluid typography.
- **What I modified myself:** [e.g., rewrote hero copy / swapped testimonial names / adjusted section padding].

### Prompt 5 — Services grid (clickable cards)
- **What I asked:** Add clickable cards for Tutoring, Study Planning, Practice Assessments, Nursing Exam Preparation, GED Preparation, and Academic Coaching.
- **Why:** The brief lists these six services as required cards.
- **AI generated:** A data-driven grid rendered from a JavaScript array; each card is a `<button>` that opens the chat with details about that service.
- **What I modified myself:** [e.g., edited the service descriptions to match my copy].

### Prompt 6 — JavaScript price calculator
- **What I asked:** Build a calculator with a $499 base package and an "Urgent 24-Hour Support" checkbox that adds a 20% rush fee, updating the total automatically.
- **Why:** Exact interactive requirement in Part II.
- **AI generated:** A live-updating calculator (base + optional extra sessions + optional 20% rush) with an `aria-live` total.
- **What I modified myself:** [e.g., I added / removed the extra-sessions option; confirmed the math: 499 → with rush 598.80].

### Prompt 7 — Live chat mock-up
- **What I asked:** Create a modal/pop-up online support assistant.
- **Why:** Required interactive feature.
- **AI generated:** A floating chat button and dialog with keyword-aware canned replies, keyboard (Esc) support, and focus management.
- **What I modified myself:** [e.g., customized the bot's greeting and replies].

### Prompt 8 — Contact form validation
- **What I asked:** Add a contact form that validates name, email, and message in JavaScript with inline errors and a success message.
- **Why:** Required validation feature.
- **AI generated:** Client-side validation (length checks + email regex), inline error text, invalid-field focus, and a success confirmation.
- **What I modified myself:** [e.g., adjusted minimum message length / error wording].

### Prompt 9 — Accessibility & responsive pass
- **What I asked:** Review the page for semantic HTML, alt text, ARIA labels, keyboard navigation, color contrast, and mobile/tablet/desktop layouts.
- **Why:** Required in the Accessibility and Responsive Design sections.
- **AI generated:** A skip link, ARIA attributes, a darker cyan for text contrast, visible focus styles, a `prefers-reduced-motion` rule, and responsive breakpoints.
- **What I modified myself:** [e.g., tested with keyboard-only navigation and a contrast checker; noted results below].

### Prompt 10 — README & documentation
- **What I asked:** Write a README with overview, technologies, install/deploy instructions, and an AI disclosure, plus this documentation report.
- **Why:** Required in Part IV and Part III.
- **What I modified myself:** [e.g., filled in my repo URL, added screenshots, personalized the reflection].

---

## 3. Human Contributions

Describe your own work honestly. Examples to adapt:

- **Code I wrote / edited:** [e.g., "I rewrote the hero and About copy, changed the accent color on X, adjusted spacing between the pricing cards, and added a second testimonial."]
- **Graphics I edited:** [e.g., "I recolored the logo tassel and re-exported both ads at final size in [tool]."]
- **Design decisions I made:** [e.g., "I chose to emphasize 'HELP.' in orange, kept the layout single-column on mobile, and decided the chat should open from the service cards."]
- **How I tested the site:**
  - Opened the site on [phone model / browser] and at desktop width; confirmed all sections reflow correctly.
  - Verified the **price calculator** math (base $499; with 20% rush = $598.80; each extra session +$60).
  - Submitted the **contact form** empty (errors shown) and valid (success message shown).
  - Opened and closed the **live chat**, sent test messages, and confirmed it closes with the Esc key.
  - Navigated the whole page with the **keyboard only** (Tab / Enter) and checked focus visibility.
  - Ran [Lighthouse / WAVE / a contrast checker] and recorded the results: [ ].

---

## 4. Reflection (≈500–750 words)

> Replace the draft below with your own honest reflection, or edit it to match your experience. Aim for 500–750 words covering benefits, limitations, ethics, lessons learned, and workflow impact.

**Draft reflection (edit to make it yours):**

Working on the Ace Academic Solutions project changed how I think about artificial intelligence as a design and development tool. Before this assignment, I mostly imagined AI as something that produces a finished answer. In practice, it worked more like a fast, tireless collaborator that could generate a first draft of almost anything — a logo, an ad layout, a JavaScript function — while leaving the real decisions to me. The most useful shift was learning to treat AI output as a starting point rather than a destination.

The clearest benefit was speed on the tedious parts. Hand-coding the scaffolding for eight responsive sections, wiring up a price calculator, and writing form-validation logic from scratch would have taken me many hours. With AI assistance I had a working version quickly, which freed me to spend my time on the things that actually needed judgment: the copy, the color choices, the spacing, and whether each interaction felt right. AI was also helpful for accessibility. It reminded me to add a skip link, ARIA labels, and a darker cyan for text contrast — details that are easy to forget when you are focused on how a page looks rather than how it is used.

The limitations were just as instructive. AI does not know what *I* want unless I tell it precisely, so vague prompts produced generic results. When I asked for exact requirements from the brief — the 1080 × 1080 dimensions, the "STUCK? WE CAN HELP." headline, the 20% rush fee — I got much closer to what I needed. I also had to verify everything. At one point I confirmed the calculator's math by hand rather than assuming it was correct, and I checked the color contrast myself instead of trusting that "accessible" meant compliant. AI can sound confident even when it is wrong, so testing is not optional.

The ethical dimension of this project stood out to me, partly because of the subject matter. Ace Academic Solutions is a company that sells *legitimate* academic support, and I noticed how important it was to keep the messaging honest — tutoring and coaching that help a student learn, not services that do the work for them. I made a point of stating that boundary clearly in the footer. That same integrity applies to using AI: the assignment requires disclosure, and it would be dishonest to present AI-generated code or graphics as entirely my own. Documenting each prompt and separating AI output from my own edits felt like the professional standard, and it mirrors how real design teams are now expected to disclose AI use to clients.

I learned that good prompting is its own skill. Specific, constraint-driven requests ("use this palette, this headline, these dimensions") worked far better than open-ended ones. I also learned to iterate: instead of asking for one perfect result, I asked for a draft, reviewed it, and requested targeted changes. That loop — generate, critique, refine — is exactly how I would work with a human collaborator, and it kept me in control of the final product.

Overall, AI improved my workflow by removing friction from the mechanical parts of the job and giving me more room for the creative and evaluative parts. But it did not replace any of the skills the course is teaching. I still had to understand HTML structure well enough to fix layout bugs, know enough CSS to adjust the responsive breakpoints, and understand JavaScript well enough to modify the validation logic. If anything, the assignment made those fundamentals feel more important, because you cannot review or correct AI output that you do not understand. My main takeaway is that AI is a powerful amplifier of a designer-developer's ability — but the direction, judgment, testing, and responsibility still have to come from me.

*(Word count: ~600 — adjust as you edit.)*

---

## AI Disclosure Statement

This project was created with the assistance of Anthropic's Claude. AI was used to generate initial graphics and code and to draft documentation. All output was reviewed, tested, and edited by the student, and every instance of AI assistance is documented in the prompt log above.
