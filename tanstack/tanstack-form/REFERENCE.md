# TanStack Form React API Reference

## Core Hooks & Functions

### useForm

Creates a form instance with type-safe field management.

```tsx
import { useForm } from '@tanstack/react-form'

const form = useForm({
  defaultValues: { firstName: '', age: 0 },
  onSubmit: async ({ value }) => console.log(value),
})
```

#### Options

| Option | Type | Description |
|--------|------|-------------|
| `defaultValues` | `TFormData` | **Required.** Initial values that define form shape and types |
| `onSubmit` | `(props: { value, meta }) => Promise<void>` | Form submission handler |
| `onSubmitMeta` | `TSubmitMeta` | Default metadata passed to onSubmit |
| `validators` | `FormValidators` | Form-level validators |
| `validationLogic` | `ValidationLogic` | Enable dynamic validation via `revalidateLogic()` |
| `listeners` | `FormListeners` | Form-level event listeners |

#### Returns (FormApi)

| Property/Method | Description |
|-----------------|-------------|
| `Field` | Field component bound to this form |
| `Subscribe` | Subscribe component for reactive UI updates |
| `handleSubmit(meta?)` | Trigger form submission with optional metadata |
| `reset()` | Reset form to default values |
| `getFieldValue(name)` | Get current value of a field |
| `setFieldValue(name, value)` | Programmatically set field value |
| `getFieldMeta(name)` | Get metadata for a field |
| `setFieldMeta(name, meta)` | Set metadata for a field |
| `state` | Current form state |
| `store` | TanStack Store instance for `useStore` |

---

### formOptions

Create reusable form configurations.

```tsx
import { formOptions, useForm } from '@tanstack/react-form'

const userFormOpts = formOptions({
  defaultValues: { firstName: '', lastName: '' },
})

// In component
const form = useForm({
  ...userFormOpts,
  onSubmit: ({ value }) => console.log(value),
})
```

---

### createFormHook

Create a custom form hook with pre-bound components.

```tsx
import { createFormHook, createFormHookContexts } from '@tanstack/react-form'

const { fieldContext, formContext, useFieldContext } = createFormHookContexts()

export const { useAppForm } = createFormHook({
  fieldComponents: { TextField, NumberField },
  formComponents: { SubmitButton },
  fieldContext,
  formContext,
})
```

#### useAppForm Returns

All `useForm` returns plus:

| Property | Description |
|----------|-------------|
| `AppField` | Field component with pre-bound field components |
| `AppForm` | Form component with pre-bound form components |

---

## Components

### form.Field

Renders a form field with render props pattern.

```tsx
<form.Field
  name="firstName"
  validators={{ onChange: ({ value }) => !value ? 'Required' : undefined }}
  listeners={{ onChange: ({ value }) => console.log(value) }}
  children={(field) => (
    <input
      value={field.state.value}
      onChange={(e) => field.handleChange(e.target.value)}
    />
  )}
/>
```

#### Props

| Prop | Type | Description |
|------|------|-------------|
| `name` | `keyof TFormData \| path string` | Field name (type-safe) |
| `mode` | `'value' \| 'array'` | Use `'array'` for array fields |
| `validators` | `FieldValidators` | Field-level validators |
| `listeners` | `FieldListeners` | Field-level event listeners |
| `children` | `(field: FieldApi) => ReactNode` | Render function |

#### FieldApi (from children)

| Property/Method | Description |
|-----------------|-------------|
| `name` | Field name |
| `state.value` | Current field value |
| `state.meta` | Field metadata (errors, touched, etc.) |
| `handleChange(value)` | Update field value |
| `handleBlur()` | Mark field as blurred |
| `pushValue(value)` | (Array mode) Add item |
| `removeValue(index)` | (Array mode) Remove item at index |
| `swapValues(a, b)` | (Array mode) Swap items |
| `moveValue(from, to)` | (Array mode) Move item |
| `insertValue(index, value)` | (Array mode) Insert at index |
| `replaceValue(index, value)` | (Array mode) Replace at index |
| `clearValues()` | (Array mode) Clear all items |

---

### form.Subscribe

Subscribe to form state for reactive updates (only re-renders when selected state changes).

```tsx
<form.Subscribe
  selector={(state) => [state.canSubmit, state.isSubmitting]}
  children={([canSubmit, isSubmitting]) => (
    <button disabled={!canSubmit}>
      {isSubmitting ? 'Submitting...' : 'Submit'}
    </button>
  )}
/>
```

#### Props

| Prop | Type | Description |
|------|------|-------------|
| `selector` | `(state: FormState) => T` | Select state slice |
| `children` | `(selected: T) => ReactNode` | Render with selected state |

---

## Validators

### Field Validators

```tsx
validators={{
  // Sync validators
  onChange: ({ value }) => !value ? 'Required' : undefined,
  onBlur: ({ value }) => value.length < 3 ? 'Too short' : undefined,
  onMount: ({ value }) => !value ? 'Initial validation' : undefined,
  onSubmit: ({ value }) => !value ? 'Must fill before submit' : undefined,
  
  // Async validators
  onChangeAsync: async ({ value }) => {
    const exists = await checkExists(value)
    return exists ? 'Already exists' : undefined
  },
  onBlurAsync: async ({ value }) => { /* ... */ },
  
  // Debouncing
  onChangeAsyncDebounceMs: 500,
  onBlurAsyncDebounceMs: 300,
  
  // Cross-field validation
  onChangeListenTo: ['otherField'],
  onBlurListenTo: ['otherField'],
}}
```

### Form Validators

```tsx
const form = useForm({
  validators: {
    onChange: ({ value }) => {
      if (!value.firstName) return { firstName: 'Required' }
      return undefined
    },
  },
})
```

### Schema Validators (Zod/Valibot)

```tsx
import { z } from 'zod'

const form = useForm({
  defaultValues: { username: '', age: 0 },
  validators: {
    onChange: z.object({
      username: z.string().min(3, 'Too short'),
      age: z.number().min(13, 'Must be 13+'),
    }),
  },
})
```

### Dynamic Validation

```tsx
import { revalidateLogic, useForm } from '@tanstack/react-form'

const form = useForm({
  defaultValues: { firstName: '' },
  validationLogic: revalidateLogic(),
  validators: {
    onDynamic: ({ value }) => {
      if (!value.firstName) return { firstName: 'Required' }
      return undefined
    },
  },
})
```

---

## Listeners

### Field Listeners

```tsx
<form.Field
  name="country"
  listeners={{
    onChange: ({ value }) => {
      form.setFieldValue('province', '')
    },
    onBlur: ({ value }) => console.log('Blurred with:', value),
    onMount: () => console.log('Field mounted'),
    
    // Debouncing
    onChangeDebounceMs: 500,
  }}
/>
```

### Form Listeners

```tsx
const form = useForm({
  listeners: {
    onMount: ({ formApi }) => {
      loggingService('mount', formApi.state.values)
    },
    onChange: ({ formApi, fieldApi }) => {
      // Auto-save on valid changes
      if (formApi.state.isValid) formApi.handleSubmit()
    },
    onSubmit: ({ formApi }) => console.log('Submitted'),
    onChangeDebounceMs: 500,
  },
})
```

---

## Form State

Access via `form.state` or `useStore(form.store, selector)`:

| Property | Type | Description |
|----------|------|-------------|
| `values` | `TFormData` | Current form values |
| `errors` | `ValidationError[]` | Form-level errors |
| `errorMap` | `Record<string, string[]>` | Field-to-errors mapping |
| `isValid` | `boolean` | True when no errors |
| `canSubmit` | `boolean` | True when valid and touched |
| `isSubmitting` | `boolean` | True during submission |
| `isSubmitted` | `boolean` | True after successful submit |
| `isDirty` | `boolean` | True if any field changed |
| `isPristine` | `boolean` | True if no field changed |
| `isTouched` | `boolean` | True if any field touched |

---

## Field Meta State

Access via `field.state.meta`:

| Property | Type | Description |
|----------|------|-------------|
| `isTouched` | `boolean` | Changed or blurred |
| `isDirty` | `boolean` | Value changed from default |
| `isPristine` | `boolean` | Value never changed |
| `isBlurred` | `boolean` | Lost focus at least once |
| `isDefaultValue` | `boolean` | Current equals default |
| `isValid` | `boolean` | No validation errors |
| `isValidating` | `boolean` | Async validation in progress |
| `errors` | `string[]` | Current validation errors |

---

## Types

```tsx
import type { AnyFieldApi, FormApi, FieldApi } from '@tanstack/react-form'

// Use AnyFieldApi for generic field components
function FieldInfo({ field }: { field: AnyFieldApi }) {
  return (
    <>
      {field.state.meta.isTouched && !field.state.meta.isValid && (
        <em>{field.state.meta.errors.join(', ')}</em>
      )}
    </>
  )
}
```
