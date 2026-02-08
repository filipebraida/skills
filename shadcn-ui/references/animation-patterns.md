# Reference: Animation Patterns

Animation patterns using Tailwind CSS and Framer Motion.

## Tailwind CSS Transitions

### Basic Transitions
```tsx
// Single property
className="transition-opacity duration-200"
className="transition-transform duration-300"
className="transition-colors duration-150"

// All properties
className="transition-all duration-200"

// Multiple specific properties
className="transition-[opacity,transform] duration-200"

// Timing functions
className="transition-all duration-300 ease-in"
className="transition-all duration-300 ease-out"
className="transition-all duration-300 ease-in-out"
```

### Common Hover Effects
```tsx
// Scale
className="transition-transform hover:scale-105"
className="transition-transform hover:scale-95"  // Press effect

// Lift
className="transition-all hover:shadow-lg hover:-translate-y-1"

// Color change
className="transition-colors hover:bg-accent"

// Opacity
className="transition-opacity hover:opacity-80"

// Combination
className="transition-all duration-200 hover:bg-accent hover:shadow-md hover:-translate-y-0.5"
```

### Built-in Animations
```tsx
className="animate-spin"           // Continuous rotation
className="animate-ping"           // Pulse/ping effect
className="animate-pulse"          // Fade in/out
className="animate-bounce"         // Bounce up/down
```

## Framer Motion Basics

### Installation
```bash
bun add framer-motion
# or
bun add motion  # Newer package name
```

### Simple Animations
```tsx
import { motion } from "framer-motion" // or "motion/react"

// Fade in
<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 0.3 }}
>
  Content
</motion.div>

// Slide up
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.4, ease: "easeOut" }}
>
  Content
</motion.div>

// Scale in
<motion.div
  initial={{ opacity: 0, scale: 0.95 }}
  animate={{ opacity: 1, scale: 1 }}
  transition={{ duration: 0.2 }}
>
  Content
</motion.div>
```

### Interactive Animations
```tsx
// Hover and tap
<motion.button
  whileHover={{ scale: 1.05 }}
  whileTap={{ scale: 0.95 }}
  transition={{ type: "spring", stiffness: 400, damping: 17 }}
>
  Click me
</motion.button>

// Drag
<motion.div
  drag
  dragConstraints={{ left: 0, right: 300, top: 0, bottom: 300 }}
  whileDrag={{ scale: 1.1 }}
>
  Drag me
</motion.div>
```

## AnimatePresence (Enter/Exit)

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

          {/* Modal */}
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

## Staggered Children

```tsx
const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.1,
      delayChildren: 0.2,
    },
  },
}

const itemVariants = {
  hidden: { opacity: 0, y: 20 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.3 }
  },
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

## Layout Animations

```tsx
// Automatic layout animation
<motion.div layout>
  {isExpanded && <ExpandedContent />}
</motion.div>

// Shared layout animation
<motion.div layoutId="card">
  <Card />
</motion.div>

// In another location, same layoutId creates smooth transition
<motion.div layoutId="card">
  <ExpandedCard />
</motion.div>
```

## Spring Physics

```tsx
// Spring configuration
transition={{
  type: "spring",
  stiffness: 300,    // Higher = snappier
  damping: 20,       // Higher = less bounce
  mass: 1,           // Higher = slower
}}

// Presets
transition={{ type: "spring", bounce: 0.25 }}  // 0-1
transition={{ type: "spring", duration: 0.5 }}

// For buttons/interactions
const buttonSpring = {
  type: "spring",
  stiffness: 400,
  damping: 17,
}
```

## Dock Magnification Effect

```tsx
import { motion, useMotionValue, useSpring, useTransform } from "motion/react"

function Dock({ children }) {
  const mouseX = useMotionValue(Infinity)

  return (
    <motion.div
      onMouseMove={(e) => mouseX.set(e.pageX)}
      onMouseLeave={() => mouseX.set(Infinity)}
      className="flex items-center gap-2 rounded-2xl border p-2"
    >
      {React.Children.map(children, (child) => (
        React.cloneElement(child, { mouseX })
      ))}
    </motion.div>
  )
}

function DockIcon({ mouseX, children }) {
  const ref = useRef(null)
  const size = 40
  const magnification = 60
  const distance = 140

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

## Scroll Animations

```tsx
import { motion, useScroll, useTransform } from "framer-motion"

function ParallaxSection() {
  const { scrollYProgress } = useScroll()
  const y = useTransform(scrollYProgress, [0, 1], [0, -100])
  const opacity = useTransform(scrollYProgress, [0, 0.5, 1], [1, 0.5, 0])

  return (
    <motion.div style={{ y, opacity }}>
      Parallax content
    </motion.div>
  )
}

// Scroll-triggered animation
function ScrollReveal({ children }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 50 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true, margin: "-100px" }}
      transition={{ duration: 0.5 }}
    >
      {children}
    </motion.div>
  )
}
```

## Reusable Variants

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

## Performance Tips

```tsx
// Use transform and opacity (GPU-accelerated)
// Good
style={{ transform: `scale(${value})`, opacity: value }}

// Avoid (causes layout)
style={{ width: value, height: value, top: value, left: value }}

// Use will-change sparingly
className="will-change-transform"

// Reduce motion for accessibility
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

## Duration Guidelines

```
Micro-interactions: 100-200ms
Button states: 150-250ms
Modal/dropdown: 200-300ms
Page transitions: 300-500ms
Complex animations: 400-600ms

Max for UI: ~500ms (beyond feels sluggish)
```
