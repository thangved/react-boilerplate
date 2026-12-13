---
name: add-page
description: Scaffold a new page in this React + Vite boilerplate with a lazy-loaded route under the /user or /admin branch, a default-exported page component, optional SCSS module, and i18n keys in locales/en and locales/vi. Use when asked to add a screen, view, or route, e.g. "add a settings page under /user" or "create an admin dashboard".
---

# Add Page

## Overview

Every page lives in `src/pages/<section>/` and is lazy-loaded from `src/router/<section>.ts`, nested under the matching layout (`src/layouts/<section>/index.tsx`). Sections are `user` and `admin`; both are wrapped by `DefaultLayout` in `src/router/index.ts`.

## Workflow

1. Decide the section (`user` or `admin`) and the URL segment (kebab-case), e.g. `/user/settings` → section `user`, segment `settings`.
2. Create the page file. Use a flat file for a single-screen page, or a folder with `index.tsx` when the page has multiple files:
   - `src/pages/user/settings.tsx` (default) or `src/pages/user/settings/index.tsx`
   - Colocate `settings.module.scss` only if the page needs local styles.
3. Add the route in `src/router/user.ts` or `src/router/admin.ts` as a sibling of the existing `path: ""` child. The route path is relative to the layout (`/user` or `/admin`):

```ts
{
  path: "settings",
  Component: lazy(() => import("@/pages/user/settings")),
},
```

4. Add i18n keys (see below) and use them in the page.
5. If the parent layout uses `<Suspense>`/loaders, no extra wiring is needed — lazy routes are already supported.

## Page template

```tsx
import { useTranslation } from "react-i18next";
import styles from "./settings.module.scss";

export default function SettingsPage() {
  const { t } = useTranslation();

  return (
    <main className={styles.page}>
      <h1>{t("settings.title")}</h1>
    </main>
  );
}
```

Notes:

- Default-export the component and name it `<Name>Page` (`SettingsPage`), matching the existing `UserIndexPage`/`AdminIndexPage`.
- Import internal modules through the `@/` alias, never relative paths across folders.
- Prefer Tailwind utilities for layout; use `*.module.scss` for component-specific rules.
- `DefaultLayout` renders nothing but the loader while the Redux `user` slice is `null`. A new page only shows once `state.user` is set — this is expected.

## i18n

Add one YAML file per page to both languages so keys do not collide:

- `locales/en/translation/settings.yml`
- `locales/vi/translation/settings.yml`

```yaml
# locales/en/translation/settings.yml
settings:
  title: Settings
```

```yaml
# locales/vi/translation/settings.yml
settings:
  title: Cài đặt
```

With `namespaceResolution: "relativePath"`, file contents merge under the `translation` namespace, so access with `t("settings.title")` (no namespace prefix needed).

## Checklist

- [ ] Route added in the correct `src/router/{user,admin}.ts` children array
- [ ] Page default-exports `<Name>Page`
- [ ] Lazy import path resolves (`@/pages/<section>/<segment>`)
- [ ] Keys added to both `locales/en` and `locales/vi`
- [ ] No unused imports (lint runs with `--max-warnings 0`)
