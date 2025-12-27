---
name: react19-modern-development
description: React 19 development with new hooks (use, useActionState, useOptimistic, useFormStatus, useTransition), Server/Client Components, and modern patterns. Use when writing ANY React code, components, forms, data fetching, or async operations.
---

# React 19 Code Generation Guide

## DECISION RULES - When to Use What

| User Wants | Use This | Import From |
|------------|----------|-------------|
| Form submission with state | `useActionState` | `react` |
| Show loading during form submit | `useFormStatus` | `react-dom` |
| Instant UI update before server confirms | `useOptimistic` | `react` |
| Non-blocking state update | `useTransition` | `react` |
| Read Promise or Context conditionally | `use` | `react` |
| Store value without re-render | `useRef` | `react` |
| Lazy load component | `lazy` + `Suspense` | `react` |
| Cache server function result | `cache` | `react` |
| Debounce input | `useDebounce` (custom) | - |
| Detect screen size | `useMediaQuery` (custom) | - |

---

## HOOK DEFINITIONS - When & Where to Use

### useState
**What:** Adds reactive state to a component. Re-renders when state changes.
**When to use:** Store any data that should trigger UI updates when changed (form inputs, toggles, counters, lists).
**Where to use:** Client components only (`'use client'`).
```jsx
const [value, setValue] = useState(initialValue);
const [user, setUser] = useState(null);  // Can be any type
const [items, setItems] = useState(() => expensiveComputation()); // Lazy init
```

### useEffect
**What:** Run side effects after render (fetch data, subscribe, DOM manipulation).
**When to use:** Data fetching, subscriptions, timers, logging, DOM updates after render.
**Where to use:** Client components only.
```jsx
useEffect(() => {
  // Effect runs after render
  const subscription = subscribe();
  return () => subscription.unsubscribe(); // Cleanup
}, [dependency]); // Re-run when dependency changes
// Empty array [] = run once on mount
// No array = run every render (rarely needed)
```

### useRef
**What:** Mutable reference that persists across renders WITHOUT causing re-renders.
**When to use:** DOM references, storing timers/intervals, previous values, any mutable value you don't want to trigger re-render.
**Where to use:** Client components only.
```jsx
const inputRef = useRef(null);           // DOM ref
const timerRef = useRef(null);           // Store timer ID
const prevValueRef = useRef(value);      // Track previous value
// Access: inputRef.current, timerRef.current
```

### useContext
**What:** Read context value from nearest provider.
**When to use:** Access theme, user, locale, or any shared state.
**Where to use:** Client components. Must be inside a Context.Provider.
**Note:** Prefer `use()` hook in React 19 - it's more flexible.
```jsx
const theme = useContext(ThemeContext);
```

### useMemo
**What:** Cache expensive computation result between re-renders.
**When to use:** Expensive calculations, derived data, referential equality for objects/arrays.
**Where to use:** Client components only.
```jsx
const sortedItems = useMemo(() => items.sort(compareFn), [items]);
const userConfig = useMemo(() => ({ id: user.id, settings }), [user.id, settings]);
```

### useCallback
**What:** Cache a function reference between re-renders.
**When to use:** Passing callbacks to memoized children, dependencies in useEffect.
**Where to use:** Client components only.
```jsx
const handleClick = useCallback((id) => {
  setSelected(id);
}, []);  // Empty deps = same function forever
```

### useReducer
**What:** State management with reducer pattern (like useState but for complex state logic).
**When to use:** Complex state with multiple sub-values, state transitions depend on previous state.
**Where to use:** Client components only.
```jsx
const [state, dispatch] = useReducer(reducer, initialState);
dispatch({ type: 'ADD_ITEM', payload: item });
```

---

## REACT 19 NEW HOOKS - Definitions

### use
**What:** Read a Promise or Context value. Unlike other hooks, can be called inside `if`/loops.
**When to use:** Read data from a Promise passed as prop, read Context conditionally.
**Where to use:** Client components, wrapped in `<Suspense>` for Promises.
**Returns:** Resolved value of Promise or Context value.
```jsx
// Read Promise (suspends until resolved)
const data = use(dataPromise);

// Read Context conditionally (can't do this with useContext!)
if (showTheme) {
  const theme = use(ThemeContext);
}
```

### useActionState
**What:** Manage form state with server actions. Tracks pending state automatically.
**When to use:** ANY form submission that calls a server action or async function.
**Where to use:** Client components (`'use client'`).
**Returns:** `[state, formAction, isPending]`
```jsx
const [state, formAction, isPending] = useActionState(
  async (prevState, formData) => {
    // prevState = previous return value (or initialState)
    // formData = submitted FormData
    return { success: true }; // This becomes next state
  },
  null // Initial state
);
// Use: <form action={formAction}>
```

### useOptimistic
**What:** Show optimistic (fake) state while async action completes.
**When to use:** Instant feedback for add/edit/delete operations (chat messages, likes, todo items).
**Where to use:** Client components.
**Returns:** `[optimisticState, addOptimistic]`
```jsx
const [optimisticItems, addOptimistic] = useOptimistic(
  items,  // Actual state
  (currentState, newValue) => [...currentState, { ...newValue, pending: true }]
);
// Call addOptimistic(value) to show optimistic update immediately
```

### useFormStatus
**What:** Get pending status of parent form submission.
**When to use:** Disable submit button, show loading spinner during form submit.
**Where to use:** MUST be in a **child component** inside a `<form>`. Does NOT work in same component as form.
**Returns:** `{ pending, data, method, action }`
```jsx
function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Loading...' : 'Submit'}</button>;
}
// Then: <form action={action}><SubmitButton /></form>
```

### useTransition
**What:** Mark state updates as non-blocking transitions. UI stays responsive.
**When to use:** Tab switching, navigation, filtering large lists, any update that might be slow.
**Where to use:** Client components.
**Returns:** `[isPending, startTransition]`
```jsx
const [isPending, startTransition] = useTransition();

const handleClick = () => {
  startTransition(() => {
    setTab(nextTab); // This update won't block UI
  });
};
// Use isPending to show loading indicator
```

### useDeferredValue
**What:** Defer updating a value until more urgent updates complete.
**When to use:** Keep input responsive while expensive renders happen in background.
**Where to use:** Client components.
```jsx
const deferredQuery = useDeferredValue(query);
// deferredQuery updates after query, allowing fast input
const isStale = query !== deferredQuery; // Show stale indicator
```

### useId
**What:** Generate unique IDs stable across server/client renders.
**When to use:** Form labels, ARIA attributes, any ID that must match server & client.
**Where to use:** Any component (works in Server Components too).
```jsx
const id = useId();
// Returns something like ":r1:" - unique per component instance
<label htmlFor={id}>Name</label>
<input id={id} />
```

---

## REACT 19 APIs - Definitions

### lazy
**What:** Load component code only when first rendered.
**When to use:** Large components, routes, modals, anything not needed on initial load.
**Where to use:** Outside component, at module level.
```jsx
const HeavyComponent = lazy(() => import('./HeavyComponent'));
// Must wrap in <Suspense fallback={...}>
```

### cache (Server Components Only)
**What:** Memoize async function results per request.
**When to use:** Expensive server-side computations, multiple components need same data.
**Where to use:** Server Components only.
```jsx
const getUser = cache(async (id) => await db.user.find(id));
// Multiple components can call getUser(id) - only one DB query
```

### startTransition (standalone)
**What:** Same as useTransition but without isPending (for non-component code).
**When to use:** Mark updates in event handlers when you don't need pending state.
**Where to use:** Anywhere.
```jsx
import { startTransition } from 'react';
startTransition(() => {
  setSearchResults(results);
});
```

---

## CORE PATTERNS - Copy-Paste Ready

### 1. Form with Server Action (MOST COMMON)

```jsx
'use client';
import { useActionState } from 'react';
import { useFormStatus } from 'react-dom';

async function submitAction(prevState, formData) {
  const data = Object.fromEntries(formData);
  try {
    await fetch('/api/submit', { method: 'POST', body: JSON.stringify(data) });
    return { success: true, message: 'Submitted!' };
  } catch {
    return { success: false, message: 'Failed' };
  }
}

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Submitting...' : 'Submit'}</button>;
}

export default function MyForm() {
  const [state, formAction, isPending] = useActionState(submitAction, null);
  return (
    <form action={formAction}>
      <input name="email" type="email" disabled={isPending} required />
      <SubmitButton />
      {state?.message && <p>{state.message}</p>}
    </form>
  );
}
```

### 2. Optimistic Update (Chat, Like, Add Item)

```jsx
'use client';
import { useOptimistic, startTransition } from 'react';

export function OptimisticList({ items, addItem }) {
  const [optimisticItems, addOptimistic] = useOptimistic(items,
    (state, newItem) => [...state, { ...newItem, pending: true }]
  );

  async function handleAdd(data) {
    addOptimistic(data);
    startTransition(async () => { await addItem(data); });
  }

  return (
    <ul>
      {optimisticItems.map(item => (
        <li key={item.id} style={{ opacity: item.pending ? 0.5 : 1 }}>
          {item.text} {item.pending && '(Saving...)'}
        </li>
      ))}
    </ul>
  );
}
```

### 3. Non-blocking Tab/Navigation

```jsx
'use client';
import { useState, useTransition } from 'react';

export function Tabs({ tabs }) {
  const [active, setActive] = useState(tabs[0].id);
  const [isPending, startTransition] = useTransition();

  const switchTab = (id) => startTransition(() => setActive(id));

  return (
    <div style={{ opacity: isPending ? 0.7 : 1 }}>
      <nav>{tabs.map(t => <button key={t.id} onClick={() => switchTab(t.id)}>{t.label}</button>)}</nav>
      {tabs.find(t => t.id === active)?.content}
    </div>
  );
}
```

### 4. Lazy Load Component

```jsx
import { lazy, Suspense } from 'react';

const HeavyComponent = lazy(() => import('./HeavyComponent'));

export default function Page() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <HeavyComponent />
    </Suspense>
  );
}
```

### 5. Read Context Conditionally (use hook)

```jsx
import { use, createContext } from 'react';

const ThemeContext = createContext('light');

function ConditionalTheme({ show }) {
  if (show) {
    const theme = use(ThemeContext);  // Can call inside if!
    return <div className={theme}>Themed content</div>;
  }
  return null;
}
```

### 6. DOM Reference

```jsx
import { useRef } from 'react';

function VideoPlayer() {
  const videoRef = useRef(null);
  return (
    <>
      <video ref={videoRef} src="/video.mp4" />
      <button onClick={() => videoRef.current?.play()}>Play</button>
    </>
  );
}
```

---

## CUSTOM HOOKS - Drop-in Ready

### useDebounce
```jsx
import { useState, useEffect } from 'react';
export function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const t = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(t);
  }, [value, delay]);
  return debounced;
}
```

### useMediaQuery
```jsx
import { useState, useEffect } from 'react';
export function useMediaQuery(query) {
  const [matches, setMatches] = useState(false);
  useEffect(() => {
    const mq = window.matchMedia(query);
    setMatches(mq.matches);
    const handler = (e) => setMatches(e.matches);
    mq.addEventListener('change', handler);
    return () => mq.removeEventListener('change', handler);
  }, [query]);
  return matches;
}
// Usage: const isMobile = useMediaQuery('(max-width: 768px)');
```

### useLocalStorage
```jsx
import { useState, useEffect } from 'react';
export function useLocalStorage(key, initial) {
  const [value, setValue] = useState(() => {
    try { return JSON.parse(localStorage.getItem(key)) ?? initial; }
    catch { return initial; }
  });
  useEffect(() => { localStorage.setItem(key, JSON.stringify(value)); }, [key, value]);
  return [value, setValue];
}
```

### useOnClickOutside
```jsx
import { useEffect } from 'react';
export function useOnClickOutside(ref, handler) {
  useEffect(() => {
    const listener = (e) => { if (!ref.current?.contains(e.target)) handler(e); };
    document.addEventListener('mousedown', listener);
    return () => document.removeEventListener('mousedown', listener);
  }, [ref, handler]);
}
```

### useFetch
```jsx
import { useState, useEffect } from 'react';
export function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  useEffect(() => {
    let cancelled = false;
    fetch(url)
      .then(r => r.json())
      .then(d => { if (!cancelled) { setData(d); setLoading(false); }})
      .catch(e => { if (!cancelled) { setError(e); setLoading(false); }});
    return () => { cancelled = true; };
  }, [url]);
  return { data, loading, error };
}
```

### usePrevious
```jsx
import { useRef, useEffect } from 'react';
export function usePrevious(value) {
  const ref = useRef();
  useEffect(() => { ref.current = value; }, [value]);
  return ref.current;
}
```

---

## ANTI-PATTERNS - Never Do This

```jsx
// ❌ WRONG: useFormStatus in same component as form
function BadForm() {
  const { pending } = useFormStatus();  // Won't work!
  return <form action={submit}></form>;
}

// ✅ CORRECT: useFormStatus in child component
function SubmitBtn() {
  const { pending } = useFormStatus();  // Works!
  return <button disabled={pending}>Submit</button>;
}
function GoodForm() {
  return <form action={submit}><SubmitBtn /></form>;
}
```

```jsx
// ❌ WRONG: Creating promise inside component
function Bad() {
  const data = use(fetch('/api/data'));  // Recreates every render!
}

// ✅ CORRECT: Create promise outside or in parent
const dataPromise = fetch('/api/data');
function Good() {
  const data = use(dataPromise);
}
```

```jsx
// ❌ WRONG: Reading ref during render
function Bad() {
  return <div>{ref.current}</div>;  // Don't do this!
}

// ✅ CORRECT: Read ref in effects or handlers
function Good() {
  useEffect(() => { console.log(ref.current); }, []);
}
```

```jsx
// ❌ WRONG: State depends on prev but not using functional update
setCount(count + 1);

// ✅ CORRECT: Use functional update
setCount(prev => prev + 1);
```

---

## SERVER vs CLIENT COMPONENTS

```jsx
// Server Component (default) - Can use async/await directly
async function ServerPage() {
  const data = await fetch('/api/data');
  return <div>{data.title}</div>;
}

// Client Component - Add 'use client' at top
'use client';
import { useState } from 'react';
function ClientCounter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

**Rule:** If component needs `useState`, `useEffect`, event handlers, or browser APIs → use `'use client'`

---

## TYPESCRIPT QUICK TYPES

```typescript
// State
const [count, setCount] = useState<number>(0);
const [user, setUser] = useState<User | null>(null);

// Ref
const inputRef = useRef<HTMLInputElement>(null);
const timerRef = useRef<NodeJS.Timeout | null>(null);

// Action State
const [state, action, pending] = useActionState<{success: boolean}, FormData>(fn, {success: false});

// Optimistic
const [items, addItem] = useOptimistic<Item[], string>(items, (s, v) => [...s, {text: v}]);
```

---

## QUICK REFERENCE

| Hook | Signature | Returns |
|------|-----------|---------|
| `useState` | `useState(initial)` | `[state, setState]` |
| `useEffect` | `useEffect(fn, deps)` | `void` |
| `useRef` | `useRef(initial)` | `{current: T}` |
| `useTransition` | `useTransition()` | `[isPending, startTransition]` |
| `useActionState` | `useActionState(fn, init)` | `[state, action, isPending]` |
| `useOptimistic` | `useOptimistic(state, updateFn)` | `[optimistic, addOptimistic]` |
| `useFormStatus` | `useFormStatus()` | `{pending, data, method, action}` |
| `use` | `use(resource)` | `resolved value` |

---

## COMPLETE EXAMPLE: CRUD Todo

```jsx
'use client';
import { useActionState, useOptimistic, startTransition, useRef } from 'react';
import { useFormStatus } from 'react-dom';

async function todoAction(prev, formData) {
  const text = formData.get('text');
  const todo = await fetch('/api/todos', { method: 'POST', body: JSON.stringify({text}) }).then(r => r.json());
  return [...prev, todo];
}

function AddButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Adding...' : 'Add'}</button>;
}

export default function TodoApp({ initial = [] }) {
  const formRef = useRef(null);
  const [todos, formAction] = useActionState(todoAction, initial);
  const [optimisticTodos, addOptimistic] = useOptimistic(todos,
    (state, text) => [...state, { id: Date.now(), text, pending: true }]
  );

  const handleSubmit = (formData) => {
    addOptimistic(formData.get('text'));
    formRef.current?.reset();
    startTransition(() => formAction(formData));
  };

  return (
    <div>
      <form action={handleSubmit} ref={formRef}>
        <input name="text" required />
        <AddButton />
      </form>
      <ul>
        {optimisticTodos.map(t => (
          <li key={t.id} style={{opacity: t.pending ? 0.5 : 1}}>{t.text}</li>
        ))}
      </ul>
    </div>
}
```

---

## SERVER ACTIONS - 'use server'

### What Are Server Actions?
Functions marked with `'use server'` run ONLY on the server. Used for database mutations, API calls, authentication.

### Server Action in Separate File (Recommended)
```jsx
// actions.js
'use server';

export async function createUser(formData) {
  const name = formData.get('name');
  const email = formData.get('email');
  
  // This runs on server - safe to use secrets, DB
  const user = await db.user.create({ data: { name, email } });
  revalidatePath('/users');  // Next.js: refresh cache
  return { success: true, user };
}

export async function deleteUser(userId) {
  await db.user.delete({ where: { id: userId } });
  revalidatePath('/users');
}
```

### Using Server Actions in Components
```jsx
// Client Component
'use client';
import { useActionState } from 'react';
import { createUser } from './actions';

export function CreateUserForm() {
  const [state, formAction, isPending] = useActionState(createUser, null);
  
  return (
    <form action={formAction}>
      <input name="name" required disabled={isPending} />
      <input name="email" type="email" required disabled={isPending} />
      <button disabled={isPending}>{isPending ? 'Creating...' : 'Create'}</button>
      {state?.success && <p>User created!</p>}
    </form>
  );
}
```

### Server Action with Validation
```jsx
'use server';
import { z } from 'zod';

const UserSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
});

export async function createUser(prevState, formData) {
  const rawData = Object.fromEntries(formData);
  
  const validated = UserSchema.safeParse(rawData);
  if (!validated.success) {
    return { errors: validated.error.flatten().fieldErrors };
  }
  
  try {
    await db.user.create({ data: validated.data });
    return { success: true };
  } catch (e) {
    return { error: 'Failed to create user' };
  }
}
```

### Server Action Patterns
```jsx
// Inline server action (simple cases)
<form action={async (formData) => {
  'use server';
  await db.save(formData);
}}>

// With bind for passing extra data
import { deleteUser } from './actions';
const deleteWithId = deleteUser.bind(null, user.id);
<form action={deleteWithId}>
  <button>Delete</button>
</form>

// Call server action programmatically
import { startTransition } from 'react';
startTransition(async () => {
  await serverAction(data);
});
```

---

## ERROR BOUNDARIES - React 19

### Error Boundary Component
```jsx
'use client';
import { Component } from 'react';

class ErrorBoundary extends Component {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error, errorInfo);
    // Log to error service
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div role="alert">
          <h2>Something went wrong</h2>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      );
    }
    return this.props.children;
  }
}

export default ErrorBoundary;
```

### Using Error Boundary
```jsx
import ErrorBoundary from './ErrorBoundary';

function App() {
  return (
    <ErrorBoundary fallback={<ErrorPage />}>
      <Suspense fallback={<Loading />}>
        <MainContent />
      </Suspense>
    </ErrorBoundary>
  );
}
```

### Error Boundary with Reset (react-error-boundary)
```jsx
'use client';
import { ErrorBoundary } from 'react-error-boundary';

function ErrorFallback({ error, resetErrorBoundary }) {
  return (
    <div role="alert">
      <p>Error: {error.message}</p>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

function App() {
  return (
    <ErrorBoundary
      FallbackComponent={ErrorFallback}
      onReset={() => {
        // Reset app state here
      }}
      onError={(error) => {
        // Log to service
      }}
    >
      <MyComponent />
    </ErrorBoundary>
  );
}
```

### Error Handling in Server Actions
```jsx
'use server';
export async function riskyAction(formData) {
  try {
    const result = await dangerousOperation(formData);
    return { success: true, data: result };
  } catch (error) {
    // Don't expose internal errors to client
    console.error(error);
    return { success: false, error: 'Something went wrong' };
  }
}
```

---

## STATE MANAGEMENT - Zustand Integration

### Basic Zustand Store
```jsx
import { create } from 'zustand';

const useStore = create((set, get) => ({
  // State
  count: 0,
  users: [],
  
  // Actions
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  setUsers: (users) => set({ users }),
  
  // Async actions
  fetchUsers: async () => {
    const res = await fetch('/api/users');
    const users = await res.json();
    set({ users });
  },
  
  // Computed (use get())
  getDoubleCount: () => get().count * 2,
}));

// Usage in component
function Counter() {
  const count = useStore((state) => state.count);
  const increment = useStore((state) => state.increment);
  return <button onClick={increment}>{count}</button>;
}
```

### Zustand with Persist
```jsx
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

const useAuthStore = create(
  persist(
    (set) => ({
      user: null,
      token: null,
      login: (user, token) => set({ user, token }),
      logout: () => set({ user: null, token: null }),
    }),
    { name: 'auth-storage' }  // localStorage key
  )
);
```

### Zustand with Immer (for complex updates)
```jsx
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';

const useTodoStore = create(
  immer((set) => ({
    todos: [],
    addTodo: (text) => set((state) => {
      state.todos.push({ id: Date.now(), text, done: false });
    }),
    toggleTodo: (id) => set((state) => {
      const todo = state.todos.find((t) => t.id === id);
      if (todo) todo.done = !todo.done;
    }),
  }))
);
```

### When to Use What
| Scenario | Use |
|----------|-----|
| Simple local state | `useState` |
| Complex local state | `useReducer` |
| Shared state (2-3 components) | Context + `use()` |
| Global app state | Zustand |
| Server state (fetching, caching) | TanStack Query / SWR |
| Form state | `useActionState` + React Hook Form |

---

## MORE CUSTOM HOOKS - Drop-in Ready

### useInfiniteScroll
```jsx
import { useState, useEffect, useRef, useCallback } from 'react';

export function useInfiniteScroll(loadMore, hasMore) {
  const [loading, setLoading] = useState(false);
  const observerRef = useRef(null);

  const lastElementRef = useCallback((node) => {
    if (loading) return;
    if (observerRef.current) observerRef.current.disconnect();
    
    observerRef.current = new IntersectionObserver((entries) => {
      if (entries[0].isIntersecting && hasMore) {
        setLoading(true);
        loadMore().finally(() => setLoading(false));
      }
    });
    
    if (node) observerRef.current.observe(node);
  }, [loading, hasMore, loadMore]);

  return { lastElementRef, loading };
}
```

### useWindowSize
```jsx
import { useState, useEffect } from 'react';

export function useWindowSize() {
  const [size, setSize] = useState({ width: 0, height: 0 });

  useEffect(() => {
    const handleResize = () => {
      setSize({ width: window.innerWidth, height: window.innerHeight });
    };
    handleResize();
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return size;
}
// Usage: const { width, height } = useWindowSize();
```

### useCopyToClipboard
```jsx
import { useState, useCallback } from 'react';

export function useCopyToClipboard() {
  const [copied, setCopied] = useState(false);

  const copy = useCallback(async (text) => {
    try {
      await navigator.clipboard.writeText(text);
      setCopied(true);
      setTimeout(() => setCopied(false), 2000);
      return true;
    } catch {
      return false;
    }
  }, []);

  return { copy, copied };
}
// Usage: const { copy, copied } = useCopyToClipboard();
```

### useToggle
```jsx
import { useState, useCallback } from 'react';

export function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue(v => !v), []);
  const setTrue = useCallback(() => setValue(true), []);
  const setFalse = useCallback(() => setValue(false), []);
  return { value, toggle, setTrue, setFalse };
}
// Usage: const { value: isOpen, toggle, setFalse: close } = useToggle();
```

### useAsync
```jsx
import { useState, useCallback } from 'react';

export function useAsync(asyncFn) {
  const [state, setState] = useState({ loading: false, error: null, data: null });

  const execute = useCallback(async (...args) => {
    setState({ loading: true, error: null, data: null });
    try {
      const data = await asyncFn(...args);
      setState({ loading: false, error: null, data });
      return data;
    } catch (error) {
      setState({ loading: false, error, data: null });
      throw error;
    }
  }, [asyncFn]);

  return { ...state, execute };
}
// Usage: const { data, loading, error, execute } = useAsync(fetchUsers);
```

### useInterval
```jsx
import { useEffect, useRef } from 'react';

export function useInterval(callback, delay) {
  const savedCallback = useRef(callback);

  useEffect(() => { savedCallback.current = callback; }, [callback]);

  useEffect(() => {
    if (delay === null) return;
    const id = setInterval(() => savedCallback.current(), delay);
    return () => clearInterval(id);
  }, [delay]);
}
// Usage: useInterval(() => setCount(c => c + 1), 1000);
// Pass null to pause: useInterval(cb, isRunning ? 1000 : null);
```

### useEventListener
```jsx
import { useEffect, useRef } from 'react';

export function useEventListener(eventName, handler, element = window) {
  const savedHandler = useRef(handler);
  useEffect(() => { savedHandler.current = handler; }, [handler]);

  useEffect(() => {
    const el = element?.current ?? element;
    if (!el?.addEventListener) return;
    
    const listener = (e) => savedHandler.current(e);
    el.addEventListener(eventName, listener);
    return () => el.removeEventListener(eventName, listener);
  }, [eventName, element]);
}
// Usage: useEventListener('keydown', (e) => console.log(e.key));
```

---

## TESTING PATTERNS - React 19

### Testing with React Testing Library
```jsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { MyForm } from './MyForm';

test('submits form successfully', async () => {
  const user = userEvent.setup();
  render(<MyForm />);

  await user.type(screen.getByLabelText(/email/i), 'test@example.com');
  await user.click(screen.getByRole('button', { name: /submit/i }));

  await waitFor(() => {
    expect(screen.getByText(/success/i)).toBeInTheDocument();
  });
});
```

### Testing useActionState
```jsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

// Mock the server action
jest.mock('./actions', () => ({
  submitForm: jest.fn().mockResolvedValue({ success: true }),
}));

test('form shows pending state', async () => {
  const user = userEvent.setup();
  render(<MyForm />);
  
  const button = screen.getByRole('button');
  await user.click(button);
  
  expect(button).toBeDisabled();
  expect(button).toHaveTextContent(/submitting/i);
  
  await waitFor(() => {
    expect(button).not.toBeDisabled();
  });
});
```

### Testing Custom Hooks
```jsx
import { renderHook, act } from '@testing-library/react';
import { useToggle } from './useToggle';

test('useToggle toggles value', () => {
  const { result } = renderHook(() => useToggle(false));

  expect(result.current.value).toBe(false);

  act(() => {
    result.current.toggle();
  });

  expect(result.current.value).toBe(true);
});
```

### Testing with Suspense
```jsx
import { render, screen } from '@testing-library/react';
import { Suspense } from 'react';

test('shows loading then content', async () => {
  render(
    <Suspense fallback={<div>Loading...</div>}>
      <AsyncComponent />
    </Suspense>
  );

  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  
  await screen.findByText(/content/i);  // Waits for content
});
```

---

## PERFORMANCE TIPS

### React Compiler (React 19)
React 19 includes a compiler that auto-memoizes. You may not need:
- `useMemo` for simple computations
- `useCallback` for stable callbacks
- `React.memo` for preventing re-renders

**But still use them for:**
- Expensive computations
- Dependencies in useEffect
- Referential equality requirements

### Key Performance Patterns
```jsx
// ✅ Colocate state - keep state close to where it's used
function Parent() {
  return <Child />;  // Parent won't re-render when Child's state changes
}
function Child() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}

// ✅ Split components to isolate re-renders
function ExpensiveList({ items }) {
  return items.map(item => <ExpensiveItem key={item.id} item={item} />);
}
const ExpensiveItem = memo(function ExpensiveItem({ item }) {
  return <div>{/* expensive render */}</div>;
});

// ✅ Use Suspense for code splitting
const HeavyChart = lazy(() => import('./HeavyChart'));
```

### Avoiding Common Performance Mistakes
```jsx
// ❌ Creating objects/arrays in render
<MyComponent style={{ color: 'red' }} />  // New object every render
<MyComponent items={[1, 2, 3]} />  // New array every render

// ✅ Stable references
const style = useMemo(() => ({ color: 'red' }), []);
const items = useMemo(() => [1, 2, 3], []);

// ❌ Anonymous functions as props
<Button onClick={() => handleClick(id)} />  // New function every render

// ✅ Use useCallback or pass data differently
const handleClick = useCallback(() => onClick(id), [id, onClick]);
<Button onClick={handleClick} />
```

---

## MIGRATION FROM REACT 18

| React 18 | React 19 |
|----------|----------|
| `useFormState` (react-dom) | `useActionState` (react) |
| Manual form pending state | `useFormStatus` / `isPending` from useActionState |
| No optimistic updates | `useOptimistic` |
| `useContext` only | `use()` - works in conditionals |
| Manual Suspense for data | `use(promise)` with Suspense |

### Migration Example
```jsx
// React 18
const [isPending, startTransition] = useTransition();
const [state, setState] = useState(null);

async function handleSubmit(formData) {
  startTransition(async () => {
    const result = await submitAction(formData);
    setState(result);
  });
}

// React 19 - cleaner!
const [state, formAction, isPending] = useActionState(submitAction, null);
// Just use: <form action={formAction}>
```

