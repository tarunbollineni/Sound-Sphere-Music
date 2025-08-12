# SoundSphere — Modern Audio Discovery Frontend

SoundSphere is a sleek **Vite + React + TypeScript + Tailwind CSS** frontend for AI‑powered music discovery.
It’s a visual/UX refresh of the original AudioMonk project with cleaner branding, glassmorphism styling,
and a responsive layout.

> ✨ Highlights: glassy navbar, gradient background, rounded cards, and mobile‑first design.

## Preview

![Navbar & Hero](public/logo.svg)

## Tech Stack
- **Vite** for lightning‑fast dev & bundling
- **React + TypeScript** for component architecture
- **Tailwind CSS** for utility‑first modern styling

## Project Structure
```
src/
  ├─ components/
  │   ├─ Navbar.tsx           # Glassmorphic top navigation
  │   └─ ShazamRecommend.tsx  # Recommendation UI (styled card)
  ├─ App.tsx                  # Landing + feature sections
  ├─ main.tsx                 # React bootstrap
public/
  └─ logo.svg                 # Temporary logo
```
Other config: `tailwind.config.js`, `postcss.config.js`, `vite.config.ts`

## Getting Started
```bash
# 1) Install
npm install

# 2) Run dev server
npm run dev

# 3) Build for production
npm run build

# 4) Preview prod build
npm run preview
```

## Customization
- Update the brand name by editing `src/components/Navbar.tsx` and the HTML `<title>` in `index.html`.
- Swap `public/logo.svg` with your logo.
- Adjust colors by changing Tailwind classes (e.g., gradients in headings/buttons).

## Notes
This repo focuses on **frontend UX**. Wire your backend/audio intelligence endpoints inside
`ShazamRecommend.tsx` or additional components as needed.

## License
MIT
