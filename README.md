# Operations Hub: construction business platform

One centralized, owner-controlled platform for a single construction company: advertising, CRM, maps, construction projects (Builder Track), employees and permissions, reporting and a Grok-powered AI assistant.

> **Status: Phase 1 (Foundation).** The application shell, design system, navigation and all nine module pages exist. **All figures are sample data**, and every sample-backed panel is marked with a yellow-and-black *Sample data* tag. No external API is connected yet.

## Quick start

Requirements: Node.js 20.9 or newer, npm.

```bash
npm install
cp .env.example .env.local   # optional in Phase 1: nothing requires keys yet
npm run dev                  # http://localhost:3000
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server with hot reload |
| `npm run build` | Production build (includes TypeScript checking) |
| `npm start` | Serve the production build |
| `npm run typecheck` | Strict TypeScript check without building |
| `npm run lint` | ESLint (Next.js core-web-vitals + TypeScript rules) |

Deploying to Vercel: import the repository, keep the defaults (framework: Next.js) and add environment variables as each phase is connected.

## Technology

- **Next.js 16** (App Router, React Server Components) · **React 19** · **TypeScript** (strict, `noUncheckedIndexedAccess`)
- **Tailwind CSS v4** with design tokens in `src/app/globals.css`
- **shadcn/ui conventions** (`components.json`, `cn()` helper, `src/components/ui`): run `npx shadcn add <component>` to add more
- **Recharts** for charts · **lucide-react** icons · **class-variance-authority**, **clsx**, **tailwind-merge**
- Planned: **Supabase** (Postgres, Auth, Storage, RLS), **xAI Grok** (server-side gateway), **Meta / Google Ads APIs**, **Google Maps Platform**, **n8n**

## Project structure

```
src/
├─ app/
│  ├─ layout.tsx               Root HTML, Archivo font, metadata
│  ├─ globals.css              Tailwind v4 + design tokens
│  ├─ not-found.tsx
│  ├─ api/ai/chat/route.ts     AI gateway endpoint (honest 503 until Phase 3)
│  └─ (platform)/              Every module shares this layout (AppShell)
│     ├─ layout.tsx
│     ├─ page.tsx              Overview dashboard  (/)
│     ├─ ai-assistant/         /ai-assistant
│     ├─ advertising/          /advertising
│     ├─ crm/                  /crm
│     ├─ maps/                 /maps
│     ├─ projects/             /projects  (Builder Track)
│     ├─ employees/            /employees
│     ├─ reports/              /reports
│     └─ settings/             /settings
├─ components/
│  ├─ ui/                      Primitives: button, card, badge, input, table, tabs, popover, status…
│  ├─ layout/                  App shell, sidebar, top bar, command search, notifications, user menu
│  ├─ charts/                  Recharts wrappers, tooltip, legend, chart tokens
│  ├─ dashboard/               KPI strip and overview panels
│  └─ modules/<module>/        Interactive pieces of each module
├─ config/
│  ├─ modules.ts               Module registry → navigation, search, permissions
│  ├─ site.ts                  Product + company identity
│  └─ ad-guardrails.ts         Proposed AI spending rules
├─ lib/                        Formatting, permissions, CRM duplicate detection,
│                              ad metrics, project forecast, server-only env status
├─ services/ai/                AI contracts and planned tool catalogue (no fake calls)
├─ types/                      Domain and permission types
└─ data/sample/                ALL demonstration data lives here, and only here
docs/ARCHITECTURE.md           Decisions, risks and the Phase 2 plan
```

## Adding a module

1. Add the key to `MODULE_KEYS` in `src/types/permissions.ts`.
2. Add an entry to `MODULES` in `src/config/modules.ts` (label, route, icon, group, phase).
3. Create `src/app/(platform)/<route>/page.tsx`.

Navigation, the command palette (Ctrl/⌘ + K) and the permission matrix pick it up automatically.

## Sample data policy

- Sample data is only imported from `src/data/sample/`. Phone numbers use the reserved `555-01xx` range and emails use `example.com`.
- Every panel that shows sample figures carries a `<SampleTag />`; the sidebar shows **Sample mode** while `siteConfig.sampleMode` is `true`.
- Placeholders for unconnected integrations say so explicitly (`<NotConnected />`) and never simulate a live connection. The AI assistant sends messages to a real API route, which answers that Grok is not connected; no AI reply is ever invented.

## What works today vs. later

| Works now | Arrives later |
| --- | --- |
| Layout, navigation, responsive design (phone, tablet, desktop) | Sign-in, invitations, roles enforced by RLS (Phase 2) |
| Command palette, notifications menu, profile menu | Grok gateway, tool calling, saved conversations (Phase 3) |
| CRM search, filters, duplicate detection, lead detail (on sample records) | Meta and Google Ads sync, campaign publishing (Phase 4) |
| Campaign table filtering, sorting and derived metrics (CPL, CAC, ROAS) | CRM database, assignments, communication logging (Phase 5) |
| Project list, stage tracker and margin forecast | Google Maps, geocoding, routes (Phase 6) |
| Role permission matrix (default templates) | Materials, expenses, payments, documents, photos (Phase 7) |
| Live check of which integration credentials are configured (Settings) | Cross-module BI and AI recommendations (Phase 8) |
