---
name: tanstack-form-react
description: Build production-ready, type-safe React forms with TanStack Form. Use when creating forms with validation, array fields, linked fields, form composition, or integrating with UI libraries. Covers useForm, form.Field, form.Subscribe, validators, listeners, and schema validation with Zod/Valibot.
---

# TanStack Form for React

TanStack Form is a powerful, type-safe, headless form library designed for production-scale React applications. It provides controlled form management with first-class TypeScript support.

## Installation

```bash
# npm
npm install @tanstack/react-form

# pnpm
pnpm add @tanstack/react-form

# bun
bun add @tanstack/react-form
```

## Core Philosophy

1. **Controlled Forms**: All forms are fully controlled for predictable state
2. **Type Inference**: Never pass generics - types are inferred from `defaultValues`
3. **Headless**: Complete styling flexibility, works with any UI library
4. **Flexible Validation**: Timing, strategy, and custom logic are all customizable

---

## Quick Start

### Basic Form with useForm

```tsx
import { useForm } from '@tanstack/react-form'

interface User {
  firstName: string
  lastName: string
}

const defaultUser: User = {
  firstName: '',
  lastName: '',
}

function MyForm() {
  const form = useForm({
    defaultValues: defaultUser,
    onSubmit: async ({ value }) => {
      console.log(value)
    },
  })

  return (
    <form
      onSubmit={(e) => {
        e.preventDefault()
        e.stopPropagation()
        form.handleSubmit()
      }}
    >
      <form.Field
        name="firstName"
        children={(field) => (
          <>
            <label htmlFor={field.name}>First Name:</label>
            <input
              id={field.name}
              name={field.name}
              value={field.state.value}
              onBlur={field.handleBlur}
              onChange={(e) => field.handleChange(e.target.value)}
            />
          </>
        )}
      />
      <form.Field
        name="lastName"
        children={(field) => (
          <>
            <label htmlFor={field.name}>Last Name:</label>
            <input
              id={field.name}
              name={field.name}
              value={field.state.value}
              onBlur={field.handleBlur}
              onChange={(e) => field.handleChange(e.target.value)}
            />
          </>
        )}
      />
      <form.Subscribe
        selector={(state) => [state.canSubmit, state.isSubmitting]}
        children={([canSubmit, isSubmitting]) => (
          <button type="submit" disabled={!canSubmit}>
            {isSubmitting ? '...' : 'Submit'}
          </button>
        )}
      />
    </form>
  )
}
```

---

## Field Validation

### Synchronous Validation

```tsx
<form.Field
  name="age"
  validators={{
    onChange: ({ value }) =>
      value < 13 ? 'You must be 13 to make an account' : undefined,
  }}
>
  {(field) => (
    <>
      <input
        type="number"
        value={field.state.value}
        onChange={(e) => field.handleChange(e.target.valueAsNumber)}
      />
      {!field.state.meta.isValid && (
        <em>{field.state.meta.errors.join(', ')}</em>
      )}
    </>
  )}
</form.Field>
```

### Asynchronous Validation with Debouncing

```tsx
<form.Field
  name="username"
  validators={{
    onChangeAsyncDebounceMs: 500,
    onChangeAsync: async ({ value }) => {
      const exists = await checkUsernameExists(value)
      return exists ? 'Username already taken' : undefined
    },
  }}
>
  {(field) => (
    <>
      <input
        value={field.state.value}
        onChange={(e) => field.handleChange(e.target.value)}
      />
      {field.state.meta.isValidating && <span>Checking...</span>}
      {!field.state.meta.isValid && (
        <em>{field.state.meta.errors.join(', ')}</em>
      )}
    </>
  )}
</form.Field>
```

### Schema Validation with Zod

```tsx
import { z } from 'zod'

const form = useForm({
  defaultValues: {
    username: '',
    age: 0,
  },
  validators: {
    onChange: z.object({
      username: z.string().min(3),
      age: z.number().min(13),
    }),
  },
  onSubmit: ({ value }) => console.log(value),
})
```

---

## Linked Fields (Password Confirmation)

```tsx
<form.Field name="password">
  {(field) => (
    <input
      type="password"
      value={field.state.value}
      onChange={(e) => field.handleChange(e.target.value)}
    />
  )}
</form.Field>

<form.Field
  name="confirm_password"
  validators={{
    onChangeListenTo: ['password'],
    onChange: ({ value, fieldApi }) => {
      if (value !== fieldApi.form.getFieldValue('password')) {
        return 'Passwords do not match'
      }
      return undefined
    },
  }}
>
  {(field) => (
    <>
      <input
        type="password"
        value={field.state.value}
        onChange={(e) => field.handleChange(e.target.value)}
      />
      {field.state.meta.errors.map((err) => (
        <div key={err}>{err}</div>
      ))}
    </>
  )}
</form.Field>
```

---

## Array Fields

```tsx
<form.Field name="hobbies" mode="array">
  {(hobbiesField) => (
    <div>
      {hobbiesField.state.value.map((_, i) => (
        <div key={i}>
          <form.Field name={`hobbies[${i}].name`}>
            {(field) => (
              <input
                value={field.state.value}
                onChange={(e) => field.handleChange(e.target.value)}
              />
            )}
          </form.Field>
          <button type="button" onClick={() => hobbiesField.removeValue(i)}>
            Remove
          </button>
        </div>
      ))}
      <button
        type="button"
        onClick={() => hobbiesField.pushValue({ name: '' })}
      >
        Add Hobby
      </button>
    </div>
  )}
</form.Field>
```

**Array Methods:**
- `pushValue(value)` - Add to end
- `removeValue(index)` - Remove at index
- `swapValues(indexA, indexB)` - Swap two items
- `moveValue(from, to)` - Move item
- `insertValue(index, value)` - Insert at index
- `replaceValue(index, value)` - Replace at index
- `clearValues()` - Clear all

---

## Reactivity

### Using useStore for Logic

```tsx
import { useStore } from '@tanstack/react-store'

const firstName = useStore(form.store, (state) => state.values.firstName)
const errors = useStore(form.store, (state) => state.errorMap)

// ❌ WRONG: Causes unnecessary re-renders
const store = useStore(form.store)
```

### Using form.Subscribe for UI

```tsx
<form.Subscribe
  selector={(state) => [state.canSubmit, state.isSubmitting]}
  children={([canSubmit, isSubmitting]) => (
    <button type="submit" disabled={!canSubmit}>
      {isSubmitting ? '...' : 'Submit'}
    </button>
  )}
/>
```

---

## Listeners (Side Effects)

```tsx
<form.Field
  name="country"
  listeners={{
    onChange: ({ value }) => {
      // Reset province when country changes
      form.setFieldValue('province', '')
    },
  }}
>
  {(field) => (
    <select
      value={field.state.value}
      onChange={(e) => field.handleChange(e.target.value)}
    >
      <option value="">Select country</option>
      <option value="US">United States</option>
      <option value="CA">Canada</option>
    </select>
  )}
</form.Field>
```

**Listener Events:** `onChange`, `onBlur`, `onMount`, `onSubmit`

---

## Form Composition (Production Pattern)

```tsx
import { createFormHook, createFormHookContexts } from '@tanstack/react-form'
import { TextField, NumberField, SubmitButton } from '~/ui-library'
import { z } from 'zod'

const { fieldContext, formContext, useFieldContext } = createFormHookContexts()

export const { useAppForm } = createFormHook({
  fieldComponents: { TextField, NumberField },
  formComponents: { SubmitButton },
  fieldContext,
  formContext,
})

// Usage
function UserForm() {
  const form = useAppForm({
    defaultValues: { username: '', age: 0 },
    validators: {
      onChange: z.object({
        username: z.string().min(3),
        age: z.number().min(13),
      }),
    },
    onSubmit: ({ value }) => console.log(value),
  })

  return (
    <form onSubmit={(e) => { e.preventDefault(); form.handleSubmit() }}>
      <form.AppField name="username" children={(field) => <field.TextField label="Username" />} />
      <form.AppField name="age" children={(field) => <field.NumberField label="Age" />} />
      <form.AppForm>
        <form.SubmitButton />
      </form.AppForm>
    </form>
  )
}
```

---

## Submission Handling with Metadata

```tsx
type FormMeta = { submitAction: 'continue' | 'backToMenu' | null }

const form = useForm({
  defaultValues: { data: '' },
  onSubmitMeta: { submitAction: null } as FormMeta,
  onSubmit: async ({ value, meta }) => {
    console.log(`Action: ${meta.submitAction}`, value)
  },
})

// In JSX
<button onClick={() => form.handleSubmit({ submitAction: 'continue' })}>
  Submit and Continue
</button>
<button onClick={() => form.handleSubmit({ submitAction: 'backToMenu' })}>
  Submit and Back
</button>
```

---

## Field State Reference

Access via `field.state.meta`:

| Property | Description |
|----------|-------------|
| `isTouched` | True after user changes or blurs the field |
| `isDirty` | True once value changed (even if reverted) |
| `isPristine` | True until value is changed |
| `isBlurred` | True once field loses focus |
| `isDefaultValue` | True when value matches default |
| `isValid` | True when no validation errors |
| `isValidating` | True during async validation |
| `errors` | Array of error messages |

---

## ESLint Configuration

If you get linting errors for `children` as props:

```json
{
  "rules": {
    "react/no-children-prop": [true, { "allowFunctions": true }]
  }
}
```

---

## Focus Management (Accessibility)

Focus first invalid field on submit failure:

```tsx
const form = useForm({
  defaultValues: { age: 0 },
  onSubmit: () => { /* ... */ },
  onSubmitInvalid: () => {
    const invalidInput = document.querySelector('[aria-invalid="true"]') as HTMLInputElement
    invalidInput?.focus()
  },
})

// In Field, add aria-invalid
<form.Field name="age">
  {(field) => (
    <input
      aria-invalid={!field.state.meta.isValid && field.state.meta.isTouched}
      value={field.state.value}
      onChange={(e) => field.handleChange(e.target.valueAsNumber)}
    />
  )}
</form.Field>
```

---

## Custom Error Types

Validators can return any truthy value as an error (not just strings):

```tsx
// Number errors
validators={{
  onChange: ({ value }) => value < 18 ? 18 - value : undefined,
}}
// Display: `You need ${error} more years`

// Object errors
validators={{
  onChange: ({ value }) => !value.includes('@') ? {
    message: 'Invalid email',
    severity: 'error',
    code: 1001,
  } : undefined,
}}

// Access errors by source with disableErrorFlat
<form.Field name="email" disableErrorFlat validators={{...}}>
  {(field) => (
    <>
      {field.state.meta.errorMap.onChange && <span>{field.state.meta.errorMap.onChange}</span>}
      {field.state.meta.errorMap.onBlur && <span>{field.state.meta.errorMap.onBlur}</span>}
    </>
  )}
</form.Field>
```

---

## Additional Resources

| File | Description |
|------|-------------|
| [REFERENCE.md](REFERENCE.md) | API reference for hooks, components, validators |
| [PATTERNS.md](PATTERNS.md) | Production patterns, UI library integration |
| [SSR.md](SSR.md) | TanStack Start, Next.js, Remix integration |
| [DEVTOOLS.md](DEVTOOLS.md) | DevTools setup and configuration |
| [TESTING.md](TESTING.md) | Unit testing forms with Vitest/Jest |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Common errors and solutions |
