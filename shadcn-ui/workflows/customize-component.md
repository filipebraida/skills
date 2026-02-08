# Workflow: Customize an Existing Component

<required_reading>
**Read these reference files NOW:**
1. references/composition-patterns.md
2. references/theming.md
</required_reading>

<process>

## Step 1: Understand the Component

Before modifying, read the component code:

```bash
# Component location
cat src/components/ui/button.tsx
```

Identify:
- What Radix primitive is it using?
- What variants exist (CVA)?
- What props are accepted?
- What styling hooks (data-slot, data-state)?

## Step 2: Decide Modification Type

**Option A: Add Variants** - New visual styles
```tsx
// Add to buttonVariants
variant: {
  // ...existing
  brand: "bg-brand text-brand-foreground hover:bg-brand/90",
  success: "bg-green-600 text-white hover:bg-green-700",
}
```

**Option B: Add Sizes** - New size options
```tsx
size: {
  // ...existing
  xs: "h-6 px-2 text-xs",
  xl: "h-12 px-8 text-lg",
}
```

**Option C: Add Props** - New behavior options
```tsx
interface ButtonProps {
  // ...existing
  loading?: boolean;
  leftIcon?: React.ReactNode;
  rightIcon?: React.ReactNode;
}
```

**Option D: Change Defaults** - Different base styling
```tsx
// Modify base classes in cva()
const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-lg ...", // Changed rounded-md to rounded-lg
)
```

## Step 3: Implement the Change

**Example: Add loading state to Button**

```tsx
// components/ui/button.tsx
import * as React from "react"
import { Slot } from "@radix-ui/react-slot"
import { cva, type VariantProps } from "class-variance-authority"
import { Loader2 } from "lucide-react"

import { cn } from "@/lib/utils"

const buttonVariants = cva(
  "inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium transition-all disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-white hover:bg-destructive/90",
        outline: "border bg-background hover:bg-accent hover:text-accent-foreground",
        secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "text-primary underline-offset-4 hover:underline",
      },
      size: {
        default: "h-9 px-4 py-2",
        sm: "h-8 rounded-md px-3",
        lg: "h-10 rounded-md px-6",
        icon: "size-9",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean
  loading?: boolean
}

function Button({
  className,
  variant,
  size,
  asChild = false,
  loading = false,
  disabled,
  children,
  ...props
}: ButtonProps) {
  const Comp = asChild ? Slot : "button"

  return (
    <Comp
      data-slot="button"
      className={cn(buttonVariants({ variant, size, className }))}
      disabled={disabled || loading}
      {...props}
    >
      {loading && <Loader2 className="h-4 w-4 animate-spin" />}
      {children}
    </Comp>
  )
}

export { Button, buttonVariants }
```

## Step 4: Add New Compound Parts (if needed)

**Example: Add ButtonGroup component**

```tsx
// Add to button.tsx

function ButtonGroup({
  className,
  children,
  ...props
}: React.HTMLAttributes<HTMLDivElement>) {
  return (
    <div
      data-slot="button-group"
      className={cn(
        "inline-flex -space-x-px rounded-md shadow-xs",
        "[&>button]:rounded-none",
        "[&>button:first-child]:rounded-l-md",
        "[&>button:last-child]:rounded-r-md",
        className
      )}
      {...props}
    >
      {children}
    </div>
  )
}

export { Button, ButtonGroup, buttonVariants }
```

## Step 5: Update TypeScript Types

Ensure all new props are properly typed:

```tsx
export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean
  loading?: boolean
  leftIcon?: React.ReactNode
  rightIcon?: React.ReactNode
}
```

## Step 6: Test All Variants

```tsx
// Create a test page or story
export function ButtonTests() {
  return (
    <div className="space-y-4 p-8">
      <div className="flex gap-2">
        <Button>Default</Button>
        <Button variant="destructive">Destructive</Button>
        <Button variant="outline">Outline</Button>
        <Button variant="secondary">Secondary</Button>
        <Button variant="ghost">Ghost</Button>
        <Button variant="link">Link</Button>
      </div>

      <div className="flex gap-2">
        <Button size="sm">Small</Button>
        <Button size="default">Default</Button>
        <Button size="lg">Large</Button>
        <Button size="icon"><PlusIcon /></Button>
      </div>

      <div className="flex gap-2">
        <Button loading>Loading</Button>
        <Button disabled>Disabled</Button>
      </div>
    </div>
  )
}
```

</process>

<anti_patterns>
Avoid:
- Breaking existing component API (backward compatibility)
- Adding too many variants (keep focused)
- Wrapping instead of editing (you own the code)
- Forgetting dark mode support
- Not testing all variant combinations
</anti_patterns>

<success_criteria>
Customization is complete when:
- [ ] Modification doesn't break existing usage
- [ ] TypeScript types updated
- [ ] Works in light and dark mode
- [ ] All variants tested visually
- [ ] Keyboard navigation still works
- [ ] No TypeScript errors
</success_criteria>
