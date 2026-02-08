# Reference: Composition Patterns

Essential patterns for building and composing shadcn/ui components.

## The asChild Pattern

Radix's composition mechanism for flexible rendering:

```tsx
import { Slot } from "@radix-ui/react-slot"

// Component implementation
function Button({ asChild = false, ...props }) {
  const Comp = asChild ? Slot : "button"
  return <Comp {...props} />
}

// Usage - renders as button
<Button>Click me</Button>

// Usage - renders as Link with button styles
<Button asChild>
  <Link href="/dashboard">Go to Dashboard</Link>
</Button>

// Usage - renders as anchor
<Button asChild>
  <a href="https://example.com" target="_blank">External Link</a>
</Button>
```

**Key rules:**
- Child must be a single element (not Fragment)
- Child must accept ref and props
- Slot merges props and forwards ref

## CVA (Class Variance Authority)

Pattern for component variants:

```tsx
import { cva, type VariantProps } from "class-variance-authority"

const buttonVariants = cva(
  // Base classes (always applied)
  "inline-flex items-center justify-center rounded-md font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-white hover:bg-destructive/90",
        outline: "border bg-background hover:bg-accent",
        secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "text-primary underline-offset-4 hover:underline",
      },
      size: {
        default: "h-9 px-4 py-2",
        sm: "h-8 rounded-md px-3 text-xs",
        lg: "h-10 rounded-md px-6",
        icon: "h-9 w-9",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

// Component using CVA
interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean
}

function Button({ className, variant, size, asChild = false, ...props }: ButtonProps) {
  const Comp = asChild ? Slot : "button"
  return (
    <Comp className={cn(buttonVariants({ variant, size, className }))} {...props} />
  )
}
```

## Compound Components

Pattern for related components that share state:

```tsx
// 1. Create context
type SidebarContextProps = {
  state: "expanded" | "collapsed"
  open: boolean
  setOpen: (open: boolean) => void
  toggleSidebar: () => void
}

const SidebarContext = React.createContext<SidebarContextProps | null>(null)

function useSidebar() {
  const context = React.useContext(SidebarContext)
  if (!context) {
    throw new Error("useSidebar must be used within SidebarProvider")
  }
  return context
}

// 2. Create provider
function SidebarProvider({
  defaultOpen = true,
  open: openProp,
  onOpenChange: setOpenProp,
  children,
}: {
  defaultOpen?: boolean
  open?: boolean
  onOpenChange?: (open: boolean) => void
  children: React.ReactNode
}) {
  const [_open, _setOpen] = React.useState(defaultOpen)
  const open = openProp ?? _open

  const setOpen = React.useCallback((value: boolean) => {
    setOpenProp ? setOpenProp(value) : _setOpen(value)
  }, [setOpenProp])

  const toggleSidebar = React.useCallback(() => setOpen(!open), [open, setOpen])
  const state = open ? "expanded" : "collapsed"

  const contextValue = React.useMemo(
    () => ({ state, open, setOpen, toggleSidebar }),
    [state, open, setOpen, toggleSidebar]
  )

  return (
    <SidebarContext.Provider value={contextValue}>
      <div data-state={state}>{children}</div>
    </SidebarContext.Provider>
  )
}

// 3. Create compound parts
function SidebarTrigger({ className, ...props }: React.ComponentProps<"button">) {
  const { toggleSidebar } = useSidebar()
  return (
    <button
      data-slot="sidebar-trigger"
      onClick={toggleSidebar}
      className={cn("...", className)}
      {...props}
    />
  )
}

function SidebarContent({ className, ...props }: React.ComponentProps<"div">) {
  const { state } = useSidebar()
  return (
    <div
      data-slot="sidebar-content"
      data-state={state}
      className={cn("data-[state=collapsed]:w-0", className)}
      {...props}
    />
  )
}
```

## data-slot Pattern

Mark component parts for external styling:

```tsx
// Component
function Empty({ className, ...props }: React.ComponentProps<"div">) {
  return (
    <div
      data-slot="empty"
      className={cn("flex flex-col items-center", className)}
      {...props}
    />
  )
}

function EmptyTitle({ className, ...props }: React.ComponentProps<"div">) {
  return (
    <div
      data-slot="empty-title"
      className={cn("text-lg font-medium", className)}
      {...props}
    />
  )
}

// CSS targeting
[data-slot="empty"] {
  /* styles for empty container */
}

[data-slot="empty-title"] {
  /* styles for title */
}
```

## data-state Pattern

Communicate component state for styling:

```tsx
// Component sets state
<div data-state={isOpen ? "open" : "closed"}>

// Tailwind styling based on state
className="data-[state=open]:bg-accent data-[state=closed]:opacity-50"

// Common states
data-state="open" | "closed"
data-state="active" | "inactive"
data-state="checked" | "unchecked"
data-state="expanded" | "collapsed"
data-state="selected" | "unselected"
data-state="on" | "off"
```

## Controlled vs Uncontrolled

Support both patterns:

```tsx
function Combobox({
  value: valueProp,        // Controlled value
  defaultValue = "",       // Uncontrolled default
  onValueChange,           // Controlled callback
  ...props
}) {
  // Internal state for uncontrolled mode
  const [internalValue, setInternalValue] = React.useState(defaultValue)

  // Use controlled value if provided, otherwise internal
  const value = valueProp ?? internalValue

  const handleChange = (newValue: string) => {
    // Update internal state (for uncontrolled)
    setInternalValue(newValue)
    // Call external handler (for controlled)
    onValueChange?.(newValue)
  }

  return <input value={value} onChange={e => handleChange(e.target.value)} {...props} />
}

// Uncontrolled usage
<Combobox defaultValue="initial" />

// Controlled usage
const [value, setValue] = useState("")
<Combobox value={value} onValueChange={setValue} />
```

## React 19 Patterns

No forwardRef needed:

```tsx
// React 19 - ref as regular prop
function Button({ ref, ...props }: { ref?: React.Ref<HTMLButtonElement> } & ButtonProps) {
  return <button ref={ref} {...props} />
}

// Works with refs directly
const buttonRef = useRef<HTMLButtonElement>(null)
<Button ref={buttonRef}>Click me</Button>
```

## Polymorphic Components

Render as different elements:

```tsx
type PolymorphicProps<E extends React.ElementType> = {
  as?: E
} & React.ComponentPropsWithoutRef<E>

function Box<E extends React.ElementType = "div">({
  as,
  ...props
}: PolymorphicProps<E>) {
  const Component = as || "div"
  return <Component {...props} />
}

// Usage
<Box>Default div</Box>
<Box as="section">Renders as section</Box>
<Box as="article">Renders as article</Box>
<Box as={Link} href="/home">Renders as Link</Box>
```

## Render Props

For maximum flexibility:

```tsx
function DataTable<T>({
  data,
  renderRow,
  renderEmpty,
}: {
  data: T[]
  renderRow: (item: T, index: number) => React.ReactNode
  renderEmpty?: () => React.ReactNode
}) {
  if (data.length === 0) {
    return renderEmpty?.() ?? <div>No data</div>
  }

  return (
    <table>
      <tbody>
        {data.map((item, index) => renderRow(item, index))}
      </tbody>
    </table>
  )
}

// Usage
<DataTable
  data={users}
  renderRow={(user) => (
    <tr key={user.id}>
      <td>{user.name}</td>
    </tr>
  )}
  renderEmpty={() => <EmptyState message="No users found" />}
/>
```
