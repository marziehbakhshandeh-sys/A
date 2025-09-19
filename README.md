# Aegis OT Security — Vercel Ready

Vite + React + Tailwind landing page pre-configured for Vercel.

## Local
```bash
npm install
npm run dev
```

## Deploy on Vercel
- Push to GitHub, then **Import Project** on Vercel.
- Build command: `npm run build`
- Output: `dist`
- Add your domain `aegissec.net` under **Settings → Domains** and follow DNS prompts.

## Contact Form
In `src/App.jsx`, replace:
```html
<form action="https://formspree.io/f/yourFormId" method="POST">
```
with your Formspree endpoint (or ask me to switch to a Vercel serverless function).

_Last generated: 2025-09-19_
