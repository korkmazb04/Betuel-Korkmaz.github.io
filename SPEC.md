# SPEC: Personal Website

## 1. Purpose and audience
- A personal portfolio site for **employers and recruiters**.
- A visitor should grasp in under 30 seconds who the person is, what they are good at, and where they have worked or studied.
- Tone: professional first, with creative touches in colour and motion.

## 2. Scope
**In scope:** three pages (Home, Skills, Experience & Education), shared header and footer, expressive animation, responsive layout.

**Out of scope:** Projects, About and Contact pages, blog, CMS, backend, forms, analytics, multiple languages, any build step.

## 3. Content
> All text below is **placeholder content for an invented persona**. Replace it with real content later.

**Persona:** Mira Okafor, "Interaction Designer & Front-End Developer".
**Tagline:** "I turn tangled ideas into calm, colourful interfaces."

### Home (`index.html`)
- Hero: name, role, tagline, animated decorative shapes (CSS only, in place of a photo).
- Three highlight cards linking internally to Skills or Experience (e.g. "5 years building interfaces", "Design systems", "Accessibility-first").
- Short closing line.

### Skills (`skills.html`)
- Grouped lists:
  - Design: Figma, prototyping, typography
  - Front end: HTML, CSS, JavaScript, accessibility
  - Practice: user research, workshops, documentation
- Each skill has an animated proficiency bar, and the level is also stated as text for accessibility.

### Experience & Education (`experience.html`)
- Vertical timeline; each entry has role or degree, place, years and 2-3 bullets.
- Experience:
  - Senior Interface Developer (2022-now)
  - Interaction Designer (2019-2022)
  - Junior Web Developer (2017-2019)
- Education:
  - MSc Human-Computer Interaction (2015-2017)
  - BSc Computer Science (2011-2015)
- Place names are fictional.

### Shared
- Header: name/logo and nav (Home, Skills, Experience), with the current page highlighted.
- Footer: copyright and a short line only. No email, phone, address, social or any other external link.

## 4. Design
- **Palette** (CSS custom properties on `:root`): cream background `#FFF6EC`, ink text `#2B2233`, coral `#FF6B5B`, amber `#FFB347`, teal `#2EC4B6`, plum `#7B2D8E`. Text and background must meet WCAG AA contrast.
- **Theme:** one warm theme. No dark-mode toggle.
- **Typography:** system font stack only. Large bold display headings, body about 18px, line length about 65 characters.
- **Layout:** centred container (max about 1100px), CSS Grid for cards, Flexbox for nav. Mobile-first, breakpoints near 600px and 900px.
- **Imagery:** no photos and no stock images. Decoration is CSS shapes and inline SVG.
- **Expressive motion:**
  - Hero shapes drift and morph.
  - Headline words animate in.
  - Sections and cards reveal on scroll.
  - Skill bars fill when visible.
  - Timeline entries slide in alternately.
  - Cards lift and tilt on hover.
  - Gentle transition on page load.
- **Motion accessibility:** all animation is disabled under `prefers-reduced-motion: reduce`. Content is fully visible without JavaScript.

## 5. Technical approach
- Plain HTML, CSS and JavaScript. No framework, build tools, package manager or external requests.
- Files, all in this folder:
  - `index.html` (start page)
  - `skills.html`
  - `experience.html`
  - `css/style.css` (shared styles)
  - `js/main.js` (shared behaviour)
- All links and images use **relative paths** (e.g. `skills.html`, `css/style.css`). Links point only to the site's own pages.
- Semantic HTML: `header`, `nav`, `main`, `section`, `footer`, one `h1` per page, `lang="en"`, viewport and description meta tags, skip-to-content link.
- CSS: custom properties, `@keyframes` and transitions, `clamp()` for fluid type.
- JavaScript (`main.js`, deferred):
  - IntersectionObserver for scroll reveals and skill-bar fills
  - Mark the current nav item
  - Optional small pointer-follow effect on the hero
  - No storage, cookies or network calls
- Progressive enhancement: JS adds the reveal classes, so pages stay readable if JS fails.
- Hosting: static files, compatible with GitHub Pages.

## 6. Must not be on the site
- No phone number, home address, photograph, email or social/external links.
- No analytics, cookies, trackers, third-party scripts or web fonts.
- No lorem ipsum. Placeholder text is realistic and meant to be replaced.

## 7. Acceptance criteria
- All three pages are reachable from `index.html` via the nav, using relative links only.
- Works at 360px, 768px and 1280px wide with no horizontal scroll.
- Lighthouse accessibility score of 95 or more; keyboard navigation and visible focus work.
- With reduced motion enabled, no animation plays.
- No network request leaves the folder (check the DevTools Network tab).
- A grep of the HTML finds no `http`, `mailto`, `tel` or absolute-path links.

## 8. Build order (later, not part of this step)
1. `css/style.css` tokens and base styles
2. Shared header and footer markup
3. Home page
4. Skills page
5. Experience page
6. `js/main.js` animations
7. Responsive, accessibility and privacy checks
