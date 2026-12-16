# Mousaa: Architecture Portfolio & Lead CRM

A portfolio site for architect Mohamed Moussa with an inquiry form and an admin CRM.

![Next.js](https://img.shields.io/badge/Next.js_15-000000?logo=nextdotjs) ![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)

## Features
**Visitors:** projects, philosophy, studio process and Instagram sections, animations, project inquiry form.

**Admin:** sign-in, lead list and details, status updates, deletion, analytics.

## Architecture
```mermaid
flowchart LR
  V[Inquiry form] --> R[/api/contact/] --> N[n8n] --> S[(Supabase: mousaa_leads)]
  A[Admin CRM] -->|Auth + RLS| S
```

## Tech stack
Next.js 15, React 18, TypeScript, Tailwind CSS 3, Three.js, React Three Fiber, GSAP, Framer Motion, Lenis, Supabase, n8n.

## Project structure
```text
src/app/          site, /admin CRM, API routes
src/components/   sections and UI
supabase/         lead table migration
server/, prisma/  Express server with mock data and a Prisma schema
```

## Getting started
```bash
npm install
cp .env.example .env.local
npm run dev
```
Run the SQL in `supabase/migrations/`, then create admin users in Supabase Auth.

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Anon key |
| `N8N_WEBHOOK_URL` | Inquiry webhook (server) |
| `INSTAGRAM_ACCESS_TOKEN`, `INSTAGRAM_USER_ID` | Instagram section |

## Scripts and deployment
`npm run dev`, `build`, `start`, `lint`, `type-check`. No automated tests.

## Known limitations
- Every authenticated Supabase user can manage leads, so public sign-ups must be disabled
- No rate limiting on the inquiry form
- The n8n workflow is not included

## Author
**Omar Saro**, AI automation and full-stack developer, Egypt. [GitHub](https://github.com/omarsaro-dev)
