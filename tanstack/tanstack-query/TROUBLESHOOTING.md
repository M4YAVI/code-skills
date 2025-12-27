# TanStack Query Troubleshooting

## Common Errors

### "No QueryClient set, use QueryClientProvider to set one"

**Cause**: Component using query hooks is not wrapped in `QueryClientProvider`.

```tsx
// ❌ Wrong
function App() {
  const { data } = useQuery({ ... }) // Error!
  return <div>{data}</div>
}

// ✅ Correct
const queryClient = new QueryClient()

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Todos />
    </QueryClientProvider>
  )
}
```

---

### Query runs on every render / infinite loops

**Cause**: Unstable queryFn or queryKey reference.

```tsx
// ❌ Wrong - new function every render
useQuery({
  queryKey: ['todos'],
  queryFn: () => fetch('/api/todos').then(r => r.json()),
})

// ❌ Wrong - inline object creates new reference
useQuery({
  queryKey: ['todos', { filter: { status: 'active' } }], // New object each render!
  queryFn: fetchTodos,
})

// ✅ Correct - stable references
const filters = useMemo(() => ({ status: 'active' }), [])

useQuery({
  queryKey: ['todos', filters],
  queryFn: fetchTodos,
})
```

---

### Query refetches immediately after SSR

**Cause**: Default `staleTime` is 0, so data is immediately stale.

```tsx
// ❌ Problem - data refetches on client mount
const queryClient = new QueryClient()

// ✅ Solution - set staleTime for SSR
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000, // 1 minute
    },
  },
})
```

---

### Type error: "data" is possibly undefined

**Cause**: TypeScript correctly identifies data can be undefined during loading.

```tsx
// ❌ TypeScript error
const { data } = useQuery({ queryKey: ['todos'], queryFn: fetchTodos })
return data.map(todo => ...) // Error: data might be undefined

// ✅ Solution 1: Guard with isPending
const { data, isPending } = useQuery(...)
if (isPending) return <Loading />
return data.map(todo => ...) // data is now defined

// ✅ Solution 2: Use Suspense
const { data } = useSuspenseQuery(...) // data is always defined

// ✅ Solution 3: Provide initialData
const { data } = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  initialData: [],
})
```

---

### fetch doesn't throw on 4xx/5xx errors

**Cause**: fetch only rejects on network errors, not HTTP errors.

```tsx
// ❌ Wrong - 404 won't trigger error state
useQuery({
  queryKey: ['todo', id],
  queryFn: () => fetch(`/api/todo/${id}`).then(r => r.json()),
})

// ✅ Correct - manually throw on HTTP errors
useQuery({
  queryKey: ['todo', id],
  queryFn: async () => {
    const response = await fetch(`/api/todo/${id}`)
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`)
    }
    return response.json()
  },
})
```

---

### Mutation callbacks not firing

**Cause**: Component unmounted before mutation completed.

```tsx
// Callbacks on useMutation definition always fire
const mutation = useMutation({
  mutationFn: createTodo,
  onSuccess: () => console.log('Always fires'), // ✅ Always
})

// Callbacks on mutate() only fire if component is mounted
mutation.mutate(todo, {
  onSuccess: () => console.log('Only if mounted'), // ⚠️ May not fire
})
```

---

### Query cache not updating after mutation

**Cause**: Forgot to invalidate or update the cache.

```tsx
// ❌ Wrong - cache is stale
const mutation = useMutation({
  mutationFn: updateTodo,
  // No invalidation!
})

// ✅ Correct - invalidate related queries
const mutation = useMutation({
  mutationFn: updateTodo,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['todos'] })
  },
})

// ✅ Or update cache directly
const mutation = useMutation({
  mutationFn: updateTodo,
  onSuccess: (newTodo) => {
    queryClient.setQueryData(['todos', newTodo.id], newTodo)
  },
})
```

---

### "Cannot read properties of undefined" in onMutate

**Cause**: Trying to access data that doesn't exist in cache.

```tsx
// ❌ Dangerous - may be undefined
onMutate: async (newTodo) => {
  const previousTodos = queryClient.getQueryData(['todos'])
  queryClient.setQueryData(['todos'], [...previousTodos, newTodo]) // Error if undefined
}

// ✅ Safe - handle undefined
onMutate: async (newTodo) => {
  const previousTodos = queryClient.getQueryData(['todos']) ?? []
  queryClient.setQueryData(['todos'], [...previousTodos, newTodo])
  return { previousTodos }
}
```

---

### Infinite query not loading more pages

**Cause**: `getNextPageParam` returning undefined when more pages exist.

```tsx
// ❌ Wrong - always returns undefined
getNextPageParam: (lastPage) => lastPage.nextCursor // undefined if no nextCursor property

// ✅ Correct - check response structure
getNextPageParam: (lastPage, allPages) => {
  // Return undefined to signal no more pages
  if (!lastPage.hasMore) return undefined
  return lastPage.nextCursor ?? allPages.length
}
```

---

### SSR: Shared cache between users

**Cause**: Creating QueryClient at module level.

```tsx
// ❌ CRITICAL BUG - shared cache leaks data between users!
const queryClient = new QueryClient() // Module-level

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      ...
    </QueryClientProvider>
  )
}

// ✅ Correct - create per-request
export default function App() {
  const [queryClient] = useState(() => new QueryClient())
  
  return (
    <QueryClientProvider client={queryClient}>
      ...
    </QueryClientProvider>
  )
}
```

---

### DevTools not showing

**Cause**: Not imported or production mode.

```tsx
// ✅ Make sure to import and render
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <MyApp />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  )
}
```

DevTools are automatically excluded from production builds.

---

## Performance Issues

### Too many re-renders

**Cause**: Subscribing to too much state.

```tsx
// ❌ Re-renders on any query state change
const { data, isLoading, isFetching, ... } = useQuery(...)

// ✅ Only subscribe to what you need
const { data } = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  notifyOnChangeProps: ['data'], // Only re-render when data changes
})
```

---

### Memory issues with large data

**Cause**: Keeping too much data in cache.

```tsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      gcTime: 5 * 60 * 1000, // Reduce from 5 minutes
      staleTime: 1 * 60 * 1000,
    },
  },
})

// For infinite queries, limit pages
useInfiniteQuery({
  queryKey: ['items'],
  queryFn: fetchItems,
  maxPages: 5, // Only keep 5 pages in memory
  ...
})
```

---

## Migration from v4 to v5

| v4 | v5 |
|----|-----|
| `cacheTime` | `gcTime` |
| `isLoading` (first load) | `isPending` |
| `isInitialLoading` | `isLoading` (isPending && isFetching) |
| `useQuery(key, fn, options)` | `useQuery({ queryKey, queryFn, ...options })` |
| `onSuccess/onError/onSettled` on useQuery | Removed (use mutation callbacks or useEffect) |
| `keepPreviousData: true` | `placeholderData: keepPreviousData` |
| `status: 'loading'` | `status: 'pending'` |

```tsx
// v4
const { isLoading, isInitialLoading } = useQuery(['todos'], fetchTodos, {
  cacheTime: 5000,
  keepPreviousData: true,
  onSuccess: (data) => console.log(data),
})

// v5
const { isPending, isLoading } = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  gcTime: 5000,
  placeholderData: keepPreviousData,
})
// Use useEffect for side effects:
useEffect(() => {
  if (data) console.log(data)
}, [data])
```

---

## Debugging Tips

1. **Use React Query Devtools** - Essential for debugging queries
2. **Check network tab** - Verify requests are being made
3. **Log queryKey** - Ensure keys match between query and invalidation
4. **Check enabled** - Disabled queries won't run
5. **Verify queryFn throws** - Errors must be thrown, not returned
