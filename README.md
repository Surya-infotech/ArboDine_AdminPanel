# ArboDine Super Admin Panel (`arbodineadminpanel`)

SaaS system administration portal for **ArboDine**, built with React 18, Vite, Material UI, Recharts, and Firebase Cloud Messaging.

## Overview
- **Package:** `arbodineadminpanel` (`v1.0.0`)
- **Production Domain:** `https://arbo-9f4k2x.arbodine.com`
- **Dev Server Port:** `3100` (configured in `vite.config.js`, with `/media-proxy` proxying `arbodine-images.s3.ap-south-1.amazonaws.com`)

## Installation
```bash
npm install
```

## Environment Variables (`.env`)
- `VITE_BACKEND_URL` — Backend API base URL (`http://localhost:8081` or `https://backend.arbodine.com`)
- `VITE_URL` — Admin panel URL (`http://localhost:3100` or `https://arbo-9f4k2x.arbodine.com`)
- `VITE_HOME_URL` — Public landing page URL (`http://localhost:5173` or `https://arbodine.com`)
- `VITE_WEBSITE_DOMAIN` — Storefront base domain (`arbodine.website` locally or `arbodine.com` in production)
- `VITE_AdminTOKEN_NAME` — Admin auth token key (`arbodineadmin_token`)
- `VITE_S3_MEDIA_PROXY` — Dev media proxy path (`/media-proxy`)
- `VITE_FIREBASE_VAPID_KEY` — Firebase Web Push VAPID public key (`arbordy-business-solutions`)

## Scripts
- `npm run dev` — Start Vite development server on port `3100`
- `npm run build` — Build production bundle into `dist/`
- `npm run lint` — Run ESLint
- `npm run preview` — Preview production build locally
