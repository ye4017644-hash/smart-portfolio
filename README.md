# Smart Portfolio — JOE.AI

A personal portfolio website for Youssef Ehab, branded **JOE.AI**. A static, single-page site that presents him as a full-stack developer and showcases his projects to potential clients.

## Features

- **Hero section** — JOE.AI branding with the tagline "Turn your idea into reality"
- **Projects grid** — 7 project cards rendered from a JavaScript data array, each with a description, tech tags, and a link
- **Interactive 3D starfield background** — 600 animated falling stars built with Three.js
- **"Joe AI" chat widget** — a rule-based assistant that answers common questions about pricing, projects, skills, and contact
- **Dark theme** — deep purple-black background with violet accents and glassmorphism project cards
- **Fully responsive**, Arabic RTL layout

## Projects showcased

1. **3D Configurator Tool** — Three.js, WebSockets, Node.js
2. **Kinoportal Platform** — JavaScript, REST API
3. **EgyptTours Web App** — Full-Stack, Web Development, UI/UX
4. **Rafiq AI Assistant** — AI Integration, Security, Tailwind
5. **Arduino Weather Station** — Arduino, C++, Hardware IoT
6. **Nuskha Ahsan Platform** — Automation, Web Tools, CSS3
7. **Nature Heroes Interactive** — Front-End, Animations, Branding

## Tech stack

- HTML5, CSS3, vanilla JavaScript (no framework)
- Three.js r128 (CDN)
- Google Fonts — Tajawal
- No build step, no backend

## Run it

Open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```

## Project structure

```
index.html
css/
  style.css
js/
  main.js         # projects data + grid rendering
  ai-chat.js      # rule-based chat widget
  three-scene.js  # 3D starfield background
```

## Notes

- The "Joe AI" chat widget is rule-based keyword matching, not a connected AI model.
- Some project links are placeholders pointing to the GitHub profile / YouTube until the live demos are published.
