# Workflow: Debug a Component Issue

<required_reading>
**Read these reference files NOW:**
1. references/composition-patterns.md
2. references/accessibility.md
</required_reading>

<process>

## Step 1: Identify the Problem Type

**Rendering Issues:**
- Component not appearing
- Wrong styles applied
- Layout broken

**Behavior Issues:**
- Click/interaction not working
- State not updating
- Events not firing

**Type Issues:**
- TypeScript errors
- Prop type mismatches

**Styling Issues:**
- Dark mode broken
- Responsive breakpoints wrong
- Animations not working

## Step 2: Check Console for Errors

```bash
# In browser DevTools
# Check Console tab for:
- React errors
- Hydration mismatches
- Missing dependencies
- Type coercion warnings
```

Common errors:
- `Hydration failed` - Server/client mismatch
- `Cannot read property` - Null reference
- `Invalid hook call` - Hook rules violation

## Step 3: Common Issues and Fixes

### Issue: Dialog/Popover Not Opening

**Cause:** Missing Radix provider or trigger pattern

```tsx
// Wrong - trigger not properly connected
<Button onClick={() => setOpen(true)}>Open</Button>
<Dialog open={open}>...</Dialog>

// Correct - use DialogTrigger
<Dialog>
  <DialogTrigger asChild>
    <Button>Open</Button>
  </DialogTrigger>
  <DialogContent>...</DialogContent>
</Dialog>
```

### Issue: Dropdown Closes Immediately

**Cause:** Click propagation or portal issues

```tsx
// Fix: Stop propagation
<DropdownMenuItem onClick={(e) => {
  e.stopPropagation()
  handleAction()
}}>
  Action
</DropdownMenuItem>

// Or use onSelect
<DropdownMenuItem onSelect={handleAction}>
  Action
</DropdownMenuItem>
```

### Issue: Combobox Search Not Working

**Cause:** CommandItem value not matching search

```tsx
// Wrong - value doesn't contain searchable text
<CommandItem value={item.id}>
  {item.name}
</CommandItem>

// Correct - include searchable text in value
<CommandItem value={`${item.id} ${item.name}`}>
  {item.name}
</CommandItem>
```

### Issue: Form Not Submitting

**Cause:** Missing form element or wrong event

```tsx
// Check: Is there a form element?
<form onSubmit={handleSubmit}>
  {/* inputs */}
  <Button type="submit">Submit</Button>
</form>

// Check: Is preventDefault called?
const handleSubmit = (e) => {
  e.preventDefault()
  // handle...
}
```

### Issue: Hydration Mismatch

**Cause:** Server/client rendering different content

```tsx
// Problem: Client-only values
<div>{new Date().toString()}</div>

// Fix: Use useEffect or suppressHydrationWarning
const [mounted, setMounted] = useState(false)
useEffect(() => setMounted(true), [])
if (!mounted) return null

// Or add "use client" directive
```

### Issue: Dark Mode Not Applying

**Cause:** Missing class or wrong structure

```tsx
// Check: Does html have dark class?
<html className="dark">

// Check: Are you using theme-aware classes?
// Wrong
<div className="bg-white text-black">

// Correct
<div className="bg-background text-foreground">
```

### Issue: asChild Not Working

**Cause:** Child not accepting ref or props

```tsx
// Wrong - Fragment can't receive props
<DialogTrigger asChild>
  <>
    <Button>Open</Button>
  </>
</DialogTrigger>

// Correct - direct element child
<DialogTrigger asChild>
  <Button>Open</Button>
</DialogTrigger>
```

### Issue: Animations Janky

**Cause:** Animating wrong properties

```tsx
// Slow - causes layout
style={{ width: animated, height: animated }}

// Fast - GPU accelerated
style={{ transform: `scale(${animated})`, opacity: animated }}
```

## Step 4: Debug Tools

**React DevTools:**
- Check component tree
- Inspect props and state
- Profile renders

**Browser DevTools:**
- Elements tab: Check DOM structure
- Computed styles: See final CSS
- Event Listeners: Verify handlers attached

**Tailwind DevTools:**
- Check class application
- Verify responsive breakpoints

## Step 5: Isolate the Issue

Create a minimal reproduction:

```tsx
// Test the component in isolation
export default function TestPage() {
  return (
    <div className="p-8">
      {/* Minimal version of problem component */}
      <Dialog>
        <DialogTrigger asChild>
          <Button>Test</Button>
        </DialogTrigger>
        <DialogContent>
          <DialogTitle>Works?</DialogTitle>
        </DialogContent>
      </Dialog>
    </div>
  )
}
```

## Step 6: Check Dependencies

```bash
# Verify versions
cat package.json | grep -E "@radix-ui|tailwind|class-variance"

# Check for conflicts
bun why @radix-ui/react-dialog
```

Common version issues:
- Radix UI version mismatches
- Tailwind v3 vs v4 syntax differences
- React 18 vs 19 patterns

</process>

<anti_patterns>
Avoid:
- Changing multiple things at once (isolate changes)
- Not reading error messages carefully
- Ignoring TypeScript warnings
- Assuming the problem is in your code (could be library bug)
- Not checking browser console
</anti_patterns>

<success_criteria>
Issue is resolved when:
- [ ] Root cause identified
- [ ] Fix implemented
- [ ] No console errors
- [ ] TypeScript compiles
- [ ] Behavior works as expected
- [ ] Fix doesn't break other components
</success_criteria>
