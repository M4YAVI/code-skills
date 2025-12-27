# Testing TanStack Query

## Test Setup

### Install Dependencies

```bash
npm install -D @testing-library/react @testing-library/jest-dom vitest jsdom
# or with Jest
npm install -D @testing-library/react @testing-library/jest-dom jest jest-environment-jsdom
```

### Create Test Utilities

```tsx
// test/test-utils.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { render, RenderOptions } from '@testing-library/react'
import { ReactElement, ReactNode } from 'react'

// Create a fresh QueryClient for each test
function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        retry: false,           // Don't retry on failure in tests
        gcTime: Infinity,       // Keep cache during test
        staleTime: Infinity,    // Never mark as stale during test
      },
      mutations: {
        retry: false,
      },
    },
  })
}

// Wrapper component
function createWrapper() {
  const testQueryClient = createTestQueryClient()
  return function Wrapper({ children }: { children: ReactNode }) {
    return (
      <QueryClientProvider client={testQueryClient}>
        {children}
      </QueryClientProvider>
    )
  }
}

// Custom render that includes QueryClientProvider
function renderWithClient(ui: ReactElement, options?: Omit<RenderOptions, 'wrapper'>) {
  const testQueryClient = createTestQueryClient()
  
  return {
    ...render(
      <QueryClientProvider client={testQueryClient}>
        {ui}
      </QueryClientProvider>,
      options
    ),
    queryClient: testQueryClient,
  }
}

export * from '@testing-library/react'
export { renderWithClient, createWrapper, createTestQueryClient }
```

---

## Testing Queries

### Basic Query Test

```tsx
// components/TodoList.test.tsx
import { screen, waitFor } from '@testing-library/react'
import { renderWithClient } from '../test/test-utils'
import { TodoList } from './TodoList'
import { http, HttpResponse } from 'msw'
import { setupServer } from 'msw/node'

// Mock API with MSW
const server = setupServer(
  http.get('/api/todos', () => {
    return HttpResponse.json([
      { id: 1, title: 'Test Todo 1' },
      { id: 2, title: 'Test Todo 2' },
    ])
  })
)

beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

test('renders todos after loading', async () => {
  renderWithClient(<TodoList />)
  
  // Initially shows loading
  expect(screen.getByText('Loading...')).toBeInTheDocument()
  
  // Wait for data
  await waitFor(() => {
    expect(screen.getByText('Test Todo 1')).toBeInTheDocument()
    expect(screen.getByText('Test Todo 2')).toBeInTheDocument()
  })
})

test('shows error message on failure', async () => {
  // Override handler for this test
  server.use(
    http.get('/api/todos', () => {
      return new HttpResponse(null, { status: 500 })
    })
  )
  
  renderWithClient(<TodoList />)
  
  await waitFor(() => {
    expect(screen.getByText(/error/i)).toBeInTheDocument()
  })
})
```

---

## Testing Mutations

```tsx
// components/AddTodo.test.tsx
import { screen, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { renderWithClient } from '../test/test-utils'
import { AddTodo } from './AddTodo'
import { http, HttpResponse } from 'msw'
import { setupServer } from 'msw/node'

const server = setupServer(
  http.post('/api/todos', async ({ request }) => {
    const body = await request.json()
    return HttpResponse.json({ id: 3, ...body })
  })
)

beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

test('adds a new todo', async () => {
  const user = userEvent.setup()
  renderWithClient(<AddTodo />)
  
  const input = screen.getByPlaceholderText('New todo')
  const button = screen.getByRole('button', { name: /add/i })
  
  await user.type(input, 'New Test Todo')
  await user.click(button)
  
  // Button should show loading state
  expect(button).toBeDisabled()
  expect(button).toHaveTextContent(/adding/i)
  
  // Wait for success
  await waitFor(() => {
    expect(button).not.toBeDisabled()
    expect(input).toHaveValue('') // Form reset
  })
})

test('shows error on mutation failure', async () => {
  server.use(
    http.post('/api/todos', () => {
      return new HttpResponse(null, { status: 400 })
    })
  )
  
  const user = userEvent.setup()
  renderWithClient(<AddTodo />)
  
  await user.type(screen.getByPlaceholderText('New todo'), 'Test')
  await user.click(screen.getByRole('button', { name: /add/i }))
  
  await waitFor(() => {
    expect(screen.getByText(/error/i)).toBeInTheDocument()
  })
})
```

---

## Testing Cache Interactions

```tsx
// Testing direct cache manipulation
test('mutation updates cache correctly', async () => {
  const user = userEvent.setup()
  const { queryClient } = renderWithClient(<TodoApp />)
  
  // Pre-populate cache
  queryClient.setQueryData(['todos'], [
    { id: 1, title: 'Existing Todo' }
  ])
  
  // Verify initial state
  expect(screen.getByText('Existing Todo')).toBeInTheDocument()
  
  // Add new todo
  await user.type(screen.getByPlaceholderText('New todo'), 'New Todo')
  await user.click(screen.getByRole('button', { name: /add/i }))
  
  await waitFor(() => {
    const cachedTodos = queryClient.getQueryData(['todos'])
    expect(cachedTodos).toHaveLength(2)
  })
})
```

---

## Testing Hooks Directly

```tsx
// hooks/useTodos.test.tsx
import { renderHook, waitFor } from '@testing-library/react'
import { createWrapper } from '../test/test-utils'
import { useTodos } from './useTodos'
import { http, HttpResponse } from 'msw'
import { setupServer } from 'msw/node'

const mockTodos = [
  { id: 1, title: 'Todo 1' },
  { id: 2, title: 'Todo 2' },
]

const server = setupServer(
  http.get('/api/todos', () => {
    return HttpResponse.json(mockTodos)
  })
)

beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

test('useTodos fetches and returns data', async () => {
  const { result } = renderHook(() => useTodos(), {
    wrapper: createWrapper(),
  })
  
  // Initially pending
  expect(result.current.isPending).toBe(true)
  
  // Wait for data
  await waitFor(() => {
    expect(result.current.isSuccess).toBe(true)
  })
  
  expect(result.current.data).toEqual(mockTodos)
})

test('useTodos handles errors', async () => {
  server.use(
    http.get('/api/todos', () => {
      return new HttpResponse(null, { status: 500 })
    })
  )
  
  const { result } = renderHook(() => useTodos(), {
    wrapper: createWrapper(),
  })
  
  await waitFor(() => {
    expect(result.current.isError).toBe(true)
  })
  
  expect(result.current.error).toBeDefined()
})
```

---

## Testing with Pre-Populated Cache

```tsx
test('renders with initial cache data', () => {
  const testQueryClient = createTestQueryClient()
  
  // Pre-populate cache
  testQueryClient.setQueryData(['user'], {
    id: 1,
    name: 'John Doe',
    email: 'john@example.com',
  })
  
  render(
    <QueryClientProvider client={testQueryClient}>
      <UserProfile />
    </QueryClientProvider>
  )
  
  // Data should be immediately available
  expect(screen.getByText('John Doe')).toBeInTheDocument()
})
```

---

## Testing Dependent Queries

```tsx
test('dependent query waits for first query', async () => {
  const { result } = renderHook(() => useUserWithPosts(1), {
    wrapper: createWrapper(),
  })
  
  // Initially, user query is loading
  expect(result.current.user.isPending).toBe(true)
  expect(result.current.posts.fetchStatus).toBe('idle') // Not started yet
  
  // Wait for user to load
  await waitFor(() => {
    expect(result.current.user.isSuccess).toBe(true)
  })
  
  // Now posts should be fetching
  expect(result.current.posts.fetchStatus).toBe('fetching')
  
  // Wait for posts
  await waitFor(() => {
    expect(result.current.posts.isSuccess).toBe(true)
  })
})
```

---

## Testing Optimistic Updates

```tsx
test('optimistic update shows immediately and rolls back on error', async () => {
  server.use(
    http.patch('/api/todos/:id', () => {
      return new HttpResponse(null, { status: 500 })
    })
  )
  
  const { queryClient } = renderWithClient(<TodoItem todo={{ id: 1, title: 'Original' }} />)
  
  // Pre-populate cache
  queryClient.setQueryData(['todos', 1], { id: 1, title: 'Original' })
  
  const user = userEvent.setup()
  await user.click(screen.getByRole('button', { name: /edit/i }))
  await user.clear(screen.getByRole('textbox'))
  await user.type(screen.getByRole('textbox'), 'Updated')
  await user.click(screen.getByRole('button', { name: /save/i }))
  
  // Optimistic update should show immediately
  expect(screen.getByText('Updated')).toBeInTheDocument()
  
  // After error, should rollback
  await waitFor(() => {
    expect(screen.getByText('Original')).toBeInTheDocument()
  })
})
```

---

## Testing Infinite Queries

```tsx
test('infinite query loads more pages', async () => {
  const { result } = renderHook(() => useInfiniteProjects(), {
    wrapper: createWrapper(),
  })
  
  // Wait for first page
  await waitFor(() => {
    expect(result.current.isSuccess).toBe(true)
  })
  
  expect(result.current.data?.pages).toHaveLength(1)
  
  // Fetch next page
  await result.current.fetchNextPage()
  
  await waitFor(() => {
    expect(result.current.data?.pages).toHaveLength(2)
  })
})
```

---

## Mocking Strategies

### MSW (Recommended)

```tsx
// Intercepts actual network requests
import { http, HttpResponse } from 'msw'
import { setupServer } from 'msw/node'

const server = setupServer(
  http.get('/api/*', () => HttpResponse.json({ data: 'mocked' }))
)
```

### Jest Mocking

```tsx
// Mock the API module directly
jest.mock('../api/todos', () => ({
  fetchTodos: jest.fn().mockResolvedValue([{ id: 1, title: 'Mocked' }]),
  createTodo: jest.fn().mockResolvedValue({ id: 2, title: 'New' }),
}))
```

### Vitest Mocking

```tsx
import { vi } from 'vitest'

vi.mock('../api/todos', () => ({
  fetchTodos: vi.fn().mockResolvedValue([{ id: 1, title: 'Mocked' }]),
}))
```

---

## Best Practices

| Do | Don't |
|----|-------|
| Create fresh QueryClient per test | Share QueryClient between tests |
| Set `retry: false` in tests | Let queries retry (slow tests) |
| Use MSW for API mocking | Mock fetch/axios directly |
| Test loading/error/success states | Only test happy path |
| Pre-populate cache when needed | Always wait for network |
| Clean up after each test | Leave stale handlers |
| Test cache invalidation | Ignore cache side effects |
