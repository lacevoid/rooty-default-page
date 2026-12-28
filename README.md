# rooty-default-page

Default landing page for `rooty.id` hostnames that do not have a real service yet. A visitor who arrives at an unmatched address sees an absurd greeting and the hostname they opened. There is nothing behind the address, and the page says so plainly.

Live at https://rooty.id (and any `*.rooty.id` subdomain).

## What it does

- Shows the visitor hostname, set client side on mount. Nothing leaves the browser.
- Greets with one line picked from a fixed pool of 100 absurd greetings in `src/lib/greetings.ts`.
- Clicking anywhere on the page shuffles to a different greeting. The greeting block animates its height so the rest of the page does not jump.
- No backend, database, cookies, analytics, or environment variables.

## Stack

- SvelteKit 3 with Svelte 5 (runes), TypeScript, Vite 8
- Prerendered static output via `@sveltejs/adapter-static`, single route
- Plain CSS in `src/app.css`, no Tailwind and no webfonts
- Node 22 and npm

Exact versions are in `package.json`.

## Develop

```sh
npm install
npm run dev
npm run check
npm run build
```

`npm run build` writes the static site to `build/`.

## Layout

```
src/lib/greetings.ts     the 100 greetings
src/routes/+page.svelte  page and shuffle interaction
src/routes/+layout.ts    prerender flag
src/app.css              design tokens and layout
```

## Specification

`MASTER_BUILD_SPECIFICATION.md` in this repository is the source of truth for purpose, design decisions, accessibility targets, and build constraints.

## Deployment

Built in the workshop container and served as static files by nginx. Production hostnames are routed through the Cloudflare Tunnel `s1.rooty.id` to the nginx catch-all for `rooty.id` and `*.rooty.id`.
