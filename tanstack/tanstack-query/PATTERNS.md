# TanStack Query Production Patterns

## Query Key Factories

Organize query keys for consistency and type safety:

```tsx
// lib/query-keys.ts
export const todoKeys = {
  all: ['todos'] as const,
  lists: () => [...todoKeys.all, 'list'] as const,
  list: (filters: TodoFilters) => [...todoKeys.lists(), filters] as const,
  details: () => [...todoKeys.all, 'detail'] as const,
  detail: (id: number) => [...todoKeys.details(), id] as const,
}

// Usage
useQuery({ queryKey: todoKeys.detail(5), queryFn: ... })
queryClient.invalidateQueries({ queryKey: todoKeys.lists() }) // Invalidates all lists
queryClient.invalidateQueries({ queryKey: todoKeys.all })     // Invalidates everything
```

---

## Query Options Factory

Combine keys with options for full type safety:

```tsx
// lib/queries/todos.ts
import { queryOptions } from '@tanstack/react-query'

export const todoQueries = {
  all: () => queryOptions({
    queryKey: ['todos'] as const,
    queryFn: fetchTodos,
      staleTime: 5 * 60 * 1000,
  }),
  
  detail: (id: number) => queryOptions({
    queryKey: ['todos', id] as const,
    queryFn: () => fetchTodoById(id),
    staleTime: 5 * 60 * 1000,
  }),
  
  byStatus: (status: string) => queryOptions({
    queryKey: ['todos', { status }] as const,
    queryFn: () => fetchTodosByStatus(status),
  }),
}

// Usage everywhere
const { data } = useQuery(todoQueries.detail(5))
await queryClient.prefetchQuery(todoQueries.all())
const cached = queryClient.getQueryData(todoQueries.detail(5).queryKey)
```

---

## Custom Hooks Pattern

Encapsulate queries in custom hooks:

```tsx
// hooks/useTodos.ts
export function useTodos(filters?: TodoFilters) {
  return useQuery({
    queryKey: ['todos', filters] as const,
    queryFn: () => api.getTodos(filters),
    staleTime: 5 * 60 * 1000,
  })
}

export function useTodo(id: number) {
  return useQuery({
    ...todoQueries.detail(id),
    enabled: id > 0,
  })
}

export function useCreateTodo() {
  const queryClient = useQueryClient()
  
  return useMutation({
    mutationFn: api.createTodo,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] })
    },
  })
}

// Usage
function TodoList() {
  const { data, isPending } = useTodos({ status: 'active' })
  const createTodo = useCreateTodo()
  // ...
}
```

---

## Optimistic Updates with Rollback

Full pattern for optimistic updates:

```tsx
function useUpdateTodo() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: api.updateTodo,
    onMutate: async (newTodo) => {
      // 1. Cancel outgoing refetches
      await queryClient.cancelQueries({ queryKey: ['todos', newTodo.id] })

      // 2. Snapshot current value
      const previousTodo = queryClient.getQueryData(['todos', newTodo.id])

      // 3. Optimistically update
      queryClient.setQueryData(['todos', newTodo.id], newTodo)

      // 4. Also update the list cache
      queryClient.setQueryData(['todos'], (old: Todo[] | undefined) => 
        old?.map(t => t.id === newTodo.id ? newTodo : t)
      )

      // 5. Return context for rollback
      return { previousTodo }
    },
    onError: (err, newTodo, context) => {
      // 6. Rollback on error
      if (context?.previousTodo) {
        queryClient.setQueryData(['todos', newTodo.id], context.previousTodo)
      }
    },
    onSettled: (data, error, variables) => {
      // 7. Always refetch to ensure consistency
      queryClient.invalidateQueries({ queryKey: ['todos', variables.id] })
      queryClient.invalidateQueries({ queryKey: ['todos'] })
    },
  })
}
```

---

## Error Boundaries with React Query

```tsx
import { QueryErrorResetBoundary } from '@tanstack/react-query'
import { ErrorBoundary } from 'react-error-boundary'

function QueryBoundary({ children }: { children: React.ReactNode }) {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary
          onReset={reset}
          fallbackRender={({ error, resetErrorBoundary }) => (
            <div className="error-fallback">
              <h2>Something went wrong</h2>
              <pre>{error.message}</pre>
              <button onClick={resetErrorBoundary}>Try again</button>
            </div>
          )}
        >
          {children}
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  )
}

// Use with Suspense
<QueryBoundary>
  <Suspense fallback={<Skeleton />}>
    <TodoList />
  </Suspense>
</QueryBoundary>
```

---

## Suspense Mode

```tsx
import { useSuspenseQuery } from '@tanstack/react-query'

// Component using suspense (no loading checks needed!)
function TodoList() {
  const { data } = useSuspenseQuery(todoQueries.all())
  return <ul>{data.map(todo => <li key={todo.id}>{todo.title}</li>)}</ul>
}

// Parent with boundaries
function App() {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary onReset={reset} fallbackRender={ErrorFallback}>
          <Suspense fallback={<TodoSkeleton />}>
            <TodoList />
          </Suspense>
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  )
}
```

---

## Parallel Queries with useQueries

Fetch multiple items in parallel:

```tsx
import { useQueries } from '@tanstack/react-query'

function UserProfiles({ userIds }: { userIds: number[] }) {
  const results = useQueries({
    queries: userIds.map(id => ({
      queryKey: ['user', id],
      queryFn: () => fetchUser(id),
      staleTime: 5 * 60 * 1000,
    })),
    combine: (results) => ({
      users: results.map(r => r.data).filter(Boolean),
      isLoading: results.some(r => r.isPending),
      hasError: results.some(r => r.isError),
    }),
  })

  if (results.isLoading) return <Loading />
  return <UserList users={results.users} />
}
```

---

## Dependent Query Chains

Execute queries in sequence:

```tsx
function UserProfile({ email }: { email: string }) {
  // Query 1: Fetch user
  const userQuery = useQuery({
    queryKey: ['user', email],
    queryFn: () => fetchUserByEmail(email),
  })

  // Query 2: Depends on Query 1
  const projectsQuery = useQuery({
    queryKey: ['projects', userQuery.data?.id],
    queryFn: () => fetchUserProjects(userQuery.data!.id),
    enabled: !!userQuery.data?.id,
  })

  // Query 3: Depends on Query 2
  const tasksQuery = useQuery({
    queryKey: ['tasks', projectsQuery.data?.[0]?.id],
    queryFn: () => fetchProjectTasks(projectsQuery.data![0].id),
    enabled: !!projectsQuery.data?.[0]?.id,
  })

  // Handle loading states
  if (userQuery.isPending) return <Loading />
  if (projectsQuery.isPending) return <Loading />
  // ...
}
```

---

## Prefetching Patterns

### On Hover

```tsx
function TodoLink({ todoId }: { todoId: number }) {
  const queryClient = useQueryClient()
  
  const prefetch = () => {
    queryClient.prefetchQuery(todoQueries.detail(todoId))
  }

  return (
    <Link
      to={`/todos/${todoId}`}
      onMouseEnter={prefetch}
      onFocus={prefetch}
    >
      View Todo
    </Link>
  )
}
```

### On Route Load (React Router)

```tsx
// router.tsx
import { queryClient } from './query-client'

export const router = createBrowserRouter([
  {
    path: '/todos/:id',
    element: <TodoPage />,
    loader: async ({ params }) => {
      const query = todoQueries.detail(Number(params.id))
      
      // Return cached data or fetch
      return (
        queryClient.getQueryData(query.queryKey) ??
        (await queryClient.fetchQuery(query))
      )
    },
  },
])
```

---

## Polling / Real-time Updates

```tsx
// Polling every 30 seconds
const { data } = useQuery({
  queryKey: ['notifications'],
  queryFn: fetchNotifications,
  refetchInterval: 30 * 1000,
  refetchIntervalInBackground: true, // Continue polling when tab hidden
})

// WebSocket integration
function useRealtimeTodos() {
  const queryClient = useQueryClient()

  useEffect(() => {
    const ws = new WebSocket('wss://api.example.com/todos')
    
    ws.onmessage = (event) => {
      const update = JSON.parse(event.data)
      
      // Update cache directly
      queryClient.setQueryData(['todos', update.id], update)
      
      // Or invalidate to refetch
      queryClient.invalidateQueries({ queryKey: ['todos'] })
    }

    return () => ws.close()
  }, [queryClient])
}
```

---

## Offline Support

```tsx
import { onlineManager } from '@tanstack/react-query'

// Check if online
const isOnline = onlineManager.isOnline()

// Subscribe to online status
const unsubscribe = onlineManager.subscribe((isOnline) => {
  console.log('Online status:', isOnline)
})

// Force network mode
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      networkMode: 'offlineFirst', // Use cache first, then fetch
    },
    mutations: {
      networkMode: 'offlineFirst',
    },
  },
})
```

---

## Global Mutation Side Effects

Set up mutations that always invalidate related queries:

```tsx
// lib/query-client.ts
export const queryClient = new QueryClient({
  defaultOptions: {
    mutations: {
      onSuccess: (data, variables, context, mutation) => {
        // Get invalidation targets from mutation meta
        const invalidates = mutation.meta?.invalidates as string[] | undefined
        if (invalidates) {
          invalidates.forEach(key => {
            queryClient.invalidateQueries({ queryKey: [key] })
          })
        }
      },
    },
  },
})

// Usage
useMutation({
  mutationFn: createTodo,
  meta: { invalidates: ['todos', 'stats'] },
})
```

---

## Request Deduplication

React Query automatically dedupes identical requests:

```tsx
// These two components share the same query - only ONE request is made
function Header() {
  const { data: user } = useQuery({ queryKey: ['user'], queryFn: fetchUser })
  return <span>{user?.name}</span>
}

function Sidebar() {
  const { data: user } = useQuery({ queryKey: ['user'], queryFn: fetchUser })
  return <nav>{user?.email}</nav>
}
```

---

## Persisting the Cache

```tsx
import { persistQueryClient } from '@tanstack/react-query-persist-client'
import { createSyncStoragePersister } from '@tanstack/query-sync-storage-persister'

const persister = createSyncStoragePersister({
  storage: window.localStorage,
})

persistQueryClient({
  queryClient,
  persister,
  maxAge: 1000 * 60 * 60 * 24, // 24 hours
})
```
