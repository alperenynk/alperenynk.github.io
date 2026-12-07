# 👋 Alperen Yanık | Portfolio

**Personal portfolio and CV site of an Information Systems Engineer: bilingual (EN / TR), dark and light themes, built with React and TypeScript.**

🔗 **Live:** [alperenynk.github.io](https://alperenynk.github.io)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-222?logo=github&logoColor=white)

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/hero-dark.png" width="420" alt="Hero, dark theme"><br><sub><b>Hero (dark)</b></sub></td>
    <td align="center"><img src="docs/screenshots/hero-light.png" width="420" alt="Hero, light theme"><br><sub><b>Hero (light)</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/experience.png" width="420" alt="Experience"><br><sub><b>Experience</b></sub></td>
    <td align="center"><img src="docs/screenshots/projects.png" width="420" alt="Projects"><br><sub><b>Projects</b></sub></td>
  </tr>
</table>

<p align="center"><img src="docs/screenshots/mobile.png" width="220" alt="Mobile view"><br><sub><b>Mobile</b></sub></p>

## ✨ Features

- **Bilingual**: English by default, Turkish on demand. The choice is saved only when the visitor switches language, so it is remembered on the next visit
- **Themes**: dark and light, follows the system setting first, saved after a manual switch, no flash on load
- **Sections**: about, experience, projects, skills, education, awards and contact
- **CV download**: serves the PDF that matches the selected language
- **Details**: animated typewriter hero, tech marquee, glow cards, scroll-reveal sections, floating avatar that points to the current section
- **Responsive**: works from phones to wide desktops
- **Content in one file**: all text for both languages lives in `src/content.ts`

## 🧱 Tech stack

| Layer | Tools |
| --- | --- |
| UI | React 18, TypeScript 5, plain CSS (custom properties for theming) |
| Build | Vite 5, `@vitejs/plugin-react` |
| Deploy | GitHub Actions to GitHub Pages |

## 🚀 Getting started

Requires Node.js 20 or newer.

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check + production build into dist/
npm run preview    # serve the production build locally
```

## ✏️ Customizing

- **Text and links**: edit `src/content.ts` (both `en` and `tr`)
- **CV files**: replace `public/cv-en.pdf` and `public/cv-tr.pdf`
- **Photos and icons**: `public/`
- **Colors and layout**: `src/styles.css`

## 🗂️ Project structure

```
├── .github/workflows/deploy.yml   # build and publish to GitHub Pages
├── public/                        # avatar images, favicons, CV PDFs
├── docs/screenshots/              # README images
├── src/
│   ├── components/                # Avatar, FloatingAvatar, GlowCard, Typewriter
│   ├── App.tsx                    # page layout and sections
│   ├── content.ts                 # all EN / TR content
│   ├── hooks.ts                   # useTheme, useLang, useReveal
│   └── styles.css
└── vite.config.ts
```

## 🌐 Deployment

Every push to `main` builds the site and publishes it through GitHub Pages. In the repository, set **Settings → Pages → Source** to **GitHub Actions**. The repo should be named `<username>.github.io` for the root URL.

## 📄 License

All rights reserved for personal content (text, photos, CV). The code structure may be used as inspiration.
