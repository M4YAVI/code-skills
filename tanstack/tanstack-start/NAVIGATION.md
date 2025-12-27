# Navigation, Links & Search Params

Complete guide to navigation patterns in TanStack Start.

---

## Link Component

### Basic Usage

```tsx
import { Link } from '@tanstack/react-router'

// Static route
<Link to="/about">About</Link>

// Dynamic route
<Link to="/posts/$postId" params={{ postId: '123' }}>
  View Post
</Link>

// With search params
<Link to="/products" search={{ category: 'electronics', page: 1 }}>
  Electronics
</Link>

// With hash
<Link to="/docs" hash="installation">
  Installation Guide
</Link>
```

### Active Link Styling

```tsx
<Link
  to="/posts"
  activeProps={{
    className: 'active-link',
    style: { fontWeight: 'bold' },
  }}
  inactiveProps={{
    className: 'inactive-link',
  }}
>
  Posts
</Link>

// With active options
<Link
  to="/posts/$postId"
  params={{ postId: '123' }}
  activeOptions={{
    exact: true, // Only active on exact match
    includeSearch: true, // Include search params in match
    includeHash: true, // Include hash in match
  }}
>
  Post 123
</Link>
```

### Preloading

```tsx
// Preload on hover (default)
<Link to="/posts" preload="intent">
  Posts
</Link>

// Preload when visible in viewport
<Link to="/about" preload="viewport">
  About
</Link>

// Preload immediately on render
<Link to="/dashboard" preload="render">
  Dashboard
</Link>

// Disable preloading
<Link to="/contact" preload={false}>
  Contact
</Link>

// Custom preload delay
<Link to="/products" preloadDelay={500}>
  Products
</Link>
```

### Disabled Links

```tsx
<Link
  to="/checkout"
  disabled={cartEmpty}
  disabledProps={{
    className: 'disabled-link',
    onClick: (e) => e.preventDefault(),
  }}
>
  Checkout
</Link>
```

### Replace vs Push

```tsx
// Push to history (default)
<Link to="/new-page">Go</Link>

// Replace current history entry
<Link to="/new-page" replace>
  Go (Replace)
</Link>
```

---

## Programmatic Navigation

### useNavigate Hook

```tsx
import { useNavigate } from '@tanstack/react-router'

function MyComponent() {
  const navigate = useNavigate()
  
  // Basic navigation
  const goToHome = () => navigate({ to: '/' })
  
  // With params
  const goToPost = (id: string) => 
    navigate({ to: '/posts/$postId', params: { postId: id } })
  
  // With search params
  const search = (query: string) =>
    navigate({ to: '/search', search: { q: query } })
  
  // Replace history
  const replaceToLogin = () =>
    navigate({ to: '/login', replace: true })
  
  // Relative navigation
  const goBack = () => navigate({ to: '..', from: Route.fullPath })
  
  return (
    <button onClick={() => goToPost('123')}>
      View Post
    </button>
  )
}
```

### useRouter Hook

```tsx
import { useRouter } from '@tanstack/react-router'

function MyComponent() {
  const router = useRouter()
  
  // Navigate
  router.navigate({ to: '/posts' })
  
  // Invalidate loaders (refetch data)
  router.invalidate()
  
  // Get current state
  const state = router.state
  
  // History methods
  router.history.back()
  router.history.forward()
  router.history.go(-2)
}
```

### Redirect in Loader/beforeLoad

```tsx
import { redirect } from '@tanstack/react-router'

export const Route = createFileRoute('/dashboard')({
  beforeLoad: async () => {
    const user = await getUser()
    if (!user) {
      throw redirect({
        to: '/login',
        search: { redirect: '/dashboard' },
      })
    }
  },
})
```

---

## Search Params

### Basic Search Params

```tsx
import { Link, useNavigate } from '@tanstack/react-router'

// Reading search params
function ProductsPage() {
  const search = Route.useSearch()
  // search = { category?: string, page?: number, sort?: string }
  
  return <div>Category: {search.category}</div>
}

// Setting search params via Link
<Link to="/products" search={{ category: 'shoes', page: 1 }}>
  Shoes
</Link>

// Setting search params programmatically
const navigate = useNavigate()
navigate({
  to: '/products',
  search: { category: 'shoes', page: 1 },
})

// Updating search params (merge with existing)
navigate({
  search: (prev) => ({ ...prev, page: 2 }),
})
```

### Validated Search Params with Zod

```tsx
import { z } from 'zod'
import { createFileRoute } from '@tanstack/react-router'

// Define search schema
const productSearchSchema = z.object({
  category: z.string().optional(),
  page: z.number().optional().default(1),
  sort: z.enum(['price', 'name', 'date']).optional().default('date'),
  minPrice: z.number().optional(),
  maxPrice: z.number().optional(),
})

type ProductSearch = z.infer<typeof productSearchSchema>

export const Route = createFileRoute('/products')({
  // Validate search params
  validateSearch: productSearchSchema,
  
  // Use search in loader
  loaderDeps: ({ search }) => ({ search }),
  
  loader: async ({ deps: { search } }) => {
    return await getProducts({
      data: {
        category: search.category,
        page: search.page,
        sort: search.sort,
        minPrice: search.minPrice,
        maxPrice: search.maxPrice,
      },
    })
  },
  
  component: ProductsPage,
})

function ProductsPage() {
  const search = Route.useSearch() // Fully typed!
  const navigate = useNavigate()
  
  const setPage = (page: number) => {
    navigate({
      search: (prev) => ({ ...prev, page }),
    })
  }
  
  const setSort = (sort: ProductSearch['sort']) => {
    navigate({
      search: (prev) => ({ ...prev, sort, page: 1 }),
    })
  }
  
  return (
    <div>
      <select 
        value={search.sort} 
        onChange={(e) => setSort(e.target.value as ProductSearch['sort'])}
      >
        <option value="date">Date</option>
        <option value="price">Price</option>
        <option value="name">Name</option>
      </select>
      
      {/* Products list */}
      
      <Pagination 
        currentPage={search.page} 
        onPageChange={setPage} 
      />
    </div>
  )
}
```

### Search Params with Fallback

```tsx
const searchSchema = z.object({
  view: z.enum(['grid', 'list']).catch('grid'), // Fallback to 'grid'
  perPage: z.number().min(1).max(100).catch(20),
  filters: z.array(z.string()).catch([]),
})
```

### Preserving Search Params

```tsx
// Preserve all search params when navigating
<Link
  to="/products/$productId"
  params={{ productId: '123' }}
  search={(prev) => prev} // Keep current search
>
  View Product
</Link>

// Preserve specific params
<Link
  to="/products"
  search={(prev) => ({ category: prev.category })}
>
  Back to Products
</Link>
```

---

## Route Params

### Basic Params

```tsx
// File: routes/posts.$postId.tsx
// URL: /posts/123

export const Route = createFileRoute('/posts/$postId')({
  component: PostPage,
})

function PostPage() {
  const { postId } = Route.useParams()
  // postId = '123'
  
  return <div>Post ID: {postId}</div>
}
```

### Multiple Params

```tsx
// File: routes/users.$userId.posts.$postId.tsx
// URL: /users/abc/posts/123

function UserPostPage() {
  const { userId, postId } = Route.useParams()
  // userId = 'abc', postId = '123'
}
```

### Catch-All / Splat Params

```tsx
// File: routes/docs.$.tsx
// URL: /docs/getting-started/installation

export const Route = createFileRoute('/docs/$')({
  component: DocsPage,
})

function DocsPage() {
  const { _splat } = Route.useParams()
  // _splat = 'getting-started/installation'
  
  const segments = _splat?.split('/') || []
  // segments = ['getting-started', 'installation']
}
```

---

## Navigation Events

### Blocking Navigation

```tsx
import { useBlocker } from '@tanstack/react-router'

function EditForm() {
  const [isDirty, setIsDirty] = useState(false)
  
  useBlocker({
    shouldBlockFn: () => isDirty,
    withResolver: true,
  })
  
  return (
    <form>
      <input onChange={() => setIsDirty(true)} />
      <button type="submit">Save</button>
    </form>
  )
}
```

### Navigation Progress Indicator

```tsx
import { useRouterState } from '@tanstack/react-router'

function NavigationProgress() {
  const isLoading = useRouterState({
    select: (s) => s.status === 'pending',
  })
  
  if (!isLoading) return null
  
  return (
    <div className="fixed top-0 left-0 right-0 h-1 bg-blue-500 animate-pulse" />
  )
}
```

### Match State

```tsx
import { useMatch } from '@tanstack/react-router'

function Sidebar() {
  // Check if route matches
  const postsMatch = useMatch({
    from: '/posts',
    shouldThrow: false,
  })
  
  return (
    <nav>
      <Link 
        to="/posts"
        className={postsMatch ? 'active' : ''}
      >
        Posts
      </Link>
    </nav>
  )
}
```

---

## Preloading Strategies

### Configure Default Preloading

```tsx
// src/router.tsx
export function getRouter() {
  return createRouter({
    routeTree,
    defaultPreload: 'intent', // 'intent' | 'viewport' | 'render' | false
    defaultPreloadDelay: 100, // ms
  })
}
```

### Manual Preloading

```tsx
import { useRouter } from '@tanstack/react-router'

function ProductCard({ product }: { product: Product }) {
  const router = useRouter()
  
  const handleMouseEnter = () => {
    router.preloadRoute({
      to: '/products/$productId',
      params: { productId: product.id },
    })
  }
  
  return (
    <div onMouseEnter={handleMouseEnter}>
      <Link to="/products/$productId" params={{ productId: product.id }}>
        {product.name}
      </Link>
    </div>
  )
}
```

---

## Pending States

### Route Pending Component

```tsx
export const Route = createFileRoute('/posts')({
  pendingComponent: () => <PostsSkeleton />,
  pendingMs: 200, // Show pending after 200ms
  pendingMinMs: 500, // Keep showing for at least 500ms
  component: PostsPage,
})
```

### Global Pending Indicator

```tsx
function GlobalPendingIndicator() {
  const isNavigating = useRouterState({
    select: (s) => s.status === 'pending',
  })
  
  return (
    <div className={`
      fixed top-0 left-0 right-0 h-1 bg-gradient-to-r from-blue-500 to-purple-500
      transition-opacity duration-300
      ${isNavigating ? 'opacity-100' : 'opacity-0'}
    `} />
  )
}

// Add to root layout
function RootComponent() {
  return (
    <>
      <GlobalPendingIndicator />
      <Outlet />
    </>
  )
}
```

---

## Not Found Handling

### Global Not Found

```tsx
// src/router.tsx
export function getRouter() {
  return createRouter({
    routeTree,
    defaultNotFoundComponent: () => (
      <div className="not-found">
        <h1>404 - Page Not Found</h1>
        <Link to="/">Go Home</Link>
      </div>
    ),
  })
}
```

### Route-Level Not Found

```tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params }) => {
    const post = await getPost({ data: { id: params.postId } })
    if (!post) {
      throw notFound()
    }
    return { post }
  },
  notFoundComponent: () => (
    <div>
      <h2>Post not found</h2>
      <Link to="/posts">View all posts</Link>
    </div>
  ),
})
```

### Catch-All 404 Route

```tsx
// routes/$.tsx (catch-all at root level)
export const Route = createFileRoute('/$')({
  component: NotFoundPage,
})

function NotFoundPage() {
  const { _splat } = Route.useParams()
  
  return (
    <div>
      <h1>Page "{_splat}" not found</h1>
      <Link to="/">Go to homepage</Link>
    </div>
  )
}
```

---

## Navigation Guards

### Auth Guard Pattern

```tsx
// routes/_authed.tsx
export const Route = createFileRoute('/_authed')({
  beforeLoad: async ({ location }) => {
    const user = await getCurrentUser()
    
    if (!user) {
      throw redirect({
        to: '/login',
        search: {
          redirect: location.href,
        },
      })
    }
    
    return { user }
  },
})

// routes/_authed/admin.tsx
export const Route = createFileRoute('/_authed/admin')({
  beforeLoad: async ({ context }) => {
    if (context.user.role !== 'admin') {
      throw redirect({ to: '/unauthorized' })
    }
  },
})
```

### Redirect After Login

```tsx
// routes/login.tsx
function LoginPage() {
  const search = Route.useSearch() // { redirect?: string }
  const navigate = useNavigate()
  
  const handleLogin = async (credentials: Credentials) => {
    await login(credentials)
    
    // Redirect to original destination or dashboard
    navigate({
      to: search.redirect || '/dashboard',
      replace: true,
    })
  }
  
  return <LoginForm onSubmit={handleLogin} />
}
```
