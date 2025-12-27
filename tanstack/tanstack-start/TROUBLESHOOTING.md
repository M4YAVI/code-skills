# TanStack Start Troubleshooting Guide

Common issues and their solutions when working with TanStack Start.

---

## Build & Development Errors

### Error: "window is not defined" / "document is not defined"

**Cause:** Browser-only code running on the server during SSR.

**Solutions:**

```tsx
// Solution 1: Use ClientOnly
import { ClientOnly } from '@tanstack/react-router'

<ClientOnly fallback={<div>Loading...</div>}>
  <BrowserOnlyComponent />
</ClientOnly>

// Solution 2: useHydrated hook
import { useHydrated } from '@tanstack/react-router'

function MyComponent() {
  const hydrated = useHydrated()
  if (!hydrated) return null
  return <div>{window.innerWidth}</div>
}

// Solution 3: useEffect (runs only on client)
useEffect(() => {
  // Safe to use window/document here
  const width = window.innerWidth
}, [])

// Solution 4: Dynamic import with ssr: false
const MapComponent = lazy(() => import('./Map'))

export const Route = createFileRoute('/map')({
  ssr: false,
  component: () => (
    <Suspense fallback={<div>Loading map...</div>}>
      <MapComponent />
    </Suspense>
  ),
})
```

---

### Error: "Hydration mismatch"

**Cause:** Server-rendered HTML differs from client render.

**Common Causes:**
- `Date.now()` or `new Date().toLocaleString()`
- `Math.random()` for IDs
- User locale/timezone differences
- `typeof window` checks that render different content

**Solutions:**

```tsx
// ❌ Bad - different on server vs client
<span>{new Date().toLocaleTimeString()}</span>

// ✅ Good - use server function to pass consistent data
const getTime = createServerFn().handler(async () => {
  return new Date().toISOString()
})

export const Route = createFileRoute('/')({
  loader: () => getTime(),
  component: () => {
    const time = Route.useLoaderData()
    return <span>{time}</span>
  },
})

// ✅ Good - defer to client only
<ClientOnly fallback={<span>--:--</span>}>
  <span>{new Date().toLocaleTimeString()}</span>
</ClientOnly>

// ✅ Good - suppress for known differences
<time suppressHydrationWarning>
  {new Date().toLocaleTimeString()}
</time>
```

---

### Error: "Cannot find module './routeTree.gen'"

**Cause:** Route tree hasn't been generated yet.

**Solution:**

```bash
# Run dev server to generate
npm run dev

# Or generate manually
npx tsr generate
```

---

### Error: "Invalid hook call" in server function

**Cause:** React hooks called inside server function handler.

**Solution:**

```tsx
// ❌ Bad - hooks in server function
const getData = createServerFn().handler(async () => {
  const [state, setState] = useState() // ERROR!
})

// ✅ Good - no hooks in server functions
const getData = createServerFn().handler(async () => {
  return await db.query()
})

// ✅ Good - hooks in components only
function MyComponent() {
  const [data, setData] = useState(null)
  
  useEffect(() => {
    getData().then(setData)
  }, [])
}
```

---

## Server Function Issues

### Error: "Failed to fetch" on server function call

**Possible Causes:**

1. **CORS issues** - Server function URL blocked

```tsx
// If calling from different origin, ensure proper setup
// Server functions should be called from same origin
```

2. **Network error** - Server not running

```bash
# Ensure dev server is running
npm run dev
```

3. **Validation error** - Input doesn't match validator

```tsx
// Check your input matches the validator
const fn = createServerFn()
  .inputValidator(z.object({ id: z.string() }))
  .handler(...)

// ❌ Wrong
await fn({ data: { id: 123 } }) // number, not string

// ✅ Correct
await fn({ data: { id: '123' } })
```

---

### Error: "process.env.X is undefined" in server function

**Cause:** Environment variable not loaded.

**Solutions:**

```bash
# 1. Check .env file exists and has the variable
cat .env
# DATABASE_URL=...

# 2. Restart dev server after adding env vars
npm run dev

# 3. Check variable name (no VITE_ prefix for server-only)
DATABASE_URL=...     # ✅ Server only
VITE_PUBLIC_KEY=...  # ✅ Client accessible
```

---

### Error: Server function returns undefined

**Cause:** Handler doesn't return a value.

```tsx
// ❌ Bad - no return
const fn = createServerFn().handler(async ({ data }) => {
  await db.insert(data)
  // Nothing returned!
})

// ✅ Good - explicit return
const fn = createServerFn().handler(async ({ data }) => {
  const result = await db.insert(data)
  return result
})
```

---

## Routing Issues

### Error: "Route not found" for existing file

**Possible Causes:**

1. **File not in routes directory**

```
src/
├── routes/          # ✅ Correct location
│   └── about.tsx
├── pages/           # ❌ Wrong - not recognized
│   └── about.tsx
```

2. **Missing Route export**

```tsx
// ❌ Bad - no Route export
export default function About() {
  return <div>About</div>
}

// ✅ Good - named Route export
export const Route = createFileRoute('/about')({
  component: About,
})

function About() {
  return <div>About</div>
}
```

3. **Route tree not regenerated**

```bash
# Stop and restart dev server
npm run dev
```

---

### Error: Dynamic route params are undefined

**Cause:** Wrong param access pattern.

```tsx
// File: routes/posts.$postId.tsx

// ❌ Bad - useParams without route context
import { useParams } from 'react-router-dom' // Wrong import!

// ✅ Good - Route.useParams()
function PostComponent() {
  const { postId } = Route.useParams()
  return <div>Post: {postId}</div>
}

// ✅ Also good - via loader
export const Route = createFileRoute('/posts/$postId')({
  loader: ({ params }) => {
    console.log(params.postId) // Available here
    return { id: params.postId }
  },
})
```

---

### Error: beforeLoad redirect not working

**Cause:** Missing `throw` keyword.

```tsx
// ❌ Bad - redirect without throw
beforeLoad: async () => {
  const user = await getUser()
  if (!user) {
    redirect({ to: '/login' }) // Does nothing!
  }
}

// ✅ Good - throw redirect
beforeLoad: async () => {
  const user = await getUser()
  if (!user) {
    throw redirect({ to: '/login' })
  }
}
```

---

## Authentication Issues

### Session not persisting

**Possible Causes:**

1. **Missing SESSION_SECRET**

```bash
# .env
SESSION_SECRET=your-32-character-or-longer-secret-key
```

2. **Cookie settings incorrect**

```tsx
export function useAppSession() {
  return useSession({
    password: process.env.SESSION_SECRET!,
    cookie: {
      secure: process.env.NODE_ENV === 'production', // true in prod only
      sameSite: 'lax',
      httpOnly: true,
    },
  })
}
```

3. **Session not awaited**

```tsx
// ❌ Bad
const session = useAppSession() // Missing await!

// ✅ Good
const session = await useAppSession()
await session.update({ userId: user.id })
```

---

### Redirect loop on protected routes

**Cause:** Auth check redirects to login, which checks auth again.

```tsx
// ❌ Bad - login page under _authed layout
routes/
├── _authed.tsx      # Protects all children
├── _authed/
│   └── login.tsx    # Causes loop!

// ✅ Good - login outside protected layout
routes/
├── _authed.tsx
├── _authed/
│   └── dashboard.tsx
├── login.tsx        # Not protected
```

---

## Performance Issues

### Slow initial page load

**Solutions:**

1. **Enable route code splitting** (default)

```tsx
// Each route file is automatically code-split
// Ensure you're not importing all routes in one file
```

2. **Lazy load heavy components**

```tsx
const HeavyChart = lazy(() => import('./HeavyChart'))

function Dashboard() {
  return (
    <Suspense fallback={<div>Loading chart...</div>}>
      <HeavyChart />
    </Suspense>
  )
}
```

3. **Optimize loader data**

```tsx
// ❌ Bad - fetching too much
loader: async () => {
  const allPosts = await getAllPosts() // 10,000 posts!
  return allPosts
}

// ✅ Good - paginate
loader: async ({ search }) => {
  const posts = await getPosts({ page: search.page, limit: 20 })
  return posts
}
```

---

### Memory leaks

**Common Causes:**

1. **Missing effect cleanup**

```tsx
useEffect(() => {
  const subscription = events.subscribe()
  
  // ❌ Bad - no cleanup
  
  // ✅ Good - cleanup on unmount
  return () => subscription.unsubscribe()
}, [])
```

2. **Stale closures in callbacks**

```tsx
// ❌ Bad - callback captures stale state
const handler = useCallback(() => {
  console.log(count) // Always logs initial count
}, []) // Missing dependency

// ✅ Good - include dependencies
const handler = useCallback(() => {
  console.log(count)
}, [count])
```

---

## Deployment Issues

### Error: "Module not found" in production

**Cause:** Missing production dependencies.

```json
// package.json
{
  "dependencies": {
    "@tanstack/react-router": "...",
    "@tanstack/react-start": "...",
    // Ensure all runtime deps are here, not devDependencies
  }
}
```

---

### Error: Environment variables undefined in production

**Solutions:**

1. **Set in hosting platform**

```bash
# Vercel, Netlify, etc. - set via dashboard
DATABASE_URL=...
SESSION_SECRET=...
```

2. **Build-time vs runtime vars**

```tsx
// Build-time (baked into bundle)
VITE_APP_NAME=MyApp  // For client

// Runtime (read at request time)
DATABASE_URL=...     // For server functions
```

---

### Static files not serving (images, fonts)

**Solution:** Put static files in `public/` directory.

```
public/
├── images/
│   └── logo.png     # Served at /images/logo.png
├── fonts/
│   └── inter.woff2  # Served at /fonts/inter.woff2
└── favicon.ico      # Served at /favicon.ico
```

---

## TypeScript Issues

### Error: "Property X does not exist on Route"

**Cause:** Route tree types not regenerated.

```bash
# Regenerate types
npm run dev

# Or manually
npx tsr generate
```

---

### Error: Type mismatch in loader data

**Cause:** Component not using correct Route context.

```tsx
// ❌ Bad - using wrong import
import { useLoaderData } from '@tanstack/react-router'
const data = useLoaderData() // Untyped!

// ✅ Good - using Route.useLoaderData()
function MyComponent() {
  const data = Route.useLoaderData() // Fully typed
}
```

---

## Quick Diagnostic Commands

```bash
# Check TanStack versions
npm list @tanstack/react-router @tanstack/react-start

# Regenerate route tree
npx tsr generate

# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install

# Clear Vite cache
rm -rf node_modules/.vite

# Build to check for errors
npm run build

# Check for TypeScript errors
npx tsc --noEmit
```

---

## Getting Help

1. **Check the docs:** https://tanstack.com/start/latest/docs
2. **GitHub Discussions:** https://github.com/TanStack/router/discussions
3. **Discord:** https://tlinz.com/discord
4. **Stack Overflow:** Tag with `tanstack-router` or `tanstack-start`
