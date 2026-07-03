# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project purpose

Minimal Next.js + Tailwind CSS starter, scaffolded with `create-next-app`, used purely to exercise the GitHub → Vercel deployment workflow. There is no custom application logic yet — treat it as a clean slate rather than an established codebase with conventions to preserve.

## Important: Next.js version notice

<!-- BEGIN:nextjs-agent-rules -->
This project uses Next.js 16, which has breaking changes from earlier versions — APIs, conventions, and file structure may differ from training data. Before writing Next.js code (routing, data fetching, config, etc.), check the bundled docs in `node_modules/next/dist/docs/` and heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Commands

```bash
npm run dev      # start dev server at http://localhost:3000 (Turbopack)
npm run build    # production build
npm run start    # run the production build locally
npm run lint     # eslint (flat config, eslint-config-next)
```

There is no test runner configured.

## Architecture

- **App Router** (`app/`), TypeScript, Tailwind CSS v4 (via `@tailwindcss/postcss`, configured through `app/globals.css`, not a `tailwind.config.*` file).
- `app/layout.tsx` — root layout; loads the Geist font pair and sets base `<html>/<body>` structure.
- `app/page.tsx` — the single home page (default create-next-app template content).
- Path alias `@/*` maps to the project root (see `tsconfig.json`).
- No `src/` directory — app code lives at the repo root under `app/`.

## Deployment

Intended deployment target is Vercel, connected to this GitHub repo. Pushing to the default branch (or opening a PR) is expected to trigger a Vercel build/preview — there is no custom CI/CD config in this repo beyond that.
