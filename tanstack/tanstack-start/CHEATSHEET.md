# TanStack Start Quick Reference Cheatsheet

## Installation

```bash
npx create-tanstack-app@latest my-app
cd my-app
npm run dev
```

---

## File Structure Quick Reference

```
src/
├── router.tsx           # createRouter config
├── routeTree.gen.ts     # Auto-generated (DO NOT EDIT)
├── routes/
│   ├── __root.tsx       # HTML shell
│   ├── index.tsx        # / route
│   ├── $param.tsx       # Dynamic route
│   ├── _layout.tsx      # Pathless layout
│   └── _layout/
│       └── page.tsx     # Nested under layout
```

---

## Route File Template

```tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/path')({
  // Data loading
  loader: async ({ params, context }) => {
    return await fetchData()
  },
  
  // Pre-load hook (auth, redirects)
  beforeLoad: async ({ params, location }) => {
    return { customContext: 'value' }
  },
  
  // Component
  component: MyComponent,
  
  // Error UI
  errorComponent: ({ error, reset }) => <div>{error.message}</div>,
  
  // Loading UI
  pendingComponent: () => <div>Loading...</div>,
  
  // SSR control
  ssr: true, // true | false | 'data-only'
})

function MyComponent() {
  const data = Route.useLoaderData()
  const params = Route.useParams()
  const search = Route.useSearch()
  const context = Route.useRouteContext()
  
  return <div>{/* UI */}</div>
}
```

---

## Server Function Template

```tsx
import { createServerFn } from '@tanstack/react-start'
import { z } from 'zod'

// Basic
export const getData = createServerFn().handler(async () => {
  return { data: 'value' }
})

// With validation
export const createItem = createServerFn({ method: 'POST' })
  .inputValidator(z.object({
    name: z.string(),
  }))
  .handler(async ({ data }) => {
    return await db.insert(data)
  })

// With middleware
export const protectedFn = createServerFn()
  .middleware([authMiddleware])
  .handler(async ({ context }) => {
    return { user: context.user }
  })
```

---

## Common Imports

```tsx
// Router
import { 
  createFileRoute,
  createRootRoute,
  Link,
  Outlet,
  redirect,
  notFound,
  useNavigate,
  useRouter,
} from '@tanstack/react-router'

// Start
import { 
  createServerFn,
  createMiddleware,
  useServerFn,
  json,
} from '@tanstack/react-start'

// Server utilities
import { 
  useSession,
  getCookie,
  setCookie,
  getRequestHeader,
  setResponseHeader,
} from '@tanstack/react-start/server'

// Client utilities
import { 
  ClientOnly,
  useHydrated,
} from '@tanstack/react-router'
```

---

## Route Patterns

| Pattern | File | URL |
|---------|------|-----|
| Index | `index.tsx` | `/` |
| Static | `about.tsx` | `/about` |
| Dynamic | `$id.tsx` | `/:id` |
| Nested | `posts.$id.tsx` | `/posts/:id` |
| Wildcard | `$.tsx` | `/*` |
| Escaped | `file[.]json.tsx` | `/file.json` |
| Layout | `_layout.tsx` | (no path) |
| Group | `(group)/page.tsx` | `/page` |

---

## Server Function Cheatsheet

```tsx
// GET (default)
createServerFn().handler(async () => {})

// POST
createServerFn({ method: 'POST' }).handler(async () => {})

// With input
.inputValidator((data: Type) => data)
.inputValidator(zodSchema)
.handler(async ({ data }) => {})

// Access context
.handler(async ({ context }) => {})

// Redirect
throw redirect({ to: '/path' })

// Not found
throw notFound()

// Access request
import { getRequestHeader } from '@tanstack/react-start/server'
const userAgent = getRequestHeader('User-Agent')
```

---

## Environment Variables

```env
# Server only (accessed via process.env)
DATABASE_URL=postgresql://...
SESSION_SECRET=...

# Client accessible (accessed via import.meta.env)
VITE_APP_NAME=My App
VITE_API_URL=https://api.example.com
```

---

## Session Management

```tsx
// utils/session.ts
import { useSession } from '@tanstack/react-start/server'

export const useAppSession = () => useSession<{
  userId?: string
}>({
  password: process.env.SESSION_SECRET!,
})

// Usage in server function
const session = await useAppSession()
await session.update({ userId: 'abc' })
session.data.userId // Read
await session.clear() // Logout
```

---

## Protected Route

```tsx
// routes/_authed.tsx
export const Route = createFileRoute('/_authed')({
  beforeLoad: async ({ location }) => {
    const user = await getCurrentUser()
    if (!user) {
      throw redirect({
        to: '/login',
        search: { redirect: location.href },
      })
    }
    return { user }
  },
})
```

---

## API Route (Server Route)

```tsx
export const Route = createFileRoute('/api/users')({
  server: {
    handlers: {
      GET: async ({ request, params }) => {
        return json({ users: [...] })
      },
      POST: async ({ request }) => {
        const body = await request.json()
        return json({ created: true })
      },
    },
  },
})
```

---

## Middleware

```tsx
const authMiddleware = createMiddleware({ type: 'function' })
  .server(async ({ next }) => {
    const user = await getUser()
    if (!user) throw redirect({ to: '/login' })
    return next({ context: { user } })
  })

// Apply to server function
createServerFn()
  .middleware([authMiddleware])
  .handler(async ({ context }) => context.user)
```

---

## Client-Only Rendering

```tsx
// Option 1: ClientOnly component
import { ClientOnly } from '@tanstack/react-router'

<ClientOnly fallback={<Placeholder />}>
  <BrowserOnlyComponent />
</ClientOnly>

// Option 2: useHydrated hook
const hydrated = useHydrated()
if (!hydrated) return null
return <BrowserComponent />

// Option 3: Disable route SSR
ssr: false
```

---

## Tailwind v4 Setup

```bash
npm install tailwindcss @tailwindcss/vite
```

```tsx
// vite.config.ts
import tailwindcss from '@tailwindcss/vite'
plugins: [tanstackStart(), tailwindcss()]
```

```css
/* src/styles/app.css */
@import 'tailwindcss';
```

```tsx
// __root.tsx
import appCss from '../styles/app.css?url'
links: [{ rel: 'stylesheet', href: appCss }]
```

---

## Key Concepts

| Concept | Description |
|---------|-------------|
| **Isomorphic** | Code runs on both server & client by default |
| **Server Function** | Runs on server, callable from anywhere |
| **Loader** | Fetches data before component renders |
| **beforeLoad** | Runs before loader (auth checks, redirects) |
| **Middleware** | Wraps server functions/routes with shared logic |
| **SSR** | Server-side rendering (on by default) |
| **Hydration** | Client takes over server-rendered HTML |
