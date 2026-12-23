# JATA v2

Job Application Tracker & Optimization monorepo — web app, Chrome extension (Manifest V3), and Supabase backend.

**Live app:** [jata-app.vercel.app](https://jata-app.vercel.app)

## Features

- **Browser Extension Capture (Manifest V3):** Extract job descriptions directly from job pages into your Capture Inbox.
- **Deterministic Match Scoring:** Score opportunities against stored resume versions with transparent evidence checks.
- **Application Pack Review UX:** Review tailored bullets, cover letters, and unresolved gaps before exporting.
- **DOCX / PDF Export:** Generate clean, formatted resume and cover letter exports directly from the web app.
- **Security & Observability:** Row Level Security (RLS) verified with a two-user smoke test harness; Sentry error tracking integrated.

## Tech Stack

- **Monorepo:** pnpm workspaces + Turborepo
- **Frontend (`apps/web`):** React 18, TypeScript, Vite, Tailwind CSS, Zustand, TanStack Query, shadcn/ui
- **Extension (`apps/extension`):** WebExtension Manifest V3
- **Backend (`supabase`):** PostgreSQL, Supabase Auth, Edge Functions (Deno/TypeScript)

## Local Development

### Prerequisites

- Node.js 20+
- pnpm 9+
- Supabase CLI (optional, for local DB/functions)

### Setup

```bash
git clone https://github.com/kiiromate/jata-v2.git
cd jata-v2
pnpm install
```

Copy `.env.example` to `.env` and configure your Supabase project values:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### Run

```bash
# Start web app
pnpm --filter @jata/web dev

# Build browser extension
pnpm --filter @jata/extension build
```

Load `apps/extension/dist` as an unpacked extension in Chrome to test capture locally.

### Database & Security

Apply migrations with the Supabase CLI:

```bash
supabase link --project-ref <your-project-ref>
supabase db push
```

Keep JWT verification enabled on Edge Functions in production unless a specific public webhook explicitly handles its own authentication.

## License

[MIT](LICENSE)
