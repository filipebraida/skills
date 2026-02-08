# Workflow: Add a shadcn Component

<required_reading>
**Read these reference files NOW:**
1. references/core-components.md
2. references/cli-registry.md
</required_reading>

<process>

## Step 1: Identify the Component

Determine which component(s) to add. Check if it's:
- **Core shadcn/ui** - available at ui.shadcn.com
- **Extended shadcn.io** - community components at shadcn.io
- **Custom registry** - internal/private components

## Step 2: Install the Component

**For core components:**
```bash
npx shadcn@latest add button dialog card
```

**For extended components (shadcn.io):**
```bash
npx shadcn@latest add https://www.shadcn.io/registry/gantt.json
npx shadcn@latest add https://www.shadcn.io/registry/kanban.json
npx shadcn@latest add https://www.shadcn.io/registry/combobox.json
```

**Preview before installing:**
```bash
npx shadcn@latest view button
```

## Step 3: Check Dependencies

After installation, verify any peer dependencies:

```bash
# Check what was installed
cat package.json | grep -A 50 '"dependencies"'
```

Common dependencies to watch for:
- `@radix-ui/*` - Radix primitives
- `class-variance-authority` - CVA for variants
- `clsx` and `tailwind-merge` - For cn() utility
- `lucide-react` - Icons
- `date-fns` - Date components
- `@tanstack/react-table` - Data table
- `framer-motion` or `motion` - Animations
- `jotai` - State for complex components

## Step 4: Verify Installation

Check the component was installed correctly:

```bash
# Component should exist
ls src/components/ui/
```

Import and use in a test:
```tsx
import { Button } from "@/components/ui/button"

export function Test() {
  return <Button>Click me</Button>
}
```

## Step 5: Configure for Your Project

Common customizations after install:

**1. Update import paths if needed:**
```tsx
// If your alias differs from @/components
import { Button } from "~/components/ui/button"
```

**2. Add project-specific variants:**
```tsx
// In button.tsx - add custom variants
variant: {
  default: "...",
  destructive: "...",
  // Add your variants
  brand: "bg-brand text-brand-foreground hover:bg-brand/90",
}
```

**3. Ensure dark mode works:**
```tsx
// Check component uses theme-aware classes
className={cn(
  "bg-background text-foreground", // Theme-aware
  "border-border", // Theme-aware
)}
```

</process>

<anti_patterns>
Avoid:
- Installing components you don't need (bloats bundle)
- Wrapping components instead of editing them directly
- Ignoring peer dependency warnings
- Using old component versions when newer exist
</anti_patterns>

<success_criteria>
Component is properly added when:
- [ ] Installed via CLI with all dependencies
- [ ] Imports work with project aliases
- [ ] TypeScript compiles without errors
- [ ] Component renders in browser
- [ ] Works in both light and dark mode
- [ ] Keyboard navigation functions
</success_criteria>
