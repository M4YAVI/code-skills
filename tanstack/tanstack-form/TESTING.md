# Testing TanStack Form

## Unit Testing with Vitest/Jest

### Basic Form Test

```tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi } from 'vitest'
import { useForm } from '@tanstack/react-form'

function LoginForm({ onSubmit }: { onSubmit: (data: any) => void }) {
  const form = useForm({
    defaultValues: { email: '', password: '' },
    onSubmit: ({ value }) => onSubmit(value),
  })

  return (
    <form
      onSubmit={(e) => {
        e.preventDefault()
        form.handleSubmit()
      }}
    >
      <form.Field name="email">
        {(field) => (
          <input
            data-testid="email"
            value={field.state.value}
            onChange={(e) => field.handleChange(e.target.value)}
          />
        )}
      </form.Field>
      <form.Field name="password">
        {(field) => (
          <input
            data-testid="password"
            type="password"
            value={field.state.value}
            onChange={(e) => field.handleChange(e.target.value)}
          />
        )}
      </form.Field>
      <button type="submit">Login</button>
    </form>
  )
}

describe('LoginForm', () => {
  it('submits form with values', async () => {
    const handleSubmit = vi.fn()
    render(<LoginForm onSubmit={handleSubmit} />)

    await userEvent.type(screen.getByTestId('email'), 'test@example.com')
    await userEvent.type(screen.getByTestId('password'), 'password123')
    await userEvent.click(screen.getByText('Login'))

    await waitFor(() => {
      expect(handleSubmit).toHaveBeenCalledWith({
        email: 'test@example.com',
        password: 'password123',
      })
    })
  })
})
```

---

## Testing Validation

```tsx
function FormWithValidation() {
  const form = useForm({
    defaultValues: { age: 0 },
    onSubmit: () => {},
  })

  return (
    <form>
      <form.Field
        name="age"
        validators={{
          onChange: ({ value }) =>
            value < 18 ? 'Must be 18 or older' : undefined,
        }}
      >
        {(field) => (
          <>
            <input
              data-testid="age"
              type="number"
              value={field.state.value}
              onChange={(e) => field.handleChange(e.target.valueAsNumber)}
            />
            {field.state.meta.errors.length > 0 && (
              <span data-testid="error">{field.state.meta.errors[0]}</span>
            )}
          </>
        )}
      </form.Field>
    </form>
  )
}

describe('FormWithValidation', () => {
  it('shows validation error for age under 18', async () => {
    render(<FormWithValidation />)

    await userEvent.clear(screen.getByTestId('age'))
    await userEvent.type(screen.getByTestId('age'), '15')

    await waitFor(() => {
      expect(screen.getByTestId('error')).toHaveTextContent('Must be 18 or older')
    })
  })

  it('clears error when valid', async () => {
    render(<FormWithValidation />)

    await userEvent.clear(screen.getByTestId('age'))
    await userEvent.type(screen.getByTestId('age'), '15')
    
    await waitFor(() => {
      expect(screen.getByTestId('error')).toBeInTheDocument()
    })

    await userEvent.clear(screen.getByTestId('age'))
    await userEvent.type(screen.getByTestId('age'), '25')

    await waitFor(() => {
      expect(screen.queryByTestId('error')).not.toBeInTheDocument()
    })
  })
})
```

---

## Testing Async Validation

```tsx
describe('AsyncValidationForm', () => {
  it('shows loading state during async validation', async () => {
    // Mock API
    vi.mock('./api', () => ({
      checkUsername: vi.fn().mockResolvedValue({ exists: true }),
    }))

    render(<AsyncValidationForm />)

    await userEvent.type(screen.getByTestId('username'), 'taken')

    // Check loading state
    await waitFor(() => {
      expect(screen.getByText('Checking...')).toBeInTheDocument()
    })

    // Check error after async validation
    await waitFor(() => {
      expect(screen.getByTestId('error')).toHaveTextContent('Username taken')
    }, { timeout: 2000 })
  })
})
```

---

## Testing Array Fields

```tsx
function TodoForm() {
  const form = useForm({
    defaultValues: { todos: [{ text: '' }] },
    onSubmit: () => {},
  })

  return (
    <form.Field name="todos" mode="array">
      {(field) => (
        <div>
          {field.state.value.map((_, i) => (
            <div key={i} data-testid={`todo-${i}`}>
              <form.Field name={`todos[${i}].text`}>
                {(subField) => (
                  <input
                    data-testid={`todo-input-${i}`}
                    value={subField.state.value}
                    onChange={(e) => subField.handleChange(e.target.value)}
                  />
                )}
              </form.Field>
              <button
                data-testid={`remove-${i}`}
                type="button"
                onClick={() => field.removeValue(i)}
              >
                Remove
              </button>
            </div>
          ))}
          <button
            data-testid="add-todo"
            type="button"
            onClick={() => field.pushValue({ text: '' })}
          >
            Add Todo
          </button>
        </div>
      )}
    </form.Field>
  )
}

describe('TodoForm', () => {
  it('adds and removes todos', async () => {
    render(<TodoForm />)

    // Initial state: 1 todo
    expect(screen.getByTestId('todo-0')).toBeInTheDocument()

    // Add todo
    await userEvent.click(screen.getByTestId('add-todo'))
    expect(screen.getByTestId('todo-1')).toBeInTheDocument()

    // Remove first todo
    await userEvent.click(screen.getByTestId('remove-0'))
    await waitFor(() => {
      expect(screen.queryByTestId('todo-1')).not.toBeInTheDocument()
    })
  })
})
```

---

## Testing Form State

```tsx
describe('FormState', () => {
  it('tracks dirty state', async () => {
    const form = renderHook(() =>
      useForm({
        defaultValues: { name: '' },
        onSubmit: () => {},
      })
    )

    expect(form.result.current.state.isDirty).toBe(false)

    act(() => {
      form.result.current.setFieldValue('name', 'John')
    })

    expect(form.result.current.state.isDirty).toBe(true)
  })

  it('tracks submission state', async () => {
    const onSubmit = vi.fn().mockImplementation(
      () => new Promise((resolve) => setTimeout(resolve, 100))
    )

    render(<FormComponent onSubmit={onSubmit} />)

    await userEvent.click(screen.getByText('Submit'))

    // Check isSubmitting becomes true
    expect(screen.getByText('Submitting...')).toBeInTheDocument()

    // Check isSubmitting becomes false
    await waitFor(() => {
      expect(screen.queryByText('Submitting...')).not.toBeInTheDocument()
    })
  })
})
```

---

## Testing Custom Form Hooks

```tsx
import { renderHook, act } from '@testing-library/react'
import { useAppForm } from './form-hook'

describe('useAppForm', () => {
  it('creates form with default values', () => {
    const { result } = renderHook(() =>
      useAppForm({
        defaultValues: { name: 'John', age: 25 },
        onSubmit: () => {},
      })
    )

    expect(result.current.getFieldValue('name')).toBe('John')
    expect(result.current.getFieldValue('age')).toBe(25)
  })

  it('updates field values', () => {
    const { result } = renderHook(() =>
      useAppForm({
        defaultValues: { name: '' },
        onSubmit: () => {},
      })
    )

    act(() => {
      result.current.setFieldValue('name', 'Jane')
    })

    expect(result.current.getFieldValue('name')).toBe('Jane')
  })
})
```

---

## Best Practices

1. **Use `data-testid`** for reliable element selection
2. **Use `waitFor`** for async operations and state updates
3. **Use `userEvent`** instead of `fireEvent` for realistic interactions
4. **Mock async validators** to avoid network calls in tests
5. **Test form state changes** using `renderHook` for hook-level testing
6. **Test accessibility** with `aria-invalid` and error announcements
