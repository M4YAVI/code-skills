# React Query DevTools Guide

## Installation

```bash
npm install @tanstack/react-query-devtools
```

## Setup

```tsx
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <MyApp />
      {/* DevTools - automatically excluded from production builds */}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  )
}
```

---

## DevTools Options

```tsx
<ReactQueryDevtools
  initialIsOpen={false}           // Start collapsed
  buttonPosition="bottom-left"    // 'top-left' | 'top-right' | 'bottom-left' | 'bottom-right'
  position="bottom"               // 'top' | 'bottom' | 'left' | 'right'
  client={queryClient}            // Optional: specific client
  errorTypes={[                   // Custom error type labels
    { name: 'Network Error', initializer: (query) => ... }
  ]}
/>
```

---

## DevTools Panel Overview

![DevTools Panel Layout]

### Query States (Color Coded)

| Color | State | Meaning |
|-------|-------|---------|
| 🟢 **Green** | Fresh | Data is fresh, no refetch needed |
| 🟡 **Yellow** | Stale | Data is stale, will refetch on trigger |
| 🔵 **Blue** | Fetching | Currently fetching data |
| 🔴 **Red** | Error | Query failed |
| ⚪ **Gray** | Inactive | No active observers (may be garbage collected) |

### Panel Sections

1. **Query List** - All queries with their keys and states
2. **Query Details** - Selected query's data, observers, cache times
3. **Actions** - Refetch, invalidate, reset, remove

---

## Debugging Workflows

### 1. "Why isn't my query running?"

Check in DevTools:
- **Enabled**: Is the query enabled? Look for `enabled: false`
- **Observers**: Are there any components subscribed?
- **State**: Is it `idle` or `pending`?

```tsx
// Common cause: enabled is falsy
useQuery({
  queryKey: ['user', userId],
  queryFn: fetchUser,
  enabled: !!userId, // Disabled when userId is undefined
})
```

### 2. "Why is my data stale immediately?"

Check:
- **staleTime**: Default is `0` (immediately stale)
- **Data Updated At**: When was the last fetch?

```tsx
// Solution: Set appropriate staleTime
useQuery({
  queryKey: ['config'],
  queryFn: fetchConfig,
  staleTime: 5 * 60 * 1000, // Fresh for 5 minutes
})
```

### 3. "Why are queries refetching constantly?"

Common causes visible in DevTools:
- **Multiple observers** with different options
- **Unstable queryKey** (new array reference each render)
- **staleTime: 0** with refetchOnWindowFocus

```tsx
// ❌ Unstable key
useQuery({
  queryKey: ['todos', { filter }], // New object every render!
  queryFn: fetchTodos,
})

// ✅ Stable key
const filters = useMemo(() => ({ filter }), [filter])
useQuery({
  queryKey: ['todos', filters],
  queryFn: fetchTodos,
})
```

### 4. "Why isn't cache updating after mutation?"

Check in DevTools:
- **Query Key**: Does invalidation key match?
- **Cache Data**: Is it still showing old data?

```tsx
// ❌ Keys don't match
useQuery({ queryKey: ['todos'] })
queryClient.invalidateQueries({ queryKey: ['todo'] }) // Different key!

// ✅ Keys match
useQuery({ queryKey: ['todos'] })
queryClient.invalidateQueries({ queryKey: ['todos'] })
```

### 5. "Why is data undefined after mutation?"

Use DevTools to watch:
- **Data before mutation**
- **optimistic update in onMutate**
- **Final data after settlement**

---

## DevTools Actions

### Refetch

Click the **↻** button to manually trigger a refetch:
- Tests network behavior
- Verifies stale data handling

### Invalidate

Click **Invalidate** to mark query as stale:
- Triggers refetch if there are observers
- Tests invalidation flow

### Reset

Click **Reset** to:
- Clear data and error
- Reset to initial state
- Useful for testing loading states

### Remove

Click **Remove** to:
- Delete from cache entirely
- Next access will be a fresh fetch

---

## Embedded DevTools (Production Toggle)

For production debugging (use carefully):

```tsx
const [showDevtools, setShowDevtools] = useState(false)

useEffect(() => {
  // @ts-expect-error
  window.toggleDevtools = () => setShowDevtools(old => !old)
}, [])

return (
  <>
    <MyApp />
    {showDevtools && (
      <React.Suspense fallback={null}>
        <ReactQueryDevtools />
      </React.Suspense>
    )}
  </>
)

// In console: window.toggleDevtools()
```

---

## Lazy Loading DevTools

Reduce bundle size by lazy loading:

```tsx
import { lazy, Suspense } from 'react'

const ReactQueryDevtools = lazy(() =>
  import('@tanstack/react-query-devtools').then(mod => ({
    default: mod.ReactQueryDevtools,
  }))
)

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <MyApp />
      {process.env.NODE_ENV === 'development' && (
        <Suspense fallback={null}>
          <ReactQueryDevtools />
        </Suspense>
      )}
    </QueryClientProvider>
  )
}
```

---

## Console Debugging

When DevTools aren't available:

```tsx
// Access QueryClient from console
const queryClient = window.__REACT_QUERY_DEVTOOLS_TARGET__

// Or expose manually
window.queryClient = queryClient

// Then in console:
queryClient.getQueryCache().getAll() // All queries
queryClient.getQueryData(['todos']) // Specific data
queryClient.getQueryState(['todos']) // Query state
queryClient.invalidateQueries({ queryKey: ['todos'] }) // Trigger refetch
```

---

## Debugging Tips

| Symptom | What to Check in DevTools |
|---------|---------------------------|
| Query stuck on pending | No observers? Check `enabled` |
| Constant refetching | Multiple observers? Unstable queryKey? |
| Cache not updating | Verify queryKey matches invalidation |
| Data disappears | Check gcTime, observers count |
| Old data showing | Check staleTime, lastUpdated |
| Errors not showing | Query retry settings |
| SSR flash | staleTime too low? |

---

## Network Tab Correlation

Use DevTools alongside browser Network tab:

1. **DevTools**: See query state, cache, observers
2. **Network Tab**: See actual HTTP requests
3. **Compare**: Are requests matching query fetches?

This helps identify:
- Request deduplication (one request, multiple observers)
- Background refetches
- Failed retries
