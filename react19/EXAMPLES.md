# React 19 Complete Examples

## Example 1: Todo App with Optimistic Updates

```jsx
'use client';
import { useOptimistic, useActionState, startTransition, useRef } from 'react';
import { useFormStatus } from 'react-dom';

// Server action
async function addTodo(prevState, formData) {
  const text = formData.get('todo');
  
  try {
    const newTodo = await saveTodoToDatabase(text);
    return { todos: [...prevState.todos, newTodo], error: null };
  } catch (error) {
    return { ...prevState, error: 'Failed to add todo' };
  }
}

async function toggleTodo(prevState, todoId) {
  try {
    await updateTodoInDatabase(todoId);
    return {
      ...prevState,
      todos: prevState.todos.map(t => 
        t.id === todoId ? { ...t, completed: !t.completed } : t
      ),
    };
  } catch (error) {
    return { ...prevState, error: 'Failed to update todo' };
  }
}

function AddTodoButton() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Adding...' : 'Add Todo'}
    </button>
  );
}

export function TodoApp({ initialTodos }) {
  const formRef = useRef(null);
  const [state, formAction] = useActionState(addTodo, { 
    todos: initialTodos, 
    error: null 
  });

  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    state.todos,
    (todos, newTodo) => [...todos, { id: `temp-${Date.now()}`, text: newTodo, pending: true }]
  );

  async function handleSubmit(formData) {
    const text = formData.get('todo');
    if (!text.trim()) return;
    
    addOptimisticTodo(text);
    formRef.current?.reset();
    formAction(formData);
  }

  async function handleToggle(todoId) {
    startTransition(async () => {
      await toggleTodo(state, todoId);
    });
  }

  return (
    <div className="todo-app">
      <h1>Todo List</h1>
      
      <form action={handleSubmit} ref={formRef}>
        <input name="todo" placeholder="What needs to be done?" required />
        <AddTodoButton />
      </form>

      {state.error && <p className="error">{state.error}</p>}

      <ul>
        {optimisticTodos.map(todo => (
          <li 
            key={todo.id} 
            className={`${todo.completed ? 'completed' : ''} ${todo.pending ? 'pending' : ''}`}
          >
            <input
              type="checkbox"
              checked={todo.completed || false}
              onChange={() => handleToggle(todo.id)}
              disabled={todo.pending}
            />
            <span>{todo.text}</span>
            {todo.pending && <span className="status">(Saving...)</span>}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Example 2: Search with Debounce and Transitions

```jsx
'use client';
import { useState, useTransition, useDeferredValue, Suspense } from 'react';

function useDebounce(value, delay = 300) {
  const [debouncedValue, setDebouncedValue] = useState(value);
  
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  
  return debouncedValue;
}

function SearchResults({ query }) {
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    if (!query) {
      setResults([]);
      return;
    }

    let cancelled = false;
    setLoading(true);

    searchAPI(query)
      .then(data => {
        if (!cancelled) setResults(data);
      })
      .finally(() => {
        if (!cancelled) setLoading(false);
      });

    return () => { cancelled = true; };
  }, [query]);

  if (loading) return <div className="loading">Searching...</div>;
  if (!query) return <div className="placeholder">Type to search</div>;
  if (results.length === 0) return <div className="no-results">No results found</div>;

  return (
    <ul className="results">
      {results.map(item => (
        <li key={item.id}>
          <h3>{item.title}</h3>
          <p>{item.description}</p>
        </li>
      ))}
    </ul>
  );
}

export function SearchPage() {
  const [query, setQuery] = useState('');
  const [isPending, startTransition] = useTransition();
  const debouncedQuery = useDebounce(query, 300);
  const deferredQuery = useDeferredValue(debouncedQuery);

  const handleChange = (e) => {
    startTransition(() => {
      setQuery(e.target.value);
    });
  };

  return (
    <div className="search-page">
      <div className="search-bar">
        <input
          type="search"
          value={query}
          onChange={handleChange}
          placeholder="Search..."
        />
        {isPending && <span className="spinner" />}
      </div>
      
      <div style={{ opacity: query !== deferredQuery ? 0.7 : 1 }}>
        <SearchResults query={deferredQuery} />
      </div>
    </div>
  );
}
```

---

## Example 3: Modal with Portal and Focus Trap

```jsx
'use client';
import { useRef, useEffect, useState, createContext, use } from 'react';
import { createPortal } from 'react-dom';

const ModalContext = createContext(null);

function useModal() {
  const context = use(ModalContext);
  if (!context) throw new Error('useModal must be used within ModalProvider');
  return context;
}

function ModalProvider({ children }) {
  const [modals, setModals] = useState([]);
  
  const openModal = (content, options = {}) => {
    const id = Date.now();
    setModals(prev => [...prev, { id, content, ...options }]);
    return id;
  };
  
  const closeModal = (id) => {
    setModals(prev => prev.filter(m => m.id !== id));
  };
  
  const closeAll = () => setModals([]);

  return (
    <ModalContext value={{ openModal, closeModal, closeAll }}>
      {children}
      {modals.map(modal => (
        <Modal key={modal.id} onClose={() => closeModal(modal.id)} {...modal}>
          {modal.content}
        </Modal>
      ))}
    </ModalContext>
  );
}

function Modal({ children, onClose, title }) {
  const overlayRef = useRef(null);
  const modalRef = useRef(null);

  useEffect(() => {
    const handleEscape = (e) => {
      if (e.key === 'Escape') onClose();
    };
    
    document.addEventListener('keydown', handleEscape);
    document.body.style.overflow = 'hidden';
    
    // Focus trap
    modalRef.current?.focus();
    
    return () => {
      document.removeEventListener('keydown', handleEscape);
      document.body.style.overflow = '';
    };
  }, [onClose]);

  const handleOverlayClick = (e) => {
    if (e.target === overlayRef.current) onClose();
  };

  return createPortal(
    <div 
      ref={overlayRef} 
      className="modal-overlay" 
      onClick={handleOverlayClick}
    >
      <div 
        ref={modalRef} 
        className="modal" 
        role="dialog" 
        aria-modal="true"
        tabIndex={-1}
      >
        <header className="modal-header">
          <h2>{title}</h2>
          <button onClick={onClose} aria-label="Close">×</button>
        </header>
        <div className="modal-content">{children}</div>
      </div>
    </div>,
    document.body
  );
}

export { ModalProvider, useModal };
```

---

## Example 4: Infinite Scroll with Intersection Observer

```jsx
'use client';
import { useState, useEffect, useRef, useCallback } from 'react';

function useInfiniteScroll(fetchMore, hasMore) {
  const [loading, setLoading] = useState(false);
  const observerRef = useRef(null);
  
  const lastElementRef = useCallback((node) => {
    if (loading) return;
    
    if (observerRef.current) {
      observerRef.current.disconnect();
    }
    
    observerRef.current = new IntersectionObserver((entries) => {
      if (entries[0].isIntersecting && hasMore && !loading) {
        setLoading(true);
        fetchMore().finally(() => setLoading(false));
      }
    });
    
    if (node) observerRef.current.observe(node);
  }, [loading, hasMore, fetchMore]);

  return { lastElementRef, loading };
}

export function InfiniteList() {
  const [items, setItems] = useState([]);
  const [page, setPage] = useState(1);
  const [hasMore, setHasMore] = useState(true);

  const fetchMore = useCallback(async () => {
    const response = await fetch(`/api/items?page=${page}`);
    const newItems = await response.json();
    
    if (newItems.length === 0) {
      setHasMore(false);
    } else {
      setItems(prev => [...prev, ...newItems]);
      setPage(prev => prev + 1);
    }
  }, [page]);

  const { lastElementRef, loading } = useInfiniteScroll(fetchMore, hasMore);

  useEffect(() => {
    fetchMore();
  }, []);

  return (
    <div className="infinite-list">
      {items.map((item, index) => (
        <div
          key={item.id}
          ref={index === items.length - 1 ? lastElementRef : null}
          className="list-item"
        >
          <h3>{item.title}</h3>
          <p>{item.description}</p>
        </div>
      ))}
      
      {loading && <div className="loading">Loading more...</div>}
      {!hasMore && <div className="end">No more items</div>}
    </div>
  );
}
```

---

## Example 5: Shopping Cart with Context

```jsx
'use client';
import { createContext, use, useReducer, useOptimistic, startTransition } from 'react';

const CartContext = createContext(null);

const cartReducer = (state, action) => {
  switch (action.type) {
    case 'ADD_ITEM':
      const existing = state.items.find(i => i.id === action.payload.id);
      if (existing) {
        return {
          ...state,
          items: state.items.map(i =>
            i.id === action.payload.id
              ? { ...i, quantity: i.quantity + 1 }
              : i
          ),
        };
      }
      return {
        ...state,
        items: [...state.items, { ...action.payload, quantity: 1 }],
      };
    
    case 'REMOVE_ITEM':
      return {
        ...state,
        items: state.items.filter(i => i.id !== action.payload),
      };
    
    case 'UPDATE_QUANTITY':
      return {
        ...state,
        items: state.items.map(i =>
          i.id === action.payload.id
            ? { ...i, quantity: action.payload.quantity }
            : i
        ),
      };
    
    case 'CLEAR':
      return { ...state, items: [] };
    
    default:
      return state;
  }
};

function CartProvider({ children }) {
  const [state, dispatch] = useReducer(cartReducer, { items: [] });
  
  const [optimisticItems, addOptimisticItem] = useOptimistic(
    state.items,
    (items, newItem) => {
      const existing = items.find(i => i.id === newItem.id);
      if (existing) {
        return items.map(i =>
          i.id === newItem.id ? { ...i, quantity: i.quantity + 1, pending: true } : i
        );
      }
      return [...items, { ...newItem, quantity: 1, pending: true }];
    }
  );

  const addItem = async (item) => {
    addOptimisticItem(item);
    startTransition(async () => {
      await saveToServer(item);
      dispatch({ type: 'ADD_ITEM', payload: item });
    });
  };

  const removeItem = (id) => dispatch({ type: 'REMOVE_ITEM', payload: id });
  const updateQuantity = (id, quantity) => 
    dispatch({ type: 'UPDATE_QUANTITY', payload: { id, quantity } });
  const clearCart = () => dispatch({ type: 'CLEAR' });

  const total = optimisticItems.reduce(
    (sum, item) => sum + item.price * item.quantity,
    0
  );

  const itemCount = optimisticItems.reduce(
    (sum, item) => sum + item.quantity,
    0
  );

  return (
    <CartContext value={{
      items: optimisticItems,
      total,
      itemCount,
      addItem,
      removeItem,
      updateQuantity,
      clearCart,
    }}>
      {children}
    </CartContext>
  );
}

function useCart() {
  const context = use(CartContext);
  if (!context) throw new Error('useCart must be used within CartProvider');
  return context;
}

// Usage in components
function AddToCartButton({ product }) {
  const { addItem } = useCart();
  return (
    <button onClick={() => addItem(product)}>
      Add to Cart
    </button>
  );
}

function CartSummary() {
  const { items, total, itemCount, removeItem } = useCart();
  
  return (
    <div className="cart">
      <h2>Cart ({itemCount} items)</h2>
      {items.map(item => (
        <div key={item.id} className={item.pending ? 'pending' : ''}>
          <span>{item.name} x {item.quantity}</span>
          <span>${(item.price * item.quantity).toFixed(2)}</span>
          <button onClick={() => removeItem(item.id)}>Remove</button>
        </div>
      ))}
      <div className="total">Total: ${total.toFixed(2)}</div>
    </div>
  );
}

export { CartProvider, useCart, AddToCartButton, CartSummary };
```

---

## Example 6: Authentication with Actions

```jsx
'use client';
import { useActionState } from 'react';
import { useFormStatus } from 'react-dom';
import { useRouter } from 'next/navigation';

async function loginAction(prevState, formData) {
  const email = formData.get('email');
  const password = formData.get('password');

  // Validation
  if (!email || !password) {
    return { error: 'Please fill in all fields' };
  }

  try {
    const response = await fetch('/api/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password }),
    });

    if (!response.ok) {
      const data = await response.json();
      return { error: data.message || 'Login failed' };
    }

    return { success: true };
  } catch (error) {
    return { error: 'Network error. Please try again.' };
  }
}

function SubmitButton() {
  const { pending } = useFormStatus();
  
  return (
    <button type="submit" disabled={pending} className="submit-btn">
      {pending ? (
        <>
          <span className="spinner" />
          Signing in...
        </>
      ) : (
        'Sign In'
      )}
    </button>
  );
}

export function LoginForm() {
  const router = useRouter();
  const [state, formAction] = useActionState(loginAction, {});

  // Redirect on success
  useEffect(() => {
    if (state.success) {
      router.push('/dashboard');
    }
  }, [state.success, router]);

  return (
    <form action={formAction} className="login-form">
      <h1>Sign In</h1>
      
      {state.error && (
        <div className="error-message" role="alert">
          {state.error}
        </div>
      )}

      <div className="form-group">
        <label htmlFor="email">Email</label>
        <input
          id="email"
          name="email"
          type="email"
          autoComplete="email"
          required
        />
      </div>

      <div className="form-group">
        <label htmlFor="password">Password</label>
        <input
          id="password"
          name="password"
          type="password"
          autoComplete="current-password"
          required
        />
      </div>

      <SubmitButton />

      <p className="signup-link">
        Don't have an account? <a href="/signup">Sign up</a>
      </p>
    </form>
  );
}
```
