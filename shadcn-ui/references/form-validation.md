# Reference: Form Validation

Validation patterns for forms using Zod, React Hook Form, TanStack Form, and Server Actions.

## Zod Schema Patterns

### Basic Schema
```tsx
import { z } from "zod"

const userSchema = z.object({
  name: z.string().min(2, "Name must be at least 2 characters"),
  email: z.string().email("Invalid email address"),
  age: z.number().min(18, "Must be at least 18"),
  website: z.string().url().optional(),
})

type UserFormData = z.infer<typeof userSchema>
```

### Common Validators
```tsx
// Strings
z.string()
  .min(1, "Required")
  .max(100, "Too long")
  .email("Invalid email")
  .url("Invalid URL")
  .regex(/^[a-z]+$/, "Lowercase only")
  .trim()

// Numbers
z.number()
  .min(0, "Must be positive")
  .max(100, "Max 100")
  .int("Must be integer")
  .positive()

// Coercion (form inputs are strings)
z.coerce.number().min(0)
z.coerce.date()
z.coerce.boolean()

// Enums
z.enum(["admin", "user", "guest"])

// Arrays
z.array(z.string()).min(1, "At least one item")

// Optional/Nullable
z.string().optional()              // string | undefined
z.string().nullable()              // string | null
z.string().nullish()               // string | null | undefined

// Default values
z.string().default("default")

// Transformations
z.string().transform(s => s.toLowerCase())
```

### Conditional Validation
```tsx
const schema = z.object({
  type: z.enum(["personal", "business"]),
  companyName: z.string().optional(),
}).refine(
  (data) => {
    if (data.type === "business") {
      return data.companyName && data.companyName.length > 0
    }
    return true
  },
  {
    message: "Company name required for business accounts",
    path: ["companyName"],
  }
)
```

### Password Confirmation
```tsx
const passwordSchema = z.object({
  password: z.string().min(8, "At least 8 characters"),
  confirmPassword: z.string(),
}).refine((data) => data.password === data.confirmPassword, {
  message: "Passwords don't match",
  path: ["confirmPassword"],
})
```

## React Hook Form Integration

### Setup
```tsx
import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
})

type FormData = z.infer<typeof schema>

function LoginForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
    reset,
    setError,
  } = useForm<FormData>({
    resolver: zodResolver(schema),
    defaultValues: {
      email: "",
      password: "",
    },
  })

  const onSubmit = async (data: FormData) => {
    try {
      await loginUser(data)
      reset()
    } catch (error) {
      setError("root", { message: "Invalid credentials" })
    }
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <TextField>
        <TextFieldLabel>Email</TextFieldLabel>
        <TextFieldInput {...register("email")} type="email" />
        {errors.email && <TextFieldError>{errors.email.message}</TextFieldError>}
      </TextField>

      <TextField>
        <TextFieldLabel>Password</TextFieldLabel>
        <TextFieldInput {...register("password")} type="password" />
        {errors.password && <TextFieldError>{errors.password.message}</TextFieldError>}
      </TextField>

      {errors.root && (
        <Alert variant="destructive">
          <AlertDescription>{errors.root.message}</AlertDescription>
        </Alert>
      )}

      <Button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Logging in..." : "Log in"}
      </Button>
    </form>
  )
}
```

### With Controller (for custom components)
```tsx
import { Controller, useForm } from "react-hook-form"

<Controller
  name="status"
  control={control}
  render={({ field }) => (
    <Select value={field.value} onValueChange={field.onChange}>
      <SelectTrigger>
        <SelectValue placeholder="Select status" />
      </SelectTrigger>
      <SelectContent>
        <SelectItem value="active">Active</SelectItem>
        <SelectItem value="inactive">Inactive</SelectItem>
      </SelectContent>
    </Select>
  )}
/>

<Controller
  name="date"
  control={control}
  render={({ field }) => (
    <Calendar
      mode="single"
      selected={field.value}
      onSelect={field.onChange}
    />
  )}
/>
```

## TanStack Form Integration

### Setup
```tsx
import { useForm } from "@tanstack/react-form"
import { zodValidator } from "@tanstack/zod-form-adapter"

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
})

function LoginForm() {
  const form = useForm({
    defaultValues: { email: "", password: "" },
    validatorAdapter: zodValidator(),
    validators: {
      onChange: schema,
    },
    onSubmit: async ({ value }) => {
      await loginUser(value)
    },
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
          <TextField>
            <TextFieldLabel>Email</TextFieldLabel>
            <TextFieldInput
              value={field.state.value}
              onChange={(e) => field.handleChange(e.target.value)}
              onBlur={field.handleBlur}
            />
            {field.state.meta.errors.length > 0 && (
              <TextFieldError>{field.state.meta.errors[0]}</TextFieldError>
            )}
          </TextField>
        )}
      </form.Field>

      <Button type="submit" disabled={form.state.isSubmitting}>
        Submit
      </Button>
    </form>
  )
}
```

## Server Actions (React 19)

### Basic Pattern
```tsx
// actions.ts
"use server"

import { z } from "zod"

const schema = z.object({
  email: z.string().email(),
  message: z.string().min(10),
})

export type ContactFormState = {
  success?: boolean
  message?: string
  errors?: {
    email?: string[]
    message?: string[]
  }
}

export async function submitContact(
  prevState: ContactFormState,
  formData: FormData
): Promise<ContactFormState> {
  const rawData = {
    email: formData.get("email"),
    message: formData.get("message"),
  }

  const result = schema.safeParse(rawData)

  if (!result.success) {
    return {
      errors: result.error.flatten().fieldErrors,
    }
  }

  try {
    await sendEmail(result.data)
    return { success: true, message: "Message sent!" }
  } catch {
    return { message: "Failed to send message" }
  }
}
```

### Client Component
```tsx
"use client"

import { useActionState } from "react"
import { submitContact, type ContactFormState } from "./actions"

function ContactForm() {
  const [state, formAction, isPending] = useActionState<ContactFormState, FormData>(
    submitContact,
    {}
  )

  return (
    <form action={formAction} className="space-y-4">
      <TextField>
        <TextFieldLabel>Email</TextFieldLabel>
        <TextFieldInput name="email" type="email" />
        {state.errors?.email && (
          <TextFieldError>{state.errors.email[0]}</TextFieldError>
        )}
      </TextField>

      <TextField>
        <TextFieldLabel>Message</TextFieldLabel>
        <Textarea name="message" rows={4} />
        {state.errors?.message && (
          <TextFieldError>{state.errors.message[0]}</TextFieldError>
        )}
      </TextField>

      {state.success && (
        <Alert>
          <AlertDescription>{state.message}</AlertDescription>
        </Alert>
      )}

      {state.message && !state.success && (
        <Alert variant="destructive">
          <AlertDescription>{state.message}</AlertDescription>
        </Alert>
      )}

      <Button type="submit" disabled={isPending}>
        {isPending ? "Sending..." : "Send Message"}
      </Button>
    </form>
  )
}
```

## Error Display Patterns

### Inline Errors
```tsx
<TextField>
  <TextFieldLabel>Email</TextFieldLabel>
  <TextFieldInput className={errors.email ? "border-destructive" : ""} />
  {errors.email && <TextFieldError>{errors.email.message}</TextFieldError>}
</TextField>
```

### Toast Errors
```tsx
import { toast } from "sonner"

const onSubmit = async (data) => {
  try {
    await submitForm(data)
    toast.success("Form submitted successfully")
  } catch (error) {
    toast.error("Something went wrong")
  }
}
```

### Summary Errors
```tsx
{Object.keys(errors).length > 0 && (
  <Alert variant="destructive">
    <AlertCircle className="h-4 w-4" />
    <AlertTitle>There were errors with your submission</AlertTitle>
    <AlertDescription>
      <ul className="list-disc pl-4">
        {Object.entries(errors).map(([field, error]) => (
          <li key={field}>{error.message}</li>
        ))}
      </ul>
    </AlertDescription>
  </Alert>
)}
```

## Async Validation

```tsx
const schema = z.object({
  username: z.string().min(3),
})

// With React Hook Form
const form = useForm({
  resolver: zodResolver(schema),
})

// Custom async validation
const validateUsername = async (username: string) => {
  const exists = await checkUsernameExists(username)
  if (exists) {
    form.setError("username", { message: "Username already taken" })
    return false
  }
  return true
}

const onSubmit = async (data) => {
  const isValid = await validateUsername(data.username)
  if (!isValid) return
  // proceed with submission
}
```

## Form State Management

```tsx
const {
  formState: {
    errors,          // Field errors
    isSubmitting,    // Form is being submitted
    isSubmitSuccessful, // Submission succeeded
    isDirty,         // Any field has changed
    isValid,         // All fields valid
    dirtyFields,     // Which fields changed
    touchedFields,   // Which fields were touched
  },
  reset,            // Reset form to defaults
  setValue,         // Programmatically set value
  setError,         // Programmatically set error
  clearErrors,      // Clear errors
  trigger,          // Manually trigger validation
  watch,            // Watch field values
} = useForm()
```
