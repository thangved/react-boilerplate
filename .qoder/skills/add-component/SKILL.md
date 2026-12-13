---
name: add-component
description: Create a reusable React component in this boilerplate following the folder + barrel + SCSS module convention (PascalCase.tsx, PascalCase.module.scss, index.ts, clsx merging). Use when asked to add a shared UI component, extract markup into a component, or create something importable from "@/components/<Name>".
---

# Add Component

## Overview

Reusable components live in `src/components/<Name>/` and are imported via `@/components/<Name>`. The canonical example is `src/components/AppLogo/`.

## Structure

```
src/components/MyComponent/
├── MyComponent.tsx
├── MyComponent.module.scss
└── index.ts
```

Omit the `.module.scss` file if the component is styled entirely with Tailwind utilities.

## Templates

`MyComponent.tsx`:

```tsx
import clsx from "clsx";
import styles from "./MyComponent.module.scss";

export type MyComponentProps = React.HTMLAttributes<HTMLDivElement>;

export default function MyComponent({ className, ...props }: MyComponentProps) {
  return <div className={clsx(styles.wrapper, className)} {...props} />;
}
```

`index.ts`:

```ts
export { default } from "./MyComponent";
```

`MyComponent.module.scss`:

```scss
.wrapper {
  display: flex;
  align-items: center;
}
```

## Rules

- Folder and file names use PascalCase; the component is a default export.
- Always accept `className` in props and merge it with `clsx(styles.<root>, className)` so callers can extend styles.
- Spread `...props` onto the root element; extend `React.HTMLAttributes<...>` (or the relevant element's props type) so standard attributes work.
- Use Tailwind utilities for layout/spacing; put complex or pseudo-element styles in the SCSS module.
- Internal imports use the `@/` alias.
- Import components through the barrel: `import MyComponent from "@/components/MyComponent";`.
- Keep components path-agnostic: no routing logic, store access, or API calls inside reusable components — accept props instead.

## Checklist

- [ ] `index.ts` barrel exists
- [ ] Default export, PascalCase name matching folder
- [ ] `className` merged via `clsx`
- [ ] No unused imports (lint runs with `--max-warnings 0`)
