# Reference: Feedback Components

Components for alerts, notifications, and user feedback.

## Toast (Sonner)

```tsx
import { toast } from "sonner"

// Basic toasts
toast("Event has been created")
toast.success("Successfully saved!")
toast.error("Something went wrong")
toast.warning("Please check your input")
toast.info("New update available")

// With description
toast.success("Profile updated", {
  description: "Your changes have been saved successfully.",
})

// With action
toast("File deleted", {
  action: {
    label: "Undo",
    onClick: () => restoreFile(),
  },
})

// Promise toast
toast.promise(saveData(), {
  loading: "Saving...",
  success: "Data saved!",
  error: "Could not save.",
})

// Custom duration
toast("Quick message", { duration: 2000 })
toast("Persistent message", { duration: Infinity })

// Positioning
// Configure in Toaster component
<Toaster position="top-right" />
<Toaster position="bottom-center" />

// Dismiss
const toastId = toast("Loading...")
toast.dismiss(toastId)
toast.dismiss() // Dismiss all
```

### Toaster Setup
```tsx
// app/layout.tsx
import { Toaster } from "@/components/ui/sonner"

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Toaster richColors />
      </body>
    </html>
  )
}
```

## Alert

```tsx
import { Alert, AlertDescription, AlertTitle } from "@/components/ui/alert"

// Default
<Alert>
  <Terminal className="h-4 w-4" />
  <AlertTitle>Heads up!</AlertTitle>
  <AlertDescription>
    You can add components to your app using the CLI.
  </AlertDescription>
</Alert>

// Destructive
<Alert variant="destructive">
  <AlertCircle className="h-4 w-4" />
  <AlertTitle>Error</AlertTitle>
  <AlertDescription>
    Your session has expired. Please log in again.
  </AlertDescription>
</Alert>

// Common patterns
// Success alert (custom styling)
<Alert className="border-green-500 bg-green-50 text-green-900 dark:bg-green-950 dark:text-green-100">
  <CheckCircle className="h-4 w-4 text-green-600" />
  <AlertTitle>Success</AlertTitle>
  <AlertDescription>Your changes have been saved.</AlertDescription>
</Alert>

// Warning alert
<Alert className="border-yellow-500 bg-yellow-50 text-yellow-900 dark:bg-yellow-950 dark:text-yellow-100">
  <AlertTriangle className="h-4 w-4 text-yellow-600" />
  <AlertTitle>Warning</AlertTitle>
  <AlertDescription>This action may have consequences.</AlertDescription>
</Alert>

// Info alert
<Alert className="border-blue-500 bg-blue-50 text-blue-900 dark:bg-blue-950 dark:text-blue-100">
  <Info className="h-4 w-4 text-blue-600" />
  <AlertTitle>Information</AlertTitle>
  <AlertDescription>New features are available.</AlertDescription>
</Alert>
```

## Badge

```tsx
import { Badge } from "@/components/ui/badge"

// Variants
<Badge>Default</Badge>
<Badge variant="secondary">Secondary</Badge>
<Badge variant="outline">Outline</Badge>
<Badge variant="destructive">Destructive</Badge>

// Common status patterns
function StatusBadge({ status }) {
  const variants = {
    active: "bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-100",
    pending: "bg-yellow-100 text-yellow-800 dark:bg-yellow-900 dark:text-yellow-100",
    inactive: "bg-gray-100 text-gray-800 dark:bg-gray-800 dark:text-gray-100",
    error: "bg-red-100 text-red-800 dark:bg-red-900 dark:text-red-100",
  }

  return (
    <Badge className={variants[status]}>
      {status}
    </Badge>
  )
}

// With dot indicator
<Badge variant="outline" className="gap-1">
  <span className="h-2 w-2 rounded-full bg-green-500" />
  Online
</Badge>
```

## Progress

```tsx
import { Progress } from "@/components/ui/progress"

// Basic
<Progress value={33} />

// With label
<div className="space-y-2">
  <div className="flex justify-between text-sm">
    <span>Uploading...</span>
    <span>33%</span>
  </div>
  <Progress value={33} />
</div>

// Indeterminate (no value)
<Progress className="animate-pulse" />

// Custom colors
<Progress
  value={66}
  className="h-2"
  indicatorClassName="bg-green-500"
/>

// Animated progress
function UploadProgress({ uploadProgress }) {
  return (
    <div className="space-y-2">
      <Progress
        value={uploadProgress}
        className="transition-all duration-300"
      />
      <p className="text-sm text-muted-foreground text-center">
        {uploadProgress}% complete
      </p>
    </div>
  )
}
```

## Skeleton

```tsx
import { Skeleton } from "@/components/ui/skeleton"

// Basic shapes
<Skeleton className="h-4 w-[250px]" />           // Text line
<Skeleton className="h-12 w-12 rounded-full" />  // Avatar
<Skeleton className="h-[200px] w-full" />        // Image/card

// Card skeleton
function CardSkeleton() {
  return (
    <Card>
      <CardHeader>
        <Skeleton className="h-5 w-[150px]" />
        <Skeleton className="h-4 w-[200px]" />
      </CardHeader>
      <CardContent>
        <Skeleton className="h-[200px] w-full" />
      </CardContent>
      <CardFooter>
        <Skeleton className="h-10 w-[100px]" />
      </CardFooter>
    </Card>
  )
}

// Table skeleton
function TableSkeleton({ rows = 5 }) {
  return (
    <div className="space-y-2">
      <Skeleton className="h-10 w-full" />
      {Array.from({ length: rows }).map((_, i) => (
        <Skeleton key={i} className="h-12 w-full" />
      ))}
    </div>
  )
}

// List skeleton
function ListSkeleton({ items = 3 }) {
  return (
    <div className="space-y-4">
      {Array.from({ length: items }).map((_, i) => (
        <div key={i} className="flex items-center space-x-4">
          <Skeleton className="h-12 w-12 rounded-full" />
          <div className="space-y-2">
            <Skeleton className="h-4 w-[200px]" />
            <Skeleton className="h-4 w-[150px]" />
          </div>
        </div>
      ))}
    </div>
  )
}
```

## Loading States

```tsx
// Spinner
import { Loader2 } from "lucide-react"

<Loader2 className="h-4 w-4 animate-spin" />

// Button loading
<Button disabled>
  <Loader2 className="mr-2 h-4 w-4 animate-spin" />
  Please wait
</Button>

// Full page loading
function PageLoading() {
  return (
    <div className="flex h-screen items-center justify-center">
      <Loader2 className="h-8 w-8 animate-spin text-muted-foreground" />
    </div>
  )
}

// Inline loading
function InlineLoading() {
  return (
    <div className="flex items-center gap-2 text-muted-foreground">
      <Loader2 className="h-4 w-4 animate-spin" />
      <span>Loading...</span>
    </div>
  )
}

// Skeleton or spinner based on content
function DataLoader({ isLoading, data, children }) {
  if (isLoading) {
    return <Skeleton className="h-[200px] w-full" />
  }

  if (!data) {
    return <EmptyState />
  }

  return children
}
```

## Empty States

```tsx
import { Empty, EmptyHeader, EmptyMedia, EmptyTitle, EmptyDescription, EmptyContent } from "@/components/ui/empty"

// Basic empty state
<Empty>
  <EmptyHeader>
    <EmptyMedia variant="icon">
      <Inbox className="h-6 w-6" />
    </EmptyMedia>
    <EmptyTitle>No results found</EmptyTitle>
    <EmptyDescription>
      Try adjusting your search or filters.
    </EmptyDescription>
  </EmptyHeader>
</Empty>

// With action
<Empty>
  <EmptyHeader>
    <EmptyMedia variant="icon">
      <FileIcon className="h-6 w-6" />
    </EmptyMedia>
    <EmptyTitle>No documents</EmptyTitle>
    <EmptyDescription>
      Get started by creating your first document.
    </EmptyDescription>
  </EmptyHeader>
  <EmptyContent>
    <Button>
      <Plus className="mr-2 h-4 w-4" />
      Create Document
    </Button>
  </EmptyContent>
</Empty>

// Error state
<Empty>
  <EmptyHeader>
    <EmptyMedia variant="icon">
      <AlertCircle className="h-6 w-6 text-destructive" />
    </EmptyMedia>
    <EmptyTitle>Something went wrong</EmptyTitle>
    <EmptyDescription>
      We couldn't load your data. Please try again.
    </EmptyDescription>
  </EmptyHeader>
  <EmptyContent>
    <Button variant="outline" onClick={retry}>
      <RefreshCw className="mr-2 h-4 w-4" />
      Try Again
    </Button>
  </EmptyContent>
</Empty>
```

## Notification Patterns

### In-app Notification List
```tsx
function NotificationList({ notifications }) {
  return (
    <div className="space-y-2">
      {notifications.map((notification) => (
        <div
          key={notification.id}
          className={cn(
            "flex items-start gap-4 rounded-lg border p-4",
            !notification.read && "bg-accent"
          )}
        >
          <div className={cn(
            "rounded-full p-2",
            notification.type === "success" && "bg-green-100 text-green-600",
            notification.type === "error" && "bg-red-100 text-red-600",
            notification.type === "info" && "bg-blue-100 text-blue-600"
          )}>
            {notification.icon}
          </div>
          <div className="flex-1 space-y-1">
            <p className="text-sm font-medium">{notification.title}</p>
            <p className="text-sm text-muted-foreground">
              {notification.description}
            </p>
            <p className="text-xs text-muted-foreground">
              {formatDistanceToNow(notification.createdAt)} ago
            </p>
          </div>
          {!notification.read && (
            <div className="h-2 w-2 rounded-full bg-primary" />
          )}
        </div>
      ))}
    </div>
  )
}
```

### Notification Bell with Badge
```tsx
function NotificationBell({ unreadCount }) {
  return (
    <Popover>
      <PopoverTrigger asChild>
        <Button variant="ghost" size="icon" className="relative">
          <Bell className="h-4 w-4" />
          {unreadCount > 0 && (
            <span className="absolute -top-1 -right-1 h-4 w-4 rounded-full bg-destructive text-[10px] font-medium text-destructive-foreground flex items-center justify-center">
              {unreadCount > 9 ? "9+" : unreadCount}
            </span>
          )}
        </Button>
      </PopoverTrigger>
      <PopoverContent className="w-80 p-0">
        <div className="p-4 border-b">
          <h4 className="font-medium">Notifications</h4>
        </div>
        <ScrollArea className="h-80">
          <NotificationList notifications={notifications} />
        </ScrollArea>
      </PopoverContent>
    </Popover>
  )
}
```

## Form Feedback

### Field Errors
```tsx
<TextField>
  <TextFieldLabel>Email</TextFieldLabel>
  <TextFieldInput
    type="email"
    className={errors.email && "border-destructive"}
  />
  {errors.email && (
    <TextFieldError>{errors.email.message}</TextFieldError>
  )}
</TextField>
```

### Form Success Message
```tsx
{isSuccess && (
  <Alert className="border-green-500 bg-green-50">
    <CheckCircle className="h-4 w-4 text-green-600" />
    <AlertTitle>Success</AlertTitle>
    <AlertDescription>Your form was submitted successfully.</AlertDescription>
  </Alert>
)}
```

### Form Error Summary
```tsx
{Object.keys(errors).length > 0 && (
  <Alert variant="destructive">
    <AlertCircle className="h-4 w-4" />
    <AlertTitle>Please fix the following errors:</AlertTitle>
    <AlertDescription>
      <ul className="list-disc pl-4 mt-2">
        {Object.entries(errors).map(([field, error]) => (
          <li key={field}>{error.message}</li>
        ))}
      </ul>
    </AlertDescription>
  </Alert>
)}
```
