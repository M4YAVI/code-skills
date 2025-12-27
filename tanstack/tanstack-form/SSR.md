# TanStack Form SSR & Meta-Framework Integration

## Overview

TanStack Form supports server-side rendering with full server validation. Framework-specific packages provide seamless integration:

| Framework | Package |
|-----------|---------|
| TanStack Start | `@tanstack/react-form-start` |
| Next.js App Router | `@tanstack/react-form-nextjs` |
| Remix | `@tanstack/react-form-remix` |

---

## TanStack Start Integration

### Installation

```bash
npm install @tanstack/react-form @tanstack/react-form-start
```

### Step 1: Create Shared Form Options

```tsx
// app/routes/index.tsx
import { formOptions } from '@tanstack/react-form-start'

export const formOpts = formOptions({
  defaultValues: {
    firstName: '',
    age: 0,
  },
})
```

### Step 2: Create Server Validation Handler

```tsx
// app/routes/index.tsx
import {
  createServerValidate,
  ServerValidateError,
  getFormData,
} from '@tanstack/react-form-start'
import { createServerFn, setResponseStatus } from '@tanstack/start'

const serverValidate = createServerValidate({
  ...formOpts,
  onServerValidate: ({ value }) => {
    if (value.age < 12) {
      return 'Server validation: You must be at least 12 to sign up'
    }
  },
})

export const handleForm = createServerFn({ method: 'POST' })
  .validator((data: unknown) => {
    if (!(data instanceof FormData)) {
      throw new Error('Invalid form data')
    }
    return data
  })
  .handler(async (ctx) => {
    try {
      const validatedData = await serverValidate(ctx.data)
      console.log('validatedData', validatedData)
      // Persist to database here
    } catch (e) {
      if (e instanceof ServerValidateError) {
        return e.response
      }
      console.error(e)
      setResponseStatus(500)
      return 'There was an internal error'
    }
    return 'Form has validated successfully'
  })

export const getFormDataFromServer = createServerFn({ method: 'GET' }).handler(
  async () => {
    return getFormData()
  }
)
```

### Step 3: Create Client Form Component

```tsx
// app/routes/index.tsx
import { useForm, mergeForm } from '@tanstack/react-form'
import { useActionData } from '@tanstack/react-router'

export default function SignupPage() {
  const actionData = useActionData()
  
  const form = useForm({
    ...formOpts,
    transform: useTransform(
      (baseForm) => mergeForm(baseForm, actionData),
      [actionData]
    ),
    onSubmit: async ({ formApi }) => {
      await handleForm({ data: new FormData(formApi.state.values as any) })
    },
  })

  return (
    <form
      action={handleForm.url}
      method="POST"
      onSubmit={(e) => {
        e.preventDefault()
        form.handleSubmit()
      }}
    >
      <form.Field name="firstName">{/* ... */}</form.Field>
      <form.Field name="age">{/* ... */}</form.Field>
      <button type="submit">Submit</button>
    </form>
  )
}
```

---

## Next.js App Router Integration

### Installation

```bash
npm install @tanstack/react-form @tanstack/react-form-nextjs
```

### Step 1: Create Shared Form Options

```tsx
// shared-code.ts
import { formOptions } from '@tanstack/react-form-nextjs'

export const formOpts = formOptions({
  defaultValues: {
    firstName: '',
    age: 0,
  },
})
```

### Step 2: Create Server Action

```tsx
// action.ts
'use server'

import {
  ServerValidateError,
  createServerValidate,
} from '@tanstack/react-form-nextjs'
import { formOpts } from './shared-code'

const serverValidate = createServerValidate({
  ...formOpts,
  onServerValidate: ({ value }) => {
    if (value.age < 12) {
      return 'Server validation: You must be at least 12 to sign up'
    }
  },
})

export default async function someAction(prev: unknown, formData: FormData) {
  try {
    const validatedData = await serverValidate(formData)
    console.log('validatedData', validatedData)
    // Persist to database here
  } catch (e) {
    if (e instanceof ServerValidateError) {
      return e.formState
    }
    throw e
  }
  // Success!
}
```

### Step 3: Create Client Form Component

```tsx
// page.tsx
'use client'

import { useForm, mergeForm } from '@tanstack/react-form'
import { useTransform } from '@tanstack/react-form-nextjs'
import { useActionState } from 'react'
import someAction from './action'
import { formOpts } from './shared-code'

export default function SignupPage() {
  const [state, action] = useActionState(someAction, formOpts.defaultValues)
  
  const form = useForm({
    ...formOpts,
    transform: useTransform((baseForm) => mergeForm(baseForm, state), [state]),
  })

  return (
    <form action={action}>
      <form.Field name="firstName">
        {(field) => (
          <input
            name="firstName"
            value={field.state.value}
            onChange={(e) => field.handleChange(e.target.value)}
          />
        )}
      </form.Field>
      <form.Field name="age">
        {(field) => (
          <input
            name="age"
            type="number"
            value={field.state.value}
            onChange={(e) => field.handleChange(e.target.valueAsNumber)}
          />
        )}
      </form.Field>
      <button type="submit">Submit</button>
    </form>
  )
}
```

---

## Remix Integration

### Installation

```bash
npm install @tanstack/react-form @tanstack/react-form-remix
```

### Step 1: Create Shared Form Options

```tsx
// routes/_index/route.tsx
import { formOptions } from '@tanstack/react-form-remix'

export const formOpts = formOptions({
  defaultValues: {
    firstName: '',
    age: 0,
  },
})
```

### Step 2: Create Remix Action

```tsx
// routes/_index/route.tsx
import {
  ServerValidateError,
  createServerValidate,
} from '@tanstack/react-form-remix'
import type { ActionFunctionArgs } from '@remix-run/node'

const serverValidate = createServerValidate({
  ...formOpts,
  onServerValidate: ({ value }) => {
    if (value.age < 12) {
      return 'Server validation: You must be at least 12 to sign up'
    }
  },
})

export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData()
  try {
    const validatedData = await serverValidate(formData)
    console.log('validatedData', validatedData)
    // Persist to database here
  } catch (e) {
    if (e instanceof ServerValidateError) {
      return e.formState
    }
    throw e
  }
  // Success!
}
```

### Step 3: Create Remix Component

```tsx
// routes/_index/route.tsx
import { useForm, mergeForm } from '@tanstack/react-form'
import { useActionData, Form } from '@remix-run/react'

export default function Index() {
  const actionData = useActionData<typeof action>()
  
  const form = useForm({
    ...formOpts,
    transform: useTransform(
      (baseForm) => mergeForm(baseForm, actionData),
      [actionData]
    ),
  })

  return (
    <Form method="post">
      <form.Field name="firstName">
        {(field) => (
          <input
            name="firstName"
            value={field.state.value}
            onChange={(e) => field.handleChange(e.target.value)}
          />
        )}
      </form.Field>
      <form.Field name="age">
        {(field) => (
          <input
            name="age"
            type="number"
            value={field.state.value}
            onChange={(e) => field.handleChange(e.target.valueAsNumber)}
          />
        )}
      </form.Field>
      <button type="submit">Submit</button>
    </Form>
  )
}
```

---

## Key SSR Concepts

### Server Validation with `createServerValidate`

- Validates FormData on the server
- Returns validated typed data or throws `ServerValidateError`
- Integrates with form options for shared type safety

### Merging Server State with `mergeForm`

- Combines client form state with server response
- Preserves server-side validation errors
- Used with `useTransform` for reactivity

### Handling `ServerValidateError`

```tsx
try {
  const validatedData = await serverValidate(formData)
} catch (e) {
  if (e instanceof ServerValidateError) {
    // Access e.formState (Next.js) or e.response (Start)
    return e.formState
  }
  throw e
}
```
