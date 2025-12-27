---
name: tanstack-start
description: Build full-stack React applications with TanStack Start. Use when creating routes, server functions, API endpoints, middleware, authentication, SSR/SPA modes, loaders, environment variables, or deploying TanStack Start apps. Covers routing, execution model, data fetching, error handling, and hosting patterns.
---

# TanStack Start Development Guide

TanStack Start is a full-stack React framework built on TanStack Router, providing SSR, server functions, API routes, and type-safe routing out of the box.

## Related Documentation

| File | Topics |
|------|--------|
| [QUERY_INTEGRATION.md](./QUERY_INTEGRATION.md) | TanStack Query setup, prefetching, mutations, infinite queries |
| [NAVIGATION.md](./NAVIGATION.md) | Links, search params, preloading, pending states, not found |
| [SEO.md](./SEO.md) | Head management, meta tags, Open Graph, sitemaps |
| [PATTERNS.md](./PATTERNS.md) | Data fetching, forms, auth, layouts, optimistic updates |
| [ADVANCED_SERVER.md](./ADVANCED_SERVER.md) | Streaming, cancellation, cookies, headers, middleware |
| [TESTING.md](./TESTING.md) | Unit tests, component tests, E2E with Playwright |
| [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) | Common errors and solutions |
| [DEPLOYMENT_GUIDES.md](./DEPLOYMENT_GUIDES.md) | Guides for Cloudflare, Vercel, Netlify, Docker |
| [CHEATSHEET.md](./CHEATSHEET.md) | Quick reference templates |

## Project Structure

```
src/
├── router.tsx              # Router configuration
├── routeTree.gen.ts        # Auto-generated route tree (DO NOT EDIT)
├── routes/
│   ├── __root.tsx          # Root route (document shell)
│   ├── index.tsx           # Home page (/)
│   ├── about.tsx           # /about
│   ├── posts.tsx           # /posts (layout)
│   ├── posts.$postId.tsx   # /posts/:postId (dynamic)
│   ├── posts/
│   │   └── $postId.tsx     # Alternative nested structure
│   ├── _authed.tsx         # Pathless layout for protected routes
│   └── _authed/
│       └── dashboard.tsx   # /dashboard (protected)
├── styles/
│   └── app.css             # Global styles
└── server/
    └── auth.ts             # Server-side auth functions
```

---

## Core Concepts

### 1. Execution Model (CRITICAL)

**All code is isomorphic by default** - runs on BOTH server and client unless explicitly constrained.

```tsx
// ✅ Route loaders are ISOMORPHIC - run on server (SSR) AND client (navigation)
export const Route = createFileRoute('/products')({
  loader: async () => {
    // Runs on server during SSR
    // Runs on client during client-side navigation
    const response = await fetch('/api/products')
    return response.json()
  },
})
```

### Execution Control APIs

| API | Environment | Use Case |
|-----|-------------|----------|
| `createServerFn()` | Server (RPC) | Database access, secrets, mutations |
| `createServerOnlyFn()` | Server ONLY | Crashes if called from client |
| `createClientOnlyFn()` | Client ONLY | localStorage, DOM APIs |
| `createIsomorphicFn()` | Both | Different implementation per environment |
| `<ClientOnly>` | Client component | Renders only after hydration |
| `useHydrated()` | Hook | Returns `true` after hydration |

```tsx
import { createServerFn, createClientOnlyFn, createIsomorphicFn } from '@tanstack/react-start'
import { ClientOnly, useHydrated } from '@tanstack/react-router'

// Server function (RPC pattern - client can call, runs on server)
const getUser = createServerFn({ method: 'GET' }).handler(async () => {
  return await db.users.findFirst()
})

// Client-only function (crashes on server)
const saveToStorage = createClientOnlyFn((key: string, value: any) => {
  localStorage.setItem(key, JSON.stringify(value))
})

// Different implementations per environment
const getDeviceInfo = createIsomorphicFn()
  .server(() => ({ type: 'server', platform: process.platform }))
  .client(() => ({ type: 'client', userAgent: navigator.userAgent }))

// Client-only component rendering
function Analytics() {
  return (
    <ClientOnly fallback={null}>
      <GoogleAnalyticsScript />
    </ClientOnly>
  )
}

// useHydrated hook for granular control
function TimeZoneDisplay() {
  const hydrated = useHydrated()
  const timeZone = hydrated 
    ? Intl.DateTimeFormat().resolvedOptions().timeZone 
    : 'UTC'
  return <div>Your timezone: {timeZone}</div>
}
```

---

## Routing

### Router Configuration (src/router.tsx)

```tsx
import { createRouter } from '@tanstack/react-router'
import { routeTree } from './routeTree.gen'

export function getRouter() {
  const router = createRouter({
    routeTree,
    scrollRestoration: true,
    defaultErrorComponent: ({ error }) => <div>Error: {error.message}</div>,
  })
  return router
}
```

### Root Route (src/routes/__root.tsx)

```tsx
import { Outlet, createRootRoute, HeadContent, Scripts } from '@tanstack/react-router'
import type { ReactNode } from 'react'
import appCss from '../styles/app.css?url'

export const Route = createRootRoute({
  head: () => ({
    meta: [
      { charSet: 'utf-8' },
      { name: 'viewport', content: 'width=device-width, initial-scale=1' },
      { title: 'My TanStack Start App' },
    ],
    links: [{ rel: 'stylesheet', href: appCss }],
  }),
  component: RootComponent,
})

function RootComponent() {
  return (
    <html>
      <head>
        <HeadContent />
      </head>
      <body>
        <Outlet />
        <Scripts />
      </body>
    </html>
  )
}
```

### File Route Patterns

| File Path | URL | Description |
|-----------|-----|-------------|
| `routes/index.tsx` | `/` | Index route |
| `routes/about.tsx` | `/about` | Static route |
| `routes/posts.tsx` | `/posts` | Layout route |
| `routes/posts.$postId.tsx` | `/posts/:postId` | Dynamic param |
| `routes/posts/$postId.tsx` | `/posts/:postId` | Nested dynamic |
| `routes/api/file/$.tsx` | `/api/file/*` | Wildcard/splat |
| `routes/my-script[.]js.tsx` | `/my-script.js` | Escaped dots |
| `routes/_layout.tsx` | (pathless) | Layout wrapper |

### Creating a Route

```tsx
// src/routes/posts.$postId.tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/posts/$postId')({
  // Data loading
  loader: async ({ params }) => {
    const post = await getPost({ data: { id: params.postId } })
    return { post }
  },
  
  // Run before loader
  beforeLoad: async ({ params, location }) => {
    // Can redirect, add context, check auth
    return { timestamp: Date.now() }
  },
  
  // Error handling
  errorComponent: ({ error }) => <div>Error: {error.message}</div>,
  
  // Component
  component: PostComponent,
})

function PostComponent() {
  const { post } = Route.useLoaderData()
  const { postId } = Route.useParams()
  const { timestamp } = Route.useRouteContext()
  
  return <article>{post.title}</article>
}
```

---

## Server Functions

Server functions run on the server but can be called from anywhere (loaders, components, hooks).

### Basic Server Function

```tsx
import { createServerFn } from '@tanstack/react-start'

// GET request (default)
export const getData = createServerFn().handler(async () => {
  return { message: 'Hello from server!' }
})

// POST request
export const saveData = createServerFn({ method: 'POST' }).handler(async () => {
  return { success: true }
})
```

### With Validation (Zod)

```tsx
import { createServerFn } from '@tanstack/react-start'
import { z } from 'zod'

const UserSchema = z.object({
  name: z.string().min(1),
  email: z.string().email(),
})

export const createUser = createServerFn({ method: 'POST' })
  .inputValidator(UserSchema)
  .handler(async ({ data }) => {
    // data is typed and validated
    return await db.users.create(data)
  })

// Usage
await createUser({ data: { name: 'John', email: 'john@example.com' } })
```

### Form Data Handling

```tsx
export const submitForm = createServerFn({ method: 'POST' })
  .inputValidator((data) => {
    if (!(data instanceof FormData)) throw new Error('Expected FormData')
    return {
      name: data.get('name')?.toString() || '',
      email: data.get('email')?.toString() || '',
    }
  })
  .handler(async ({ data }) => {
    return { success: true }
  })
```

### Error Handling, Redirects, Not Found

```tsx
import { createServerFn } from '@tanstack/react-start'
import { redirect, notFound } from '@tanstack/react-router'

// Redirect
export const requireAuth = createServerFn().handler(async () => {
  const user = await getCurrentUser()
  if (!user) {
    throw redirect({ to: '/login' })
  }
  return user
})

// Not Found
export const getPost = createServerFn()
  .inputValidator((data: { id: string }) => data)
  .handler(async ({ data }) => {
    const post = await db.findPost(data.id)
    if (!post) {
      throw notFound()
    }
    return post
  })
```

### Using Server Functions in Components

```tsx
import { useServerFn } from '@tanstack/react-start'
import { useQuery } from '@tanstack/react-query'

function PostList() {
  const getPosts = useServerFn(getServerPosts)
  
  const { data } = useQuery({
    queryKey: ['posts'],
    queryFn: () => getPosts(),
  })
  
  return <ul>{data?.map(post => <li key={post.id}>{post.title}</li>)}</ul>
}
```

---

## Server Routes (API Endpoints)

Define HTTP endpoints directly in route files.

### Basic Server Route

```tsx
// routes/api/hello.tsx
import { createFileRoute } from '@tanstack/react-router'
import { json } from '@tanstack/react-start'

export const Route = createFileRoute('/api/hello')({
  server: {
    handlers: {
      GET: async ({ request }) => {
        return json({ message: 'Hello, World!' })
      },
      POST: async ({ request }) => {
        const body = await request.json()
        return json({ received: body })
      },
    },
  },
})
```

### Dynamic Path Parameters

```tsx
// routes/api/users/$id.tsx
export const Route = createFileRoute('/api/users/$id')({
  server: {
    handlers: {
      GET: async ({ params }) => {
        const { id } = params
        return json({ userId: id })
      },
    },
  },
})
```

### Combined Route (Component + API)

```tsx
// routes/hello.tsx
export const Route = createFileRoute('/hello')({
  server: {
    handlers: {
      POST: async ({ request }) => {
        const body = await request.json()
        return json({ message: `Hello, ${body.name}!` })
      },
    },
  },
  component: HelloComponent,
})

function HelloComponent() {
  const [reply, setReply] = useState('')
  
  const handleClick = async () => {
    const res = await fetch('/hello', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: 'User' }),
    })
    const data = await res.json()
    setReply(data.message)
  }
  
  return <button onClick={handleClick}>Say Hello</button>
}
```

### Handler Context

Each handler receives:
- `request` - Standard Request object
- `params` - Dynamic path parameters
- `context` - Middleware-provided context

---

## Middleware

### Server Function Middleware

```tsx
import { createMiddleware, createServerFn } from '@tanstack/react-start'
import { zodValidator } from '@tanstack/zod-adapter'
import { z } from 'zod'

// Auth middleware
const authMiddleware = createMiddleware({ type: 'function' })
  .server(async ({ next }) => {
    const user = await getCurrentUser()
    if (!user) throw redirect({ to: '/login' })
    return next({ context: { user } })
  })

// Logging middleware  
const loggingMiddleware = createMiddleware({ type: 'function' })
  .server(async ({ next }) => {
    console.log('Request started')
    const result = await next()
    console.log('Request completed')
    return result
  })

// Input validation middleware
const workspaceMiddleware = createMiddleware({ type: 'function' })
  .inputValidator(zodValidator(z.object({ workspaceId: z.string() })))
  .server(({ next, data }) => {
    console.log('Workspace:', data.workspaceId)
    return next()
  })

// Using middleware
const protectedFn = createServerFn()
  .middleware([authMiddleware, loggingMiddleware])
  .handler(async ({ context }) => {
    // context.user is available
    return { user: context.user }
  })
```

### Request Middleware (for Server Routes)

```tsx
const requestMiddleware = createMiddleware({ type: 'request' })
  .server(async ({ next, request }) => {
    // Modify request/response
    const response = await next()
    return response
  })
```

---

## Authentication

### Session Management

```tsx
// utils/session.ts
import { useSession } from '@tanstack/react-start/server'

type SessionData = {
  userId?: string
  email?: string
  role?: string
}

export function useAppSession() {
  return useSession<SessionData>({
    name: 'app-session',
    password: process.env.SESSION_SECRET!, // At least 32 characters
    cookie: {
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'lax',
      httpOnly: true,
    },
  })
}
```

### Auth Server Functions

```tsx
// server/auth.ts
import { createServerFn } from '@tanstack/react-start'
import { redirect } from '@tanstack/react-router'
import { useAppSession } from '../utils/session'

export const loginFn = createServerFn({ method: 'POST' })
  .inputValidator((data: { email: string; password: string }) => data)
  .handler(async ({ data }) => {
    const user = await authenticateUser(data.email, data.password)
    if (!user) return { error: 'Invalid credentials' }
    
    const session = await useAppSession()
    await session.update({ userId: user.id, email: user.email })
    
    throw redirect({ to: '/dashboard' })
  })

export const logoutFn = createServerFn({ method: 'POST' }).handler(async () => {
  const session = await useAppSession()
  await session.clear()
  throw redirect({ to: '/' })
})

export const getCurrentUserFn = createServerFn({ method: 'GET' }).handler(async () => {
  const session = await useAppSession()
  if (!session.data.userId) return null
  return await getUserById(session.data.userId)
})
```

### Protected Routes Layout

```tsx
// routes/_authed.tsx
import { createFileRoute, redirect } from '@tanstack/react-router'
import { getCurrentUserFn } from '../server/auth'

export const Route = createFileRoute('/_authed')({
  beforeLoad: async ({ location }) => {
    const user = await getCurrentUserFn()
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

```tsx
// routes/_authed/dashboard.tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/_authed/dashboard')({
  component: DashboardComponent,
})

function DashboardComponent() {
  const { user } = Route.useRouteContext()
  return <h1>Welcome, {user.email}!</h1>
}
```

---

## Environment Variables

### Security Rules

| Context | Access | Format |
|---------|--------|--------|
| Server Functions | All variables | `process.env.VAR_NAME` |
| Client Code | VITE_ prefixed only | `import.meta.env.VITE_VAR_NAME` |

```env
# .env
DATABASE_URL=postgresql://...    # Server only
JWT_SECRET=super-secret          # Server only
VITE_APP_NAME=My App             # Available on client
VITE_API_URL=https://api.example # Available on client
```

```tsx
// Server function - can access any variable
const getUser = createServerFn().handler(async () => {
  const db = await connect(process.env.DATABASE_URL) // ✅ Server-only
  return db.user.findFirst()
})

// Client component - only VITE_ prefixed
export function AppHeader() {
  return <h1>{import.meta.env.VITE_APP_NAME}</h1> // ✅ Client-safe
  // import.meta.env.DATABASE_URL // ❌ undefined
}
```

---

## Hydration Errors

Common causes: locale/timezone differences, `Date.now()`, random IDs, browser-only APIs.

### Strategies

```tsx
// Strategy 1: Use cookies for client context
const getServerNow = createServerFn().handler(async () => {
  const timeZone = getCookie('tz') || 'UTC'
  return new Intl.DateTimeFormat('en-US', { timeZone }).format(new Date())
})

// Strategy 2: ClientOnly wrapper
import { ClientOnly } from '@tanstack/react-router'

<ClientOnly fallback={<span>—</span>}>
  <RelativeTime ts={someTs} />
</ClientOnly>

// Strategy 3: useHydrated hook
function TimeDisplay() {
  const hydrated = useHydrated()
  return hydrated ? new Date().toLocaleString() : 'Loading...'
}

// Strategy 4: Disable SSR for route
export const Route = createFileRoute('/unstable')({
  ssr: false, // or 'data-only'
  component: () => <ExpensiveViz />,
})

// Strategy 5: Suppress warning (last resort)
<time suppressHydrationWarning>{new Date().toLocaleString()}</time>
```

---

## SSR Modes

### Selective SSR (per-route)

```tsx
// Full SSR (default)
ssr: true

// No SSR - runs loader/component on client only
ssr: false

// Data SSR only - loader on server, component on client
ssr: 'data-only'

// Function form for dynamic control
ssr: ({ request }) => request.url.includes('?bot=true')
```

### SPA Mode (entire app)

```tsx
// vite.config.ts
export default defineConfig({
  plugins: [
    tanstackStart({
      spa: {
        enabled: true,
      },
    }),
  ],
})
```

Benefits: Easier deployment, cheaper hosting, simpler client-side logic.
Caveats: Slower time to content, less SEO friendly.

---

## Error Boundaries

### Global Default

```tsx
// src/router.tsx
export function getRouter() {
  const router = createRouter({
    routeTree,
    defaultErrorComponent: ({ error, reset }) => (
      <div>
        <h1>Something went wrong</h1>
        <p>{error.message}</p>
        <button onClick={reset}>Try again</button>
      </div>
    ),
  })
  return router
}
```

### Per-Route Override

```tsx
export const Route = createFileRoute('/posts/$postId')({
  component: PostComponent,
  errorComponent: ({ error, reset }) => (
    <div>
      <p>Failed to load post: {error.message}</p>
      <button onClick={reset}>Retry</button>
    </div>
  ),
})
```

---

## Tailwind CSS v4 Integration

### Installation

```bash
npm install tailwindcss @tailwindcss/vite
```

### Vite Config

```tsx
// vite.config.ts
import { defineConfig } from 'vite'
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [tanstackStart(), tailwindcss()],
})
```

### CSS File

```css
/* src/styles/app.css */
@import 'tailwindcss';
```

### Root Route

```tsx
// src/routes/__root.tsx
/// <reference types="vite/client" />
import appCss from '../styles/app.css?url'

export const Route = createRootRoute({
  head: () => ({
    links: [{ rel: 'stylesheet', href: appCss }],
  }),
})
```

---

## Path Aliases

### tsconfig.json

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "~/*": ["./src/*"]
    }
  }
}
```

### Vite Config

```tsx
import viteTsConfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [
    viteTsConfigPaths({ projects: ['./tsconfig.json'] }),
    tanstackStart(),
  ],
})
```

```tsx
// Now use clean imports
import { Button } from '~/components/ui/button'
// instead of
import { Button } from '../../../components/ui/button'
```

---

## Database Integration

```tsx
import { createServerFn } from '@tanstack/react-start'

const db = createMyDatabaseClient()

export const getUser = createServerFn().handler(async ({ context }) => {
  return await db.getUser(context.userId)
})

export const createUser = createServerFn({ method: 'POST' })
  .inputValidator(UserSchema)
  .handler(async ({ data }) => {
    return await db.createUser(data)
  })
```

Recommended providers: Neon (Postgres), Convex, Prisma Postgres.

---

## Hosting & Deployment

| Provider | Preset |
|----------|--------|
| Cloudflare Workers ⭐ | `cloudflare-workers` |
| Netlify ⭐ | `netlify` |
| Vercel | `vercel` |
| Node.js | `node-server` |
| Bun | `bun` |
| Railway/Docker | `node-server` |

---

## Common Patterns

### Data Loading with React Query

```tsx
export const Route = createFileRoute('/posts')({
  loader: () => getPosts(),
  component: PostsComponent,
})

function PostsComponent() {
  const initialData = Route.useLoaderData()
  
  const { data } = useQuery({
    queryKey: ['posts'],
    queryFn: () => getPosts(),
    initialData,
  })
  
  return <PostList posts={data} />
}
```

### Form Submission

```tsx
function ContactForm() {
  const submit = useServerFn(submitContactForm)
  
  return (
    <form onSubmit={async (e) => {
      e.preventDefault()
      const formData = new FormData(e.currentTarget)
      await submit({ data: formData })
    }}>
      <input name="email" type="email" required />
      <button type="submit">Submit</button>
    </form>
  )
}
```

### ISR (Incremental Static Regeneration)

Set cache headers in server functions or routes:

```tsx
export const Route = createFileRoute('/blog/$slug')({
  loader: async ({ params }) => {
    const post = await getPost(params.slug)
    return post
  },
  headers: () => ({
    'Cache-Control': 'public, max-age=60, stale-while-revalidate=3600',
  }),
})
```

---

## Quick Reference

| Task | Solution |
|------|----------|
| Create page route | `createFileRoute('/path')({ component })` |
| Dynamic route | `$paramName` in filename |
| Server function | `createServerFn().handler()` |
| API endpoint | `server: { handlers: { GET, POST } }` |
| Protected route | `beforeLoad` with redirect |
| Session access | `useSession()` in server functions |
| Client-only render | `<ClientOnly>` or `ssr: false` |
| Environment secret | `process.env.SECRET` in server fn |
| Public env var | `VITE_` prefix, `import.meta.env` |
