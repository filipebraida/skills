# Workflow: Add Animations and Transitions

<required_reading>
**Read these reference files NOW:**
1. references/animation-patterns.md
</required_reading>

<process>

## Step 1: Choose Animation Library

**Option A: Tailwind CSS Animations** - Simple transitions
```tsx
// Built-in animations
className="transition-all duration-200"
className="animate-spin"
className="animate-pulse"
```

**Option B: Framer Motion** - Complex animations
```bash
bun add framer-motion
# or for latest
bun add motion
```

**Option C: CSS Keyframes** - Custom animations in Tailwind config

## Step 2: Tailwind Transitions (Quick)

For simple state changes, use Tailwind:

```tsx
// Hover transitions
<Button className="transition-transform hover:scale-105">
  Hover me
</Button>

// Color transitions
<div className="transition-colors hover:bg-accent">
  Hover for color
</div>

// Multiple properties
<Card className="transition-all duration-200 hover:shadow-lg hover:-translate-y-1">
  Lift on hover
</Card>
```

## Step 3: Framer Motion Basics

```tsx
"use client"

import { motion } from "framer-motion" // or "motion/react"

// Fade in
<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 0.3 }}
>
  Fades in
</motion.div>

// Slide in
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.4, ease: "easeOut" }}
>
  Slides up
</motion.div>

// Scale on hover
<motion.button
  whileHover={{ scale: 1.05 }}
  whileTap={{ scale: 0.95 }}
>
  Interactive
</motion.button>
```

## Step 4: Enter/Exit Animations

Use `AnimatePresence` for mount/unmount:

```tsx
import { AnimatePresence, motion } from "framer-motion"

function Modal({ isOpen, onClose, children }) {
  return (
    <AnimatePresence>
      {isOpen && (
        <>
          {/* Backdrop */}
          <motion.div
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            className="fixed inset-0 bg-black/50"
            onClick={onClose}
          />

          {/* Content */}
          <motion.div
            initial={{ opacity: 0, scale: 0.95, y: 10 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.95, y: 10 }}
            transition={{ duration: 0.2 }}
            className="fixed inset-0 flex items-center justify-center"
          >
            {children}
          </motion.div>
        </>
      )}
    </AnimatePresence>
  )
}
```

## Step 5: Reusable Animation Variants

Create consistent animation language:

```tsx
// lib/animations.ts
export const fadeIn = {
  initial: { opacity: 0 },
  animate: { opacity: 1 },
  exit: { opacity: 0 },
}

export const slideUp = {
  initial: { opacity: 0, y: 20 },
  animate: { opacity: 1, y: 0 },
  exit: { opacity: 0, y: 20 },
}

export const slideInRight = {
  initial: { opacity: 0, x: 20 },
  animate: { opacity: 1, x: 0 },
  exit: { opacity: 0, x: 20 },
}

export const scaleIn = {
  initial: { opacity: 0, scale: 0.95 },
  animate: { opacity: 1, scale: 1 },
  exit: { opacity: 0, scale: 0.95 },
}

// Usage
import { slideUp } from "@/lib/animations"

<motion.div {...slideUp} transition={{ duration: 0.3 }}>
  Content
</motion.div>
```

## Step 6: Staggered Children Animations

```tsx
const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.1,
    },
  },
}

const itemVariants = {
  hidden: { opacity: 0, y: 20 },
  visible: { opacity: 1, y: 0 },
}

function List({ items }) {
  return (
    <motion.ul
      variants={containerVariants}
      initial="hidden"
      animate="visible"
    >
      {items.map((item) => (
        <motion.li key={item.id} variants={itemVariants}>
          {item.name}
        </motion.li>
      ))}
    </motion.ul>
  )
}
```

## Step 7: Dock Component (macOS-style magnification)

Example from the project:

```tsx
"use client"

import { motion, useMotionValue, useSpring, useTransform } from "motion/react"

const DEFAULT_SIZE = 40
const DEFAULT_MAGNIFICATION = 60
const DEFAULT_DISTANCE = 140

function Dock({ children, iconSize = DEFAULT_SIZE, iconMagnification = DEFAULT_MAGNIFICATION }) {
  const mouseX = useMotionValue(Infinity)

  return (
    <motion.div
      onMouseMove={(e) => mouseX.set(e.pageX)}
      onMouseLeave={() => mouseX.set(Infinity)}
      className="flex items-center gap-2 rounded-2xl border p-2 backdrop-blur-md"
    >
      {React.Children.map(children, (child) => (
        React.cloneElement(child, { mouseX, size: iconSize, magnification: iconMagnification })
      ))}
    </motion.div>
  )
}

function DockIcon({ mouseX, size, magnification, distance = DEFAULT_DISTANCE, children }) {
  const ref = useRef(null)

  const distanceCalc = useTransform(mouseX, (val) => {
    const bounds = ref.current?.getBoundingClientRect() ?? { x: 0, width: 0 }
    return val - bounds.x - bounds.width / 2
  })

  const sizeTransform = useTransform(
    distanceCalc,
    [-distance, 0, distance],
    [size, magnification, size]
  )

  const scaleSize = useSpring(sizeTransform, {
    mass: 0.1,
    stiffness: 150,
    damping: 12,
  })

  return (
    <motion.div
      ref={ref}
      style={{ width: scaleSize, height: scaleSize }}
      className="flex items-center justify-center rounded-full"
    >
      {children}
    </motion.div>
  )
}
```

## Step 8: Respect Reduced Motion

```tsx
import { useReducedMotion } from "framer-motion"

function AnimatedComponent() {
  const prefersReducedMotion = useReducedMotion()

  return (
    <motion.div
      initial={{ opacity: 0, y: prefersReducedMotion ? 0 : 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: prefersReducedMotion ? 0 : 0.3 }}
    >
      Accessible animation
    </motion.div>
  )
}

// Or use CSS
<div className="motion-safe:animate-bounce motion-reduce:animate-none">
  Bounces only if motion OK
</div>
```

</process>

<anti_patterns>
Avoid:
- Animating layout properties (width, height, top, left) - use transform
- Long animation durations (keep under 500ms for micro-interactions)
- Forgetting AnimatePresence for exit animations
- Not testing with prefers-reduced-motion
- Over-animating everything (less is more)
</anti_patterns>

<success_criteria>
Animation is complete when:
- [ ] Uses GPU-accelerated properties (transform, opacity)
- [ ] Duration appropriate (200-400ms typical)
- [ ] Respects prefers-reduced-motion
- [ ] No jank or stuttering
- [ ] Enter/exit animations work
- [ ] Consistent across similar components
</success_criteria>
