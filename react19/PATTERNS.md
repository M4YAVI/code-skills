# React 19 Advanced Patterns

## Server Components vs Client Components

### Server Component (default)
```jsx
// app/page.jsx - Server Component by default
import { cache } from 'react';

const getData = cache(async () => {
  const res = await fetch('https://api.example.com/data');
  return res.json();
});

export default async function Page() {
  const data = await getData();
  return <div>{data.title}</div>;
}
```

### Client Component
```jsx
'use client';
// Add 'use client' directive at the top

import { useState, useEffect } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>Count: {count}</button>;
}
```

### Mixed Pattern
```jsx
// Server Component fetches data
async function ProductPage({ productId }) {
  const product = await fetchProduct(productId);
  
  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      {/* Client Component handles interactivity */}
      <AddToCartButton product={product} />
    </div>
  );
}

// Client Component for interactivity
'use client';
function AddToCartButton({ product }) {
  const [isPending, startTransition] = useTransition();
  
  const handleClick = () => {
    startTransition(async () => {
      await addToCart(product.id);
    });
  };
  
  return (
    <button onClick={handleClick} disabled={isPending}>
      {isPending ? 'Adding...' : 'Add to Cart'}
    </button>
  );
}
```

---

## Form Patterns

### Progressive Enhancement Form
```jsx
'use client';
import { useActionState } from 'react';
import { useFormStatus } from 'react-dom';

async function signup(prevState, formData) {
  const email = formData.get('email');
  const password = formData.get('password');
  
  const errors = {};
  if (!email.includes('@')) errors.email = 'Invalid email';
  if (password.length < 8) errors.password = 'Password too short';
  
  if (Object.keys(errors).length > 0) {
    return { errors, success: false };
  }
  
  await createUser({ email, password });
  return { success: true, message: 'Account created!' };
}

function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Creating...' : 'Sign Up'}
    </button>
  );
}

export function SignupForm() {
  const [state, formAction] = useActionState(signup, { errors: {} });

  return (
    <form action={formAction}>
      <div>
        <input name="email" type="email" placeholder="Email" />
        {state.errors?.email && <span className="error">{state.errors.email}</span>}
      </div>
      <div>
        <input name="password" type="password" placeholder="Password" />
        {state.errors?.password && <span className="error">{state.errors.password}</span>}
      </div>
      <SubmitButton />
      {state.success && <p className="success">{state.message}</p>}
    </form>
  );
}
```

### Multi-step Form with Transitions
```jsx
'use client';
import { useState, useTransition } from 'react';

export function MultiStepForm() {
  const [step, setStep] = useState(1);
  const [isPending, startTransition] = useTransition();
  const [formData, setFormData] = useState({});

  const nextStep = (data) => {
    startTransition(() => {
      setFormData(prev => ({ ...prev, ...data }));
      setStep(prev => prev + 1);
    });
  };

  return (
    <div style={{ opacity: isPending ? 0.7 : 1 }}>
      {step === 1 && <PersonalInfo onNext={nextStep} />}
      {step === 2 && <ContactInfo onNext={nextStep} data={formData} />}
      {step === 3 && <Review data={formData} />}
    </div>
  );
}
```

---

## Optimistic Updates Pattern

### Chat Application
```jsx
'use client';
import { useOptimistic, useRef, startTransition } from 'react';
import { useFormStatus } from 'react-dom';

function MessageInput() {
  const { pending } = useFormStatus();
  return (
    <input
      name="message"
      placeholder="Type a message..."
      disabled={pending}
      autoComplete="off"
    />
  );
}

export function Chat({ messages, sendMessage }) {
  const formRef = useRef(null);
  
  const [optimisticMessages, addOptimisticMessage] = useOptimistic(
    messages,
    (state, newMessage) => [
      ...state,
      {
        id: `temp-${Date.now()}`,
        text: newMessage,
        pending: true,
        timestamp: new Date().toISOString(),
      },
    ]
  );

  async function handleSubmit(formData) {
    const message = formData.get('message');
    if (!message.trim()) return;
    
    addOptimisticMessage(message);
    formRef.current?.reset();
    
    startTransition(async () => {
      await sendMessage(message);
    });
  }

  return (
    <div className="chat">
      <div className="messages">
        {optimisticMessages.map((msg) => (
          <div key={msg.id} className={msg.pending ? 'pending' : ''}>
            <span>{msg.text}</span>
            {msg.pending && <span className="status">Sending...</span>}
          </div>
        ))}
      </div>
      <form action={handleSubmit} ref={formRef}>
        <MessageInput />
        <button type="submit">Send</button>
      </form>
    </div>
  );
}
```

### Like Button with Optimistic Update
```jsx
'use client';
import { useOptimistic, startTransition } from 'react';

export function LikeButton({ postId, initialLikes, initialLiked }) {
  const [optimistic, setOptimistic] = useOptimistic(
    { likes: initialLikes, liked: initialLiked },
    (state, action) => ({
      likes: action === 'like' ? state.likes + 1 : state.likes - 1,
      liked: action === 'like',
    })
  );

  async function toggleLike() {
    const action = optimistic.liked ? 'unlike' : 'like';
    setOptimistic(action);
    
    startTransition(async () => {
      await updateLike(postId, action);
    });
  }

  return (
    <button onClick={toggleLike} className={optimistic.liked ? 'liked' : ''}>
      ❤️ {optimistic.likes}
    </button>
  );
}
```

---

## Data Fetching Patterns

### Parallel Data Fetching
```jsx
// Server Component
async function Dashboard() {
  // Fetch in parallel
  const [user, posts, notifications] = await Promise.all([
    fetchUser(),
    fetchPosts(),
    fetchNotifications(),
  ]);

  return (
    <div>
      <UserProfile user={user} />
      <PostList posts={posts} />
      <NotificationBell count={notifications.length} />
    </div>
  );
}
```

### Streaming with Suspense
```jsx
import { Suspense } from 'react';

async function SlowComponent() {
  const data = await fetch('/slow-api');
  return <div>{data}</div>;
}

export default function Page() {
  return (
    <div>
      <h1>Dashboard</h1>
      <FastContent />
      <Suspense fallback={<Skeleton />}>
        <SlowComponent />
      </Suspense>
    </div>
  );
}
```

### Nested Suspense Boundaries
```jsx
export default function App() {
  return (
    <Suspense fallback={<AppSkeleton />}>
      <Header />
      <main>
        <Suspense fallback={<SidebarSkeleton />}>
          <Sidebar />
        </Suspense>
        <Suspense fallback={<ContentSkeleton />}>
          <MainContent />
        </Suspense>
      </main>
    </Suspense>
  );
}
```

---

## Error Handling Patterns

### Error Boundary with use
```jsx
'use client';
import { use } from 'react';
import { ErrorBoundary } from 'react-error-boundary';

function DataComponent({ promise }) {
  const data = use(promise);
  return <div>{data.content}</div>;
}

function ErrorFallback({ error, resetErrorBoundary }) {
  return (
    <div role="alert">
      <h2>Something went wrong</h2>
      <pre>{error.message}</pre>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

export function DataSection() {
  const dataPromise = fetchData();
  
  return (
    <ErrorBoundary FallbackComponent={ErrorFallback}>
      <Suspense fallback={<Loading />}>
        <DataComponent promise={dataPromise} />
      </Suspense>
    </ErrorBoundary>
  );
}
```

### Form Error Handling
```jsx
async function submitWithValidation(prevState, formData) {
  try {
    const result = await validateAndSubmit(formData);
    return { success: true, data: result };
  } catch (error) {
    if (error.name === 'ValidationError') {
      return { success: false, errors: error.errors };
    }
    return { success: false, message: 'An unexpected error occurred' };
  }
}
```

---

## Performance Patterns

### Deferred Values
```jsx
import { useDeferredValue, useMemo } from 'react';

function SearchResults({ query }) {
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;
  
  const results = useMemo(
    () => filterResults(deferredQuery),
    [deferredQuery]
  );

  return (
    <ul style={{ opacity: isStale ? 0.5 : 1 }}>
      {results.map(item => <li key={item.id}>{item.name}</li>)}
    </ul>
  );
}
```

### Memoization
```jsx
import { memo, useMemo, useCallback } from 'react';

const ExpensiveList = memo(function ExpensiveList({ items, onItemClick }) {
  return (
    <ul>
      {items.map(item => (
        <li key={item.id} onClick={() => onItemClick(item.id)}>
          {item.name}
        </li>
      ))}
    </ul>
  );
});

function Parent({ data }) {
  const items = useMemo(() => processData(data), [data]);
  const handleClick = useCallback((id) => console.log(id), []);
  
  return <ExpensiveList items={items} onItemClick={handleClick} />;
}
```

---

## Context Patterns

### Theme Context with use
```jsx
import { createContext, use } from 'react';

const ThemeContext = createContext('light');

function ThemedButton({ show }) {
  // use() can be called conditionally!
  if (show) {
    const theme = use(ThemeContext);
    return <button className={`btn-${theme}`}>Themed Button</button>;
  }
  return null;
}

export function App() {
  return (
    <ThemeContext value="dark">
      <ThemedButton show={true} />
    </ThemeContext>
  );
}
```

### Compound Components Pattern
```jsx
'use client';
import { createContext, use, useState } from 'react';

const AccordionContext = createContext(null);

function Accordion({ children, defaultOpen = null }) {
  const [openId, setOpenId] = useState(defaultOpen);
  
  return (
    <AccordionContext value={{ openId, setOpenId }}>
      <div className="accordion">{children}</div>
    </AccordionContext>
  );
}

function AccordionItem({ id, title, children }) {
  const { openId, setOpenId } = use(AccordionContext);
  const isOpen = openId === id;
  
  return (
    <div className="accordion-item">
      <button onClick={() => setOpenId(isOpen ? null : id)}>
        {title} {isOpen ? '▲' : '▼'}
      </button>
      {isOpen && <div className="content">{children}</div>}
    </div>
  );
}

Accordion.Item = AccordionItem;
export { Accordion };
```
