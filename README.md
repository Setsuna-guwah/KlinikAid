# KlinikAid — Web Portal

**An AI-Assisted Web Platform for Automated Inquiry and Record Management**
Capstone project by **Healthioneers** · Client: **Bloodcare Medical Laboratory**, Rodriguez, Rizal

KlinikAid is a multi-role clinic management web portal. It handles patient queue management, document validation, departmental record entry, descriptive analytics, and a RAG-grounded AI chatbot for clinic inquiries. It was built for the staff and patients of a DOH-licensed diagnostic laboratory.

**Status: in production** at [klinik-aid.vercel.app](https://klinik-aid.vercel.app). Feature development is complete. Ongoing work is limited to fixes, performance and hardening.

> This repository contains the **web portal** and the Supabase Edge Functions the mobile app calls (`supabase/functions/`). The companion mobile app (OCR scanning, patient mobile client) is maintained separately.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router), React 19, TypeScript (strict) |
| Styling | Tailwind CSS v3, shadcn-style components on `@base-ui/react` |
| Database | Supabase PostgreSQL + pgvector, Row Level Security on every table |
| Auth | Supabase Auth (TOTP MFA) |
| Storage | Supabase Storage (private bucket) |
| AI | Google Gemini 2.5 Flash (chatbot + extraction), `gemini-embedding-001` (768-dim embeddings) |
| Charts | Recharts |
| Testing | Vitest, Playwright, live RLS posture checks |
| Deployment | Vercel; CI on GitHub Actions |

---

## User Roles

KlinikAid serves five roles, each with enforced access boundaries: **Admin** (full oversight), **Receptionist** (queue & document review), **Department Staff** (own department records), **Medical Specialist** (read-only analytics), and **Patient** (own dashboard, chatbot, submissions). Permissions resolve through `role_id` → `role_permissions`. See [ROLES_AND_ROUTES](./documentation/ROLES_AND_ROUTES.md).

---

## Quick Start

**Prerequisites:** Node.js 20.19+ (CI runs Node 22), npm, a Supabase project, a Gemini API key.

```bash
git clone https://github.com/Setsuna-guwah/KlinikAid.git
cd KlinikAid
npm ci
cp .env.example .env.local   # then fill in your own values; never commit this file
```

**Database**
- **Fresh Supabase project:** run `src/lib/db/schema.sql` once in the SQL editor or with `psql`. It is the current schema through migration 48, so do not replay the migrations on top of it. See [database setup](documentation/DATABASE.md#database-setup).
- **Existing database:** apply, in order, only the `migration_N.sql` files newer than your recorded migration history.

```bash
npm run dev      # http://localhost:3000
npm run build    # production build
npm run start    # serve the production build
```

---

## Checks

| Task | Command |
|---|---|
| Everything CI runs (typecheck, lint, tests, build, browser checks) | `npm run verify` |
| Typecheck | `npm run typecheck` |
| Lint | `npm run lint` |
| Unit + config tests | `npm test` |
| Browser checks (after a build) | `npm run test:browser` |
| Live RLS posture against your project | `npm run test:rls` |

Every PR to `master` runs `npm run verify` in GitHub Actions, and the `Merge readiness` check gates the merge. Details are in [VERIFICATION.md](./documentation/VERIFICATION.md).

---

## Documentation

- [documentation/README](./documentation/README.md): setup and environment variable reference
- [ARCHITECTURE](./documentation/ARCHITECTURE.md): route groups, role gate, RAG flow
- [DATABASE](./documentation/DATABASE.md): schema, migrations, RPCs, RLS
- [ROLES_AND_ROUTES](./documentation/ROLES_AND_ROUTES.md): RBAC reference
- [CONVENTIONS](./documentation/CONVENTIONS.md): coding standards and known limitations
- [RAG_CONTENT_GUIDELINES](./documentation/RAG_CONTENT_GUIDELINES.md): writing chatbot knowledge-base documents
- [VERIFICATION](./documentation/VERIFICATION.md): PR checks and CI
- [AGENTS](./AGENTS.md): notes for contributors and coding agents
- [supabase/functions/chat](./supabase/functions/chat/README.md): mobile chatbot Edge Function (kept in sync with `/api/chat`)
- [tools/perf](./tools/perf/README.md): user-action performance benchmark

---

## License

No open-source license is granted. This is an academic capstone project, deployed for its client, Bloodcare Medical Laboratory.
