# Reference: Accessibility

Accessibility patterns and best practices for shadcn/ui components.

## Radix Primitives Foundation

shadcn/ui is built on Radix UI which provides:
- Full keyboard navigation
- ARIA attributes
- Focus management
- Screen reader support

## Keyboard Navigation

### Focus Management
```tsx
// Focus trap in dialogs (automatic with Radix)
<Dialog>
  <DialogContent>
    {/* Focus is trapped here */}
    {/* Tab cycles through focusable elements */}
    {/* Escape closes dialog */}
  </DialogContent>
</Dialog>

// Initial focus
<DialogContent onOpenAutoFocus={(e) => {
  e.preventDefault()
  document.getElementById("custom-input")?.focus()
}}>
```

### Common Keyboard Patterns
```
Dialog/Sheet/Drawer:
  Escape     → Close
  Tab        → Cycle focus

Dropdown/Select:
  Enter/Space → Open/Select
  Arrow Up/Down → Navigate options
  Escape     → Close
  Home/End   → First/Last option

Tabs:
  Arrow Left/Right → Switch tabs
  Home/End   → First/Last tab

Accordion:
  Enter/Space → Toggle section
  Arrow Up/Down → Navigate headers

Command (cmdk):
  Arrow Up/Down → Navigate
  Enter      → Select
  Escape     → Clear/Close
```

## ARIA Attributes

### Automatic (from Radix)
```tsx
// Radix adds these automatically
<Dialog>
  {/* role="dialog", aria-modal="true" */}
  <DialogContent aria-describedby="dialog-description">
    <DialogTitle>Title</DialogTitle>
    <DialogDescription id="dialog-description">
      Description
    </DialogDescription>
  </DialogContent>
</Dialog>
```

### Manual Additions
```tsx
// Icon-only buttons need labels
<Button size="icon" aria-label="Delete item">
  <Trash className="h-4 w-4" />
</Button>

// Or use sr-only
<Button size="icon">
  <Trash className="h-4 w-4" />
  <span className="sr-only">Delete item</span>
</Button>

// Loading states
<Button disabled aria-busy="true">
  <Loader2 className="h-4 w-4 animate-spin" aria-hidden="true" />
  <span>Loading...</span>
</Button>

// Live regions for dynamic content
<div aria-live="polite" aria-atomic="true">
  {statusMessage}
</div>
```

## Screen Reader Support

### Visually Hidden Text
```tsx
// Use sr-only for screen reader only content
<span className="sr-only">Opens in new tab</span>

// Icon with meaning
<Button>
  <ExternalLink className="h-4 w-4" aria-hidden="true" />
  <span>Visit website</span>
  <span className="sr-only">(opens in new tab)</span>
</Button>

// Decorative icons
<div className="flex items-center gap-2">
  <CheckCircle className="h-4 w-4 text-green-500" aria-hidden="true" />
  <span>Task completed</span>
</div>
```

### Semantic HTML
```tsx
// Use correct elements
<nav aria-label="Main navigation">
  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/about">About</a></li>
  </ul>
</nav>

// Headings hierarchy
<main>
  <h1>Page Title</h1>
  <section>
    <h2>Section Title</h2>
    <h3>Subsection</h3>
  </section>
</main>

// Button vs Link
<Button onClick={handleAction}>Action</Button>  {/* For actions */}
<Button asChild>
  <Link href="/page">Navigation</Link>         {/* For navigation */}
</Button>
```

## Form Accessibility

### Labels and Errors
```tsx
// Always associate labels
<div className="grid gap-2">
  <Label htmlFor="email">Email</Label>
  <Input
    id="email"
    type="email"
    aria-describedby="email-error"
    aria-invalid={!!errors.email}
  />
  {errors.email && (
    <p id="email-error" className="text-sm text-destructive" role="alert">
      {errors.email.message}
    </p>
  )}
</div>

// Required fields
<Label htmlFor="name">
  Name <span aria-hidden="true">*</span>
  <span className="sr-only">(required)</span>
</Label>
<Input id="name" required aria-required="true" />
```

### Form Groups
```tsx
// Fieldset for related inputs
<fieldset>
  <legend className="text-lg font-medium">Contact Information</legend>
  <div className="space-y-4 mt-4">
    <TextField>
      <TextFieldLabel>Email</TextFieldLabel>
      <TextFieldInput type="email" />
    </TextField>
    <TextField>
      <TextFieldLabel>Phone</TextFieldLabel>
      <TextFieldInput type="tel" />
    </TextField>
  </div>
</fieldset>

// Radio group
<RadioGroup aria-labelledby="size-label">
  <Label id="size-label">Select size</Label>
  <div className="flex gap-4">
    <div className="flex items-center space-x-2">
      <RadioGroupItem value="sm" id="sm" />
      <Label htmlFor="sm">Small</Label>
    </div>
    <div className="flex items-center space-x-2">
      <RadioGroupItem value="md" id="md" />
      <Label htmlFor="md">Medium</Label>
    </div>
  </div>
</RadioGroup>
```

## Color Contrast

### Minimum Ratios
```
Normal text: 4.5:1
Large text (18pt+): 3:1
UI components: 3:1
```

### Testing Colors
```tsx
// shadcn defaults meet WCAG AA
bg-primary text-primary-foreground     // ✓ Sufficient contrast
bg-muted text-muted-foreground         // ✓ Sufficient contrast

// Be careful with custom colors
bg-yellow-200 text-yellow-800          // Check contrast!
```

## Focus Indicators

### Default Ring
```tsx
// Built into components
className="focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring"

// Custom focus styles
className="focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2"
```

### Skip Links
```tsx
// Add skip link for keyboard users
<a
  href="#main-content"
  className="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:bg-background focus:px-4 focus:py-2 focus:rounded"
>
  Skip to main content
</a>

<main id="main-content" tabIndex={-1}>
  {/* Page content */}
</main>
```

## Reduced Motion

### Respect User Preference
```tsx
// Tailwind classes
className="motion-safe:animate-bounce motion-reduce:animate-none"

// Framer Motion
import { useReducedMotion } from "framer-motion"

function AnimatedComponent() {
  const prefersReducedMotion = useReducedMotion()

  return (
    <motion.div
      initial={{ opacity: 0, y: prefersReducedMotion ? 0 : 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: prefersReducedMotion ? 0 : 0.3 }}
    >
      Content
    </motion.div>
  )
}
```

### CSS Approach
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Data Tables

```tsx
// Accessible table structure
<Table>
  <TableHeader>
    <TableRow>
      <TableHead scope="col">Name</TableHead>
      <TableHead scope="col">Email</TableHead>
      <TableHead scope="col">
        <span className="sr-only">Actions</span>
      </TableHead>
    </TableRow>
  </TableHeader>
  <TableBody>
    {data.map((row) => (
      <TableRow key={row.id}>
        <TableCell>{row.name}</TableCell>
        <TableCell>{row.email}</TableCell>
        <TableCell>
          <Button size="icon" aria-label={`Edit ${row.name}`}>
            <Edit className="h-4 w-4" />
          </Button>
        </TableCell>
      </TableRow>
    ))}
  </TableBody>
</Table>

// Sortable columns
<TableHead>
  <Button
    variant="ghost"
    onClick={() => column.toggleSorting()}
    aria-label={`Sort by name, currently ${column.getIsSorted() || 'unsorted'}`}
  >
    Name
    <ArrowUpDown className="ml-2 h-4 w-4" aria-hidden="true" />
  </Button>
</TableHead>
```

## Testing Checklist

```
[ ] Keyboard navigation works without mouse
[ ] Focus indicator visible on all interactive elements
[ ] Tab order is logical
[ ] Screen reader announces content correctly
[ ] Color is not the only way to convey information
[ ] Text has sufficient contrast
[ ] Animations respect reduced motion preference
[ ] Form fields have associated labels
[ ] Error messages are announced
[ ] Images have alt text
[ ] Headings are properly nested
[ ] Skip link works
```

## Tools

- **axe DevTools** - Browser extension for a11y testing
- **WAVE** - Web accessibility evaluation tool
- **VoiceOver** (Mac) / **NVDA** (Windows) - Screen readers
- **Lighthouse** - Accessibility audit in Chrome DevTools
