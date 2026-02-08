# Reference: Data Components

Components for displaying and visualizing data.

## Charts (Recharts)

### Installation
```bash
bunx shadcn@latest add chart
```

### Area Chart
```tsx
import { Area, AreaChart, CartesianGrid, XAxis, YAxis } from "recharts"
import { ChartContainer, ChartTooltip, ChartTooltipContent } from "@/components/ui/chart"

const chartData = [
  { month: "Jan", desktop: 186, mobile: 80 },
  { month: "Feb", desktop: 305, mobile: 200 },
  { month: "Mar", desktop: 237, mobile: 120 },
]

const chartConfig = {
  desktop: { label: "Desktop", color: "hsl(var(--chart-1))" },
  mobile: { label: "Mobile", color: "hsl(var(--chart-2))" },
}

<ChartContainer config={chartConfig} className="h-[300px]">
  <AreaChart data={chartData}>
    <CartesianGrid strokeDasharray="3 3" />
    <XAxis dataKey="month" />
    <YAxis />
    <ChartTooltip content={<ChartTooltipContent />} />
    <Area
      type="monotone"
      dataKey="desktop"
      stackId="a"
      stroke="var(--color-desktop)"
      fill="var(--color-desktop)"
      fillOpacity={0.4}
    />
    <Area
      type="monotone"
      dataKey="mobile"
      stackId="a"
      stroke="var(--color-mobile)"
      fill="var(--color-mobile)"
      fillOpacity={0.4}
    />
  </AreaChart>
</ChartContainer>
```

### Bar Chart
```tsx
import { Bar, BarChart, XAxis, YAxis } from "recharts"

<ChartContainer config={chartConfig} className="h-[300px]">
  <BarChart data={chartData}>
    <XAxis dataKey="month" />
    <YAxis />
    <ChartTooltip content={<ChartTooltipContent />} />
    <Bar dataKey="desktop" fill="var(--color-desktop)" radius={4} />
    <Bar dataKey="mobile" fill="var(--color-mobile)" radius={4} />
  </BarChart>
</ChartContainer>
```

### Line Chart
```tsx
import { Line, LineChart, XAxis, YAxis } from "recharts"

<ChartContainer config={chartConfig} className="h-[300px]">
  <LineChart data={chartData}>
    <XAxis dataKey="month" />
    <YAxis />
    <ChartTooltip content={<ChartTooltipContent />} />
    <Line
      type="monotone"
      dataKey="desktop"
      stroke="var(--color-desktop)"
      strokeWidth={2}
    />
    <Line
      type="monotone"
      dataKey="mobile"
      stroke="var(--color-mobile)"
      strokeWidth={2}
    />
  </LineChart>
</ChartContainer>
```

### Pie Chart
```tsx
import { Pie, PieChart, Cell } from "recharts"

const data = [
  { name: "Chrome", value: 275, fill: "var(--color-chrome)" },
  { name: "Safari", value: 200, fill: "var(--color-safari)" },
  { name: "Firefox", value: 187, fill: "var(--color-firefox)" },
]

<ChartContainer config={chartConfig} className="h-[300px]">
  <PieChart>
    <Pie
      data={data}
      cx="50%"
      cy="50%"
      innerRadius={60}
      outerRadius={80}
      dataKey="value"
    />
    <ChartTooltip content={<ChartTooltipContent />} />
  </PieChart>
</ChartContainer>
```

## Carousel

```tsx
import {
  Carousel,
  CarouselContent,
  CarouselItem,
  CarouselNext,
  CarouselPrevious,
} from "@/components/ui/carousel"

<Carousel className="w-full max-w-xs">
  <CarouselContent>
    {items.map((item, index) => (
      <CarouselItem key={index}>
        <Card>
          <CardContent className="flex aspect-square items-center justify-center p-6">
            {item}
          </CardContent>
        </Card>
      </CarouselItem>
    ))}
  </CarouselContent>
  <CarouselPrevious />
  <CarouselNext />
</Carousel>

// Multiple items per view
<Carousel>
  <CarouselContent className="-ml-2 md:-ml-4">
    {items.map((item, index) => (
      <CarouselItem key={index} className="pl-2 md:pl-4 md:basis-1/2 lg:basis-1/3">
        <Card>{item}</Card>
      </CarouselItem>
    ))}
  </CarouselContent>
</Carousel>

// Auto-play with Autoplay plugin
import Autoplay from "embla-carousel-autoplay"

<Carousel
  plugins={[Autoplay({ delay: 3000 })]}
  opts={{ loop: true }}
>
  ...
</Carousel>
```

## Calendar

```tsx
import { Calendar } from "@/components/ui/calendar"

// Single date
const [date, setDate] = useState<Date | undefined>()

<Calendar
  mode="single"
  selected={date}
  onSelect={setDate}
  className="rounded-md border"
/>

// Date range
const [dateRange, setDateRange] = useState<DateRange | undefined>()

<Calendar
  mode="range"
  selected={dateRange}
  onSelect={setDateRange}
  numberOfMonths={2}
/>

// Multiple dates
const [dates, setDates] = useState<Date[] | undefined>()

<Calendar
  mode="multiple"
  selected={dates}
  onSelect={setDates}
/>

// With disabled dates
<Calendar
  mode="single"
  selected={date}
  onSelect={setDate}
  disabled={(date) =>
    date < new Date() || date > new Date(Date.now() + 30 * 24 * 60 * 60 * 1000)
  }
/>
```

## Gantt Chart (shadcn.io)

```bash
bunx shadcn@latest add https://shadcn.io/r/gantt.json
```

```tsx
import { Gantt, GanttHeader, GanttBody } from "@/components/ui/gantt"

const tasks = [
  {
    id: "1",
    title: "Planning",
    start: new Date("2024-01-01"),
    end: new Date("2024-01-15"),
  },
  {
    id: "2",
    title: "Development",
    start: new Date("2024-01-16"),
    end: new Date("2024-02-28"),
  },
]

<Gantt tasks={tasks} startDate={new Date("2024-01-01")} endDate={new Date("2024-03-31")}>
  <GanttHeader />
  <GanttBody />
</Gantt>
```

## Kanban Board (shadcn.io)

```bash
bunx shadcn@latest add https://shadcn.io/r/kanban.json
```

```tsx
import { Kanban, KanbanColumn, KanbanCard } from "@/components/ui/kanban"

const columns = [
  { id: "todo", title: "To Do", cards: [...] },
  { id: "in-progress", title: "In Progress", cards: [...] },
  { id: "done", title: "Done", cards: [...] },
]

<Kanban
  columns={columns}
  onCardMove={(cardId, targetColumn) => handleMove(cardId, targetColumn)}
>
  {columns.map((column) => (
    <KanbanColumn key={column.id} id={column.id} title={column.title}>
      {column.cards.map((card) => (
        <KanbanCard key={card.id} id={card.id}>
          {card.title}
        </KanbanCard>
      ))}
    </KanbanColumn>
  ))}
</Kanban>
```

## Tree View

```tsx
import { TreeView, TreeItem } from "@/components/ui/tree-view"

const data = [
  {
    id: "1",
    name: "Documents",
    children: [
      { id: "1.1", name: "Resume.pdf" },
      { id: "1.2", name: "Cover Letter.pdf" },
    ],
  },
  {
    id: "2",
    name: "Photos",
    children: [
      { id: "2.1", name: "Vacation" },
      { id: "2.2", name: "Family" },
    ],
  },
]

<TreeView>
  {data.map((item) => (
    <TreeItem key={item.id} id={item.id} label={item.name}>
      {item.children?.map((child) => (
        <TreeItem key={child.id} id={child.id} label={child.name} />
      ))}
    </TreeItem>
  ))}
</TreeView>
```

## Timeline

```tsx
import { Timeline, TimelineItem, TimelineConnector, TimelineContent } from "@/components/ui/timeline"

const events = [
  { date: "2024-01-01", title: "Project Started", description: "..." },
  { date: "2024-02-15", title: "Phase 1 Complete", description: "..." },
  { date: "2024-03-30", title: "Launch", description: "..." },
]

<Timeline>
  {events.map((event, index) => (
    <TimelineItem key={index}>
      <TimelineConnector />
      <TimelineContent>
        <div className="text-sm text-muted-foreground">{event.date}</div>
        <div className="font-medium">{event.title}</div>
        <div className="text-sm">{event.description}</div>
      </TimelineContent>
    </TimelineItem>
  ))}
</Timeline>
```

## Progress

```tsx
import { Progress } from "@/components/ui/progress"

// Basic
<Progress value={66} />

// With label
<div className="space-y-2">
  <div className="flex justify-between text-sm">
    <span>Progress</span>
    <span>66%</span>
  </div>
  <Progress value={66} />
</div>

// Animated
const [progress, setProgress] = useState(0)

useEffect(() => {
  const timer = setInterval(() => {
    setProgress((prev) => (prev >= 100 ? 0 : prev + 10))
  }, 500)
  return () => clearInterval(timer)
}, [])

<Progress value={progress} />
```

## Empty State

```tsx
import { Empty, EmptyHeader, EmptyMedia, EmptyTitle, EmptyDescription, EmptyContent } from "@/components/ui/empty"

<Empty>
  <EmptyHeader>
    <EmptyMedia variant="icon">
      <InboxIcon className="h-6 w-6" />
    </EmptyMedia>
    <EmptyTitle>No messages</EmptyTitle>
    <EmptyDescription>
      You haven't received any messages yet.
    </EmptyDescription>
  </EmptyHeader>
  <EmptyContent>
    <Button>
      <PlusIcon className="mr-2 h-4 w-4" />
      Compose Message
    </Button>
  </EmptyContent>
</Empty>
```

## Stat Cards

```tsx
function StatCard({ title, value, change, trend }) {
  return (
    <Card>
      <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
        <CardTitle className="text-sm font-medium">{title}</CardTitle>
        {trend === "up" ? (
          <ArrowUpIcon className="h-4 w-4 text-green-500" />
        ) : (
          <ArrowDownIcon className="h-4 w-4 text-red-500" />
        )}
      </CardHeader>
      <CardContent>
        <div className="text-2xl font-bold">{value}</div>
        <p className="text-xs text-muted-foreground">
          {change} from last month
        </p>
      </CardContent>
    </Card>
  )
}

// Grid of stats
<div className="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
  <StatCard title="Total Revenue" value="$45,231.89" change="+20.1%" trend="up" />
  <StatCard title="Subscriptions" value="+2,350" change="+180.1%" trend="up" />
  <StatCard title="Sales" value="+12,234" change="+19%" trend="up" />
  <StatCard title="Active Now" value="+573" change="+201" trend="up" />
</div>
```
