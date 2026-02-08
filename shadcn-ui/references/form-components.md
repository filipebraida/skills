# Reference: Form Components

Complete reference for form-related components.

## Input

```tsx
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"

// Basic
<Input type="text" placeholder="Enter text..." />

// With label
<div className="grid gap-2">
  <Label htmlFor="email">Email</Label>
  <Input id="email" type="email" placeholder="name@example.com" />
</div>

// Disabled
<Input disabled placeholder="Disabled input" />

// With icon
<div className="relative">
  <Search className="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-muted-foreground" />
  <Input className="pl-10" placeholder="Search..." />
</div>

// File input
<Input type="file" accept="image/*" />
```

## TextField (Custom Compound)

```tsx
import { TextField, TextFieldLabel, TextFieldInput, TextFieldError } from "@/components/ui/text-field"

// Basic usage
<TextField>
  <TextFieldLabel>Email</TextFieldLabel>
  <TextFieldInput type="email" placeholder="name@example.com" />
</TextField>

// With error
<TextField>
  <TextFieldLabel>Password</TextFieldLabel>
  <TextFieldInput type="password" />
  <TextFieldError>Password must be at least 8 characters</TextFieldError>
</TextField>

// With React Hook Form
<TextField>
  <TextFieldLabel>Username</TextFieldLabel>
  <TextFieldInput {...register("username")} />
  {errors.username && <TextFieldError>{errors.username.message}</TextFieldError>}
</TextField>
```

## Textarea

```tsx
import { Textarea } from "@/components/ui/textarea"

// Basic
<Textarea placeholder="Enter your message..." />

// With label
<div className="grid gap-2">
  <Label htmlFor="message">Message</Label>
  <Textarea id="message" rows={4} />
</div>

// Resizable (default) vs fixed
<Textarea className="resize-none" />
```

## Select

```tsx
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
  SelectGroup,
  SelectLabel,
  SelectSeparator,
} from "@/components/ui/select"

// Basic
<Select>
  <SelectTrigger className="w-[180px]">
    <SelectValue placeholder="Select option" />
  </SelectTrigger>
  <SelectContent>
    <SelectItem value="option1">Option 1</SelectItem>
    <SelectItem value="option2">Option 2</SelectItem>
    <SelectItem value="option3">Option 3</SelectItem>
  </SelectContent>
</Select>

// With groups
<Select>
  <SelectTrigger>
    <SelectValue placeholder="Select fruit" />
  </SelectTrigger>
  <SelectContent>
    <SelectGroup>
      <SelectLabel>Fruits</SelectLabel>
      <SelectItem value="apple">Apple</SelectItem>
      <SelectItem value="banana">Banana</SelectItem>
    </SelectGroup>
    <SelectSeparator />
    <SelectGroup>
      <SelectLabel>Vegetables</SelectLabel>
      <SelectItem value="carrot">Carrot</SelectItem>
      <SelectItem value="potato">Potato</SelectItem>
    </SelectGroup>
  </SelectContent>
</Select>

// Controlled
const [value, setValue] = useState("")
<Select value={value} onValueChange={setValue}>
  ...
</Select>
```

## Combobox (Searchable Select)

```tsx
import { Combobox } from "@/components/ui/combobox"

// Basic usage
<Combobox
  options={[
    { value: "react", label: "React" },
    { value: "vue", label: "Vue" },
    { value: "angular", label: "Angular" },
  ]}
  placeholder="Select framework..."
  searchPlaceholder="Search frameworks..."
  emptyMessage="No framework found."
  onValueChange={(value) => console.log(value)}
/>

// With clear button
<Combobox
  options={options}
  value={selectedValue}
  onValueChange={setSelectedValue}
  clearable
/>

// Custom option rendering
<Combobox
  options={users.map(user => ({
    value: user.id,
    label: user.name,
    icon: <Avatar src={user.avatar} />,
  }))}
/>
```

## Checkbox

```tsx
import { Checkbox } from "@/components/ui/checkbox"

// Basic
<div className="flex items-center space-x-2">
  <Checkbox id="terms" />
  <Label htmlFor="terms">Accept terms</Label>
</div>

// Controlled
const [checked, setChecked] = useState(false)
<Checkbox checked={checked} onCheckedChange={setChecked} />

// With description
<div className="items-top flex space-x-2">
  <Checkbox id="terms1" />
  <div className="grid gap-1.5 leading-none">
    <Label htmlFor="terms1">Accept terms</Label>
    <p className="text-sm text-muted-foreground">
      You agree to our Terms of Service.
    </p>
  </div>
</div>
```

## Radio Group

```tsx
import { RadioGroup, RadioGroupItem } from "@/components/ui/radio-group"

<RadioGroup defaultValue="option1" onValueChange={(value) => console.log(value)}>
  <div className="flex items-center space-x-2">
    <RadioGroupItem value="option1" id="option1" />
    <Label htmlFor="option1">Option 1</Label>
  </div>
  <div className="flex items-center space-x-2">
    <RadioGroupItem value="option2" id="option2" />
    <Label htmlFor="option2">Option 2</Label>
  </div>
</RadioGroup>
```

## Switch

```tsx
import { Switch } from "@/components/ui/switch"

// Basic
<div className="flex items-center space-x-2">
  <Switch id="airplane-mode" />
  <Label htmlFor="airplane-mode">Airplane Mode</Label>
</div>

// Controlled
const [enabled, setEnabled] = useState(false)
<Switch checked={enabled} onCheckedChange={setEnabled} />
```

## Slider

```tsx
import { Slider } from "@/components/ui/slider"

// Basic
<Slider defaultValue={[50]} max={100} step={1} />

// Range
<Slider defaultValue={[25, 75]} max={100} step={1} />

// Controlled
const [value, setValue] = useState([50])
<Slider value={value} onValueChange={setValue} />
```

## Date Picker

```tsx
import { DatePicker } from "@/components/ui/date-picker"
// Or build from calendar + popover

// Basic
const [date, setDate] = useState<Date>()

<Popover>
  <PopoverTrigger asChild>
    <Button variant="outline" className={cn(!date && "text-muted-foreground")}>
      <CalendarIcon className="mr-2 h-4 w-4" />
      {date ? format(date, "PPP") : "Pick a date"}
    </Button>
  </PopoverTrigger>
  <PopoverContent className="w-auto p-0">
    <Calendar
      mode="single"
      selected={date}
      onSelect={setDate}
      initialFocus
    />
  </PopoverContent>
</Popover>
```

## Dropzone

```tsx
import { Dropzone } from "@/components/ui/dropzone"

<Dropzone
  accept={{ "image/*": [".png", ".jpg", ".jpeg"] }}
  maxSize={5 * 1024 * 1024}
  onDrop={(files) => handleUpload(files)}
>
  <div className="flex flex-col items-center gap-2">
    <UploadIcon className="h-8 w-8 text-muted-foreground" />
    <p>Drag & drop or click to upload</p>
    <p className="text-sm text-muted-foreground">PNG, JPG up to 5MB</p>
  </div>
</Dropzone>
```

## Tags Input

```tsx
import { TagsInput } from "@/components/ui/tags-input"

const [tags, setTags] = useState<string[]>([])

<TagsInput
  value={tags}
  onValueChange={setTags}
  placeholder="Add tags..."
/>
```

## Color Picker

```tsx
import { ColorPicker } from "@/components/ui/color-picker"

const [color, setColor] = useState("#000000")

<ColorPicker value={color} onChange={setColor} />
```

## Form Layout Patterns

### Horizontal Form
```tsx
<form className="space-y-4">
  <div className="grid grid-cols-4 items-center gap-4">
    <Label htmlFor="name" className="text-right">Name</Label>
    <Input id="name" className="col-span-3" />
  </div>
  <div className="grid grid-cols-4 items-center gap-4">
    <Label htmlFor="email" className="text-right">Email</Label>
    <Input id="email" type="email" className="col-span-3" />
  </div>
</form>
```

### Vertical Form
```tsx
<form className="space-y-4">
  <div className="grid gap-2">
    <Label htmlFor="name">Name</Label>
    <Input id="name" />
  </div>
  <div className="grid gap-2">
    <Label htmlFor="email">Email</Label>
    <Input id="email" type="email" />
  </div>
</form>
```

### Form with Sections
```tsx
<form className="space-y-8">
  <div className="space-y-4">
    <h3 className="text-lg font-medium">Personal Information</h3>
    <Separator />
    <div className="grid gap-4 md:grid-cols-2">
      <TextField>
        <TextFieldLabel>First Name</TextFieldLabel>
        <TextFieldInput />
      </TextField>
      <TextField>
        <TextFieldLabel>Last Name</TextFieldLabel>
        <TextFieldInput />
      </TextField>
    </div>
  </div>

  <div className="space-y-4">
    <h3 className="text-lg font-medium">Contact</h3>
    <Separator />
    <TextField>
      <TextFieldLabel>Email</TextFieldLabel>
      <TextFieldInput type="email" />
    </TextField>
  </div>
</form>
```
