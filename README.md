
# Patton Heavy Duty — Next.js Site

## Quick start
1. Install: `npm install`
2. Run dev: `npm run dev` (http://localhost:3000)
3. Build for prod: `npm run build && npm start`

## Images
Place your images in `public/uploads/` with the filenames used in `app/page.tsx`. Replace the placeholders by uploading your real photos to that folder.

## Quote API
POST `/api/quote` with form fields. Wire this to email/SMS by editing `app/api/quote/route.ts`. Suggested providers:
- Email: SendGrid/Mailgun (use API keys via environment variables)
- SMS: Twilio

## Deploy
- **Vercel (recommended):** import the repo; Framework preset: Next.js; then set the project build command automatically.
- **Netlify/Render:** use Next.js adapter defaults.

