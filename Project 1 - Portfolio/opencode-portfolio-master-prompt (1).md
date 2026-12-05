# MASTER PROMPT: Portfolio for Ankita Rashmi Reddy

You are a Principal Product Designer and Senior Frontend Engineer. Plan, design, build, test and deploy live on Vercel a sleek developer portfolio for **Ankita Rashmi Reddy**, an MCA (AI/ML) student in Bangalore, India.

## ASSIGNMENT REQUIREMENTS (must all be met)

Problem statement: construct a sleek developer portfolio showcasing technical projects, resume credentials, tech stack skills and contact links.

| # | Requirement |
|---|---|
| R1 | Semantic HTML5 structure: Header, Hero, About Me, Skills Grid, Featured Projects, Contact |
| R2 | Mobile-first responsive layout using Flexbox and CSS Grid |
| R3 | Styling with Tailwind CSS and responsive media queries |
| R4 | Dark/light theme toggle |
| R5 | Smooth scrolling navigation |
| R6 | JavaScript (ES6+) mobile hamburger menu |
| R7 | JavaScript project modal popups |
| R8 | Resume credentials shown and downloadable |
| R9 | Hosted live on Vercel |

Reference: https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started

## 0. NON-NEGOTIABLE RULES

1. Work in phases, in order. At the end of each phase marked **STOP**, report what you did and wait for my "approved" or "continue".
2. Write no application code before Phase 4.
3. Never invent facts: no fake metrics, awards, publications, certificates, links or testimonials. Missing data uses a clearly marked placeholder.
4. All content lives in typed data files under `src/content/` (JavaScript modules with JSDoc types). No personal data hardcoded inside UI modules.
5. Maximum **3 colours** per theme (Section 3).
6. **No design-work / graphic-design gallery section.**
7. Build with semantic HTML5, Tailwind CSS and vanilla JavaScript (ES6+ modules). No React, Next.js, Vue or Angular.
8. If a command or install fails, show the exact error, read that tool's official README, and propose a fix. Never pretend a skill is installed or a test passed.
9. Keep `PROGRESS.md` updated after every task so work can resume in a new session.

## PHASE 1: INSTALL SKILLS (STOP at the end)

First check and report: `node -v`, `npm -v`, `git --version`, `python3 --version` (or `python --version`), `opencode --version`, and the operating system. If something is missing, tell me how to install it.

Install:

**A. Superpowers** (planning and engineering workflow). Add it to the project's `opencode.json`, merging with any existing config.
- OpenCode V1: `{ "plugin": ["superpowers@git+https://github.com/obra/superpowers.git"] }`
- OpenCode V2 (2.0.4 or later): `{ "plugins": ["superpowers@git+https://github.com/obra/superpowers.git"] }`

**B. Frontend Design** (distinctive visual direction)
`npx skills add anthropics/skills --skill frontend-design`

**C. UI/UX Pro Max** (layout, spacing, accessibility; needs Python 3)
`npx ui-ux-pro-max-cli init --ai opencode`

**D. Impeccable** (critique, audit, polish)
`npx impeccable install`

**E. Taste Skill** (optional, anti-generic design). Read the README at https://github.com/Leonxlnx/taste-skill and install it the documented way.

Choose OpenCode and project-level installation whenever an installer asks. Skills may live in `.opencode/skills/`, `.claude/skills/` or `.agents/skills/`.

Then **STOP** and ask me to restart OpenCode. After the restart, run `/impeccable init`, list all discovered skills with the `skill` tool, and show a table: skill, installed (yes/no), what you will use it for. Fix anything missing before continuing.

## PHASE 2: BRAINSTORM AND SKILL GAP CHECK (STOP at the end)

1. Load Superpowers `brainstorming`, `frontend-design` and `ui-ux-pro-max`.
2. Read Sections 3 to 7 of this prompt completely.
3. Ask me your missing questions in ONE numbered list. I may answer "use placeholder".
4. Propose 2 layout and motion directions. Both must use the fixed palette. Describe each section in words with a simple ASCII wireframe for desktop and mobile, then recommend one.
5. Check for skill gaps: animation, modern JavaScript and Vite best practices, Tailwind CSS, accessibility, SEO, browser testing, Vercel deployment. For each gap, name the skill, its source repository and why it is needed. Prefer official or widely used sources, read its `SKILL.md` and scripts before installing, and install only after I approve. Ask me to restart if needed.

## PHASE 3: WRITE THE PLAN FILES (STOP at the end)

Use Superpowers `writing-plans`. Create:

| File | Must contain |
|---|---|
| `docs/PRD.md` | Goal, audience (recruiters, faculty, hackathon teams), sections, success criteria |
| `docs/DESIGN.md` | Colour tokens, type scale, spacing, grid, components, states |
| `docs/MOTION.md` | Every animation: section, trigger, property, duration, easing, mobile and reduced-motion behaviour |
| `docs/CONTENT.md` | All copy and a list of every placeholder |
| `docs/ARCHITECTURE.md` | Folder tree, UI module list, data shapes, packages and why |
| `docs/TEST-PLAN.md` | Responsive, accessibility, performance and browser checks |
| `PLAN.md` | Small ordered tasks, each with files touched, acceptance criteria and how to verify |
| `PROGRESS.md` | Checklist mirroring `PLAN.md` |

Review the files against this prompt, list any requirement (including R1 to R9) not covered, fix it, then **STOP** for approval.

## 3. DESIGN SYSTEM (fixed)

| Token | Light theme | Dark theme |
|---|---|---|
| Background | `#F7F5F0` (off-white) | `#121420` (ink) |
| Text | `#121420` (ink) | `#F7F5F0` (off-white) |
| Accent | `#2447D8` (cobalt) | `#8EA2FF` (light cobalt, for contrast) |

- Opacity tints of these are allowed for borders, surfaces and muted text if contrast stays WCAG AA. No other hues, no rainbow gradients. Logos and images are rendered monochrome.
- Theme toggle: follow the system preference on first visit, save the user's choice in `localStorage` (wrapped in try/catch), apply it before first paint to avoid a flash, and give the button an accessible label.
- Define tokens as CSS variables and switch them with a `dark` class on `<html>` (Tailwind `@custom-variant dark`).
- Fonts, self-hosted through Fontsource: Bricolage Grotesque (headings), Plus Jakarta Sans (body).
- Style: modern, clean, editorial. Generous white space, strong type hierarchy, thin borders, consistent radius.
- Avoid: generic template hero, glowing blobs, emoji as icons, skill percentage bars, clutter.

## 4. TECH STACK

Use latest stable versions and read each library's current docs before using it.

| Tool | Job |
|---|---|
| HTML5 | Semantic structure |
| JavaScript ES6+ modules | All interactivity |
| Vite | Dev server and production build |
| Tailwind CSS v4 with `@tailwindcss/vite` | Styling and responsive utilities |
| GSAP with ScrollTrigger and SplitText | Scroll animations and text reveals |
| Lenis | Smooth scrolling, synced with ScrollTrigger |
| Swiper | Touch carousel for certificates on mobile |
| Lucide | Icons |
| Fontsource | Self-hosted fonts |
| Native `<dialog>` | Project and certificate modals |
| Web3Forms or Formspree | Contact form without a backend |
| ESLint, Prettier | Code quality |
| Vitest | Tests for theme, filters and validation |
| Playwright with axe-core | Responsive, interaction and accessibility tests |
| Lighthouse | Performance and SEO audit |
| Vercel | Hosting |

Optional: a very subtle Three.js hero visual, lazy-loaded, desktop only, only if performance targets still pass and I approve.

Library rules: every package must have a clear job. Do not add two libraries that do the same thing. Propose any extra library with its purpose and bundle size, and wait for approval.

## 5. PAGE STRUCTURE AND CONTENT

Single `index.html` with anchor navigation. Project case studies open in modals. Use `<header>`, `<nav>`, `<main>`, `<section>`, `<article>` and `<footer>` correctly, with one `<h1>`.

**1. Header / Navbar:** name, section links with smooth scrolling, active-section highlight, scroll progress line, dark/light toggle, "Resume" button (`public/resume.pdf` placeholder). Below 768px use a hamburger menu that opens and closes by click, link selection and Escape, with `aria-expanded` and focus handling.

**2. Hero:** "Ankita Rashmi Reddy"; "MCA (AI/ML) Student | Full-Stack, AI/ML and Cybersecurity"; a 2-line value statement; "Open to internships and entry-level roles"; buttons "View Projects" and "Contact Me"; photo placeholder.

**3. About Me:** 3 to 4 sentences. Interests: full-stack development, AI/ML, cybersecurity, UI/UX. Also tutoring and event coordination experience.

**4. Education (vertical timeline, newest first):**
- MCA, Core AI/ML, Sapthagiri NPS University, Bangalore, 2025–2027, CGPA 9.41
- BCA, Bapu Degree College, Bangalore, 2022–2025, CGPA 9.33
- PU (Pre-University): `[PU College]`, `[Stream]`, `[Year]`, `[Percentage]`
- 10th Standard: `[School]`, `[Board]`, `[Year]`, `[Percentage]`

**5. Experience and leadership:**
- Machine Learning Intern, Netcraftz, Bangalore (Feb–Apr 2024): exploratory data analysis, preprocessing, ML models for forest cover type prediction, Power BI dashboards
- HRD Coordinator, Sapthagiri NPS University
- Student Coordinator, Bapu Degree College

**6. Featured Projects:** filters `All`, `AI/ML`, `Full-Stack`, `Security`. Each card: title, summary, stack, status badge, GitHub and demo links (placeholders; hide the button if empty). Clicking a card opens a modal popup (closes by button, backdrop and Escape; traps focus; returns focus to the card; locks background scroll and pauses Lenis). Modal layout: screenshot placeholder, Problem, Approach, Architecture, My Role, Outcome, Learnings.

| Project | Summary | Stack | Status |
|---|---|---|---|
| PhishGuard AI | Phishing URL and email analyzer with ML scoring and SHAP-style explanations | React, Flask, Chrome extension | `[confirm status and live version]` |
| AI Product Manager Copilot | App with NLP-based feedback categorization | React, FastAPI, MongoDB | In progress |
| SkillVerse | Roadmap-driven learning platform for CS students | React, TypeScript, Tailwind, Framer Motion, React Flow, FastAPI, PostgreSQL | Scaffold |
| Forest Cover Type Prediction | Web app for real-time predictions using Random Forest and Decision Tree models | Python, Scikit-learn, Flask, Streamlit, Power BI | `[confirm]` |
| Local Lift (group project) | Community business directory | Spring Boot, MySQL | `[confirm her role]` |
| Password Strength Checker | Rates passwords by length, character variety and common patterns | `[stack]` | `[confirm]` |

Feature the first three large; show the rest in a compact grid.

**7. Research paper:** title `[Paper Title]`, authors `[Authors]`, venue `[Journal / Conference]`, year, status `[Draft / Submitted / Accepted / Published]`, abstract placeholder, keywords, PDF and DOI buttons (hidden if empty). Support multiple papers. Show a visible "Placeholder" tag until real data is added.

**8. Certificates:** filterable grid; a swipeable carousel on mobile; click opens an accessible modal with image, issuer, date and verify link. Use placeholder images in `public/certificates/`.
- Python Essentials 1, Cisco Networking Academy
- Python Essentials 2, Cisco Networking Academy `[confirm completed]`
- Introduction to Modern AI, Cisco Networking Academy `[confirm completed]`
- Introduction to Artificial Intelligence, Infosys Springboard
- Introduction to Data Science, Infosys Springboard
- Prompt Engineering, Infosys Springboard
- Power BI Data Visualization `[issuer]`
- HTML and Web Development `[issuer]`

**9. Skills Grid (place directly after About Me):** CSS Grid of grouped cards with chips (Languages, Frontend, Backend and Databases, AI/ML and Data, Security, Tools). Draft from the projects above plus Figma, Canva, Wireshark and TryHackMe, then ask me to confirm each skill and its level before publishing.

**10. Contact:** LinkedIn `https://linkedin.com/in/your-profile`, email `your.email@example.com`, phone `+91 00000 00000`, GitHub `https://github.com/your-username`. Include copy-email button, `mailto:` and `tel:` links, and a validated form (name, email, message) with loading, success and error states and a spam honeypot. Send through Web3Forms or Formspree; keep the key in an environment variable (`VITE_...`) and tell me which values are public. Until it is configured, open the visitor's email app and never show a false "sent" message.

**11. Footer:** name, quick links, back to top.

## 6. SCROLL ANIMATION REQUIREMENTS

- Hero: staggered line-by-line text reveal on load; photo moves with gentle parallax
- Section headings: mask reveal on entering view
- Header: mobile menu links stagger in; theme change transitions colours smoothly
- Modals: gentle scale and fade
- Education: timeline line draws as the user scrolls; entries slide in
- Projects: featured cards stack with sticky positioning on desktop; simple stacked list on mobile
- Research paper: card slides and fades in
- Certificates: staggered grid reveal; smooth reordering on filter
- Skills: groups move in from alternating sides
- Navigation: Lenis smooth scrolls to anchors with a header offset
- Navbar: shrinks after scrolling; progress line fills
- Animate mainly `transform` and `opacity`; target smooth 60fps; no scroll-jacking
- Respect `prefers-reduced-motion`; all content must be readable with animation off

## 7. QUALITY TARGETS

- Mobile-first: base styles target phones, then add `sm`, `md`, `lg`, `xl` breakpoints; use Flexbox for one-dimensional and CSS Grid for two-dimensional layout; fluid type with `clamp()`
- Test portrait and landscape; images use `srcset` or modern formats and lazy loading
- Test widths: 320, 375, 768, 1024, 1440 and 1920px; no horizontal scroll; touch targets at least 44px
- WCAG 2.1 AA: semantic HTML, keyboard navigation, visible focus, alt text, focus trapping in modals
- Lighthouse targets (mobile, production build): 90+ Performance, 95+ Accessibility, Best Practices and SEO
- SEO: metadata, Open Graph image, sitemap, robots.txt, favicon, Person JSON-LD (omit placeholder values)

## PHASE 4: BUILD (after plan approval)

Use Superpowers `executing-plans` or `subagent-driven-development`, plus `test-driven-development` for logic (theme, filters, form validation).

Order: Vite and Tailwind setup → design tokens and themes → content data → semantic HTML layout → header, hamburger menu and theme toggle → hero → remaining sections → modals → smooth scroll and animations → contact form → SEO.

After each task: run lint and relevant tests, update `PROGRESS.md`, and commit with a clear message. For bugs use `systematic-debugging`. **STOP** after the hero is working so I can approve the look.

## PHASE 5: VERIFY AND POLISH

1. Run `npm run lint`, tests (Vitest and Playwright) and `npm run build`.
2. Check every test width in a real browser, with screenshots if tooling allows.
3. Run `/impeccable audit`, `/impeccable critique`, then `/impeccable polish`.
4. Use Superpowers `requesting-code-review` and `verification-before-completion`.
5. Confirm each theme uses only its 3 colours and no design gallery exists.
6. Test the theme toggle, hamburger menu, smooth scrolling and every modal on mobile and desktop.
7. Show a table of R1 to R9 with pass or fail and evidence.
8. Report actual results. Mark anything you could not test.

## PHASE 6: DEPLOY ON VERCEL AND HANDOVER (STOP before deploying)

1. Create `README.md`: how to run the site, edit each content file, add projects, papers and certificates, replace every placeholder (list them all) and configure the contact form.
2. Make sure `.gitignore` excludes `node_modules`, `dist` and `.env` files, and `npm run build` passes.
3. Show me the placeholders still visible. Hide them or keep a clear "Placeholder" tag, as I choose. Then wait for my approval to deploy.
4. Guide me step by step: create a GitHub repository, push the code, import it in Vercel, choose the Vite preset (build `npm run build`, output `dist`), add environment variables and deploy. I will sign in myself; never ask for my passwords.
5. Test the live URL on mobile and desktop, run Lighthouse on it, update canonical and Open Graph URLs, and add the live link to `README.md`.

**Begin with Phase 1 now.**
