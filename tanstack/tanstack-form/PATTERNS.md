# TanStack Form Patterns

## Production Form Composition

### Creating a Reusable Form Hook

```tsx
// lib/form-hook.ts
import { createFormHook, createFormHookContexts } from '@tanstack/react-form'
import { TextField, NumberField, SelectField, CheckboxField } from '~/components/form-fields'
import { SubmitButton, ResetButton, FormError } from '~/components/form-components'

export const { fieldContext, formContext, useFieldContext } = createFormHookContexts()

export const { useAppForm } = createFormHook({
  fieldComponents: {
    TextField,
    NumberField,
    SelectField,
    CheckboxField,
  },
  formComponents: {
    SubmitButton,
    ResetButton,
    FormError,
  },
  fieldContext,
  formContext,
})
```

### Creating Pre-bound Field Components

```tsx
// components/form-fields/TextField.tsx
import { useFieldContext } from '~/lib/form-hook'

interface TextFieldProps {
  label: string
  placeholder?: string
}

export function TextField({ label, placeholder }: TextFieldProps) {
  const field = useFieldContext<string>()
  
  return (
    <div className="field-group">
      <label htmlFor={field.name}>{label}</label>
      <input
        id={field.name}
        name={field.name}
        type="text"
        value={field.state.value}
        placeholder={placeholder}
        onBlur={field.handleBlur}
        onChange={(e) => field.handleChange(e.target.value)}
      />
      {field.state.meta.isTouched && !field.state.meta.isValid && (
        <span className="error">{field.state.meta.errors.join(', ')}</span>
      )}
    </div>
  )
}
```

### Usage Pattern

```tsx
function UserProfileForm() {
  const form = useAppForm({
    defaultValues: {
      name: '',
      email: '',
      age: 0,
      country: '',
    },
    validators: {
      onChange: z.object({
        name: z.string().min(2),
        email: z.string().email(),
        age: z.number().min(13),
        country: z.string().min(1),
      }),
    },
    onSubmit: ({ value }) => updateProfile(value),
  })

  return (
    <form onSubmit={(e) => { e.preventDefault(); form.handleSubmit() }}>
      <form.AppField name="name" children={(field) => <field.TextField label="Name" />} />
      <form.AppField name="email" children={(field) => <field.TextField label="Email" />} />
      <form.AppField name="age" children={(field) => <field.NumberField label="Age" />} />
      <form.AppField name="country" children={(field) => <field.SelectField label="Country" />} />
      
      <form.AppForm>
        <form.SubmitButton />
      </form.AppForm>
    </form>
  )
}
```

---

## Async Initial Values with TanStack Query

```tsx
import { useForm } from '@tanstack/react-form'
import { useQuery } from '@tanstack/react-query'

interface UserData {
  firstName: string
  lastName: string
  email: string
}

function EditUserForm({ userId }: { userId: string }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
  })

  const form = useForm({
    defaultValues: {
      firstName: data?.firstName ?? '',
      lastName: data?.lastName ?? '',
      email: data?.email ?? '',
    },
    onSubmit: async ({ value }) => {
      await updateUser(userId, value)
    },
  })

  if (isLoading) return <div>Loading...</div>
  if (error) return <div>Error loading user</div>

  return <form>{/* Form fields */}</form>
}
```

---

## Conditional Fields

```tsx
function OrderForm() {
  const form = useForm({
    defaultValues: {
      orderType: 'digital' as 'digital' | 'physical',
      email: '',
      shippingAddress: '',
    },
    onSubmit: ({ value }) => placeOrder(value),
  })

  return (
    <form>
      <form.Field name="orderType">
        {(field) => (
          <select
            value={field.state.value}
            onChange={(e) => field.handleChange(e.target.value as 'digital' | 'physical')}
          >
            <option value="digital">Digital</option>
            <option value="physical">Physical</option>
          </select>
        )}
      </form.Field>

      <form.Field name="email">
        {(field) => (
          <input
            type="email"
            value={field.state.value}
            onChange={(e) => field.handleChange(e.target.value)}
          />
        )}
      </form.Field>

      {/* Conditional field using form.Subscribe */}
      <form.Subscribe selector={(state) => state.values.orderType}>
        {(orderType) =>
          orderType === 'physical' && (
            <form.Field name="shippingAddress">
              {(field) => (
                <textarea
                  value={field.state.value}
                  onChange={(e) => field.handleChange(e.target.value)}
                  placeholder="Shipping Address"
                />
              )}
            </form.Field>
          )
        }
      </form.Subscribe>
    </form>
  )
}
```

---

## Multi-Step Form Wizard

```tsx
function WizardForm() {
  const [step, setStep] = useState(1)
  
  const form = useForm({
    defaultValues: {
      // Step 1
      firstName: '',
      lastName: '',
      // Step 2
      email: '',
      phone: '',
      // Step 3
      address: '',
      city: '',
    },
    onSubmit: ({ value }) => submitWizard(value),
  })

  const validateCurrentStep = async () => {
    // Trigger validation for current step fields
    const isValid = await form.validateField(step === 1 ? 'firstName' : step === 2 ? 'email' : 'address')
    return isValid
  }

  const nextStep = async () => {
    if (await validateCurrentStep()) {
      setStep((s) => Math.min(s + 1, 3))
    }
  }

  const prevStep = () => setStep((s) => Math.max(s - 1, 1))

  return (
    <form onSubmit={(e) => { e.preventDefault(); form.handleSubmit() }}>
      {step === 1 && (
        <>
          <form.Field name="firstName">{/* ... */}</form.Field>
          <form.Field name="lastName">{/* ... */}</form.Field>
        </>
      )}
      {step === 2 && (
        <>
          <form.Field name="email">{/* ... */}</form.Field>
          <form.Field name="phone">{/* ... */}</form.Field>
        </>
      )}
      {step === 3 && (
        <>
          <form.Field name="address">{/* ... */}</form.Field>
          <form.Field name="city">{/* ... */}</form.Field>
        </>
      )}

      <div className="wizard-controls">
        {step > 1 && <button type="button" onClick={prevStep}>Previous</button>}
        {step < 3 && <button type="button" onClick={nextStep}>Next</button>}
        {step === 3 && <button type="submit">Submit</button>}
      </div>
    </form>
  )
}
```

---

## UI Library Integration (shadcn/ui)

```tsx
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { Button } from '@/components/ui/button'

function ShadcnForm() {
  const form = useForm({
    defaultValues: { email: '', password: '' },
    onSubmit: ({ value }) => signIn(value),
  })

  return (
    <form onSubmit={(e) => { e.preventDefault(); form.handleSubmit() }}>
      <form.Field name="email">
        {(field) => (
          <div className="space-y-2">
            <Label htmlFor={field.name}>Email</Label>
            <Input
              id={field.name}
              type="email"
              value={field.state.value}
              onBlur={field.handleBlur}
              onChange={(e) => field.handleChange(e.target.value)}
            />
            {field.state.meta.errors.length > 0 && (
              <p className="text-sm text-destructive">
                {field.state.meta.errors.join(', ')}
              </p>
            )}
          </div>
        )}
      </form.Field>

      <form.Subscribe
        selector={(state) => [state.canSubmit, state.isSubmitting]}
      >
        {([canSubmit, isSubmitting]) => (
          <Button type="submit" disabled={!canSubmit}>
            {isSubmitting ? 'Signing in...' : 'Sign In'}
          </Button>
        )}
      </form.Subscribe>
    </form>
  )
}
```

---

## Complex Array with Nested Objects

```tsx
interface TeamMember {
  name: string
  role: string
  skills: string[]
}

function TeamForm() {
  const form = useForm({
    defaultValues: {
      teamName: '',
      members: [] as TeamMember[],
    },
    onSubmit: ({ value }) => createTeam(value),
  })

  return (
    <form>
      <form.Field name="teamName">{/* ... */}</form.Field>

      <form.Field name="members" mode="array">
        {(membersField) => (
          <div>
            <h3>Team Members</h3>
            {membersField.state.value.map((_, memberIndex) => (
              <div key={memberIndex} className="member-card">
                <form.Field name={`members[${memberIndex}].name`}>
                  {(field) => (
                    <input
                      placeholder="Name"
                      value={field.state.value}
                      onChange={(e) => field.handleChange(e.target.value)}
                    />
                  )}
                </form.Field>

                <form.Field name={`members[${memberIndex}].role`}>
                  {(field) => (
                    <select
                      value={field.state.value}
                      onChange={(e) => field.handleChange(e.target.value)}
                    >
                      <option value="">Select role</option>
                      <option value="developer">Developer</option>
                      <option value="designer">Designer</option>
                      <option value="manager">Manager</option>
                    </select>
                  )}
                </form.Field>

                {/* Nested array for skills */}
                <form.Field name={`members[${memberIndex}].skills`} mode="array">
                  {(skillsField) => (
                    <div>
                      {skillsField.state.value.map((_, skillIndex) => (
                        <div key={skillIndex}>
                          <form.Field name={`members[${memberIndex}].skills[${skillIndex}]`}>
                            {(field) => (
                              <input
                                value={field.state.value}
                                onChange={(e) => field.handleChange(e.target.value)}
                              />
                            )}
                          </form.Field>
                          <button
                            type="button"
                            onClick={() => skillsField.removeValue(skillIndex)}
                          >
                            Remove Skill
                          </button>
                        </div>
                      ))}
                      <button
                        type="button"
                        onClick={() => skillsField.pushValue('')}
                      >
                        Add Skill
                      </button>
                    </div>
                  )}
                </form.Field>

                <button
                  type="button"
                  onClick={() => membersField.removeValue(memberIndex)}
                >
                  Remove Member
                </button>
              </div>
            ))}
            <button
              type="button"
              onClick={() =>
                membersField.pushValue({ name: '', role: '', skills: [] })
              }
            >
              Add Member
            </button>
          </div>
        )}
      </form.Field>
    </form>
  )
}
```

---

## Auto-Save Pattern

```tsx
function AutoSaveForm() {
  const form = useForm({
    defaultValues: { content: '' },
    listeners: {
      onChange: ({ formApi }) => {
        if (formApi.state.isValid) {
          formApi.handleSubmit()
        }
      },
      onChangeDebounceMs: 2000, // 2 second debounce
    },
    onSubmit: async ({ value }) => {
      await saveContent(value.content)
    },
  })

  return (
    <form>
      <form.Field name="content">
        {(field) => (
          <textarea
            value={field.state.value}
            onChange={(e) => field.handleChange(e.target.value)}
          />
        )}
      </form.Field>

      <form.Subscribe selector={(state) => state.isSubmitting}>
        {(isSubmitting) => isSubmitting && <span>Saving...</span>}
      </form.Subscribe>
    </form>
  )
}
```

---

## Form Reset with Confirmation

```tsx
function FormWithReset() {
  const form = useForm({
    defaultValues: { name: '', email: '' },
    onSubmit: ({ value }) => submit(value),
  })

  const handleReset = () => {
    if (window.confirm('Are you sure you want to reset the form?')) {
      form.reset()
    }
  }

  return (
    <form>
      {/* Fields... */}
      
      <form.Subscribe selector={(state) => state.isDirty}>
        {(isDirty) => (
          <button type="button" onClick={handleReset} disabled={!isDirty}>
            Reset
          </button>
        )}
      </form.Subscribe>
    </form>
  )
}
```
