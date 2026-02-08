# Reference: CLI and Registry

Installing and managing shadcn/ui components.

## Installation Commands

### Core shadcn/ui Components

```bash
# Install from shadcn/ui (uses npx internally)
bunx shadcn@latest add button
bunx shadcn@latest add card
bunx shadcn@latest add dialog

# Install multiple at once
bunx shadcn@latest add button card input label

# Install all components
bunx shadcn@latest add --all

# Overwrite existing
bunx shadcn@latest add button --overwrite
```

### Extended Components (shadcn.io registry)

```bash
# Data components
bunx shadcn@latest add https://shadcn.io/r/gantt.json
bunx shadcn@latest add https://shadcn.io/r/kanban.json
bunx shadcn@latest add https://shadcn.io/r/table.json

# Rich text editors
bunx shadcn@latest add https://shadcn.io/r/editor.json
bunx shadcn@latest add https://shadcn.io/r/minimal-tiptap.json

# Form components
bunx shadcn@latest add https://shadcn.io/r/combobox.json
bunx shadcn@latest add https://shadcn.io/r/dropzone.json
bunx shadcn@latest add https://shadcn.io/r/color-picker.json
bunx shadcn@latest add https://shadcn.io/r/tags-input.json

# Calendar/Date
bunx shadcn@latest add https://shadcn.io/r/calendar.json
bunx shadcn@latest add https://shadcn.io/r/date-picker.json
bunx shadcn@latest add https://shadcn.io/r/date-range-picker.json

# Media
bunx shadcn@latest add https://shadcn.io/r/image-cropper.json

# Interactive
bunx shadcn@latest add https://shadcn.io/r/dock.json

# Special effects
bunx shadcn@latest add https://shadcn.io/r/confetti.json
bunx shadcn@latest add https://shadcn.io/r/fireworks.json
```

## Component Categories

### Core (shadcn/ui)
```
# Layout
accordion, aspect-ratio, card, collapsible, resizable,
scroll-area, separator, tabs

# Forms
button, checkbox, form, input, label, radio-group,
select, slider, switch, textarea, toggle, toggle-group

# Navigation
breadcrumb, command, context-menu, dropdown-menu,
menubar, navigation-menu, pagination, sidebar, tabs

# Feedback
alert, alert-dialog, badge, progress, skeleton,
sonner (toast), tooltip

# Overlay
dialog, drawer, hover-card, popover, sheet, tooltip

# Data Display
avatar, calendar, carousel, chart, table
```

### Extended (shadcn.io)
```
# Data
gantt, kanban, table (advanced), tree-view

# Rich Text
editor (Plate), minimal-tiptap, novel

# Forms
combobox, dropzone, color-picker, tags-input,
phone-input, otp-input, password-input

# Time/Date
calendar (advanced), date-picker, date-range-picker,
time-picker, timeline

# Media
image-cropper, avatar-upload, file-upload

# Interactive
dock, sortable-list, drag-and-drop

# Special Effects
confetti, fireworks, sparkles
```

## Project Configuration

### components.json
```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.ts",
    "css": "src/app/globals.css",
    "baseColor": "zinc",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  }
}
```

### Style Options
- `default` - Classic shadcn style
- `new-york` - More refined, current default

### Path Configuration
Components install to paths defined in `aliases`:
- UI components → `@/components/ui/`
- Hooks → `@/hooks/`
- Utils → `@/lib/`

## Registry Structure

Custom registry for organization components:

```json
{
  "$schema": "https://ui.shadcn.com/schema/registry.json",
  "name": "my-registry",
  "homepage": "https://my-company.com/ui",
  "items": [
    {
      "name": "custom-button",
      "type": "registry:ui",
      "dependencies": ["@radix-ui/react-slot"],
      "files": [
        {
          "path": "components/ui/custom-button.tsx",
          "type": "registry:ui"
        }
      ]
    }
  ]
}
```

## Common Dependencies

Components may install these dependencies:

```bash
# Core
@radix-ui/react-slot          # asChild pattern
class-variance-authority      # CVA for variants
clsx, tailwind-merge         # cn() utility

# UI Primitives
@radix-ui/react-dialog
@radix-ui/react-dropdown-menu
@radix-ui/react-popover
@radix-ui/react-select
@radix-ui/react-tabs
@radix-ui/react-tooltip

# Data
@tanstack/react-table        # Data tables
recharts                     # Charts
date-fns                     # Date utilities
react-day-picker            # Calendar

# Forms
react-hook-form             # Form handling
@hookform/resolvers         # Zod integration
zod                         # Validation

# Rich Text
@tiptap/react               # Tiptap editor
@tiptap/starter-kit
@udecode/plate              # Plate editor

# Animation
framer-motion               # Animations
motion                      # Newer framer-motion

# Icons
lucide-react               # Default icons

# Utilities
cmdk                       # Command palette
embla-carousel-react       # Carousel
vaul                       # Drawer
sonner                     # Toast
```

## Troubleshooting

### Component not found
```bash
# Check available components
bunx shadcn@latest add --help

# Use registry URL for extended components
bunx shadcn@latest add https://shadcn.io/r/component-name.json
```

### Dependency conflicts
```bash
# Check for duplicate packages
bun why @radix-ui/react-dialog

# Force reinstall
rm -rf node_modules bun.lockb && bun install
```

### Path issues
```bash
# Verify components.json paths
cat components.json

# Components should appear in:
ls src/components/ui/
```

### Style mismatch
```bash
# Re-init with correct style
bunx shadcn@latest init

# Or manually update components.json
```
