# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault is a web platform for playing retro-style games online and competing for high scores. UI copy and domain naming are in **Spanish** (e.g. `biblioteca`, `salon`, `reproductor`); keep that convention.

The repo follows **Spec Driven Design** using the `/spec` and `/spec-impl` skills from `Klerith/fernando-skills` (install with `npx skills@latest add Klerith/fernando-skills`). Write a spec before implementing a feature.

## Commands

```bash
npm run dev     # next dev (Turbopack)
npm run build   # next build
npm run start   # serve production build
npm run lint    # eslint (flat config: next core-web-vitals + typescript)
```

There is no test runner configured yet.

## Stack and config notes

- Next.js 16.5 (App Router, `app/`), React 19.3, TypeScript strict, Tailwind CSS v4.
- This Next.js version differs from training data — read the relevant guide in `node_modules/next/dist/docs/` before writing Next.js code (see AGENTS.md).
- `next.config.ts` enables `cacheComponents` and `partialPrefetching`, so data fetching/caching follows the Cache Components model (`"use cache"`, `cacheLife`, `cacheTag`, Suspense boundaries for dynamic data). Check `node_modules/next/dist/docs/app/api-reference/config/next-config-js/cacheComponents.md`.
- Tailwind v4 is wired through a Turbopack loader rule (`@tailwindcss/turbopack`) on `*.css` in `next.config.ts`, not PostCSS. Theme tokens live in `app/globals.css` via `@theme inline`.
- Page/layout props use the global generated types (e.g. `LayoutProps<"/">`, `PageProps<...>`).
- Path alias: `@/*` → repo root.

## skills
usa siempre /frontend-design para hacer interfaces de usuario

## Design reference: `references/templates/`

The global theme is already ported: `app/arcade-vault.css` is a 1:1 copy of `styles.css` (inside `@layer components`, `#root` → `.av-app`), fonts load via `next/font` in `app/fonts.ts`, and `app/globals.css` exposes the tokens as Tailwind utilities (`bg-bg-2`, `text-cyan`, `font-pixel`, `border-line`…). `app/layout.tsx` renders the `.av-bg` / `.av-noise` background layers. Reuse the template's class names (`btn`, `card`, `chip`, `cover-*`, `crt`, `modal`…) when porting screens. The screens themselves are not ported yet.

The target UI is a standalone React 18 + Babel-in-browser prototype in `references/templates/` (open `Arcade Vault.html`). It is a **reference to port**, not code to import:

- `app.jsx` — hash-based router with screens: `biblioteca` (game library), `detalle` (game detail), `player` (game player + score submission), `auth` (login), `salon` (hall of fame / leaderboard). User and scores are persisted in `localStorage` (`av_user`, `av_scores`) — placeholders for a real backend.
- `data.jsx` — mock data: `GAMES` (id, title, short/long description, category, cover class, accent color, best score, plays), `CATS`, `PLAYERS`, seeded score generator.
- `reproductor.jsx` — the player currently simulates scoring with a timer; real games are not implemented yet.
- `styles.css` — the retro neon theme: CSS variables (`--bg*`, `--ink*`, `--cyan`, `--magenta`, `--yellow`, `--green`, gold/silver/bronze for rankings), fonts Press Start 2P + JetBrains Mono/Courier Prime, and CSS-drawn game covers (`cover-*` classes).
When porting, map each prototype screen to an App Router route and replace hash routing/`localStorage` with Next.js routing and server-side data.
