---
name: tanstack-query-react
description: Master server state management with TanStack Query (React Query v5). Use for data fetching, caching, mutations, optimistic updates, pagination, infinite scroll, SSR/hydration, and real-time sync. Covers useQuery, useMutation, useInfiniteQuery, query keys, invalidation, prefetching, and TypeScript patterns.
---

# TanStack Query for React (v5)

TanStack Query (formerly React Query) is the standard for server state management in React. It handles fetching, caching, synchronizing, and updating server data with zero configuration.

## Installation

```bash
npm install @tanstack/react-query
# Optional devtools
npm install @tanstack/react-query-devtools
```

## Core Concepts

1. **Server State ≠ Client State**: Server data is remote, async, and can change without your knowledge
2. **Smart Caching**: Automatic background updates, deduplication, and garbage collection
3. **Declarative**: Queries are dependencies tied to unique keys
4. **Zero Config**: Works out-of-the-box with sensible defaults

---

## Quick Start

```tsx
import { QueryClient, QueryClientProvider, useQuery } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'

const queryClient = new QueryClient()

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Todos />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  )
}

function Todos() {
  const { isPending, isError, data, error } = useQuery({
    queryKey: ['todos'],
    queryFn: () => fetch('/api/todos').then(res => res.json()),
  })

  if (isPending) return <div>Loading...</div>
  if (isError) return <div>Error: {error.message}</div>

  return (
    <ul>
      {data.map(todo => (
        <li key={todo.id}>{todo.title}</li>
      ))}
    </ul>
  )
}
```

---

## Query Keys

Query keys uniquely identify cached data. **Always use arrays.**

```tsx
// ✅ Simple key
useQuery({ queryKey: ['todos'], queryFn: fetchTodos })

// ✅ Key with ID
useQuery({ queryKey: ['todo', todoId], queryFn: () => fetchTodoById(todoId) })

// ✅ Key with filters (object order doesn't matter)
useQuery({ queryKey: ['todos', { status: 'done', page: 3 }], queryFn: fetchTodos })

// ⚠️ Array order DOES matter
['todos', 5] !== ['todos', 5, 'preview']
```

> **Rule**: If a variable affects the query result, include it in the query key.

---

## useQuery (Reading Data)

```tsx
const {
  data,           // The query result
  error,          // Error object if failed
  isPending,      // No data yet (first load)
  isError,        // Query errored
  isSuccess,      // Query succeeded
  isFetching,     // Currently fetching (including background)
  isStale,        // Data is stale
  refetch,        // Manual refetch function
  fetchStatus,    // 'fetching' | 'paused' | 'idle'
} = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  staleTime: 5 * 60 * 1000,    // Fresh for 5 minutes
  gcTime: 30 * 60 * 1000,      // Keep in cache 30 minutes (was cacheTime)
  refetchOnWindowFocus: true,  // Refetch when window regains focus
  refetchInterval: 60000,      // Poll every 60 seconds
  retry: 3,                    // Retry failed queries 3 times
  enabled: !!userId,           // Only run when userId exists
  select: data => data.filter(t => t.done), // Transform data
})
```

### Query States

| `status` | `isPending` | `isError` | `isSuccess` | Meaning |
|----------|-------------|-----------|-------------|---------|
| `pending` | ✅ | - | - | No data yet |
| `error` | - | ✅ | - | Query failed |
| `success` | - | - | ✅ | Data available |

### Fetch Status (independent of status)

| `fetchStatus` | Meaning |
|---------------|---------|
| `fetching` | Query is running |
| `paused` | Query wants to run but is paused (network) |
| `idle` | Query is not running |

---

## useMutation (Creating/Updating/Deleting)

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

function AddTodo() {
  const queryClient = useQueryClient()
  
  const mutation = useMutation({
    mutationFn: (newTodo: Todo) => axios.post('/api/todos', newTodo),
    onSuccess: () => {
      // Invalidate and refetch
      queryClient.invalidateQueries({ queryKey: ['todos'] })
    },
  })

  return (
    <button
      onClick={() => mutation.mutate({ title: 'New Todo' })}
      disabled={mutation.isPending}
    >
      {mutation.isPending ? 'Adding...' : 'Add Todo'}
    </button>
  )
}
```

### Mutation Callbacks

```tsx
useMutation({
  mutationFn: updateTodo,
  onMutate: async (variables) => {
    // Called before mutation, return value passed to onError/onSettled
    return { previousData: queryClient.getQueryData(['todos']) }
  },
  onSuccess: (data, variables, context) => {
    // Called on success
  },
  onError: (error, variables, context) => {
    // Called on error, context contains onMutate return value
    queryClient.setQueryData(['todos'], context.previousData)
  },
  onSettled: (data, error, variables, context) => {
    // Called after success OR error
    queryClient.invalidateQueries({ queryKey: ['todos'] })
  },
})
```

---

## Query Invalidation

```tsx
const queryClient = useQueryClient()

// Invalidate all queries starting with 'todos'
queryClient.invalidateQueries({ queryKey: ['todos'] })

// Invalidate exact query
queryClient.invalidateQueries({ queryKey: ['todos', 5], exact: true })

// Invalidate all queries
queryClient.invalidateQueries()

// Invalidate and refetch active queries
await queryClient.invalidateQueries({ queryKey: ['todos'], refetchType: 'active' })
```

---

## Optimistic Updates

### Method 1: Via UI (using mutation variables)

```tsx
function TodoItem({ todo }) {
  const mutation = useMutation({
    mutationFn: updateTodo,
    onSettled: () => queryClient.invalidateQueries({ queryKey: ['todos'] }),
  })

  return (
    <li style={{ opacity: mutation.isPending ? 0.5 : 1 }}>
      {mutation.isPending ? mutation.variables.title : todo.title}
    </li>
  )
}
```

### Method 2: Via Cache (with rollback)

```tsx
const mutation = useMutation({
  mutationFn: updateTodo,
  onMutate: async (newTodo) => {
    // Cancel outgoing refetches
    await queryClient.cancelQueries({ queryKey: ['todos'] })
    
    // Snapshot previous value
    const previousTodos = queryClient.getQueryData(['todos'])
    
    // Optimistically update
    queryClient.setQueryData(['todos'], (old) => [...old, newTodo])
    
    // Return context for rollback
    return { previousTodos }
  },
  onError: (err, newTodo, context) => {
    // Rollback on error
    queryClient.setQueryData(['todos'], context.previousTodos)
  },
  onSettled: () => {
    // Always refetch after error or success
    queryClient.invalidateQueries({ queryKey: ['todos'] })
  },
})
```

---

## Dependent Queries

Use `enabled` to create query chains:

```tsx
// First query
const { data: user } = useQuery({
  queryKey: ['user', email],
  queryFn: () => fetchUserByEmail(email),
})

// Second query runs only after first succeeds
const { data: projects } = useQuery({
  queryKey: ['projects', user?.id],
  queryFn: () => fetchProjectsByUser(user.id),
  enabled: !!user?.id, // Only runs when user.id is truthy
})
```

---

## Pagination

```tsx
import { keepPreviousData, useQuery } from '@tanstack/react-query'

function Projects() {
  const [page, setPage] = useState(0)
  
  const { data, isPlaceholderData, isFetching } = useQuery({
    queryKey: ['projects', page],
    queryFn: () => fetchProjects(page),
    placeholderData: keepPreviousData, // Keep old data while fetching new
  })

  return (
    <>
      {data?.projects.map(p => <div key={p.id}>{p.name}</div>)}
      <button
        onClick={() => setPage(old => old - 1)}
        disabled={page === 0}
      >
        Previous
      </button>
      <button
        onClick={() => setPage(old => old + 1)}
        disabled={isPlaceholderData || !data?.hasMore}
      >
        Next
      </button>
      {isFetching && <span>Loading...</span>}
    </>
  )
}
```

---

## Infinite Queries (Load More / Infinite Scroll)

```tsx
import { useInfiniteQuery } from '@tanstack/react-query'

function Projects() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    status,
  } = useInfiniteQuery({
    queryKey: ['projects'],
    queryFn: ({ pageParam }) => fetchProjects(pageParam),
    initialPageParam: 0,
    getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
  })

  if (status === 'pending') return <p>Loading...</p>
  if (status === 'error') return <p>Error!</p>

  return (
    <>
      {data.pages.map((page, i) => (
        <React.Fragment key={i}>
          {page.data.map(project => (
            <p key={project.id}>{project.name}</p>
          ))}
        </React.Fragment>
      ))}
      <button
        onClick={() => fetchNextPage()}
        disabled={!hasNextPage || isFetchingNextPage}
      >
        {isFetchingNextPage
          ? 'Loading more...'
          : hasNextPage
          ? 'Load More'
          : 'Nothing more'}
      </button>
    </>
  )
}
```

---

## Prefetching

```tsx
const queryClient = useQueryClient()

// Prefetch on hover
function TodoLink({ todoId }) {
  const prefetch = () => {
    queryClient.prefetchQuery({
      queryKey: ['todo', todoId],
      queryFn: () => fetchTodoById(todoId),
      staleTime: 5 * 60 * 1000, // Only prefetch if older than 5 min
    })
  }

  return (
    <Link
      to={`/todo/${todoId}`}
      onMouseEnter={prefetch}
      onFocus={prefetch}
    >
      View Todo
    </Link>
  )
}
```

---

## Query Cancellation

```tsx
useQuery({
  queryKey: ['todos'],
  queryFn: async ({ signal }) => {
    const response = await fetch('/api/todos', { signal })
    if (!response.ok) throw new Error('Network error')
    return response.json()
  },
})

// With axios
useQuery({
  queryKey: ['todos'],
  queryFn: ({ signal }) => axios.get('/api/todos', { signal }),
})
```

---

## TypeScript Patterns

### Type-Safe Query Options

```tsx
import { queryOptions, useQuery } from '@tanstack/react-query'

// Define reusable query options
function todoQueryOptions(todoId: number) {
  return queryOptions({
    queryKey: ['todo', todoId] as const,
    queryFn: () => fetchTodoById(todoId),
    staleTime: 5 * 60 * 1000,
  })
}

// Use in components
const { data } = useQuery(todoQueryOptions(5))
// data is correctly typed!

// Use in prefetch
queryClient.prefetchQuery(todoQueryOptions(5))

// Use in getQueryData
const cached = queryClient.getQueryData(todoQueryOptions(5).queryKey)
// cached is correctly typed!
```

### Properly Typed Query Functions

```tsx
// ❌ Bad: axios returns any by default
const { data } = useQuery({
  queryKey: ['todos'],
  queryFn: () => axios.get('/todos').then(res => res.data),
})

// ✅ Good: Explicitly type the return
const fetchTodos = (): Promise<Todo[]> =>
  axios.get('/todos').then(res => res.data)

const { data } = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
})
// data: Todo[] | undefined
```

---

## SSR / Hydration (Next.js)

```tsx
// app/providers.tsx
'use client'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { useState } from 'react'

export function Providers({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(
    () => new QueryClient({
      defaultOptions: {
        queries: {
          staleTime: 60 * 1000, // Avoid immediate refetch on client
        },
      },
    })
  )

  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  )
}
```

### With Hydration

```tsx
// Page with SSR data
import { dehydrate, HydrationBoundary, QueryClient } from '@tanstack/react-query'

export async function getServerSideProps() {
  const queryClient = new QueryClient()
  
  await queryClient.prefetchQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  return {
    props: {
      dehydratedState: dehydrate(queryClient),
    },
  }
}

export default function Page({ dehydratedState }) {
  return (
    <HydrationBoundary state={dehydratedState}>
      <Todos />
    </HydrationBoundary>
  )
}
```

---

## Default Options

```tsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5,     // 5 minutes
      gcTime: 1000 * 60 * 30,       // 30 minutes (was cacheTime)
      retry: 3,
      refetchOnWindowFocus: true,
      refetchOnMount: true,
      refetchOnReconnect: true,
    },
    mutations: {
      retry: 1,
    },
  },
})
```

---

## Best Practices

| Do | Don't |
|----|-------|
| Always use arrays for query keys | Use primitive strings as keys |
| Include all dependencies in key | Forget variables that affect results |
| Use `queryOptions()` for reusable queries | Copy-paste queryKey/queryFn everywhere |
| Invalidate related queries after mutations | Forget to sync UI with server |
| Use `enabled` for conditional fetching | Call hooks conditionally |
| Set `staleTime` > 0 for SSR | Leave staleTime at 0 (causes refetch flash) |
| Type your query functions | Rely on any from axios/fetch |

---

## Additional Resources

| File | Description |
|------|-------------|
| [REFERENCE.md](REFERENCE.md) | Complete API reference for all hooks and options |
| [PATTERNS.md](PATTERNS.md) | Production patterns: query factories, error boundaries, suspense |
| [NEXTJS.md](NEXTJS.md) | 🔥 Next.js App Router, Server Components, streaming, Server Actions |
| [TESTING.md](TESTING.md) | Testing queries, mutations, hooks with React Testing Library + MSW |
| [DEVTOOLS.md](DEVTOOLS.md) | React Query DevTools usage and debugging guide |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Common errors and solutions + v4→v5 migration |
