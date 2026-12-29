# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

Code Arena: the React frontend of a game where 2-5 friends race to solve LeetCode problems, kept as a sample project. No backend ships in this repo. Live at https://sagargupta.online/code-arena/, where GitHub sign-in does not work and `/demo` plays a full match against bots on an in-browser server.

## Run and check

```
cd frontend
pnpm install
pnpm dev
pnpm lint
pnpm test
pnpm build
```

`pnpm screenshots` rewrites the README screenshots and needs `pnpm build` and then `pnpm preview` running.

## Not visible in the code

- GitHub Pages deploys on a push to `main` that touches `frontend/` or the deploy workflow.
- The deploy workflow builds with `VITE_API_URL` and `VITE_WS_URL` set to a Render host that answers 503 (checked 2026-12-29), which is why sign-in fails there.
- `typescript` is aliased to `@typescript/typescript6` because typescript-eslint supports only versions below 6.1 (checked 2026-12-29); `@typescript/native` is TS 7 and provides the `tsc` that `pnpm build` runs. Drop the alias once typescript-eslint supports TS 7.
- The backend contract the UI was built against (events, scoring, time limits) is in `docs/superpowers/specs/2026-04-03-code-arena-design.md`. Its auth section is out of date: the UI uses GitHub OAuth (`/api/auth/github/login` and `/callback`, see `frontend/src/services/api.ts`), then a Bearer JWT for REST and `?token=` on the WebSocket (README). `DemoRoom` in `frontend/src/demo/` plays the server's half, so a protocol change goes into it too.

## Rules here

- Keep a file to about 150 lines; split it when it grows past that.
- One React component per file.
- Tailwind only, no inline styles for layout.