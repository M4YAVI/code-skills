# Testing TanStack Start Applications

## Testing Setup

### Install Dependencies

```bash
npm install -D vitest @testing-library/react @testing-library/dom jsdom @vitejs/plugin-react
```

### Vite Test Config

```tsx
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/test/setup.ts'],
  },
})
```

### Test Setup File

```tsx
// src/test/setup.ts
import '@testing-library/jest-dom'
import { afterEach } from 'vitest'
import { cleanup } from '@testing-library/react'

afterEach(() => {
  cleanup()
})
```

---

## Testing Server Functions

```tsx
// src/server/users.ts
export const getUser = createServerFn()
  .inputValidator(z.object({ id: z.string() }))
  .handler(async ({ data }) => {
    return await db.users.findUnique({ where: { id: data.id } })
  })

// src/server/users.test.ts
import { describe, it, expect, vi } from 'vitest'
import { getUser } from './users'

// Mock database
vi.mock('../db', () => ({
  db: {
    users: {
      findUnique: vi.fn(),
    },
  },
}))

describe('getUser', () => {
  it('returns user by id', async () => {
    const mockUser = { id: '1', name: 'John' }
    vi.mocked(db.users.findUnique).mockResolvedValue(mockUser)
    
    const result = await getUser({ data: { id: '1' } })
    
    expect(result).toEqual(mockUser)
  })
  
  it('throws on invalid input', async () => {
    await expect(
      getUser({ data: { id: '' } })
    ).rejects.toThrow()
  })
})
```

---

## Testing Components

### Basic Component Test

```tsx
// src/components/Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react'
import { describe, it, expect, vi } from 'vitest'
import { Button } from './Button'

describe('Button', () => {
  it('renders children', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByText('Click me')).toBeInTheDocument()
  })
  
  it('calls onClick when clicked', () => {
    const handleClick = vi.fn()
    render(<Button onClick={handleClick}>Click</Button>)
    
    fireEvent.click(screen.getByText('Click'))
    expect(handleClick).toHaveBeenCalledTimes(1)
  })
  
  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click</Button>)
    expect(screen.getByText('Click')).toBeDisabled()
  })
})
```

### Testing with Router Context

```tsx
import { render, screen } from '@testing-library/react'
import { RouterProvider, createMemoryHistory, createRouter } from '@tanstack/react-router'
import { routeTree } from '../routeTree.gen'

function renderWithRouter(initialPath = '/') {
  const router = createRouter({
    routeTree,
    history: createMemoryHistory({ initialEntries: [initialPath] }),
  })
  
  return render(<RouterProvider router={router} />)
}

describe('Navigation', () => {
  it('renders home page', async () => {
    renderWithRouter('/')
    expect(await screen.findByText('Welcome')).toBeInTheDocument()
  })
  
  it('renders about page', async () => {
    renderWithRouter('/about')
    expect(await screen.findByText('About Us')).toBeInTheDocument()
  })
})
```

---

## Testing with React Query

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { render, screen, waitFor } from '@testing-library/react'

function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { retry: false },
      mutations: { retry: false },
    },
  })
}

function renderWithQuery(ui: React.ReactNode) {
  const queryClient = createTestQueryClient()
  return render(
    <QueryClientProvider client={queryClient}>
      {ui}
    </QueryClientProvider>
  )
}

describe('PostsList', () => {
  it('shows loading then data', async () => {
    vi.mocked(getPosts).mockResolvedValue([
      { id: '1', title: 'Post 1' },
    ])
    
    renderWithQuery(<PostsList />)
    
    expect(screen.getByText('Loading...')).toBeInTheDocument()
    
    await waitFor(() => {
      expect(screen.getByText('Post 1')).toBeInTheDocument()
    })
  })
})
```

---

## E2E Testing with Playwright

### Setup

```bash
npm install -D @playwright/test
npx playwright install
```

### Config

```tsx
// playwright.config.ts
import { defineConfig } from '@playwright/test'

export default defineConfig({
  testDir: './e2e',
  webServer: {
    command: 'npm run dev',
    port: 3000,
    reuseExistingServer: !process.env.CI,
  },
  use: {
    baseURL: 'http://localhost:3000',
  },
})
```

### E2E Test

```tsx
// e2e/navigation.spec.ts
import { test, expect } from '@playwright/test'

test('home page loads', async ({ page }) => {
  await page.goto('/')
  await expect(page).toHaveTitle(/My App/)
  await expect(page.getByRole('heading', { name: 'Welcome' })).toBeVisible()
})

test('navigation works', async ({ page }) => {
  await page.goto('/')
  await page.click('text=About')
  await expect(page).toHaveURL('/about')
})

test('form submission', async ({ page }) => {
  await page.goto('/contact')
  await page.fill('input[name="email"]', 'test@example.com')
  await page.fill('textarea[name="message"]', 'Hello!')
  await page.click('button[type="submit"]')
  await expect(page.getByText('Message sent!')).toBeVisible()
})
```

### Auth E2E Test

```tsx
// e2e/auth.spec.ts
import { test, expect } from '@playwright/test'

test('login flow', async ({ page }) => {
  await page.goto('/login')
  await page.fill('input[name="email"]', 'user@example.com')
  await page.fill('input[name="password"]', 'password123')
  await page.click('button[type="submit"]')
  
  await expect(page).toHaveURL('/dashboard')
  await expect(page.getByText('Welcome back')).toBeVisible()
})

test('protected route redirects to login', async ({ page }) => {
  await page.goto('/dashboard')
  await expect(page).toHaveURL(/\/login/)
})
```

---

## Mocking Server Functions

```tsx
// __mocks__/server.ts
import { vi } from 'vitest'

export const getUser = vi.fn()
export const createPost = vi.fn()

// In test file
vi.mock('../server', () => ({
  getUser: vi.fn().mockResolvedValue({ id: '1', name: 'Test' }),
  createPost: vi.fn().mockResolvedValue({ id: '1', title: 'New Post' }),
}))
```

---

## Test Scripts

```json
// package.json
{
  "scripts": {
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest --coverage",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui"
  }
}
```

---

## Best Practices

| Practice | Description |
|----------|-------------|
| **Isolate tests** | Each test should be independent |
| **Mock external deps** | Database, APIs, server functions |
| **Test user behavior** | Not implementation details |
| **Use data-testid** | For elements hard to query |
| **E2E for critical paths** | Login, checkout, key flows |
