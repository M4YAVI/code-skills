# TanStack Start Common Patterns & Recipes

Advanced patterns and real-world recipes for TanStack Start applications.

---

## Data Fetching Patterns

### Pattern 1: Loader + React Query (Recommended)

Best for: Data that needs to be fresh on navigation AND support background refetching.

```tsx
// src/routes/posts.tsx
import { createFileRoute } from '@tanstack/react-router'
import { useQuery, useSuspenseQuery } from '@tanstack/react-query'

const postsQueryOptions = {
  queryKey: ['posts'],
  queryFn: () => getPosts(),
  staleTime: 1000 * 60 * 5, // 5 minutes
}

export const Route = createFileRoute('/posts')({
  loader: ({ context: { queryClient } }) => {
    // Prefetch on server, use cache on client navigation
    return queryClient.ensureQueryData(postsQueryOptions)
  },
  component: PostsComponent,
})

function PostsComponent() {
  // Use suspense query to leverage streamed loader data
  const { data: posts } = useSuspenseQuery(postsQueryOptions)
  
  return (
    <ul>
      {posts.map(post => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  )
}
```

### Pattern 2: Server Function Only

Best for: Simple pages, no background refetching needed.

```tsx
export const Route = createFileRoute('/about')({
  loader: async () => {
    const data = await getAboutData()
    return { data }
  },
  component: () => {
    const { data } = Route.useLoaderData()
    return <div>{data.content}</div>
  },
})
```

### Pattern 3: Parallel Data Loading

Best for: Pages with multiple independent data requirements.

```tsx
export const Route = createFileRoute('/dashboard')({
  loader: async () => {
    // Fetch in parallel
    const [user, stats, notifications] = await Promise.all([
      getCurrentUser(),
      getDashboardStats(),
      getNotifications(),
    ])
    return { user, stats, notifications }
  },
  component: DashboardComponent,
})
```

### Pattern 4: Dependent Data Loading

Best for: When one piece of data depends on another.

```tsx
export const Route = createFileRoute('/users/$userId')({
  loader: async ({ params }) => {
    const user = await getUser({ data: { id: params.userId } })
    // Fetch posts only after we have the user
    const posts = await getUserPosts({ data: { userId: user.id } })
    return { user, posts }
  },
})
```

---

## Form Handling Patterns

### Pattern 1: Basic Form with Server Function

```tsx
import { createServerFn } from '@tanstack/react-start'
import { useServerFn } from '@tanstack/react-start'
import { z } from 'zod'

const ContactSchema = z.object({
  name: z.string().min(1, 'Name required'),
  email: z.string().email('Invalid email'),
  message: z.string().min(10, 'Message too short'),
})

const submitContact = createServerFn({ method: 'POST' })
  .inputValidator(ContactSchema)
  .handler(async ({ data }) => {
    await saveToDatabase(data)
    return { success: true }
  })

function ContactForm() {
  const [errors, setErrors] = useState<Record<string, string>>({})
  const [isPending, setIsPending] = useState(false)
  
  const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault()
    setIsPending(true)
    setErrors({})
    
    const formData = new FormData(e.currentTarget)
    const data = Object.fromEntries(formData)
    
    try {
      await submitContact({ data })
      // Success - redirect or show message
    } catch (error) {
      if (error instanceof z.ZodError) {
        const fieldErrors: Record<string, string> = {}
        error.errors.forEach(err => {
          if (err.path[0]) fieldErrors[err.path[0].toString()] = err.message
        })
        setErrors(fieldErrors)
      }
    } finally {
      setIsPending(false)
    }
  }
  
  return (
    <form onSubmit={handleSubmit}>
      <input name="name" placeholder="Name" />
      {errors.name && <span className="error">{errors.name}</span>}
      
      <input name="email" type="email" placeholder="Email" />
      {errors.email && <span className="error">{errors.email}</span>}
      
      <textarea name="message" placeholder="Message" />
      {errors.message && <span className="error">{errors.message}</span>}
      
      <button type="submit" disabled={isPending}>
        {isPending ? 'Sending...' : 'Send'}
      </button>
    </form>
  )
}
```

### Pattern 2: Progressive Enhancement (No JS Required)

```tsx
const submitForm = createServerFn({ method: 'POST' })
  .inputValidator((data) => {
    const formData = data as FormData
    return {
      email: formData.get('email')?.toString() || '',
    }
  })
  .handler(async ({ data }) => {
    await subscribeToNewsletter(data.email)
    throw redirect({ to: '/thank-you' })
  })

function NewsletterForm() {
  return (
    <form action={submitForm.url} method="POST">
      <input name="email" type="email" required />
      <button type="submit">Subscribe</button>
    </form>
  )
}
```

### Pattern 3: React Query Mutation

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

function CreatePostForm() {
  const queryClient = useQueryClient()
  
  const mutation = useMutation({
    mutationFn: (data: { title: string; content: string }) => 
      createPost({ data }),
    onSuccess: () => {
      // Invalidate posts list
      queryClient.invalidateQueries({ queryKey: ['posts'] })
    },
  })
  
  return (
    <form onSubmit={(e) => {
      e.preventDefault()
      const formData = new FormData(e.currentTarget)
      mutation.mutate({
        title: formData.get('title') as string,
        content: formData.get('content') as string,
      })
    }}>
      <input name="title" />
      <textarea name="content" />
      <button disabled={mutation.isPending}>
        {mutation.isPending ? 'Creating...' : 'Create Post'}
      </button>
      {mutation.isError && <p>Error: {mutation.error.message}</p>}
    </form>
  )
}
```

---

## Authentication Patterns

### Pattern 1: Auth Context Provider

```tsx
// contexts/AuthContext.tsx
import { createContext, useContext, ReactNode } from 'react'

type User = { id: string; email: string; role: string }
type AuthContextType = {
  user: User | null
  isLoading: boolean
  login: (email: string, password: string) => Promise<void>
  logout: () => Promise<void>
}

const AuthContext = createContext<AuthContextType | null>(null)

export function AuthProvider({ 
  children, 
  initialUser 
}: { 
  children: ReactNode
  initialUser: User | null 
}) {
  const [user, setUser] = useState<User | null>(initialUser)
  const [isLoading, setIsLoading] = useState(false)
  
  const login = async (email: string, password: string) => {
    setIsLoading(true)
    try {
      const result = await loginFn({ data: { email, password } })
      if (result.error) throw new Error(result.error)
      setUser(result.user)
    } finally {
      setIsLoading(false)
    }
  }
  
  const logout = async () => {
    await logoutFn()
    setUser(null)
  }
  
  return (
    <AuthContext.Provider value={{ user, isLoading, login, logout }}>
      {children}
    </AuthContext.Provider>
  )
}

export function useAuth() {
  const context = useContext(AuthContext)
  if (!context) throw new Error('useAuth must be within AuthProvider')
  return context
}
```

### Pattern 2: Role-Based Access Control (RBAC)

```tsx
// Middleware for role checking
const requireRole = (allowedRoles: string[]) => 
  createMiddleware({ type: 'function' })
    .server(async ({ next }) => {
      const session = await useAppSession()
      const user = session.data.userId 
        ? await getUserById(session.data.userId) 
        : null
      
      if (!user || !allowedRoles.includes(user.role)) {
        throw new Error('Unauthorized')
      }
      
      return next({ context: { user } })
    })

// Usage
const adminOnlyFn = createServerFn()
  .middleware([requireRole(['admin'])])
  .handler(async ({ context }) => {
    // Only admins reach here
    return { message: `Welcome admin ${context.user.email}` }
  })

// Route-level RBAC
export const Route = createFileRoute('/_authed/admin')({
  beforeLoad: async () => {
    const user = await getCurrentUserFn()
    if (user?.role !== 'admin') {
      throw redirect({ to: '/unauthorized' })
    }
    return { user }
  },
})
```

### Pattern 3: OAuth Flow

```tsx
// routes/auth/callback.tsx
export const Route = createFileRoute('/auth/callback')({
  loader: async ({ search }) => {
    const { code, state } = search as { code: string; state: string }
    
    // Exchange code for tokens
    const tokens = await exchangeCodeForTokens({ data: { code, state } })
    
    if (tokens.error) {
      throw redirect({ to: '/login', search: { error: tokens.error } })
    }
    
    // Create session
    const session = await useAppSession()
    await session.update({
      userId: tokens.user.id,
      accessToken: tokens.accessToken,
    })
    
    throw redirect({ to: '/dashboard' })
  },
})
```

---

## Layout Patterns

### Pattern 1: Nested Layouts

```
routes/
├── _layout.tsx           # Shared header/footer
├── _layout/
│   ├── index.tsx         # Home page
│   ├── about.tsx         # About page
│   └── _sidebar.tsx      # Sidebar layout
│       └── dashboard.tsx # Dashboard with sidebar
```

```tsx
// routes/_layout.tsx
export const Route = createFileRoute('/_layout')({
  component: () => (
    <div>
      <Header />
      <main>
        <Outlet />
      </main>
      <Footer />
    </div>
  ),
})

// routes/_layout/_sidebar.tsx
export const Route = createFileRoute('/_layout/_sidebar')({
  component: () => (
    <div className="flex">
      <Sidebar />
      <div className="flex-1">
        <Outlet />
      </div>
    </div>
  ),
})
```

### Pattern 2: Conditional Layouts Based on Auth

```tsx
// routes/_authed.tsx
export const Route = createFileRoute('/_authed')({
  beforeLoad: async () => {
    const user = await getCurrentUserFn()
    if (!user) throw redirect({ to: '/login' })
    return { user }
  },
  component: () => {
    const { user } = Route.useRouteContext()
    return (
      <div>
        <AuthenticatedHeader user={user} />
        <Outlet />
      </div>
    )
  },
})

// routes/_public.tsx
export const Route = createFileRoute('/_public')({
  component: () => (
    <div>
      <PublicHeader />
      <Outlet />
    </div>
  ),
})
```

---

## Error Handling Patterns

### Pattern 1: Global Error Boundary with Reporting

```tsx
// src/router.tsx
function GlobalErrorComponent({ error, reset }: ErrorComponentProps) {
  // Report to error tracking service
  useEffect(() => {
    reportError(error)
  }, [error])
  
  return (
    <div className="error-container">
      <h1>Something went wrong</h1>
      <p>{error.message}</p>
      <div className="error-actions">
        <button onClick={reset}>Try Again</button>
        <button onClick={() => window.location.href = '/'}>
          Go Home
        </button>
      </div>
    </div>
  )
}

export function getRouter() {
  return createRouter({
    routeTree,
    defaultErrorComponent: GlobalErrorComponent,
  })
}
```

### Pattern 2: Typed Error Responses

```tsx
// types/errors.ts
export class AppError extends Error {
  constructor(
    message: string,
    public code: string,
    public statusCode: number = 400
  ) {
    super(message)
    this.name = 'AppError'
  }
}

export class NotFoundError extends AppError {
  constructor(resource: string) {
    super(`${resource} not found`, 'NOT_FOUND', 404)
  }
}

export class UnauthorizedError extends AppError {
  constructor() {
    super('Unauthorized', 'UNAUTHORIZED', 401)
  }
}

// Usage in server function
const getPost = createServerFn()
  .inputValidator((data: { id: string }) => data)
  .handler(async ({ data }) => {
    const post = await db.posts.find(data.id)
    if (!post) throw new NotFoundError('Post')
    return post
  })
```

### Pattern 3: Error Boundary with Different States

```tsx
function PostErrorComponent({ error, reset }: ErrorComponentProps) {
  if (error instanceof NotFoundError) {
    return (
      <div className="not-found">
        <h2>Post Not Found</h2>
        <Link to="/posts">View All Posts</Link>
      </div>
    )
  }
  
  if (error instanceof UnauthorizedError) {
    return (
      <div className="unauthorized">
        <h2>Please Log In</h2>
        <Link to="/login">Go to Login</Link>
      </div>
    )
  }
  
  // Generic error
  return (
    <div className="error">
      <h2>Error</h2>
      <p>{error.message}</p>
      <button onClick={reset}>Retry</button>
    </div>
  )
}
```

---

## Optimistic Updates Pattern

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

function TodoItem({ todo }: { todo: Todo }) {
  const queryClient = useQueryClient()
  
  const toggleMutation = useMutation({
    mutationFn: (completed: boolean) => 
      updateTodo({ data: { id: todo.id, completed } }),
    
    // Optimistic update
    onMutate: async (completed) => {
      // Cancel outgoing refetches
      await queryClient.cancelQueries({ queryKey: ['todos'] })
      
      // Snapshot previous value
      const previousTodos = queryClient.getQueryData(['todos'])
      
      // Optimistically update
      queryClient.setQueryData(['todos'], (old: Todo[]) =>
        old.map(t => t.id === todo.id ? { ...t, completed } : t)
      )
      
      // Return context for rollback
      return { previousTodos }
    },
    
    // Rollback on error
    onError: (err, completed, context) => {
      queryClient.setQueryData(['todos'], context?.previousTodos)
    },
    
    // Refetch after success or error
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] })
    },
  })
  
  return (
    <label>
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={(e) => toggleMutation.mutate(e.target.checked)}
      />
      {todo.title}
    </label>
  )
}
```

---

## Search & Pagination Pattern

```tsx
import { createFileRoute, useNavigate } from '@tanstack/react-router'
import { z } from 'zod'

const searchSchema = z.object({
  q: z.string().optional(),
  page: z.number().optional().default(1),
  limit: z.number().optional().default(10),
})

export const Route = createFileRoute('/products')({
  validateSearch: searchSchema,
  
  loaderDeps: ({ search }) => ({ search }),
  
  loader: async ({ deps: { search } }) => {
    return await searchProducts({
      data: {
        query: search.q,
        page: search.page,
        limit: search.limit,
      },
    })
  },
  
  component: ProductsPage,
})

function ProductsPage() {
  const { products, total, page, limit } = Route.useLoaderData()
  const search = Route.useSearch()
  const navigate = useNavigate()
  
  const totalPages = Math.ceil(total / limit)
  
  return (
    <div>
      <input
        type="search"
        defaultValue={search.q}
        onChange={(e) => {
          navigate({
            search: { ...search, q: e.target.value, page: 1 },
          })
        }}
        placeholder="Search products..."
      />
      
      <ul>
        {products.map(product => (
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
      
      <div className="pagination">
        <button
          disabled={page <= 1}
          onClick={() => navigate({ search: { ...search, page: page - 1 } })}
        >
          Previous
        </button>
        <span>Page {page} of {totalPages}</span>
        <button
          disabled={page >= totalPages}
          onClick={() => navigate({ search: { ...search, page: page + 1 } })}
        >
          Next
        </button>
      </div>
    </div>
  )
}
```

---

## File Upload Pattern

```tsx
const uploadFile = createServerFn({ method: 'POST' })
  .inputValidator((data) => {
    if (!(data instanceof FormData)) throw new Error('Expected FormData')
    const file = data.get('file') as File
    if (!file) throw new Error('No file provided')
    if (file.size > 5 * 1024 * 1024) throw new Error('File too large (max 5MB)')
    return { file, name: data.get('name')?.toString() }
  })
  .handler(async ({ data }) => {
    const buffer = await data.file.arrayBuffer()
    const fileName = `${Date.now()}-${data.file.name}`
    
    // Upload to S3, Cloudflare R2, etc.
    const url = await uploadToStorage(buffer, fileName)
    
    return { url, fileName }
  })

function FileUploadForm() {
  const [uploading, setUploading] = useState(false)
  const [preview, setPreview] = useState<string | null>(null)
  
  const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault()
    setUploading(true)
    
    const formData = new FormData(e.currentTarget)
    
    try {
      const result = await uploadFile({ data: formData })
      console.log('Uploaded:', result.url)
    } catch (error) {
      console.error('Upload failed:', error)
    } finally {
      setUploading(false)
    }
  }
  
  return (
    <form onSubmit={handleSubmit}>
      <input
        type="file"
        name="file"
        accept="image/*"
        onChange={(e) => {
          const file = e.target.files?.[0]
          if (file) setPreview(URL.createObjectURL(file))
        }}
      />
      {preview && <img src={preview} alt="Preview" />}
      <button type="submit" disabled={uploading}>
        {uploading ? 'Uploading...' : 'Upload'}
      </button>
    </form>
  )
}
```

---

## Websocket/Real-time Pattern

```tsx
// Since server functions are request-response, use external services for real-time
// Example with Pusher/Ably/Supabase Realtime

function ChatRoom({ roomId }: { roomId: string }) {
  const [messages, setMessages] = useState<Message[]>([])
  
  // Initial load via server function
  const { data: initialMessages } = useSuspenseQuery({
    queryKey: ['messages', roomId],
    queryFn: () => getMessages({ data: { roomId } }),
  })
  
  // Real-time subscription
  useEffect(() => {
    const channel = supabase
      .channel(`room:${roomId}`)
      .on('broadcast', { event: 'message' }, ({ payload }) => {
        setMessages(prev => [...prev, payload])
      })
      .subscribe()
    
    return () => {
      channel.unsubscribe()
    }
  }, [roomId])
  
  // Send message via server function
  const sendMessage = async (content: string) => {
    await createMessage({ data: { roomId, content } })
    // Broadcast happens on server side
  }
  
  return (
    <div>
      {[...initialMessages, ...messages].map(msg => (
        <div key={msg.id}>{msg.content}</div>
      ))}
      <MessageInput onSend={sendMessage} />
    </div>
  )
}
```
