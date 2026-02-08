# Workflow: Build a Form with Validation

<required_reading>
**Read these reference files NOW:**
1. references/form-components.md
2. references/form-validation.md
3. references/core-components.md
</required_reading>

<process>

## Step 1: Choose Form Strategy

**Option A: Server Actions (Next.js 15+)** - Recommended for most cases
- Progressive enhancement (works without JS)
- Use `useActionState` for form state
- Server-side validation with Zod

**Option B: React Hook Form** - For complex client-side forms
- Real-time validation
- Complex field dependencies
- Multi-step forms

**Option C: TanStack Form** - For maximum control
- Headless form management
- Fine-grained reactivity
- Complex validation scenarios

## Step 2: Install Required Components

```bash
# Core form components
npx shadcn@latest add input label button

# Optional based on needs
npx shadcn@latest add select textarea checkbox radio-group switch
npx shadcn@latest add combobox  # For searchable selects
npx shadcn@latest add calendar  # For date pickers
```

## Step 3: Create Field Components

Build reusable field components that combine label, input, and error:

```tsx
// components/ui/text-field.tsx
import { useId } from "react";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { cn } from "@/lib/utils";

interface TextFieldProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label: string;
  error?: string | null;
  description?: string;
}

export function TextField({
  label,
  error,
  description,
  className,
  id: providedId,
  required,
  ...props
}: TextFieldProps) {
  const generatedId = useId();
  const id = providedId || generatedId;
  const hasError = !!error;

  return (
    <div className="space-y-2">
      <Label htmlFor={id}>
        {label}
        {required && <span className="text-destructive ml-1">*</span>}
      </Label>
      <Input
        id={id}
        className={cn("peer", className)}
        aria-invalid={hasError}
        aria-describedby={
          hasError ? `${id}-error` : description ? `${id}-description` : undefined
        }
        required={required}
        {...props}
      />
      {description && !hasError && (
        <p id={`${id}-description`} className="text-sm text-muted-foreground">
          {description}
        </p>
      )}
      {hasError && (
        <p
          id={`${id}-error`}
          className="text-sm text-destructive"
          role="alert"
        >
          {error}
        </p>
      )}
    </div>
  );
}
```

## Step 4: Define Validation Schema

```tsx
// lib/schemas/user-schema.ts
import { z } from "zod";

export const userSchema = z.object({
  name: z.string().min(2, "Name must be at least 2 characters"),
  email: z.string().email("Invalid email address"),
  password: z
    .string()
    .min(8, "Password must be at least 8 characters")
    .regex(/[A-Z]/, "Must contain uppercase letter")
    .regex(/[a-z]/, "Must contain lowercase letter")
    .regex(/[0-9]/, "Must contain number"),
});

export type UserFormData = z.infer<typeof userSchema>;
```

## Step 5: Build the Form (Server Actions)

```tsx
// app/signup/page.tsx
"use client";

import { useActionState } from "react";
import { TextField } from "@/components/ui/text-field";
import { Button } from "@/components/ui/button";
import { createUser } from "./actions";

export default function SignUpPage() {
  const [state, formAction, isPending] = useActionState(createUser, {
    errors: {},
    message: null,
  });

  return (
    <form action={formAction} className="space-y-4">
      <TextField
        name="name"
        label="Name"
        error={state.errors?.name?.[0]}
        required
      />
      <TextField
        name="email"
        label="Email"
        type="email"
        error={state.errors?.email?.[0]}
        required
      />
      <TextField
        name="password"
        label="Password"
        type="password"
        error={state.errors?.password?.[0]}
        required
      />

      {state.message && (
        <p className="text-sm text-destructive">{state.message}</p>
      )}

      <Button type="submit" disabled={isPending}>
        {isPending ? "Creating..." : "Create Account"}
      </Button>
    </form>
  );
}
```

```tsx
// app/signup/actions.ts
"use server";

import { userSchema } from "@/lib/schemas/user-schema";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

type FormState = {
  errors?: Record<string, string[]>;
  message?: string | null;
};

export async function createUser(
  prevState: FormState,
  formData: FormData
): Promise<FormState> {
  const validatedFields = userSchema.safeParse({
    name: formData.get("name"),
    email: formData.get("email"),
    password: formData.get("password"),
  });

  if (!validatedFields.success) {
    return {
      errors: validatedFields.error.flatten().fieldErrors,
      message: "Please fix the errors below.",
    };
  }

  // Create user in database
  try {
    await db.user.create({ data: validatedFields.data });
  } catch (error) {
    return { message: "Failed to create user." };
  }

  revalidatePath("/users");
  redirect("/users");
}
```

## Step 6: Add Loading and Success States

```tsx
// Use isPending from useActionState
<Button type="submit" disabled={isPending}>
  {isPending ? (
    <>
      <Spinner className="mr-2 h-4 w-4 animate-spin" />
      Creating...
    </>
  ) : (
    "Create Account"
  )}
</Button>

// Show success toast on completion
import { toast } from "sonner";

useEffect(() => {
  if (state.success) {
    toast.success("Account created successfully!");
  }
}, [state.success]);
```

</process>

<anti_patterns>
Avoid:
- Client-only validation (always validate on server)
- Missing error states on inputs
- No loading indicators during submission
- Not using Zod for shared validation
- Forgetting aria-invalid and aria-describedby
</anti_patterns>

<success_criteria>
Form is complete when:
- [ ] All fields have labels and error states
- [ ] Server-side validation with Zod
- [ ] Client-side validation feedback
- [ ] Loading state during submission
- [ ] Accessible (keyboard nav, screen reader)
- [ ] Works without JavaScript (progressive enhancement)
- [ ] Error messages are clear and actionable
</success_criteria>
