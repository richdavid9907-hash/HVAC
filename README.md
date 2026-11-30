# NorthPeak Heating & Cooling — Vite React website

A responsive HVAC contractor landing-page starter built with React, Vite, TypeScript, Lucide icons and CSS animations.


## Run locally
1. Install Node.js (LTS).
2. In the project folder, run `npm install`.
3. Run `npm run dev` to preview.
4. Run `npm run build` to create the production build in `dist/`.

## Deploy to Cloudflare Pages
- Framework preset: Vite
- Build command: `npm run build`
- Build output directory: `dist`
- Root directory: `/`

## Before publishing — customize these placeholders
- Replace `NorthPeak` in `src/App.tsx` with your actual company name.
- Replace phone number and `PHONE_LINK`.
- Replace `hello@yourcompany.com` in the form with your business email.
- Replace sample service cities/areas.
- Replace sample years, review rating and testimonial text with verified business information.
- Update FAQ responses to reflect your actual policies and services.
- Add actual company logo and service imagery if available.
- If you use Supabase or another backend, configure its credentials securely in Cloudflare environment variables. Do not publish private keys in GitHub.

The estimate form currently opens the visitor's email app (mailto) and does not store submissions. For a production lead form, connect it to a CRM, secure serverless endpoint, or form provider.
