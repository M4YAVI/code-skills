# TanStack Query + Start Integration

Complete guide to integrating TanStack Query with TanStack Start for optimal data fetching.

---

## Setup

### Install TanStack Query

```bash
npm install @tanstack/react-query
```

### Configure QueryClient in Router

```tsx
// src/router.tsx
import { createRouter } from '@tanstack/react-router'
import { QueryClient } from '@tanstack/react-query'
import { routeTree } from './routeTree.gen'

export function getRouter() {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 1000 * 60, // 1 minute
        gcTime: 1000 * 60 * 5, // 5 minutes (formerly cacheTime)
      },
    },
  })

  const router = createRouter({
    routeTree,
    context: {
      queryClient,
    },
  })

  return router
}

// Type augmentation for router context
declare module '@tanstack/react-router' {
  interface Register {
    router: ReturnType<typeof getRouter>
  }
}
```

### Add QueryClientProvider in Root

```tsx
// src/routes/__root.tsx
import { QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'

export const Route = createRootRouteWithContext<{
  queryClient: QueryClient
}>()({
  component: RootComponent,
})

function RootComponent() {
  const { queryClient } = Route.useRouteContext()
  
  return (
    <QueryClientProvider client={queryClient}>
      <html>
        <head><HeadContent /></head>
        <body>
          <Outlet />
          <Scripts />
          <ReactQueryDevtools initialIsOpen={false} />
        </body>
      </html>
    </QueryClientProvider>
  )
}
```

---

## Data Fetching Patterns

### Pattern 1: Prefetch in Loader + useSuspenseQuery

**Best for:** Data that must be available immediately, with background refetching.

```tsx
// Define query options (reusable)
import { queryOptions } from '@tanstack/react-query'

export const postsQueryOptions = queryOptions({
  queryKey: ['posts'],
  queryFn: () => getPosts(),
  staleTime: 1000 * 60 * 5, // 5 minutes
})

export const postQueryOptions = (postId: string) =>
  queryOptions({
    queryKey: ['posts', postId],
    queryFn: () => getPost({ data: { id: postId } }),
    staleTime: 1000 * 60 * 5,
  })

// Route with prefetching
export const Route = createFileRoute('/posts')({
  loader: async ({ context: { queryClient } }) => {
    // Prefetch - doesn't throw if fails
    await queryClient.prefetchQuery(postsQueryOptions)
    // Or ensure data exists (throws on error)
    // await queryClient.ensureQueryData(postsQueryOptions)
  },
  component: PostsComponent,
})

function PostsComponent() {
  // Use suspense query - data is guaranteed from loader
  const { data: posts } = useSuspenseQuery(postsQueryOptions)
  
  return (
    <ul>
      {posts.map(post => (
        <li key={post.id}>
          <Link to="/posts/$postId" params={{ postId: post.id }}>
            {post.title}
          </Link>
        </li>
      ))}
    </ul>
  )
}
```

### Pattern 2: Ensure Data in Loader

**Best for:** Critical data that must exist before rendering.

```tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ context: { queryClient }, params }) => {
    // This will throw if data can't be fetched
    const post = await queryClient.ensureQueryData(
      postQueryOptions(params.postId)
    )
    return { post }
  },
  component: PostComponent,
})

function PostComponent() {
  const { postId } = Route.useParams()
  
  // Data already in cache from loader
  const { data: post } = useSuspenseQuery(postQueryOptions(postId))
  
  return <article>{post.content}</article>
}
```

### Pattern 3: Parallel Prefetching

**Best for:** Pages with multiple data requirements.

```tsx
export const Route = createFileRoute('/dashboard')({
  loader: async ({ context: { queryClient } }) => {
    // Prefetch all in parallel
    await Promise.all([
      queryClient.prefetchQuery(userQueryOptions),
      queryClient.prefetchQuery(statsQueryOptions),
      queryClient.prefetchQuery(notificationsQueryOptions),
    ])
  },
  component: DashboardComponent,
})

function DashboardComponent() {
  const { data: user } = useSuspenseQuery(userQueryOptions)
  const { data: stats } = useSuspenseQuery(statsQueryOptions)
  const { data: notifications } = useSuspenseQuery(notificationsQueryOptions)
  
  return (
    <div>
      <UserCard user={user} />
      <StatsChart stats={stats} />
      <NotificationList notifications={notifications} />
    </div>
  )
}
```

### Pattern 4: Deferred Loading with useQuery

**Best for:** Non-critical data that can load after initial render.

```tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ context: { queryClient }, params }) => {
    // Only prefetch critical data
    await queryClient.ensureQueryData(postQueryOptions(params.postId))
    // Don't wait for comments
  },
  component: PostComponent,
})

function PostComponent() {
  const { postId } = Route.useParams()
  
  // Critical - already in cache
  const { data: post } = useSuspenseQuery(postQueryOptions(postId))
  
  // Deferred - loads after render
  const { data: comments, isLoading } = useQuery({
    queryKey: ['posts', postId, 'comments'],
    queryFn: () => getComments({ data: { postId } }),
  })
  
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
      
      <section>
        <h2>Comments</h2>
        {isLoading ? (
          <div>Loading comments...</div>
        ) : (
          comments?.map(c => <Comment key={c.id} comment={c} />)
        )}
      </section>
    </article>
  )
}
```

---

## Mutations

### Basic Mutation

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

function CreatePostForm() {
  const queryClient = useQueryClient()
  const navigate = useNavigate()
  
  const mutation = useMutation({
    mutationFn: (data: { title: string; content: string }) =>
      createPost({ data }),
    onSuccess: (newPost) => {
      // Invalidate posts list
      queryClient.invalidateQueries({ queryKey: ['posts'] })
      // Navigate to new post
      navigate({ to: '/posts/$postId', params: { postId: newPost.id } })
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
      <input name="title" required />
      <textarea name="content" required />
      <button type="submit" disabled={mutation.isPending}>
        {mutation.isPending ? 'Creating...' : 'Create Post'}
      </button>
      {mutation.error && <p className="error">{mutation.error.message}</p>}
    </form>
  )
}
```

### Optimistic Mutation

```tsx
function ToggleLikeButton({ postId, isLiked }: Props) {
  const queryClient = useQueryClient()
  
  const mutation = useMutation({
    mutationFn: () => toggleLike({ data: { postId } }),
    
    // Optimistic update
    onMutate: async () => {
      // Cancel refetches
      await queryClient.cancelQueries({ queryKey: ['posts', postId] })
      
      // Snapshot
      const previous = queryClient.getQueryData(['posts', postId])
      
      // Optimistically update
      queryClient.setQueryData(['posts', postId], (old: Post) => ({
        ...old,
        isLiked: !old.isLiked,
        likeCount: old.isLiked ? old.likeCount - 1 : old.likeCount + 1,
      }))
      
      return { previous }
    },
    
    // Rollback on error
    onError: (err, variables, context) => {
      queryClient.setQueryData(['posts', postId], context?.previous)
    },
    
    // Refetch after settle
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['posts', postId] })
    },
  })
  
  return (
    <button 
      onClick={() => mutation.mutate()}
      disabled={mutation.isPending}
    >
      {isLiked ? '❤️' : '🤍'} Like
    </button>
  )
}
```

---

## Invalidation Patterns

### After Mutation

```tsx
const mutation = useMutation({
  mutationFn: createComment,
  onSuccess: () => {
    // Invalidate specific query
    queryClient.invalidateQueries({ queryKey: ['posts', postId, 'comments'] })
    
    // Invalidate all posts queries
    queryClient.invalidateQueries({ queryKey: ['posts'] })
    
    // Invalidate everything
    queryClient.invalidateQueries()
  },
})
```

### Route-Based Invalidation

```tsx
// Invalidate when navigating away
export const Route = createFileRoute('/posts/$postId/edit')({
  beforeLoad: () => {
    // Will refetch when returning to this route
  },
  onLeave: ({ context: { queryClient } }) => {
    queryClient.invalidateQueries({ queryKey: ['posts'] })
  },
})
```

### Time-Based Refetching

```tsx
const { data } = useQuery({
  queryKey: ['notifications'],
  queryFn: getNotifications,
  refetchInterval: 30000, // Refetch every 30 seconds
  refetchIntervalInBackground: true, // Even when tab is hidden
})
```

---

## Suspense Boundaries

### Route-Level Suspense

```tsx
export const Route = createFileRoute('/posts')({
  pendingComponent: () => <PostsSkeleton />,
  errorComponent: ({ error }) => <PostsError error={error} />,
  component: PostsComponent,
})
```

### Component-Level Suspense

```tsx
function Dashboard() {
  return (
    <div>
      <Suspense fallback={<StatsSkeleton />}>
        <StatsPanel />
      </Suspense>
      
      <Suspense fallback={<ActivitySkeleton />}>
        <ActivityFeed />
      </Suspense>
    </div>
  )
}

function StatsPanel() {
  const { data } = useSuspenseQuery(statsQueryOptions)
  return <Stats data={data} />
}
```

---

## Infinite Queries

```tsx
const postsInfiniteQueryOptions = infiniteQueryOptions({
  queryKey: ['posts', 'infinite'],
  queryFn: ({ pageParam }) => 
    getPosts({ data: { cursor: pageParam, limit: 10 } }),
  initialPageParam: null as string | null,
  getNextPageParam: (lastPage) => lastPage.nextCursor,
})

function InfinitePostsList() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useSuspenseInfiniteQuery(postsInfiniteQueryOptions)
  
  return (
    <div>
      {data.pages.flatMap(page => 
        page.posts.map(post => <PostCard key={post.id} post={post} />)
      )}
      
      <button
        onClick={() => fetchNextPage()}
        disabled={!hasNextPage || isFetchingNextPage}
      >
        {isFetchingNextPage ? 'Loading...' : hasNextPage ? 'Load More' : 'No more posts'}
      </button>
    </div>
  )
}
```

---

## Query Key Factory Pattern

```tsx
// queryKeys.ts
export const queryKeys = {
  all: ['posts'] as const,
  lists: () => [...queryKeys.all, 'list'] as const,
  list: (filters: PostFilters) => [...queryKeys.lists(), filters] as const,
  details: () => [...queryKeys.all, 'detail'] as const,
  detail: (id: string) => [...queryKeys.details(), id] as const,
  comments: (postId: string) => [...queryKeys.detail(postId), 'comments'] as const,
}

// Usage
queryClient.invalidateQueries({ queryKey: queryKeys.lists() })
queryClient.invalidateQueries({ queryKey: queryKeys.detail(postId) })
```

---

## Server State vs Client State

```tsx
// Server state - use React Query
const { data: posts } = useQuery({
  queryKey: ['posts'],
  queryFn: getPosts,
})

// Client state - use React state or Zustand
const [isModalOpen, setIsModalOpen] = useState(false)

// URL state - use router search params
const search = Route.useSearch()
const navigate = useNavigate()

function setFilter(filter: string) {
  navigate({ search: { ...search, filter } })
}
```

---

## DevTools Setup

```tsx
// src/routes/__root.tsx
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'

function RootComponent() {
  return (
    <QueryClientProvider client={queryClient}>
      {/* ... */}
      
      {/* Only in development */}
      {import.meta.env.DEV && (
        <ReactQueryDevtools 
          initialIsOpen={false}
          buttonPosition="bottom-right"
        />
      )}
    </QueryClientProvider>
  )
}
```

---

## Best Practices

### 1. Define Query Options Separately

```tsx
// ✅ Good - reusable, type-safe
export const userQueryOptions = queryOptions({
  queryKey: ['user'],
  queryFn: getUser,
})

// ❌ Bad - inline, not reusable
useQuery({
  queryKey: ['user'],
  queryFn: getUser,
})
```

### 2. Use staleTime Appropriately

```tsx
// Frequently changing data
staleTime: 0 // Always refetch

// Semi-static data  
staleTime: 1000 * 60 * 5 // 5 minutes

// Rarely changing data
staleTime: Infinity // Only fetch once
```

### 3. Prefetch on Hover/Intent

```tsx
function PostLink({ post }: { post: Post }) {
  const queryClient = useQueryClient()
  
  return (
    <Link
      to="/posts/$postId"
      params={{ postId: post.id }}
      onMouseEnter={() => {
        // Prefetch on hover
        queryClient.prefetchQuery(postQueryOptions(post.id))
      }}
    >
      {post.title}
    </Link>
  )
}
```

### 4. Handle Loading and Error States

```tsx
function PostsList() {
  const { data, isLoading, error, refetch } = useQuery(postsQueryOptions)
  
  if (isLoading) return <PostsSkeleton />
  if (error) return <ErrorMessage error={error} onRetry={refetch} />
  
  return <PostsGrid posts={data} />
}
```
