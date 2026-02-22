# HAHA.AI — Project Overview

## Description
Credit-based AI image generation web app with Stripe payments, glassmorphism dark UI, and freemium model.

## Stack
- **Frontend**: React + Vite + TypeScript, TanStack Query, Framer Motion, shadcn/ui, Tailwind CSS
- **Backend**: Express.js + TypeScript, Drizzle ORM, PostgreSQL
- **Auth**: Replit Auth (session-based)
- **Payments**: Stripe (Apple Pay / Google Pay via Payment Request API, Checkout fallback)
- **AI**: Google Gemini API (image generation)

## Key Features
- **Splash screen**: 3-phase animated intro (appear → hold → vortex) with Web Audio API sounds (whoosh + bubble pops). No crystal sound on intro; crystal shimmer fires only on plan card click.
- **Freemium**: 2 free credits on signup. X dismiss button on Pro screen visible only while credits > 0. When credits hit 0, Pro screen becomes mandatory.
- **Plans**: Starter €6.99 (5cr), Prank Master €14.99 (15cr), Legendary €29.99 (40cr) — each card directly triggers Apple/Google Pay or Checkout fallback.
- **User IDs**: Each user gets a unique `HAHA-XXXX` format display ID (e.g. HAHA-7328), shown in the app header.
- **Admin Panel**: Secret route `/admin-panel` protected by `ADMIN_PASSWORD` env var. Lists all users, allows adding credits by HAHA display ID.

## Environment Variables (Secrets)
- `GEMINI_API_KEY` — Google Gemini for image generation
- `STRIPE_SECRET_KEY` — Stripe backend
- `STRIPE_PUBLISHABLE_KEY` — Stripe frontend (enables native Apple/Google Pay; falls back to Checkout without it)
- `STRIPE_WEBHOOK_SECRET` — Stripe webhook verification
- `SESSION_SECRET` — Express session signing
- `ADMIN_PASSWORD` — Password for /admin-panel

## File Structure
```
client/src/
  pages/
    home.tsx          — Main app page (generator + gallery)
    admin.tsx         — Password-protected admin panel
  components/
    splash-screen.tsx — 3D animated intro with Web Audio
    unlock-pro.tsx    — Pro upgrade screen with per-plan payments
  hooks/
    use-auth.ts       — Replit Auth hook
server/
  routes.ts           — API routes (images, Stripe, admin)
  storage.ts          — DB operations (Drizzle)
  db.ts               — PostgreSQL connection
shared/
  schema.ts           — Drizzle ORM schema (users, images, sessions)
  models/auth.ts      — Replit Auth User type (includes displayId, credits)
  routes.ts           — Shared API route definitions
```

## Database Schema
- `users`: id (varchar UUID), display_id (varchar unique, e.g. HAHA-7328), email, first_name, last_name, profile_image_url, credits (default 2), stripe_customer_id, subscription_status, timestamps
- `images`: id (serial), userId, prompt, image_url, created_at
- `sessions`: Replit Auth sessions table

## Admin Panel Usage
Navigate to `/admin-panel`, enter the admin password, then use HAHA-XXXX ID to add credits to any user.
