# TanStack Query API Reference

## useQuery Options

```tsx
useQuery({
  // Required
  queryKey: ['todos'],                   // Unique key for caching
  queryFn: fetchTodos,                   // Function returning Promise

  // Timing
  staleTime: 0,                          // Time (ms) until data is stale
  gcTime: 5 * 60 * 1000,                 // Time (ms) to keep unused data (was cacheTime)
  refetchInterval: false,                // Polling interval (ms) or false
  refetchIntervalInBackground: false,    // Continue polling when tab hidden

  // Refetch Behavior
  refetchOnMount: true,                  // Refetch when component mounts
  refetchOnWindowFocus: true,            // Refetch when window regains focus
  refetchOnReconnect: true,              // Refetch when network reconnects

  // Error Handling
  retry: 3,                              // Number of retries on failure
  retryDelay: attemptIndex => Math.min(1000 * 2 ** attemptIndex, 30000),
  throwOnError: false,                   // Throw to error boundary

  // Conditional
  enabled: true,                         // Enable/disable query

  // Transformations
  select: (data) => data.filter(x => x), // Transform/select data
  placeholderData: [],                   // Placeholder while loading
  initialData: undefined,                // Initial cache data
  initialDataUpdatedAt: Date.now(),      // When initialData was last updated

  // Network
  networkMode: 'online',                 // 'online' | 'always' | 'offlineFirst'

  // Meta
  meta: { key: 'value' },                // Custom metadata
})
```

## useQuery Return Values

```tsx
const {
  // Data
  data,                    // TData | undefined - The query result
  dataUpdatedAt,           // number - Timestamp of last data update
  
  // Status (mutually exclusive)
  status,                  // 'pending' | 'error' | 'success'
  isPending,               // boolean - No data, first fetch
  isError,                 // boolean - Query failed
  isSuccess,               // boolean - Query succeeded
  
  // Fetch Status
  fetchStatus,             // 'fetching' | 'paused' | 'idle'
  isFetching,              // boolean - Query is fetching
  isPaused,                // boolean - Query is paused (offline)
  
  // Extra States
  isStale,                 // boolean - Data is stale
  isPlaceholderData,       // boolean - Currently showing placeholder
  isRefetching,            // boolean - Background refetching
  isLoading,               // boolean - isPending && isFetching
  isLoadingError,          // boolean - First load failed
  isRefetchError,          // boolean - Refetch failed
  
  // Error
  error,                   // TError | null
  errorUpdatedAt,          // number
  failureCount,            // number
  failureReason,           // TError | null
  
  // Actions
  refetch,                 // () => Promise - Manual refetch
  
  // Query Object
  promise,                 // Promise<TData> - Use with Suspense
} = useQuery({ ... })
```

---

## useMutation Options

```tsx
useMutation({
  // Required
  mutationFn: (variables) => axios.post('/api', variables),

  // Lifecycle Callbacks
  onMutate: (variables) => {
    // Called before mutationFn
    // Return value is passed to onError/onSettled as context
    return { previousData: [...] }
  },
  onSuccess: (data, variables, context) => {
    // Called on success
  },
  onError: (error, variables, context) => {
    // Called on error, context is onMutate return value
  },
  onSettled: (data, error, variables, context) => {
    // Called on success OR error
  },

  // Retries
  retry: 0,                              // Default: no retries for mutations
  retryDelay: attemptIndex => Math.min(1000 * 2 ** attemptIndex, 30000),

  // Error Handling
  throwOnError: false,

  // Network
  networkMode: 'online',

  // Mutation Scope (for globally coordinating mutations)
  scope: { id: 'mutation-scope' },

  // Meta
  meta: { key: 'value' },
  
  // Optional key
  mutationKey: ['addTodo'],
})
```

## useMutation Return Values

```tsx
const {
  // Data
  data,                    // TData | undefined
  variables,               // TVariables - Variables passed to mutate()
  
  // Status
  status,                  // 'idle' | 'pending' | 'error' | 'success'
  isIdle,                  // boolean - Haven't been called yet
  isPending,               // boolean - Mutation is running
  isError,                 // boolean - Mutation failed
  isSuccess,               // boolean - Mutation succeeded
  
  // Error
  error,                   // TError | null
  failureCount,            // number
  failureReason,           // TError | null
  
  // Actions
  mutate,                  // (variables, options?) => void
  mutateAsync,             // (variables, options?) => Promise<TData>
  reset,                   // () => void - Reset to idle state
  
  // Timestamps
  submittedAt,             // number
} = useMutation({ ... })
```

---

## useInfiniteQuery Options

All useQuery options plus:

```tsx
useInfiniteQuery({
  queryKey: ['projects'],
  queryFn: ({ pageParam }) => fetchProjects(pageParam),
  
  // Required for infinite queries
  initialPageParam: 0,                   // First page param
  getNextPageParam: (lastPage, allPages, lastPageParam, allPageParams) => {
    return lastPage.nextCursor ?? undefined // Return undefined to stop
  },
  
  // Optional: For bi-directional scrolling
  getPreviousPageParam: (firstPage, allPages, firstPageParam, allPageParams) => {
    return firstPage.prevCursor ?? undefined
  },
  
  // Limit pages in cache
  maxPages: 10,
  
  // All other useQuery options work too
  staleTime: 5000,
  gcTime: 30000,
})
```

## useInfiniteQuery Return Values

All useQuery returns plus:

```tsx
const {
  // Data is structured differently
  data: {
    pages: TData[],        // Array of page data
    pageParams: TPageParam[], // Array of page params
  },
  
  // Pagination
  hasNextPage,             // boolean
  hasPreviousPage,         // boolean
  isFetchingNextPage,      // boolean
  isFetchingPreviousPage,  // boolean
  
  // Actions
  fetchNextPage,           // () => Promise
  fetchPreviousPage,       // () => Promise
  
  // ... all useQuery returns
} = useInfiniteQuery({ ... })
```

---

## QueryClient Methods

```tsx
const queryClient = useQueryClient()

// Fetch & Prefetch
queryClient.fetchQuery(options)              // Fetch and return data
queryClient.prefetchQuery(options)           // Prefetch (no return)
queryClient.fetchInfiniteQuery(options)
queryClient.prefetchInfiniteQuery(options)
queryClient.ensureQueryData(options)         // Get from cache or fetch

// Cache Manipulation
queryClient.getQueryData(queryKey)           // Get cached data
queryClient.getQueriesData({ queryKey })     // Get multiple queries
queryClient.setQueryData(queryKey, updater)  // Set cached data
queryClient.setQueriesData(filters, updater)

// Query State
queryClient.getQueryState(queryKey)
queryClient.getQueryDefaults(queryKey)
queryClient.setQueryDefaults(queryKey, options)

// Invalidation
queryClient.invalidateQueries({ queryKey })  // Mark as stale & refetch
queryClient.refetchQueries({ queryKey })     // Force refetch
queryClient.cancelQueries({ queryKey })      // Cancel in-flight queries
queryClient.removeQueries({ queryKey })      // Remove from cache

// Mutations
queryClient.getMutationDefaults(mutationKey)
queryClient.setMutationDefaults(mutationKey, options)
queryClient.isMutating({ mutationKey })

// Cache Management
queryClient.clear()                          // Clear entire cache
queryClient.resetQueries({ queryKey })       // Reset to initial state
queryClient.getQueryCache()
queryClient.getMutationCache()
```

---

## Query Filters

Used with `invalidateQueries`, `refetchQueries`, `cancelQueries`, etc:

```tsx
queryClient.invalidateQueries({
  queryKey: ['todos'],            // Matches prefix by default
  exact: true,                    // Exact match only
  stale: true,                    // Only stale queries
  fetchStatus: 'fetching',        // Only fetching queries
  type: 'active',                 // 'active' | 'inactive' | 'all'
  predicate: (query) => {         // Custom filter function
    return query.queryKey[0] === 'todos'
  },
})
```

---

## Helper Functions

### queryOptions (Type-Safe Query Options)

```tsx
import { queryOptions } from '@tanstack/react-query'

// Define once
const todosQueryOptions = () => queryOptions({
  queryKey: ['todos'] as const,
  queryFn: fetchTodos,
  staleTime: 5 * 60 * 1000,
})

// Use everywhere
useQuery(todosQueryOptions())
queryClient.prefetchQuery(todosQueryOptions())
queryClient.getQueryData(todosQueryOptions().queryKey)
```

### infiniteQueryOptions

```tsx
import { infiniteQueryOptions } from '@tanstack/react-query'

const projectsQueryOptions = () => infiniteQueryOptions({
  queryKey: ['projects'] as const,
  queryFn: ({ pageParam }) => fetchProjects(pageParam),
  initialPageParam: 0,
  getNextPageParam: (lastPage) => lastPage.nextCursor,
})
```

### keepPreviousData

```tsx
import { keepPreviousData } from '@tanstack/react-query'

useQuery({
  queryKey: ['todos', page],
  queryFn: () => fetchTodos(page),
  placeholderData: keepPreviousData, // Show previous page while fetching next
})
```

### skipToken (Disable Query Type-Safely)

```tsx
import { skipToken } from '@tanstack/react-query'

useQuery({
  queryKey: ['user', userId],
  queryFn: userId ? () => fetchUser(userId) : skipToken,
})
```

---

## useQueries (Parallel Queries)

```tsx
import { useQueries } from '@tanstack/react-query'

const results = useQueries({
  queries: todoIds.map(id => ({
    queryKey: ['todo', id],
    queryFn: () => fetchTodoById(id),
  })),
  combine: (results) => ({
    data: results.map(r => r.data),
    pending: results.some(r => r.isPending),
  }),
})

// results.data - Combined data
// results.pending - Are any pending
```

---

## useSuspenseQuery

```tsx
import { useSuspenseQuery } from '@tanstack/react-query'

// Must be wrapped in Suspense boundary!
function Todos() {
  const { data } = useSuspenseQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })
  
  // data is always defined (no isPending check needed)
  return <ul>{data.map(todo => ...)}</ul>
}

// In parent
<Suspense fallback={<Loading />}>
  <Todos />
</Suspense>
```

Also available: `useSuspenseInfiniteQuery`, `useSuspenseQueries`

---

## QueryErrorResetBoundary

```tsx
import { QueryErrorResetBoundary } from '@tanstack/react-query'
import { ErrorBoundary } from 'react-error-boundary'

function App() {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary
          onReset={reset}
          fallbackRender={({ resetErrorBoundary }) => (
            <div>
              Error!
              <button onClick={resetErrorBoundary}>Try again</button>
            </div>
          )}
        >
          <Todos />
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  )
}
```

---

## QueryFunctionContext

The query function receives a context object:

```tsx
useQuery({
  queryKey: ['todos', { status, page }],
  queryFn: (context) => {
    context.queryKey   // ['todos', { status, page }]
    context.signal     // AbortSignal for cancellation
    context.pageParam  // Only for infinite queries
    context.meta       // Custom meta if provided
    return fetchTodos(context.queryKey[1])
  },
})
```

---

## Type Registration (Global Types)

```tsx
// src/types/react-query.d.ts
import '@tanstack/react-query'

declare module '@tanstack/react-query' {
  interface Register {
    defaultError: AxiosError
    queryMeta: {
      requiresAuth?: boolean
    }
    mutationMeta: {
      invalidates?: string[]
    }
  }
}
```
