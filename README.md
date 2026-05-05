# qa-practice-remix

A viiibin **practice repo**. Bare Remix v2 + Vite + TypeScript scaffold paired
with a [`SPEC.md`](./SPEC.md) describing exactly what the agent should build.

## Use it

1. Open viiibin → New Project → Import from GitHub
2. Paste: `https://github.com/iii-Partners/qa-practice-remix`
3. Once the workspace loads, ask the agent: **"Read SPEC.md and build it."**
4. Watch the preview update with the implemented feature.

## What you get

- Remix v2 (latest 2.17.x) + Vite + React 18 + TypeScript
- Dev server bound to `0.0.0.0:3000` (so viiibin's preview proxy finds it)
- A clean `app/routes/_index.tsx` — empty `<main />`, no demo content
- A standard `SPEC.md` with strict, parseable acceptance criteria

## Why Remix v2 (not React Router 7)?

Remix v2 has been upstreamed into React Router 7 and is in maintenance mode.
We pin to Remix v2 here for two reasons:

1. **Platform compatibility.** viiibin's framework detector recognises
   `@remix-run/dev` (the Remix v2 plugin); React Router 7 uses
   `@react-router/dev` and would currently fall through to the generic
   Vite path.
2. **What the upstream `create-remix` CLI publishes.** The
   `remix-run/examples/__template` repo (used as the source for this
   scaffold) is still the official Remix v2 starting point.

When viiibin adds React Router 7 detection, this repo will either bump to
RR7 framework mode or a sibling `qa-practice-react-router` repo will be
created.

## Why "practice"?

This repo is part of viiibin's framework validation matrix
([milestone M57](https://github.com/iii-Partners/viiibin/milestone/103)).
The same SPEC across nine framework variants — React, Next.js, Astro, Vue,
Nuxt, Svelte/Kit, Remix, Angular — proves the platform handles each one
end-to-end. The repos are also a clean starting point for anyone evaluating
viiibin.

## Local sanity check

```bash
npm install
npm run dev    # http://localhost:3000
npm run build  # → build/client/ + build/server/
```

## Framework notes

- Remix v2's Vite integration is a Vite plugin, so the `vite.config.ts`
  triggers viiibin's vite-aware prep path.
- Routes live in `app/routes/`. `_index.tsx` maps to `/`.
- Use loaders/actions for server-side data; mark client-only logic with
  `useEffect` or split into `*.client.tsx` files.

## License

MIT — see [LICENSE](./LICENSE).
