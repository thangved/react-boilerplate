---
name: add-redux-slice
description: Add a Redux Toolkit slice to this boilerplate with typed state and actions, register it in src/store/index.ts, and use the typed useAppSelector/useAppDispatch hooks. Use when asked to add client/global UI state (toggles, current user, filters, counters) that must be shared across components.
---

# Add Redux Slice

## Overview

Global state uses Redux Toolkit slices in `src/store/`, registered in `src/store/index.ts`. The existing `src/store/user.ts` (`userSlice`) is the reference. Server data belongs in TanStack Query, not Redux.

## Workflow

1. Create `src/store/<name>.ts`:

```ts
import { createSlice, PayloadAction } from "@reduxjs/toolkit";

export type CounterState = {
  value: number;
};

const initialState: CounterState = {
  value: 0,
};

export const counterSlice = createSlice({
  name: "counter",
  initialState,
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
    setCounter: (_state, action: PayloadAction<number>) => action.payload,
  },
});

export const { increment, setCounter } = counterSlice.actions;
```

2. Register it in `src/store/index.ts`:

```ts
import { counterSlice } from "./counter";

const store = configureStore({
  reducer: {
    [userSlice.name]: userSlice.reducer,
    [counterSlice.name]: counterSlice.reducer,
  },
});
```

3. Use it from components with the typed hooks:

```tsx
import { useAppDispatch, useAppSelector } from "@/hooks";
import { increment } from "@/store/counter";

const value = useAppSelector((state) => state.counter.value);
const dispatch = useAppDispatch();

dispatch(increment());
```

## Rules

- `createSlice().name` becomes the `state.<name>` key — keep it unique and lowercase camelCase.
- `RootState` and `AppDispatch` are derived from the store, so registering the slice is enough; no manual type unions to edit.
- Use `useAppSelector`/`useAppDispatch` from `@/hooks`; never `useSelector`/`useDispatch` directly (they are untyped).
- RTK slices use Immer: mutate `state` directly inside reducers. Returning a new value (as `userSlice.setUser` does for its whole state) is only appropriate when the entire slice value is a single object.
- Select narrowly (`state.counter.value`), not the whole slice, to limit re-renders.
- Async server calls go through `src/services/*` + TanStack Query. Use `createAsyncThunk` only for client-side async workflows that are not HTTP resource fetches.

## Checklist

- [ ] Slice registered in `src/store/index.ts`
- [ ] Actions exported from the slice file
- [ ] Components use typed hooks from `@/hooks`
- [ ] No unused imports (lint runs with `--max-warnings 0`)
