# TanStack Query with Next.js App Router

## Next.js 14+ Setup (App Router)

### Provider Setup

```tsx
// app/providers.tsx
'use client'

import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'
import { useState } from 'react'

function makeQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        // SSR: avoid refetching immediately on client
        staleTime: 60 * 1000,
      },
    },
  })
}

let browserQueryClient: QueryClient | undefined = undefined

function getQueryClient() {
  if (typeof window === 'undefined') {
    // Server: always make a new query client
    return makeQueryClient()
  } else {
    // Browser: make a new client if we don't already have one
    if (!browserQueryClient) browserQueryClient = makeQueryClient()
    return browserQueryClient
  }
}

export default function Providers({ children }: { children: React.ReactNode }) {
  const queryClient = getQueryClient()

  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  )
}
```

```tsx
// app/layout.tsx
import Providers from './providers'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  )
}
```

---

## Server Components + TanStack Query

### Pattern 1: Fetch in Server Component, Hydrate to Client

```tsx
// app/todos/page.tsx (Server Component)
import { dehydrate, HydrationBoundary, QueryClient } from '@tanstack/react-query'
import { TodoList } from './components/TodoList'

async function getTodos() {
  const res = await fetch('https://api.example.com/todos', {
    next: { revalidate: 60 }, // Next.js cache
  })
  return res.json()
}

export default async function TodosPage() {
  const queryClient = new QueryClient()

  await queryClient.prefetchQuery({
    queryKey: ['todos'],
    queryFn: getTodos,
  })

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <TodoList />
    </HydrationBoundary>
  )
}
```

```tsx
// app/todos/components/TodoList.tsx (Client Component)
'use client'

import { useQuery } from '@tanstack/react-query'

export function TodoList() {
  // This will use the prefetched data!
  const { data, isPending } = useQuery({
    queryKey: ['todos'],
    queryFn: async () => {
      const res = await fetch('https://api.example.com/todos')
      return res.json()
    },
  })

  if (isPending) return <div>Loading...</div>
  
  return (
    <ul>
      {data.map((todo: any) => (
        <li key={todo.id}>{todo.title}</li>
      ))}
    </ul>
  )
}
```

---

### Pattern 2: Prefetch Multiple Queries

```tsx
// app/dashboard/page.tsx
import { dehydrate, HydrationBoundary, QueryClient } from '@tanstack/react-query'
import Dashboard from './components/Dashboard'

export default async function DashboardPage() {
  const queryClient = new QueryClient()

  // Prefetch in parallel
  await Promise.all([
    queryClient.prefetchQuery({
      queryKey: ['user'],
      queryFn: fetchUser,
    }),
    queryClient.prefetchQuery({
      queryKey: ['stats'],
      queryFn: fetchStats,
    }),
    queryClient.prefetchQuery({
      queryKey: ['notifications'],
      queryFn: fetchNotifications,
    }),
  ])

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <Dashboard />
    </HydrationBoundary>
  )
}
```

---

### Pattern 3: Pass Server Data as Props (No Prefetch)

```tsx
// app/user/[id]/page.tsx (Server Component)
async function getUser(id: string) {
  const res = await fetch(`https://api.example.com/users/${id}`)
  return res.json()
}

export default async function UserPage({ params }: { params: { id: string } }) {
  const user = await getUser(params.id)
  return <UserProfile initialData={user} userId={params.id} />
}
```

```tsx
// app/user/[id]/UserProfile.tsx (Client Component)
'use client'

import { useQuery } from '@tanstack/react-query'

export function UserProfile({ initialData, userId }: Props) {
  const { data } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
    initialData, // Use server data initially
    staleTime: 60 * 1000,
  })
  
  return <div>{data.name}</div>
}
```

---

## Streaming with Suspense

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react'
import { dehydrate, HydrationBoundary, QueryClient } from '@tanstack/react-query'

export default async function DashboardPage() {
  const queryClient = new QueryClient()

  // Don't await - let Next.js stream
  queryClient.prefetchQuery({
    queryKey: ['slowData'],
    queryFn: fetchSlowData,
  })

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <h1>Dashboard</h1>
      <Suspense fallback={<Skeleton />}>
        <SlowComponent />
      </Suspense>
    </HydrationBoundary>
  )
}
```

```tsx
// app/dashboard/SlowComponent.tsx
'use client'

import { useSuspenseQuery } from '@tanstack/react-query'

export function SlowComponent() {
  const { data } = useSuspenseQuery({
    queryKey: ['slowData'],
    queryFn: fetchSlowData,
  })
  
  return <div>{data}</div>
}
```

---

## Server Actions with Mutations

```tsx
// app/actions.ts
'use server'

import { revalidatePath } from 'next/cache'

export async function createTodo(formData: FormData) {
  const title = formData.get('title')
  
  await fetch('https://api.example.com/todos', {
    method: 'POST',
    body: JSON.stringify({ title }),
  })
  
  revalidatePath('/todos')
}
```

```tsx
// app/todos/AddTodo.tsx
'use client'

import { useMutation, useQueryClient } from '@tanstack/react-query'
import { createTodo } from '../actions'

export function AddTodo() {
  const queryClient = useQueryClient()
  
  const mutation = useMutation({
    mutationFn: async (formData: FormData) => {
      await createTodo(formData)
    },
    onSuccess: () => {
      // Invalidate React Query cache
      queryClient.invalidateQueries({ queryKey: ['todos'] })
    },
  })

  return (
    <form action={(formData) => mutation.mutate(formData)}>
      <input name="title" />
      <button type="submit" disabled={mutation.isPending}>
        {mutation.isPending ? 'Adding...' : 'Add'}
      </button>
    </form>
  )
}
```

---

## Route Handlers

```tsx
// app/api/todos/route.ts
import { NextResponse } from 'next/server'

export async function GET() {
  const todos = await db.todos.findMany()
  return NextResponse.json(todos)
}

export async function POST(request: Request) {
  const body = await request.json()
  const todo = await db.todos.create({ data: body })
  return NextResponse.json(todo)
}
```

```tsx
// Client usage
const { data } = useQuery({
  queryKey: ['todos'],
  queryFn: () => fetch('/api/todos').then(res => res.json()),
})
```

---

## Prefetching with generateMetadata

```tsx
// app/post/[slug]/page.tsx
import { QueryClient } from '@tanstack/react-query'

const queryClient = new QueryClient()

export async function generateMetadata({ params }: Props) {
  const post = await queryClient.fetchQuery({
    queryKey: ['post', params.slug],
    queryFn: () => fetchPost(params.slug),
  })

  return {
    title: post.title,
    description: post.excerpt,
  }
}

export default async function PostPage({ params }: Props) {
  // Data is already in cache from generateMetadata!
  await queryClient.prefetchQuery({
    queryKey: ['post', params.slug],
    queryFn: () => fetchPost(params.slug),
  })

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <Post slug={params.slug} />
    </HydrationBoundary>
  )
}
```

---

## ISR + React Query

Combine Next.js ISR with React Query for optimal caching:

```tsx
// app/products/page.tsx
export const revalidate = 3600 // Revalidate every hour

export default async function ProductsPage() {
  const queryClient = new QueryClient()

  await queryClient.prefetchQuery({
    queryKey: ['products'],
    queryFn: async () => {
      const res = await fetch('https://api.example.com/products', {
        next: { tags: ['products'] },
      })
      return res.json()
    },
  })

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <ProductList />
    </HydrationBoundary>
  )
}
```

On-demand revalidation:

```tsx
// app/api/revalidate/route.ts
import { revalidateTag } from 'next/cache'

export async function POST() {
  revalidateTag('products')
  return Response.json({ revalidated: true })
}
```

---

## Best Practices for Next.js

| Do | Don't |
|----|-------|
| Create QueryClient in getQueryClient() pattern | Create at module level |
| Set staleTime > 0 for SSR | Use default staleTime: 0 |
| Prefetch in Server Components | Fetch everything client-side |
| Use HydrationBoundary | Skip hydration (causes flash) |
| Combine with Next.js caching | Ignore Next.js cache headers |
| Use Server Actions for mutations | Create custom API routes |
| Stream with Suspense | Block rendering on slow data |

---

## Caching Layers

```
┌─────────────────────────────────────────────┐
│              Browser Cache                   │
│  (React Query - staleTime, gcTime)          │
├─────────────────────────────────────────────┤
│           Next.js Data Cache                 │
│  (fetch cache, revalidate, tags)            │
├─────────────────────────────────────────────┤
│            Full Route Cache                  │
│  (Static/ISR pages)                         │
├─────────────────────────────────────────────┤
│              CDN Cache                       │
│  (Edge caching)                             │
├─────────────────────────────────────────────┤
│            Origin Server                     │
│  (Database, external APIs)                  │
└─────────────────────────────────────────────┘
```

React Query handles the browser cache layer, while Next.js handles server-side caching. They work together for optimal performance.
