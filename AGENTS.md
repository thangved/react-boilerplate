# AGENTS.md

React SPA boilerplate: React 19 + TypeScript, Vite 8, Redux Toolkit, TanStack Query, Axios, React Router 7, Tailwind CSS 4, SCSS modules, PWA, i18n (en/vi).

## Commands

| Command                       | Purpose                                                                                                                       |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `npm i`                       | Install deps. `package-lock.json` is gitignored and CI/Docker both use plain `npm i`, so a fresh resolve must always succeed. |
| `npm run dev`                 | Vite dev server.                                                                                                              |
| `npm run build`               | `tsc && vite build` (type-check is part of the build).                                                                        |
| `npm run lint`                | ESLint flat config, `--max-warnings 0`.                                                                                       |
| `npm test`                    | `vitest` (watch mode locally). Use `npx vitest run` for a one-shot run.                                                       |
| `npm run coverage`            | `vitest run --coverage`.                                                                                                      |
| `npm run knip`                | Unused files/exports/deps.                                                                                                    |
| `npm run generate-pwa-assets` | Regenerate PWA icons from `public/logo.svg`.                                                                                  |
| `npm start`                   | `vite preview` of `dist/`.                                                                                                    |

Node version comes from `.nvmrc` (26.x). Docker builds with `node:26` and serves via nginx.

## Dependency constraints (do not break these)

- `typescript` must stay on `^6.0.3`. `@typescript-eslint` 8.x only supports `<6.1.0`; TypeScript 7 will cause `npm i` to fail with ERESOLVE.
- `@tailwindcss/vite` and `tailwindcss` must stay `>=4.3.5` while on Vite 8 (older Tailwind vite plugins peer-cap at Vite 7).
- `vite-plugin-optimize-css-modules` must stay `>=1.4.0` for Vite 8 support.
- Before bumping any peer-dependent package, verify its `peerDependencies` range covers the installed Vite/ESLint/TypeScript majors.

## Architecture

- Entry: `src/main.tsx` wraps the router with `I18nextProvider` → `QueryClientProvider` → Redux `Provider`.
- Path alias: `@/*` → `src/*` (configured in both `vite.config.ts` and `tsconfig.json`). Use it for all internal imports.
- Routing: `src/router/index.ts` defines `/user` and `/admin` branches; route modules lazy-load layouts/pages via `Component: lazy(() => import(...))`. Add new routes in `src/router/admin.ts` or `src/router/user.ts`.
- Layouts: `src/layouts/{default,user,admin}` render `<Outlet />` inside `<Suspense>`; `default` additionally gates rendering on a logged-in user from the Redux store.
- Global state: Redux Toolkit slices in `src/store/` (registered in `src/store/index.ts`). Use the typed hooks `useAppSelector` / `useAppDispatch` from `@/hooks`, never raw `useSelector`/`useDispatch`.
- Server state: TanStack Query via the shared `queryClient` in `src/store/queryClient.ts`.
- HTTP: `src/services/base.service.ts` creates an axios client with `baseURL: /api/<resource>`, injects the bearer token, and unwraps `res.data` / throws `error.response.data`. Extend `CrudService<T>` for standard CRUD endpoints.
- Auth token: `TokenService` persists it in localStorage under `app:token:access`.
- Types: models extend `Base` (`id`, `createdAt`, `updatedAt`) in `src/types/`; use `BaseInput<T>` / `BaseUpdate<T>` for write payloads.
- i18n: YAML resources in `locales/<lang>/translation/*.yml`, loaded at build time through `virtual:i18next-loader`. Add new keys to both `en` and `vi`.
- Styling: Tailwind 4 is imported in `src/global.css` (linked from `index.html`); base styles live in `src/index.css` (imported from `main.tsx`). Component styles are SCSS modules (`*.module.scss`) merged with `clsx`.
- Images: imported through `vite-imagetools` (webp by default).
- PWA: configured in `vite.config.ts` (`VitePWA`, `selfDestroying: true`); icons served from `public/`.

## Conventions

- Commits follow Conventional Commits (commitlint + husky `commit-msg` hook).
- Pre-commit runs lint-staged: `eslint --fix` on ts/tsx, `prettier --write` on ts/tsx/css/scss/json/md.
- Prettier: 120 columns, `organize-imports`, `packagejson` and `tailwindcss` plugins.
- Components: one folder per component with `PascalCase.tsx`, `PascalCase.module.scss`, and an `index.ts` barrel; default export.
- Pages/layouts are default-exported function components.
- Tests are colocated as `*.spec.ts(x)` using Vitest (import `describe`/`it`/`expect` explicitly; no globals).

## Workflow rules

- Do not run build, test, lint, dev server, install, or git commands unless explicitly requested; after editing files, report the change and propose verification instead.
- CI (`.github/workflows/ci.yml`) runs only `npm run build` and `npm test`; lint is not CI-gated.
