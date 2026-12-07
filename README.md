<a href="https://brun0sant0s.github.io/myCV/">
  <img src="./docs/readme/banner.svg" width="100%" alt="myCV, the portfolio of Bruno Santos">
</a>

<br>

<p align="center">
  <a href="https://brun0sant0s.github.io/myCV/"><img src="./docs/readme/buttons/mycv-live.svg" height="40" alt="Visit the live site"></a>
  <a href="https://brun0sant0s.github.io/myCV/documents/CV_BRUNO_EN.pdf"><img src="./docs/readme/buttons/cv.svg" height="40" alt="Download CV (PDF)"></a>
  <a href="https://github.com/Brun0Sant0s"><img src="./docs/readme/buttons/profile.svg" height="40" alt="GitHub profile"></a>
</p>

<p align="center">
  <b>My personal site: experience, projects, courses and contact, in English and Portuguese.</b><br>
  Built with React, Vite and Tailwind CSS, and designed to read like a code editor.
</p>

<br>

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/readme/headers/01-overview-dark.svg">
  <img src="./docs/readme/headers/01-overview-light.svg" width="100%" alt="01 Overview">
</picture></h2>

myCV is a one-page portfolio where every section is a file in an editor. The tab bar at the bottom has one `.jsx` file per section, the language is a JSX prop, the stack becomes a wall of code behind my name, and the contact form is a component you fill in and run.

It lives at **[brun0sant0s.github.io/myCV](https://brun0sant0s.github.io/myCV/)**, on GitHub Pages.

<br>

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/readme/headers/02-screens-dark.svg">
  <img src="./docs/readme/headers/02-screens-light.svg" width="100%" alt="02 Screens">
</picture></h2>

<a href="https://brun0sant0s.github.io/myCV/"><img src="./docs/readme/desktop.webp" width="100%" alt="The site on desktop: the hero with the name over a wall of code, the About section, the swimlane experience timeline and a project with its screens"></a>

<a href="https://brun0sant0s.github.io/myCV/"><img src="./docs/readme/mobile.webp" width="100%" alt="The site on a phone: home, about, the experience by year, a project and the certificates"></a>

<br>

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/readme/headers/03-features-dark.svg">
  <img src="./docs/readme/headers/03-features-light.svg" width="100%" alt="03 Features">
</picture></h2>

**Sections**

- **Editor navigation:** one `.jsx` tab per section, and the open tab follows the scroll. The language is a prop, `<Site lang="en" />`; click the value to switch. On phones only the open file shows, and tapping it opens a file explorer.
- **Hero:** the name over a wall of the stack written as code, shuffled on every visit in random code styles (`<React />`, `"Figma"`, `Node.js()`, `// Scrum`) and lit by a light that wanders around on its own.
- **About:** bio, skills, education and languages, next to a deck of cards.
- **Experience:** a swimlane timeline on large screens, with one lane per role, year by year. On phones it becomes a vertical timeline you open by year.
- **Projects:** each project with its real screens in phone or browser frames, its features, tech badges and links.
- **Certificates:** a carousel of courses, each with its certificate as a PDF.
- **Contact:** the form is a `<Bruno />` component. Fill in the props and press Run, or Ctrl + Enter, to send it through EmailJS. Every other value is a link.

**Details**

- **Two languages:** English and Portuguese, picked from the browser and remembered. Content lives in JSON, with the Portuguese version applied on top; anything missing falls back to English, with a warning while developing.
- **Motion:** Framer Motion with one shared easing curve. The wandering light, the autoplay and the scroll reveals respect *reduce motion*.
- **Feels native on phones:** instant tap feedback, hover styles only on devices that can hover, no zoom on form fields and safe areas around the notch.
- **Always the latest CV:** the CV links carry a fingerprint of the PDFs, so a new CV is never served from cache.
- **Checked before every deploy:** lint, build and Playwright tests on desktop and phone run before the site is published.

<br>

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/readme/headers/04-tech-stack-dark.svg">
  <img src="./docs/readme/headers/04-tech-stack-light.svg" width="100%" alt="04 Tech stack">
</picture></h2>

- **UI:** React 19, Tailwind CSS 3, Framer Motion 12 and React Icons
- **Build:** Vite 6
- **Contact form:** EmailJS
- **Quality:** ESLint 9, Prettier 3 and Playwright
- **Hosting:** GitHub Pages, through `gh-pages`
- **Type:** Syncopate, Montserrat and JetBrains Mono, from Google Fonts

<br>

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/readme/headers/05-develop-dark.svg">
  <img src="./docs/readme/headers/05-develop-light.svg" width="100%" alt="05 Develop">
</picture></h2>

You need Node.js 18 or newer. The tests use the Chrome installed on your machine.

```bash
git clone https://github.com/Brun0Sant0s/myCV.git
cd myCV
npm install
npm start
```

| Command | What it does |
| --- | --- |
| `npm start` | Development server at http://localhost:3000/myCV/ |
| `npm run lint` | ESLint over `src/` |
| `npm run format` | Prettier over the source files |
| `npm test` | Builds the site and runs the Playwright checks in `tests/` (uses the installed Chrome) |
| `npm run deploy` | Lint, build and test, then publish `build/` to the `gh-pages` branch |

#### Where things are

```
src/
  App.jsx               the page, section by section
  components/
    layout/             tab bar (EditorNav) and the big section titles
    sections/           Hero, About, Experience (+ experience/), Projects, Certifications, Contacts
    ui/                 small shared pieces (tech badges, carousel controls)
  hooks/                autoplay, scroll reveal, media queries
  data/                 content in English: projects, timeline, courses
  i18n/                 interface texts (strings.js) and the Portuguese content (data.js)
  assets/               photos, project logos and screenshots (assets/projects/media)
public/                 favicons, social image, CV and certificate PDFs
tests/                  Playwright checks run before each deploy
docs/readme/            images of this README
```

#### Editing content

- **Projects, timeline, courses:** edit the English text in `src/data/*.json`, then the Portuguese one in `src/i18n/data.js`. It uses the same `id`, so a missing translation shows in English, with a warning in the console while developing.
- **Screenshots:** add a `.jpg` to `src/assets/projects/media/` and reference its file name (without the extension) in the project's `media.items`.
- **Interface texts** (buttons, titles, labels): `src/i18n/strings.js`, both languages side by side.
- **CV:** replace `public/documents/CV_BRUNO_EN.pdf` and `CV_BRUNO_PT.pdf`.

<br>

<p align="center"><sub>Designed and built by <a href="https://github.com/Brun0Sant0s">Bruno Santos</a> · <a href="https://www.linkedin.com/in/bruno-santos-a8560221a/">LinkedIn</a></sub></p>
