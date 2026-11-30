# NeuralFlow — AI Workflow Automation

> Automate with neural precision. The next-generation AI automation platform. Build, deploy, and scale complex workflows with zero code and infinite possibilities.

**Live demo:** https://catmomof2.github.io/neuralflow-landing-page/

NeuralFlow is the landing page and full-stack app for NeuralFlow, an AI workflow automation platform. The site presents the product, its pricing, and a working newsletter signup and contact form backed by an Express + tRPC server and a MySQL database.

## What it does

- **Visual Workflow Builder** — build automations in four steps: Create Trigger, Add AI Action, Connect Integration, Deploy & Monitor.
- **AI actions** — apply AI to analyze, categorize, or transform data inside a workflow.
- **100+ integrations** — including Slack, Salesforce, HubSpot, Stripe, Google Sheets, and Zapier.
- **Real-time monitoring** — deploy instantly and watch executions live.
- **No-code** — drag-and-drop workflows; no programming knowledge required.
- **Security** — SOC 2 Type II compliant, end-to-end encryption, GDPR and CCPA compliant (as stated on the site).

## Pages

| Route | Page |
| ----- | ---- |
| `/` | Home — hero, interactive demo walkthrough, pricing, FAQ, testimonials, newsletter signup, contact form |
| `/features` | Full feature breakdown |
| `/404` | Not found |

## Tech stack

| Layer | Tech |
| ----- | ---- |
| Frontend | React 19, Vite 8, Tailwind CSS 4, wouter, Radix UI, Framer Motion |
| Backend | Express 5, tRPC 11, Drizzle ORM, MySQL, jose |
| Tooling | TypeScript 6, Vitest 5, pnpm 10, Prettier |
| CI / deploy | GitHub Actions — Node.js CI and Deploy to GitHub Pages |

## Project structure

```
neuralflow-landing-page/
├── client/               # React + Vite frontend
│   └── src/
│       ├── pages/        # Home.tsx, Features.tsx, NotFound.tsx
│       ├── components/   # UI components (Radix-based)
│       └── lib/          # tRPC client, utilities
├── server/               # Express + tRPC backend
│   ├── _core/            # server bootstrap, auth, tRPC setup
│   ├── routers.ts        # tRPC app router (auth, landing)
│   └── db.ts             # Drizzle + MySQL access
├── shared/               # shared constants and types
├── drizzle/              # schema and migrations
└── .github/workflows/    # Node.js CI, Deploy to GitHub Pages
```

## Getting started

Prerequisites: Node.js 20+ and pnpm 10.

```bash
pnpm install
pnpm dev      # dev server (tsx watch)
```

Build and run in production:

```bash
pnpm build    # vite build + esbuild server bundle to dist/
pnpm start    # NODE_ENV=production node dist/index.js
```

### Environment variables

| Variable | Required | Purpose |
| -------- | -------- | ------- |
| `DATABASE_URL` | No | MySQL connection string. Without it the server still runs, but newsletter signups and contact submissions are not stored. |
| `VITE_ANALYTICS_ENDPOINT` | No | Base URL of the Umami analytics instance used by the tracking snippet. |
| `VITE_ANALYTICS_WEBSITE_ID` | No | Umami website ID for the tracking snippet. |

To set up the database tables:

```bash
pnpm db:push   # drizzle-kit generate && drizzle-kit migrate
```

## Scripts

| Script | What it does |
| ------ | ------------ |
| `pnpm dev` | Start the dev server with live reload |
| `pnpm build` | Build the frontend and bundle the server |
| `pnpm start` | Run the production server |
| `pnpm check` | Typecheck (`tsc --noEmit`) |
| `pnpm test` | Run the test suite (`vitest run`) |
| `pnpm format` | Format with Prettier |
| `pnpm db:push` | Generate and apply database migrations |

## API

The backend exposes a tRPC router (`server/routers.ts`):

- `auth.me` / `auth.logout` — session user and logout (session cookie).
- `landing.subscribeNewsletter` — newsletter signup (validated email).
- `landing.submitContact` — contact form submission (name, email, company, message).
- `landing.getEmailSignups` / `landing.getContactSubmissions` — admin-only reads.

Data is stored in MySQL via Drizzle (`users`, `emailSignups`, `contactSubmissions`).

## Deployment

**GitHub Pages (static preview).** Pushing to `main` runs the Deploy to GitHub Pages workflow, which builds the static frontend (`vite build --base=/neuralflow-landing-page/`) and deploys it. Note that this is a static-only preview: the Express / tRPC backend and database do not run on Pages, so the newsletter and contact forms and sign-in will not work there.

**Full app.** Run the server for the complete experience:

```bash
pnpm build && pnpm start
```

## Tests & CI

- `pnpm test` runs the Vitest suite; `pnpm check` typechecks the project.
- Node.js CI runs the tests on every push and pull request to `main`.

## License

MIT.
