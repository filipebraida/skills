# Workflow: Set Up Theming and Dark Mode

<required_reading>
**Read these reference files NOW:**
1. references/theming.md
</required_reading>

<process>

## Step 1: Understand the Color System

shadcn/ui uses CSS variables with HSL values:

```css
:root {
  --background: 0 0% 100%;          /* White */
  --foreground: 222.2 84% 4.9%;     /* Near black */
  --primary: 222.2 47.4% 11.2%;     /* Dark blue */
  --primary-foreground: 210 40% 98%; /* Light text on primary */
  /* ... more colors */
}

.dark {
  --background: 222.2 84% 4.9%;     /* Dark */
  --foreground: 210 40% 98%;        /* Light text */
  /* ... inverted colors */
}
```

## Step 2: Set Up Dark Mode Toggle

Install the theme provider:

```bash
bun add next-themes
```

Create the provider:

```tsx
// components/theme-provider.tsx
"use client"

import * as React from "react"
import { ThemeProvider as NextThemesProvider } from "next-themes"

export function ThemeProvider({
  children,
  ...props
}: React.ComponentProps<typeof NextThemesProvider>) {
  return <NextThemesProvider {...props}>{children}</NextThemesProvider>
}
```

Wrap your app:

```tsx
// app/layout.tsx
import { ThemeProvider } from "@/components/theme-provider"

export default function RootLayout({ children }) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body>
        <ThemeProvider
          attribute="class"
          defaultTheme="system"
          enableSystem
          disableTransitionOnChange
        >
          {children}
        </ThemeProvider>
      </body>
    </html>
  )
}
```

## Step 3: Create Theme Toggle Component

```tsx
// components/theme-toggle.tsx
"use client"

import * as React from "react"
import { Moon, Sun } from "lucide-react"
import { useTheme } from "next-themes"

import { Button } from "@/components/ui/button"
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu"

export function ThemeToggle() {
  const { setTheme } = useTheme()

  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline" size="icon">
          <Sun className="h-4 w-4 rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
          <Moon className="absolute h-4 w-4 rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
          <span className="sr-only">Toggle theme</span>
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        <DropdownMenuItem onClick={() => setTheme("light")}>
          Light
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("dark")}>
          Dark
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("system")}>
          System
        </DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  )
}
```

## Step 4: Customize Colors

Edit your `globals.css`:

```css
@layer base {
  :root {
    /* Light mode colors */
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;

    --card: 0 0% 100%;
    --card-foreground: 222.2 84% 4.9%;

    --popover: 0 0% 100%;
    --popover-foreground: 222.2 84% 4.9%;

    --primary: 222.2 47.4% 11.2%;
    --primary-foreground: 210 40% 98%;

    --secondary: 210 40% 96%;
    --secondary-foreground: 222.2 84% 4.9%;

    --muted: 210 40% 96%;
    --muted-foreground: 215.4 16.3% 46.9%;

    --accent: 210 40% 96%;
    --accent-foreground: 222.2 84% 4.9%;

    --destructive: 0 84% 60%;
    --destructive-foreground: 0 0% 100%;

    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 222.2 84% 4.9%;

    --radius: 0.5rem;

    /* Custom brand colors */
    --brand: 250 95% 60%;
    --brand-foreground: 0 0% 100%;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;

    --card: 222.2 84% 4.9%;
    --card-foreground: 210 40% 98%;

    --popover: 222.2 84% 4.9%;
    --popover-foreground: 210 40% 98%;

    --primary: 210 40% 98%;
    --primary-foreground: 222.2 47.4% 11.2%;

    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;

    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;

    --accent: 217.2 32.6% 17.5%;
    --accent-foreground: 210 40% 98%;

    --destructive: 0 62% 30%;
    --destructive-foreground: 210 40% 98%;

    --border: 217.2 32.6% 17.5%;
    --input: 217.2 32.6% 17.5%;
    --ring: 212.7 26.8% 83.9%;

    /* Custom brand colors - dark mode */
    --brand: 250 95% 70%;
    --brand-foreground: 222.2 84% 4.9%;
  }
}
```

## Step 5: Add Brand Colors to Tailwind

```ts
// tailwind.config.ts
export default {
  theme: {
    extend: {
      colors: {
        brand: "hsl(var(--brand))",
        "brand-foreground": "hsl(var(--brand-foreground))",
      },
    },
  },
}
```

Use in components:

```tsx
<Button className="bg-brand text-brand-foreground hover:bg-brand/90">
  Brand Button
</Button>
```

## Step 6: Create Color Utilities

```tsx
// lib/colors.ts
export function getContrastColor(hslString: string): "light" | "dark" {
  // Parse HSL and determine if light or dark text needed
  const [h, s, l] = hslString.split(" ").map(parseFloat)
  return l > 50 ? "dark" : "light"
}

// For dynamic theming
export function setThemeColor(name: string, value: string) {
  document.documentElement.style.setProperty(`--${name}`, value)
}
```

## Step 7: Test Dark Mode

Verify all components work in both modes:

```tsx
// Test page
export default function ThemeTest() {
  return (
    <div className="p-8 space-y-4">
      <div className="flex gap-2">
        <Button>Primary</Button>
        <Button variant="secondary">Secondary</Button>
        <Button variant="outline">Outline</Button>
        <Button variant="destructive">Destructive</Button>
        <Button variant="ghost">Ghost</Button>
      </div>

      <Card>
        <CardHeader>
          <CardTitle>Card Title</CardTitle>
          <CardDescription>Card description text</CardDescription>
        </CardHeader>
        <CardContent>
          <p className="text-muted-foreground">Muted text</p>
          <p className="text-foreground">Regular text</p>
        </CardContent>
      </Card>

      <div className="flex gap-2">
        <Badge>Default</Badge>
        <Badge variant="secondary">Secondary</Badge>
        <Badge variant="outline">Outline</Badge>
        <Badge variant="destructive">Destructive</Badge>
      </div>
    </div>
  )
}
```

</process>

<anti_patterns>
Avoid:
- Hardcoding colors (always use CSS variables)
- Using rgba() instead of hsl() with opacity
- Forgetting dark mode variants
- Not testing all components in both modes
- Missing suppressHydrationWarning on html tag
</anti_patterns>

<success_criteria>
Theming is complete when:
- [ ] Dark mode toggle works
- [ ] System preference respected
- [ ] All components render correctly in both modes
- [ ] Custom brand colors defined
- [ ] No flash of wrong theme on load
- [ ] Colors accessible (contrast ratios)
</success_criteria>
