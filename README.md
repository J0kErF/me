# Portfolio website

The source of a personal portfolio site (mryosef.com): a single page built with Next.js.

## Features
- Sections: hero, ledger, about, projects, PyMaster, Arraba Hackathon and contact.
- Navigation bar, footer and motion effects.
- Page metadata, Open Graph image, generated icons and JSON-LD structured data.
- Latin, Arabic and Hebrew fonts (IBM Plex).
- Downloadable CV in `public/`.

## Tech stack
- Next.js 15, React 19, TypeScript 5
- Tailwind CSS 4, Framer Motion 12, lucide-react

## Getting started
```bash
npm install
npm run dev     # http://localhost:3000
npm run build
npm start
```

No environment variables are needed.

## Project structure
```
app/                   layout, page, icons, Open Graph image
components/sections/   page sections
components/custom/     navbar, footer, motion helpers
lib/                   motion and utility helpers
public/                static files
```

## Status
Complete static site. Text content is written directly in the section components.
