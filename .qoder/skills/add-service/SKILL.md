---
name: add-service
description: Add typed API access to this boilerplate: model types extending Base, a CrudService subclass targeting /api/<resource>, a barrel export, and optional TanStack Query hooks. Use when asked to call a new backend resource, add CRUD endpoints, or wire an API into React Query.
---

# Add Service

## Overview

HTTP access uses Axios through `BaseService`/`CrudService` in `src/services/`. `BaseService` creates a client with `baseURL: /api/<resource>`, injects `Authorization: Bearer <token>` from `TokenService` (localStorage `app:token:access`), unwraps `res.data`, and throws `error.response.data` on failure. Do not add `.then(r => r.data)` yourself.

## Workflow

1. Add model types in `src/types/<model>.ts`, extending `Base`:

```ts
import { Base, BaseInput } from "./base";

export type Thing = Base & {
  name: string;
};

export type ThingInput = BaseInput<Thing>;
```

2. Create `src/services/thing.service.ts`:

```ts
import type { Thing } from "@/types/thing";
import { CrudService } from "./crud.service";

class ThingService extends CrudService<Thing> {
  constructor() {
    super("things");
  }

  search(keyword: string): Promise<Thing[]> {
    return this.client.get("", { params: { q: keyword } });
  }
}

export const thingService = new ThingService();
```

`CrudService<T>` already provides `create(BaseInput<T>)`, `getAll()`, `get(id)`, `update(id, BaseUpdate<T>)`, and `delete(id)`.

3. Export it from the barrel `src/services/index.ts`:

```ts
export * from "./thing.service";
```

4. Optionally add TanStack Query hooks (colocate in `src/services/thing.service.ts`, or only the hooks in `src/hooks/` if you prefer):

```ts
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";

export const thingKeys = {
  all: ["things"] as const,
  detail: (id: string) => [...thingKeys.all, id] as const,
};

export function useThings() {
  return useQuery({ queryKey: thingKeys.all, queryFn: () => thingService.getAll() });
}

export function useCreateThing() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (input: ThingInput) => thingService.create(input),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: thingKeys.all }),
  });
}
```

## Rules

- Resource path passed to `super(...)` is the URL after `/api/`, e.g. `super("things")` → `/api/things`.
- Use `import type` for types and keep the `@/` alias for cross-folder imports.
- `Base` fields (`id`, `createdAt`, `updatedAt`) are server-managed; write payloads use `BaseInput<T>`/`BaseUpdate<T>`.
- Errors thrown are the API error body (`error.response.data`) or the Axios error when there is no response; handle them in the hook/component, not in the service.
- One service instance per resource (`export const thingService = new ThingService()`), imported directly.
- Server state lives in TanStack Query. Do not copy fetched data into Redux.
- If endpoints need auth-free or custom axios behavior, extend `BaseService` instead of `CrudService`.

## Checklist

- [ ] Types extend `Base`, inputs use `BaseInput`
- [ ] Service extends `CrudService` (or `BaseService`) and is exported from `src/services/index.ts`
- [ ] Query keys are stable and included in `invalidateQueries` after mutations
- [ ] No unused imports (lint runs with `--max-warnings 0`)
