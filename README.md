# IDBridge

Website for **BizScore**, a hackathon concept for alternative credit scoring of micro and small businesses in Azerbaijan. The idea: use business activity that banks do not normally see to produce a 0–100 Business Stability Score.

**Live site:** https://idbridge.vercel.app

This repository contains the presentation website only. It has no backend and does not calculate real scores.

## Pages

Home, About, Services, Features, Solutions, Help, FAQ, Terms, Privacy and Cookies. The home page explains the problem, the solution, how scoring would work, a worked example and the system architecture.

## Tech stack

React 18 · React Router 6 · Vite 5 · Tailwind CSS 3

## Getting started

```bash
git clone https://github.com/nurlancoder/IDBridge.git
cd IDBridge
npm install
npm run dev
```

| Command | What it does |
|---|---|
| `npm run dev` | Development server |
| `npm run build` | Production build in `dist/` |
| `npm run preview` | Serve the production build locally |

## Project structure

```text
src/
  App.jsx         Routes
  components/     Navbar, footer and home page sections
  pages/          One file per route
vercel.json       Deployment settings
```

## License

MIT. See [LICENSE](LICENSE).
