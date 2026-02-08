# Reference: Theming

CSS variables, dark mode, and customization for shadcn/ui.

## CSS Variables System

shadcn/ui uses CSS variables with HSL values:

```css
/* Format: hue saturation% lightness% */
--primary: 222.2 47.4% 11.2%;

/* Usage in Tailwind */
className="bg-primary text-primary-foreground"

/* Compiled to */
background-color: hsl(var(--primary));
color: hsl(var(--primary-foreground));
```

## Default Color Palette

```css
:root {
  /* Page colors */
  --background: 0 0% 100%;              /* White */
  --foreground: 222.2 84% 4.9%;         /* Near black */

  /* Card/elevated surfaces */
  --card: 0 0% 100%;
  --card-foreground: 222.2 84% 4.9%;

  /* Popover/dropdown */
  --popover: 0 0% 100%;
  --popover-foreground: 222.2 84% 4.9%;

  /* Primary action */
  --primary: 222.2 47.4% 11.2%;         /* Dark blue */
  --primary-foreground: 210 40% 98%;    /* Light text */

  /* Secondary action */
  --secondary: 210 40% 96%;             /* Light gray */
  --secondary-foreground: 222.2 84% 4.9%;

  /* Muted/disabled */
  --muted: 210 40% 96%;
  --muted-foreground: 215.4 16.3% 46.9%;

  /* Accent/highlight */
  --accent: 210 40% 96%;
  --accent-foreground: 222.2 84% 4.9%;

  /* Destructive/error */
  --destructive: 0 84% 60%;             /* Red */
  --destructive-foreground: 0 0% 100%;

  /* Borders and inputs */
  --border: 214.3 31.8% 91.4%;
  --input: 214.3 31.8% 91.4%;
  --ring: 222.2 84% 4.9%;               /* Focus ring */

  /* Border radius */
  --radius: 0.5rem;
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
}
```

## Dark Mode Setup

### Install next-themes
```bash
bun add next-themes
```

### Theme Provider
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

### Layout Integration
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

### Theme Toggle
```tsx
"use client"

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
        <DropdownMenuItem onClick={() => setTheme("light")}>Light</DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("dark")}>Dark</DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("system")}>System</DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  )
}
```

## Custom Brand Colors

### Add to globals.css
```css
@layer base {
  :root {
    /* Existing colors... */

    /* Custom brand */
    --brand: 250 95% 60%;               /* Purple */
    --brand-foreground: 0 0% 100%;

    /* Custom success */
    --success: 142 76% 36%;             /* Green */
    --success-foreground: 0 0% 100%;

    /* Custom warning */
    --warning: 38 92% 50%;              /* Orange */
    --warning-foreground: 0 0% 0%;
  }

  .dark {
    --brand: 250 95% 70%;
    --brand-foreground: 222.2 84% 4.9%;

    --success: 142 76% 46%;
    --success-foreground: 222.2 84% 4.9%;

    --warning: 38 92% 60%;
    --warning-foreground: 222.2 84% 4.9%;
  }
}
```

### Add to Tailwind Config
```ts
// tailwind.config.ts
export default {
  theme: {
    extend: {
      colors: {
        brand: "hsl(var(--brand))",
        "brand-foreground": "hsl(var(--brand-foreground))",
        success: "hsl(var(--success))",
        "success-foreground": "hsl(var(--success-foreground))",
        warning: "hsl(var(--warning))",
        "warning-foreground": "hsl(var(--warning-foreground))",
      },
    },
  },
}
```

### Usage
```tsx
<Button className="bg-brand text-brand-foreground hover:bg-brand/90">
  Brand Button
</Button>

<Badge className="bg-success text-success-foreground">
  Success
</Badge>
```

## Color Opacity

```tsx
/* Use / syntax for opacity */
className="bg-primary/50"        /* 50% opacity */
className="bg-primary/10"        /* 10% opacity */
className="text-muted-foreground/80"
```

## Semantic Color Usage

```tsx
/* Backgrounds */
bg-background          /* Page background */
bg-card                /* Card/container */
bg-popover             /* Dropdowns/popovers */
bg-muted               /* Subtle backgrounds */
bg-accent              /* Hover/active states */

/* Text */
text-foreground        /* Primary text */
text-muted-foreground  /* Secondary text */
text-primary           /* Links/accents */
text-destructive       /* Errors */

/* Borders */
border                 /* Default border color */
border-input           /* Input borders */
ring-ring              /* Focus rings */

/* Interactive states */
hover:bg-accent        /* Hover background */
focus:ring-ring        /* Focus ring */
data-[state=open]:bg-accent
```

## Dynamic Theming

### Runtime Color Changes
```tsx
function setThemeColor(name: string, value: string) {
  document.documentElement.style.setProperty(`--${name}`, value)
}

// Usage
setThemeColor("primary", "200 80% 50%")
```

### Theme Presets
```tsx
const themes = {
  default: {
    primary: "222.2 47.4% 11.2%",
    secondary: "210 40% 96%",
  },
  ocean: {
    primary: "200 80% 50%",
    secondary: "200 40% 96%",
  },
  forest: {
    primary: "142 76% 36%",
    secondary: "142 40% 96%",
  },
}

function applyTheme(themeName: keyof typeof themes) {
  const theme = themes[themeName]
  Object.entries(theme).forEach(([key, value]) => {
    document.documentElement.style.setProperty(`--${key}`, value)
  })
}
```

## Chart Colors

```css
:root {
  --chart-1: 12 76% 61%;
  --chart-2: 173 58% 39%;
  --chart-3: 197 37% 24%;
  --chart-4: 43 74% 66%;
  --chart-5: 27 87% 67%;
}

.dark {
  --chart-1: 220 70% 50%;
  --chart-2: 160 60% 45%;
  --chart-3: 30 80% 55%;
  --chart-4: 280 65% 60%;
  --chart-5: 340 75% 55%;
}
```

## Sidebar Theming

```css
:root {
  --sidebar-background: 0 0% 98%;
  --sidebar-foreground: 240 5.3% 26.1%;
  --sidebar-primary: 240 5.9% 10%;
  --sidebar-primary-foreground: 0 0% 98%;
  --sidebar-accent: 240 4.8% 95.9%;
  --sidebar-accent-foreground: 240 5.9% 10%;
  --sidebar-border: 220 13% 91%;
  --sidebar-ring: 217.2 91.2% 59.8%;
}

.dark {
  --sidebar-background: 240 5.9% 10%;
  --sidebar-foreground: 240 4.8% 95.9%;
  --sidebar-primary: 224.3 76.3% 48%;
  --sidebar-primary-foreground: 0 0% 100%;
  --sidebar-accent: 240 3.7% 15.9%;
  --sidebar-accent-foreground: 240 4.8% 95.9%;
  --sidebar-border: 240 3.7% 15.9%;
  --sidebar-ring: 217.2 91.2% 59.8%;
}
```

## Best Practices

1. **Always use semantic colors** - Never hardcode `bg-white` or `text-black`
2. **Test both modes** - Every component should work in light and dark
3. **Use foreground pairs** - Every background has a matching foreground
4. **Opacity for variants** - Use `bg-primary/10` instead of new variables
5. **Suppress hydration warning** - Add to `<html>` for theme flash prevention
