# Reference: Core Components

Quick reference for fundamental shadcn/ui components.

## Button

```tsx
import { Button } from "@/components/ui/button"

// Variants
<Button>Default</Button>
<Button variant="destructive">Destructive</Button>
<Button variant="outline">Outline</Button>
<Button variant="secondary">Secondary</Button>
<Button variant="ghost">Ghost</Button>
<Button variant="link">Link</Button>

// Sizes
<Button size="sm">Small</Button>
<Button size="default">Default</Button>
<Button size="lg">Large</Button>
<Button size="icon"><PlusIcon /></Button>

// With asChild (render as different element)
<Button asChild>
  <Link href="/dashboard">Go to Dashboard</Link>
</Button>

// Loading state (custom addition)
<Button loading disabled>
  <Loader2 className="h-4 w-4 animate-spin" />
  Processing...
</Button>
```

## Card

```tsx
import {
  Card,
  CardHeader,
  CardTitle,
  CardDescription,
  CardContent,
  CardFooter,
} from "@/components/ui/card"

<Card>
  <CardHeader>
    <CardTitle>Card Title</CardTitle>
    <CardDescription>Card description text</CardDescription>
  </CardHeader>
  <CardContent>
    <p>Card content goes here</p>
  </CardContent>
  <CardFooter>
    <Button>Action</Button>
  </CardFooter>
</Card>
```

## Badge

```tsx
import { Badge } from "@/components/ui/badge"

<Badge>Default</Badge>
<Badge variant="secondary">Secondary</Badge>
<Badge variant="outline">Outline</Badge>
<Badge variant="destructive">Destructive</Badge>
```

## Separator

```tsx
import { Separator } from "@/components/ui/separator"

<Separator />                    // Horizontal
<Separator orientation="vertical" className="h-4" />
```

## Avatar

```tsx
import { Avatar, AvatarImage, AvatarFallback } from "@/components/ui/avatar"

<Avatar>
  <AvatarImage src="https://github.com/user.png" alt="@user" />
  <AvatarFallback>JD</AvatarFallback>
</Avatar>
```

## Skeleton

```tsx
import { Skeleton } from "@/components/ui/skeleton"

// Loading states
<Skeleton className="h-4 w-[250px]" />
<Skeleton className="h-12 w-12 rounded-full" />

// Card loading
<Card>
  <CardHeader>
    <Skeleton className="h-5 w-[150px]" />
    <Skeleton className="h-4 w-[200px]" />
  </CardHeader>
  <CardContent>
    <Skeleton className="h-[200px] w-full" />
  </CardContent>
</Card>
```

## ScrollArea

```tsx
import { ScrollArea, ScrollBar } from "@/components/ui/scroll-area"

// Vertical scroll
<ScrollArea className="h-[200px]">
  <div className="p-4">
    {items.map(item => <div key={item.id}>{item.name}</div>)}
  </div>
</ScrollArea>

// Horizontal scroll
<ScrollArea className="w-full whitespace-nowrap">
  <div className="flex space-x-4 p-4">
    {items.map(item => <Card key={item.id}>{item.name}</Card>)}
  </div>
  <ScrollBar orientation="horizontal" />
</ScrollArea>
```

## Aspect Ratio

```tsx
import { AspectRatio } from "@/components/ui/aspect-ratio"

<AspectRatio ratio={16 / 9}>
  <img src="/image.jpg" alt="Image" className="object-cover" />
</AspectRatio>
```

## Collapsible

```tsx
import {
  Collapsible,
  CollapsibleTrigger,
  CollapsibleContent,
} from "@/components/ui/collapsible"

const [isOpen, setIsOpen] = useState(false)

<Collapsible open={isOpen} onOpenChange={setIsOpen}>
  <CollapsibleTrigger asChild>
    <Button variant="ghost">
      Toggle
      <ChevronDown className={cn("transition-transform", isOpen && "rotate-180")} />
    </Button>
  </CollapsibleTrigger>
  <CollapsibleContent>
    Hidden content revealed
  </CollapsibleContent>
</Collapsible>
```

## Toggle

```tsx
import { Toggle } from "@/components/ui/toggle"

<Toggle aria-label="Toggle bold">
  <Bold className="h-4 w-4" />
</Toggle>

<Toggle variant="outline">
  Outline Toggle
</Toggle>

// Controlled
const [pressed, setPressed] = useState(false)
<Toggle pressed={pressed} onPressedChange={setPressed}>
  {pressed ? "On" : "Off"}
</Toggle>
```

## Toggle Group

```tsx
import { ToggleGroup, ToggleGroupItem } from "@/components/ui/toggle-group"

// Single selection
<ToggleGroup type="single" defaultValue="center">
  <ToggleGroupItem value="left"><AlignLeft /></ToggleGroupItem>
  <ToggleGroupItem value="center"><AlignCenter /></ToggleGroupItem>
  <ToggleGroupItem value="right"><AlignRight /></ToggleGroupItem>
</ToggleGroup>

// Multiple selection
<ToggleGroup type="multiple">
  <ToggleGroupItem value="bold"><Bold /></ToggleGroupItem>
  <ToggleGroupItem value="italic"><Italic /></ToggleGroupItem>
  <ToggleGroupItem value="underline"><Underline /></ToggleGroupItem>
</ToggleGroup>
```

## Common Patterns

### Button with Icon
```tsx
<Button>
  <PlusIcon className="mr-2 h-4 w-4" />
  Add Item
</Button>

// Icon only
<Button size="icon" variant="ghost">
  <MoreHorizontal className="h-4 w-4" />
  <span className="sr-only">More options</span>
</Button>
```

### Card Grid
```tsx
<div className="grid gap-4 md:grid-cols-2 lg:grid-cols-3">
  {items.map(item => (
    <Card key={item.id}>
      <CardHeader>
        <CardTitle>{item.title}</CardTitle>
      </CardHeader>
      <CardContent>{item.content}</CardContent>
    </Card>
  ))}
</div>
```

### Empty State Card
```tsx
<Card className="border-dashed">
  <CardContent className="flex flex-col items-center justify-center py-10">
    <InboxIcon className="h-10 w-10 text-muted-foreground" />
    <h3 className="mt-4 text-lg font-medium">No items</h3>
    <p className="mt-2 text-sm text-muted-foreground">
      Get started by creating a new item.
    </p>
    <Button className="mt-4">
      <PlusIcon className="mr-2 h-4 w-4" />
      Create Item
    </Button>
  </CardContent>
</Card>
```
