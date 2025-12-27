# TanStack Form Troubleshooting

## Common Errors

### "A component is changing an uncontrolled input to be controlled"

**Cause:** Missing `defaultValues` in `useForm` or `form.Field`.

**Solution:** Always provide `defaultValues` with initial values for all fields:

```tsx
// ❌ Wrong
const form = useForm({
  onSubmit: ({ value }) => console.log(value),
})

// ✅ Correct
const form = useForm({
  defaultValues: {
    firstName: '', // Provide initial value
    age: 0,
  },
  onSubmit: ({ value }) => console.log(value),
})
```

---

### "Field value is of type unknown"

**Cause:** Form type is too complex for TypeScript to infer.

**Solution:** Cast the value or simplify your form structure:

```tsx
// Quick fix: cast the value
const value = field.state.value as string

// Better: break down large forms
interface PersonalInfo { name: string; age: number }
interface ContactInfo { email: string; phone: string }

// Use smaller, focused forms
const personalForm = useForm({ defaultValues: personalInfoDefaults })
const contactForm = useForm({ defaultValues: contactInfoDefaults })
```

---

### "Type instantiation is excessively deep and possibly infinite"

**Cause:** TypeScript struggling with complex type definitions.

**Solution:** 
1. Report to [TanStack Form GitHub](https://github.com/TanStack/form/issues)
2. This is a TypeScript error only - code will still work at runtime
3. Consider simplifying form structure

---

### ESLint: "react/no-children-prop" Error

**Cause:** ESLint rule conflicts with TanStack Form's render prop pattern.

**Solution:** Configure ESLint to allow function children:

```json
{
  "rules": {
    "react/no-children-prop": ["error", { "allowFunctions": true }]
  }
}
```

---

### Field Not Updating on Change

**Cause:** Missing `onChange` handler or not calling `field.handleChange`.

**Solution:**

```tsx
// ❌ Wrong
<input value={field.state.value} />

// ✅ Correct
<input
  value={field.state.value}
  onChange={(e) => field.handleChange(e.target.value)}
/>
```

---

### Validation Not Running

**Cause:** Validator key doesn't match event timing.

**Solution:** Use correct validator key:

```tsx
validators={{
  onChange: () => {},      // Runs on every change
  onBlur: () => {},        // Runs when field loses focus
  onSubmit: () => {},      // Runs on form submit
  onChangeAsync: () => {}, // Async version of onChange
}}
```

Also ensure you're calling the right handler:

```tsx
// For onBlur validation
<input
  onBlur={field.handleBlur} // Required!
  onChange={(e) => field.handleChange(e.target.value)}
/>
```

---

### Array Field Items Not Rendering

**Cause:** Missing `mode="array"` on the field.

**Solution:**

```tsx
// ❌ Wrong
<form.Field name="items">

// ✅ Correct  
<form.Field name="items" mode="array">
```

---

### Linked Field Validation Not Triggering

**Cause:** Missing `onChangeListenTo` or `onBlurListenTo`.

**Solution:**

```tsx
<form.Field
  name="confirmPassword"
  validators={{
    onChangeListenTo: ['password'], // Add this!
    onChange: ({ value, fieldApi }) => {
      if (value !== fieldApi.form.getFieldValue('password')) {
        return 'Passwords do not match'
      }
    },
  }}
/>
```

---

### Form State Not Reactive

**Cause:** TanStack Form doesn't cause re-renders by default.

**Solution:** Use `useStore` or `form.Subscribe`:

```tsx
// For logic
const firstName = useStore(form.store, (state) => state.values.firstName)

// For UI
<form.Subscribe selector={(state) => state.values.firstName}>
  {(firstName) => <span>{firstName}</span>}
</form.Subscribe>
```

---

### useStore Causing Excessive Re-renders

**Cause:** Missing selector in `useStore`.

**Solution:** Always provide a selector:

```tsx
// ❌ Wrong - re-renders on ANY state change
const store = useStore(form.store)

// ✅ Correct - only re-renders when firstName changes
const firstName = useStore(form.store, (state) => state.values.firstName)
```

---

### Async Validation Too Frequent

**Cause:** Missing debounce configuration.

**Solution:** Add debounce:

```tsx
validators={{
  onChangeAsyncDebounceMs: 500, // Wait 500ms after last keystroke
  onChangeAsync: async ({ value }) => {
    const exists = await checkExists(value)
    return exists ? 'Already taken' : undefined
  },
}}
```

---

### Submit Button Disabled Initially

**Cause:** `canSubmit` is false until form is touched.

**Solution:** This is expected behavior. If you want submit always enabled:

```tsx
<form.Subscribe selector={(state) => state.isSubmitting}>
  {(isSubmitting) => (
    <button type="submit" disabled={isSubmitting}>
      Submit
    </button>
  )}
</form.Subscribe>
```

Or combine with `isPristine`:

```tsx
<form.Subscribe selector={(state) => [state.canSubmit, state.isPristine]}>
  {([canSubmit, isPristine]) => (
    <button disabled={!canSubmit || isPristine}>Submit</button>
  )}
</form.Subscribe>
```

---

### Form Not Submitting

**Cause:** Missing `e.preventDefault()` or not calling `form.handleSubmit()`.

**Solution:**

```tsx
<form
  onSubmit={(e) => {
    e.preventDefault()      // Required!
    e.stopPropagation()     // Recommended
    form.handleSubmit()     // Required!
  }}
>
```

---

### Dynamic Validation Not Working

**Cause:** Missing `validationLogic` option.

**Solution:**

```tsx
import { revalidateLogic, useForm } from '@tanstack/react-form'

const form = useForm({
  defaultValues: { firstName: '' },
  validationLogic: revalidateLogic(), // Required for onDynamic!
  validators: {
    onDynamic: ({ value }) => {
      if (!value.firstName) return { firstName: 'Required' }
    },
  },
})
```

---

## Performance Tips

1. **Always use selectors** with `useStore` and `form.Subscribe`
2. **Avoid rendering entire form state** - select only what you need
3. **Use `form.Subscribe` for UI** - it only re-renders the subscribed component
4. **Debounce async validations** to reduce API calls
5. **Break large forms** into smaller components or multi-step wizards
