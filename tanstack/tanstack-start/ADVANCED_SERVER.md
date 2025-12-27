# Advanced Server Function Features

## Streaming Responses

### Stream Text

```tsx
export const streamText = createServerFn().handler(async function* () {
  yield 'Starting...\n'
  await delay(500)
  yield 'Processing...\n'
  await delay(500)
  yield 'Done!'
})

// Usage in component
function StreamingComponent() {
  const [text, setText] = useState('')
  
  async function startStream() {
    for await (const chunk of await streamText()) {
      setText(prev => prev + chunk)
    }
  }
  
  return (
    <div>
      <button onClick={startStream}>Start</button>
      <pre>{text}</pre>
    </div>
  )
}
```

### Stream JSON Objects

```tsx
export const streamItems = createServerFn().handler(async function* () {
  const items = await fetchManyItems()
  for (const item of items) {
    yield item // Each item streamed as it's ready
    await delay(100)
  }
})
```

---

## Request Cancellation

```tsx
export const searchItems = createServerFn()
  .inputValidator(z.object({ query: z.string() }))
  .handler(async ({ data, signal }) => {
    // signal is AbortSignal - check if cancelled
    const results = await fetch(`/api/search?q=${data.query}`, { signal })
    
    // Or check manually
    if (signal.aborted) {
      throw new Error('Request cancelled')
    }
    
    return results.json()
  })

// Client auto-cancels on component unmount or new request
function SearchComponent() {
  const [query, setQuery] = useState('')
  const debouncedQuery = useDebounce(query, 300)
  
  const { data } = useQuery({
    queryKey: ['search', debouncedQuery],
    queryFn: ({ signal }) => searchItems({ data: { query: debouncedQuery }, signal }),
    enabled: debouncedQuery.length > 0,
  })
}
```

---

## Raw Response Returns

```tsx
export const downloadFile = createServerFn()
  .inputValidator(z.object({ fileId: z.string() }))
  .handler(async ({ data }) => {
    const file = await getFile(data.fileId)
    
    // Return raw Response object
    return new Response(file.buffer, {
      headers: {
        'Content-Type': file.mimeType,
        'Content-Disposition': `attachment; filename="${file.name}"`,
      },
    })
  })

export const getImage = createServerFn()
  .inputValidator(z.object({ id: z.string() }))
  .handler(async ({ data }) => {
    const imageBuffer = await fetchImage(data.id)
    
    return new Response(imageBuffer, {
      headers: {
        'Content-Type': 'image/png',
        'Cache-Control': 'public, max-age=31536000',
      },
    })
  })
```

---

## Cookie Management

```tsx
import { getCookie, setCookie, deleteCookie } from '@tanstack/react-start/server'

export const setTheme = createServerFn({ method: 'POST' })
  .inputValidator(z.object({ theme: z.enum(['light', 'dark']) }))
  .handler(async ({ data }) => {
    setCookie('theme', data.theme, {
      maxAge: 60 * 60 * 24 * 365, // 1 year
      path: '/',
      httpOnly: false, // Allow client JS to read
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'lax',
    })
    return { success: true }
  })

export const getTheme = createServerFn().handler(async () => {
  return getCookie('theme') || 'light'
})

export const clearPreferences = createServerFn({ method: 'POST' }).handler(async () => {
  deleteCookie('theme')
  deleteCookie('locale')
  return { success: true }
})
```

---

## Request/Response Headers

```tsx
import { 
  getRequestHeader, 
  setResponseHeader,
  getRequestHeaders,
} from '@tanstack/react-start/server'

export const trackRequest = createServerFn().handler(async () => {
  // Read request headers
  const userAgent = getRequestHeader('User-Agent')
  const acceptLanguage = getRequestHeader('Accept-Language')
  const allHeaders = getRequestHeaders()
  
  // Set response headers
  setResponseHeader('X-Request-Id', crypto.randomUUID())
  setResponseHeader('Cache-Control', 'private, max-age=60')
  
  return { userAgent, acceptLanguage }
})
```

---

## Server Context Access

```tsx
import { getWebRequest } from '@tanstack/react-start/server'

export const getClientIp = createServerFn().handler(async () => {
  const request = getWebRequest()
  
  // Access full Request object
  const ip = request.headers.get('x-forwarded-for') 
    || request.headers.get('x-real-ip')
    || 'unknown'
  
  const url = new URL(request.url)
  
  return { ip, path: url.pathname }
})
```

---

## Global Middleware

```tsx
// src/middleware/global.ts
import { createMiddleware } from '@tanstack/react-start'

export const globalMiddleware = createMiddleware({ type: 'function' })
  .server(async ({ next }) => {
    const start = Date.now()
    
    try {
      const result = await next()
      console.log(`Request completed in ${Date.now() - start}ms`)
      return result
    } catch (error) {
      console.error('Request failed:', error)
      throw error
    }
  })

// Apply to all server functions via composition
export const createAppServerFn = () => 
  createServerFn().middleware([globalMiddleware])

// Usage
export const getUser = createAppServerFn().handler(async () => {
  return await db.users.findFirst()
})
```

---

## Middleware Composition

```tsx
const logMiddleware = createMiddleware({ type: 'function' })
  .server(async ({ next }) => {
    console.log('Before')
    const result = await next()
    console.log('After')
    return result
  })

const authMiddleware = createMiddleware({ type: 'function' })
  .server(async ({ next }) => {
    const user = await getUser()
    if (!user) throw redirect({ to: '/login' })
    return next({ context: { user } })
  })

const adminMiddleware = createMiddleware({ type: 'function' })
  .middleware([authMiddleware]) // Depends on auth
  .server(async ({ next, context }) => {
    if (context.user.role !== 'admin') {
      throw new Error('Unauthorized')
    }
    return next()
  })

// Composed middleware chain: log -> auth -> admin -> handler
export const adminAction = createServerFn()
  .middleware([logMiddleware, adminMiddleware])
  .handler(async ({ context }) => {
    return { admin: context.user }
  })
```

---

## Rate Limiting Pattern

```tsx
const rateLimits = new Map<string, { count: number; resetAt: number }>()

const rateLimitMiddleware = createMiddleware({ type: 'function' })
  .server(async ({ next }) => {
    const ip = getRequestHeader('x-forwarded-for') || 'unknown'
    const now = Date.now()
    const limit = rateLimits.get(ip)
    
    if (limit && limit.resetAt > now && limit.count >= 100) {
      throw new Error('Rate limit exceeded')
    }
    
    if (!limit || limit.resetAt <= now) {
      rateLimits.set(ip, { count: 1, resetAt: now + 60000 })
    } else {
      limit.count++
    }
    
    return next()
  })
```

---

## Error Serialization

```tsx
class ApiError extends Error {
  constructor(
    message: string,
    public code: string,
    public status: number = 400
  ) {
    super(message)
  }
}

export const riskyOperation = createServerFn().handler(async () => {
  try {
    return await doSomethingRisky()
  } catch (error) {
    if (error instanceof ApiError) {
      // Serialize for client
      return { 
        error: true, 
        code: error.code, 
        message: error.message 
      }
    }
    throw error
  }
})
```

---

## Type-Safe Context Chain

```tsx
// Each middleware adds to context type
const authMiddleware = createMiddleware({ type: 'function' })
  .server(async ({ next }) => {
    const user = await getUser()
    return next({ context: { user } }) // adds { user: User }
  })

const workspaceMiddleware = createMiddleware({ type: 'function' })
  .middleware([authMiddleware])
  .inputValidator(z.object({ workspaceId: z.string() }))
  .server(async ({ next, context, data }) => {
    const workspace = await getWorkspace(data.workspaceId, context.user.id)
    return next({ context: { ...context, workspace } }) // adds { workspace: Workspace }
  })

// Handler has fully typed context
export const workspaceAction = createServerFn()
  .middleware([workspaceMiddleware])
  .handler(async ({ context }) => {
    // context: { user: User, workspace: Workspace }
    return context.workspace.settings
  })
```

---

## Quick Reference

| Feature | API |
|---------|-----|
| Stream data | `async function*` handler |
| Cancel request | Access `signal` in handler |
| Raw response | Return `Response` object |
| Get cookie | `getCookie(name)` |
| Set cookie | `setCookie(name, value, options)` |
| Request header | `getRequestHeader(name)` |
| Response header | `setResponseHeader(name, value)` |
| Full request | `getWebRequest()` |
