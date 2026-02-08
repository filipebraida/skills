# Reference: Hooks

Custom React hooks commonly used with shadcn/ui.

## useMediaQuery

Responsive design hook:

```tsx
import { useEffect, useState } from "react"

function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState(false)

  useEffect(() => {
    const media = window.matchMedia(query)
    if (media.matches !== matches) {
      setMatches(media.matches)
    }
    const listener = () => setMatches(media.matches)
    media.addEventListener("change", listener)
    return () => media.removeEventListener("change", listener)
  }, [matches, query])

  return matches
}

// Usage
function Component() {
  const isDesktop = useMediaQuery("(min-width: 768px)")
  const isMobile = useMediaQuery("(max-width: 767px)")
  const prefersDark = useMediaQuery("(prefers-color-scheme: dark)")

  return isDesktop ? <DesktopView /> : <MobileView />
}
```

## useLocalStorage

Persist state to localStorage:

```tsx
import { useState, useEffect } from "react"

function useLocalStorage<T>(key: string, initialValue: T): [T, (value: T) => void] {
  const [storedValue, setStoredValue] = useState<T>(() => {
    if (typeof window === "undefined") return initialValue
    try {
      const item = window.localStorage.getItem(key)
      return item ? JSON.parse(item) : initialValue
    } catch (error) {
      return initialValue
    }
  })

  const setValue = (value: T) => {
    try {
      setStoredValue(value)
      if (typeof window !== "undefined") {
        window.localStorage.setItem(key, JSON.stringify(value))
      }
    } catch (error) {
      console.error(error)
    }
  }

  return [storedValue, setValue]
}

// Usage
function Settings() {
  const [theme, setTheme] = useLocalStorage("theme", "light")
  const [sidebarOpen, setSidebarOpen] = useLocalStorage("sidebar", true)
}
```

## useDebounce

Debounce rapidly changing values:

```tsx
import { useState, useEffect } from "react"

function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value)

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay)
    return () => clearTimeout(timer)
  }, [value, delay])

  return debouncedValue
}

// Usage
function Search() {
  const [query, setQuery] = useState("")
  const debouncedQuery = useDebounce(query, 300)

  useEffect(() => {
    if (debouncedQuery) {
      searchAPI(debouncedQuery)
    }
  }, [debouncedQuery])

  return <Input value={query} onChange={(e) => setQuery(e.target.value)} />
}
```

## useCopyToClipboard

Copy text to clipboard:

```tsx
import { useState, useCallback } from "react"

function useCopyToClipboard(): [boolean, (text: string) => Promise<void>] {
  const [copied, setCopied] = useState(false)

  const copy = useCallback(async (text: string) => {
    try {
      await navigator.clipboard.writeText(text)
      setCopied(true)
      setTimeout(() => setCopied(false), 2000)
    } catch (error) {
      console.error("Failed to copy:", error)
      setCopied(false)
    }
  }, [])

  return [copied, copy]
}

// Usage
function CopyButton({ text }) {
  const [copied, copy] = useCopyToClipboard()

  return (
    <Button onClick={() => copy(text)}>
      {copied ? <Check className="h-4 w-4" /> : <Copy className="h-4 w-4" />}
    </Button>
  )
}
```

## useOnClickOutside

Detect clicks outside an element:

```tsx
import { useEffect, RefObject } from "react"

function useOnClickOutside<T extends HTMLElement>(
  ref: RefObject<T>,
  handler: (event: MouseEvent | TouchEvent) => void
) {
  useEffect(() => {
    const listener = (event: MouseEvent | TouchEvent) => {
      if (!ref.current || ref.current.contains(event.target as Node)) {
        return
      }
      handler(event)
    }

    document.addEventListener("mousedown", listener)
    document.addEventListener("touchstart", listener)

    return () => {
      document.removeEventListener("mousedown", listener)
      document.removeEventListener("touchstart", listener)
    }
  }, [ref, handler])
}

// Usage
function Dropdown() {
  const [isOpen, setIsOpen] = useState(false)
  const ref = useRef<HTMLDivElement>(null)

  useOnClickOutside(ref, () => setIsOpen(false))

  return (
    <div ref={ref}>
      <Button onClick={() => setIsOpen(!isOpen)}>Toggle</Button>
      {isOpen && <DropdownContent />}
    </div>
  )
}
```

## useWindowSize

Track window dimensions:

```tsx
import { useState, useEffect } from "react"

function useWindowSize() {
  const [size, setSize] = useState({ width: 0, height: 0 })

  useEffect(() => {
    function handleResize() {
      setSize({ width: window.innerWidth, height: window.innerHeight })
    }

    handleResize()
    window.addEventListener("resize", handleResize)
    return () => window.removeEventListener("resize", handleResize)
  }, [])

  return size
}

// Usage
function ResponsiveComponent() {
  const { width, height } = useWindowSize()
  const columns = width > 1200 ? 4 : width > 768 ? 2 : 1
}
```

## useScrollPosition

Track scroll position:

```tsx
import { useState, useEffect } from "react"

function useScrollPosition() {
  const [scrollPosition, setScrollPosition] = useState({ x: 0, y: 0 })

  useEffect(() => {
    function handleScroll() {
      setScrollPosition({ x: window.scrollX, y: window.scrollY })
    }

    window.addEventListener("scroll", handleScroll, { passive: true })
    return () => window.removeEventListener("scroll", handleScroll)
  }, [])

  return scrollPosition
}

// Usage
function Header() {
  const { y } = useScrollPosition()
  const isScrolled = y > 50

  return (
    <header className={cn(
      "sticky top-0 transition-all",
      isScrolled && "bg-background/80 backdrop-blur shadow-sm"
    )}>
      ...
    </header>
  )
}
```

## useMounted

Safe client-side only rendering:

```tsx
import { useState, useEffect } from "react"

function useMounted() {
  const [mounted, setMounted] = useState(false)

  useEffect(() => {
    setMounted(true)
  }, [])

  return mounted
}

// Usage - prevent hydration mismatch
function ThemeToggle() {
  const mounted = useMounted()
  const { theme, setTheme } = useTheme()

  if (!mounted) {
    return <Button variant="ghost" size="icon" disabled />
  }

  return (
    <Button variant="ghost" size="icon" onClick={() => setTheme(theme === "dark" ? "light" : "dark")}>
      {theme === "dark" ? <Sun /> : <Moon />}
    </Button>
  )
}
```

## useKeyPress

Detect specific key presses:

```tsx
import { useEffect, useCallback } from "react"

function useKeyPress(targetKey: string, handler: () => void) {
  const handleKeyDown = useCallback(
    (event: KeyboardEvent) => {
      if (event.key === targetKey) {
        handler()
      }
    },
    [targetKey, handler]
  )

  useEffect(() => {
    window.addEventListener("keydown", handleKeyDown)
    return () => window.removeEventListener("keydown", handleKeyDown)
  }, [handleKeyDown])
}

// Usage
function CommandPalette() {
  const [open, setOpen] = useState(false)

  useKeyPress("k", () => {
    // Check for Cmd/Ctrl modifier
    if (event.metaKey || event.ctrlKey) {
      setOpen(true)
    }
  })
}
```

## useHotkeys

Complex keyboard shortcuts:

```tsx
import { useEffect, useCallback } from "react"

type ModifierKey = "ctrl" | "alt" | "shift" | "meta"

function useHotkeys(
  keys: string,
  callback: (event: KeyboardEvent) => void,
  deps: any[] = []
) {
  const handleKeyDown = useCallback((event: KeyboardEvent) => {
    const parts = keys.toLowerCase().split("+")
    const key = parts.pop()
    const modifiers = parts as ModifierKey[]

    const modifierChecks = {
      ctrl: event.ctrlKey,
      alt: event.altKey,
      shift: event.shiftKey,
      meta: event.metaKey,
    }

    const modifiersMatch = modifiers.every((mod) => modifierChecks[mod])
    const keyMatches = event.key.toLowerCase() === key

    if (modifiersMatch && keyMatches) {
      event.preventDefault()
      callback(event)
    }
  }, [keys, callback, ...deps])

  useEffect(() => {
    window.addEventListener("keydown", handleKeyDown)
    return () => window.removeEventListener("keydown", handleKeyDown)
  }, [handleKeyDown])
}

// Usage
function Editor() {
  useHotkeys("ctrl+s", () => save())
  useHotkeys("ctrl+shift+p", () => openCommandPalette())
  useHotkeys("meta+k", () => openSearch())
}
```

## useControllableState

Support both controlled and uncontrolled:

```tsx
import { useState, useCallback } from "react"

function useControllableState<T>({
  prop,
  defaultProp,
  onChange,
}: {
  prop?: T
  defaultProp?: T
  onChange?: (value: T) => void
}): [T | undefined, (value: T) => void] {
  const [uncontrolledState, setUncontrolledState] = useState(defaultProp)
  const isControlled = prop !== undefined
  const value = isControlled ? prop : uncontrolledState

  const setValue = useCallback(
    (nextValue: T) => {
      if (!isControlled) {
        setUncontrolledState(nextValue)
      }
      onChange?.(nextValue)
    },
    [isControlled, onChange]
  )

  return [value, setValue]
}

// Usage in component
function Combobox({
  value: valueProp,
  defaultValue,
  onValueChange,
  ...props
}) {
  const [value, setValue] = useControllableState({
    prop: valueProp,
    defaultProp: defaultValue,
    onChange: onValueChange,
  })

  return <input value={value} onChange={(e) => setValue(e.target.value)} {...props} />
}
```

## usePrevious

Track previous value:

```tsx
import { useRef, useEffect } from "react"

function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T>()

  useEffect(() => {
    ref.current = value
  }, [value])

  return ref.current
}

// Usage
function Counter({ count }) {
  const prevCount = usePrevious(count)

  return (
    <div>
      Now: {count}, Before: {prevCount}
    </div>
  )
}
```
