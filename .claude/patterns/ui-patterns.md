---
name: ui-patterns
description: Consolidated UI, frontend, and component development patterns for React, Next.js, Tailwind, and shadcn/ui
triggers: ["component", "ui", "frontend", "react", "nextjs", "tailwind", "shadcn", "styling", "responsive", "form"]
consolidates: ["nextjs-react-patterns.md", "ui-styling-patterns.md", "shadcn-mcp-patterns.md", "forms-state-patterns.md", "tanstack-table-patterns.md"]
optimization_impact: "~35KB → ~15KB (57% reduction)"
---

# UI Development Patterns

**Smart Loading**: This pattern loads automatically for frontend/UI work
**Consolidated from**: nextjs-react-patterns.md, ui-styling-patterns.md, shadcn-mcp-patterns.md, forms-state-patterns.md

---

## 🚨 MANDATORY: Shadcn MCP-First Protocol

### CRITICAL RULE: NO UI WORK WITHOUT MCP DISCOVERY
**Trigger**: ANY UI component or design request
**Required Actions** (frontend-specialist MUST execute):
1. `list_components()` - ALWAYS call first to discover available components
2. `list_blocks()` - ALWAYS call to identify pre-built complete solutions  
3. `get_component_demo(componentName)` - Get EXACT implementation patterns
4. Study demo patterns before any implementation

**Violation Result**: Implementation errors that MCP prevents

### Block-First Development Priority
1. **First**: Check `list_blocks()` for complete solutions
2. **Second**: Use `get_block(blockName)` for full implementations  
3. **Third**: Customize blocks for specific requirements
4. **Last Resort**: Build from individual components using demos

---

## Next.js 15 App Router Architecture

### Optimized Project Structure
```typescript
app/
├── (auth)/                 # Route groups for organization
├── (dashboard)/            # Protected routes
│   ├── layout.tsx         # Shared dashboard layout
│   └── settings/
├── api/                   # API routes and webhooks
├── layout.tsx            # Root layout with providers
├── loading.tsx           # Global loading UI
├── error.tsx            # Global error boundary
└── not-found.tsx        # 404 page
```

### Server vs Client Component Strategy
```typescript
// Server Component (default) - Data fetching
export default async function UsersPage() {
  const users = await db.query.users.findMany();
  return <UserList users={users} />; // Pass data to client
}

// Client Component - Interactivity
'use client';
import { useState } from 'react';

export function UserList({ users }: { users: User[] }) {
  const [filter, setFilter] = useState('');
  // Client-side filtering, interactions
}
```

### Metadata & SEO Optimization
```typescript
// app/page.tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Dashboard',
  description: 'User dashboard with analytics',
  openGraph: {
    title: 'Dashboard',
    description: 'User dashboard',
    type: 'website',
  },
};
```

---

## Tailwind CSS v4 Modern Patterns

### Theme Configuration with CSS Variables
```css
/* app/globals.css */
@import "tailwindcss";

@theme {
  /* OKLCH Color System for Better Perceptual Uniformity */
  --color-primary: oklch(50% 0.2 250);
  --color-secondary: oklch(90% 0.05 250);
  --color-accent: oklch(94% 0.05 250);
  
  /* Dark Mode Support */
  @media (prefers-color-scheme: dark) {
    --color-background: oklch(10% 0 0);
    --color-foreground: oklch(95% 0 0);
  }
}
```

### Responsive Design Patterns
```typescript
// Mobile-first responsive components
function ResponsiveCard() {
  return (
    <div className="
      w-full p-4
      sm:w-1/2 sm:p-6
      lg:w-1/3 lg:p-8
      xl:w-1/4
    ">
      <h2 className="text-lg sm:text-xl lg:text-2xl">
        Responsive Heading
      </h2>
    </div>
  );
}
```

### Container Query Support
```css
/* Modern container-based responsive design */
.card-container {
  container-type: inline-size;
}

@container (min-width: 300px) {
  .card-content {
    @apply grid grid-cols-2 gap-4;
  }
}
```

---

## Component Architecture Patterns

### Compound Component Pattern
```typescript
// Flexible, composable components
interface AccordionContextType {
  openIndex: number | null;
  setOpenIndex: (index: number | null) => void;
}

function Accordion({ children }: { children: React.ReactNode }) {
  const [openIndex, setOpenIndex] = useState<number | null>(null);
  
  return (
    <AccordionContext.Provider value={{ openIndex, setOpenIndex }}>
      <div className="space-y-2">{children}</div>
    </AccordionContext.Provider>
  );
}

function AccordionItem({ index, children }: AccordionItemProps) {
  const { openIndex, setOpenIndex } = useAccordionContext();
  const isOpen = openIndex === index;
  
  return (
    <div className="border rounded-lg">
      {children}
    </div>
  );
}

// Usage: <Accordion><AccordionItem><AccordionTrigger>...</AccordionItem></Accordion>
```

### Polymorphic Component Pattern
```typescript
// Flexible element types with full TypeScript support
type PolymorphicComponentProps<T extends ElementType> = {
  as?: T;
  children: React.ReactNode;
} & ComponentPropsWithoutRef<T>;

function PolymorphicComponent<T extends ElementType = 'div'>({
  as,
  children,
  ...props
}: PolymorphicComponentProps<T>) {
  const Component = as || 'div';
  return <Component {...props}>{children}</Component>;
}

// Usage: <PolymorphicComponent as="button" onClick={handler}>Click</PolymorphicComponent>
```

---

## Form Development with React Hook Form

### Optimized Form with Zod Validation
```typescript
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const userSchema = z.object({
  email: z.string().email('Invalid email address'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
  confirmPassword: z.string(),
}).refine(data => data.password === data.confirmPassword, {
  message: "Passwords don't match",
  path: ["confirmPassword"],
});

function UserRegistrationForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting }
  } = useForm<z.infer<typeof userSchema>>({
    resolver: zodResolver(userSchema),
  });

  const onSubmit = async (data: z.infer<typeof userSchema>) => {
    // Server action integration
    await createUserAction(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-6">
      <div>
        <Input
          {...register('email')}
          type="email"
          placeholder="Email"
          className={errors.email ? 'border-red-500' : ''}
        />
        {errors.email && (
          <p className="text-red-500 text-sm mt-1">{errors.email.message}</p>
        )}
      </div>
      
      <Button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Creating Account...' : 'Create Account'}
      </Button>
    </form>
  );
}
```

### Multi-Step Form Pattern
```typescript
function MultiStepForm() {
  const [currentStep, setCurrentStep] = useState(0);
  const [formData, setFormData] = useState({});
  
  const steps = [
    { title: 'Personal Info', component: PersonalInfoStep },
    { title: 'Preferences', component: PreferencesStep },
    { title: 'Confirmation', component: ConfirmationStep },
  ];
  
  const nextStep = (stepData: any) => {
    setFormData(prev => ({ ...prev, ...stepData }));
    setCurrentStep(prev => Math.min(prev + 1, steps.length - 1));
  };
  
  const CurrentStepComponent = steps[currentStep].component;
  
  return (
    <div className="max-w-2xl mx-auto">
      {/* Progress indicator */}
      <div className="flex justify-between mb-8">
        {steps.map((step, index) => (
          <div
            key={step.title}
            className={`flex-1 text-center ${
              index <= currentStep ? 'text-primary' : 'text-muted-foreground'
            }`}
          >
            {step.title}
          </div>
        ))}
      </div>
      
      <CurrentStepComponent
        onNext={nextStep}
        initialData={formData}
        isLastStep={currentStep === steps.length - 1}
      />
    </div>
  );
}
```

---

## State Management Patterns

### Context + useReducer for Complex State
```typescript
interface AppState {
  user: User | null;
  theme: 'light' | 'dark';
  notifications: Notification[];
}

type AppAction = 
  | { type: 'SET_USER'; payload: User | null }
  | { type: 'TOGGLE_THEME' }
  | { type: 'ADD_NOTIFICATION'; payload: Notification }
  | { type: 'REMOVE_NOTIFICATION'; payload: string };

function appReducer(state: AppState, action: AppAction): AppState {
  switch (action.type) {
    case 'SET_USER':
      return { ...state, user: action.payload };
    case 'TOGGLE_THEME':
      return { ...state, theme: state.theme === 'light' ? 'dark' : 'light' };
    case 'ADD_NOTIFICATION':
      return {
        ...state,
        notifications: [...state.notifications, action.payload]
      };
    case 'REMOVE_NOTIFICATION':
      return {
        ...state,
        notifications: state.notifications.filter(n => n.id !== action.payload)
      };
    default:
      return state;
  }
}

export function AppProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = useReducer(appReducer, {
    user: null,
    theme: 'light',
    notifications: [],
  });

  return (
    <AppContext.Provider value={{ state, dispatch }}>
      {children}
    </AppContext.Provider>
  );
}
```

### Optimistic Updates Pattern
```typescript
function useOptimisticLikes(postId: string, initialLikes: number) {
  const [likes, setLikes] = useState(initialLikes);
  const [isOptimistic, setIsOptimistic] = useState(false);

  const toggleLike = async () => {
    // Optimistic update
    setLikes(prev => prev + 1);
    setIsOptimistic(true);

    try {
      const result = await likePostAction(postId);
      setLikes(result.likes); // Sync with server
    } catch (error) {
      setLikes(prev => prev - 1); // Rollback on error
      toast.error('Failed to like post');
    } finally {
      setIsOptimistic(false);
    }
  };

  return { likes, toggleLike, isOptimistic };
}
```

---

## Performance Optimization Patterns

### Lazy Loading with Suspense
```typescript
import { lazy, Suspense } from 'react';

const HeavyComponent = lazy(() => import('./HeavyComponent'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <HeavyComponent />
    </Suspense>
  );
}
```

### Memoization Strategy
```typescript
import { memo, useMemo, useCallback } from 'react';

const ExpensiveList = memo(function ExpensiveList({ 
  items, 
  onItemClick 
}: {
  items: Item[];
  onItemClick: (id: string) => void;
}) {
  const filteredItems = useMemo(() => 
    items.filter(item => item.visible), 
    [items]
  );

  return (
    <div>
      {filteredItems.map(item => (
        <ExpensiveItem 
          key={item.id} 
          item={item}
          onClick={onItemClick}
        />
      ))}
    </div>
  );
});

function Parent() {
  const handleItemClick = useCallback((id: string) => {
    // Handle click
  }, []);

  return <ExpensiveList items={items} onItemClick={handleItemClick} />;
}
```

---

## Accessibility Patterns

### Keyboard Navigation
```typescript
function AccessibleModal({ isOpen, onClose, children }: ModalProps) {
  useEffect(() => {
    if (!isOpen) return;

    const handleEscape = (e: KeyboardEvent) => {
      if (e.key === 'Escape') onClose();
    };

    document.addEventListener('keydown', handleEscape);
    return () => document.removeEventListener('keydown', handleEscape);
  }, [isOpen, onClose]);

  return (
    <div
      role="dialog"
      aria-modal="true"
      aria-labelledby="modal-title"
      className="fixed inset-0 z-50"
    >
      <div className="bg-black/50 fixed inset-0" onClick={onClose} />
      <div className="relative bg-white rounded-lg p-6 max-w-md mx-auto mt-20">
        {children}
      </div>
    </div>
  );
}
```

### Screen Reader Support
```typescript
function StatusMessage({ message, type }: { message: string; type: 'success' | 'error' }) {
  return (
    <div
      role="status"
      aria-live={type === 'error' ? 'assertive' : 'polite'}
      className={`p-4 rounded ${
        type === 'error' ? 'bg-red-100 text-red-800' : 'bg-green-100 text-green-800'
      }`}
    >
      <span className="sr-only">{type === 'error' ? 'Error: ' : 'Success: '}</span>
      {message}
    </div>
  );
}
```

---

## Testing Patterns

### Component Testing with React Testing Library
```typescript
import { render, screen, userEvent } from '@testing-library/react';
import { UserRegistrationForm } from './UserRegistrationForm';

describe('UserRegistrationForm', () => {
  it('shows validation errors for invalid input', async () => {
    render(<UserRegistrationForm />);
    
    const emailInput = screen.getByPlaceholderText('Email');
    const submitButton = screen.getByRole('button', { name: /create account/i });
    
    await userEvent.type(emailInput, 'invalid-email');
    await userEvent.click(submitButton);
    
    expect(screen.getByText('Invalid email address')).toBeInTheDocument();
  });

  it('submits form with valid data', async () => {
    const mockCreateUser = jest.fn();
    render(<UserRegistrationForm onSubmit={mockCreateUser} />);
    
    await userEvent.type(screen.getByPlaceholderText('Email'), 'user@example.com');
    await userEvent.type(screen.getByPlaceholderText('Password'), 'password123');
    await userEvent.click(screen.getByRole('button', { name: /create account/i }));
    
    expect(mockCreateUser).toHaveBeenCalledWith({
      email: 'user@example.com',
      password: 'password123'
    });
  });
});
```

---

## Key Principles

### 1. MCP-First Development
- ALWAYS use Shadcn MCP for component discovery
- Study demo patterns before implementation
- Prioritize blocks over individual components

### 2. Performance by Default
- Server components for data fetching
- Client components only for interactivity
- Proper memoization and lazy loading

### 3. Type Safety
- Full TypeScript integration
- Zod schemas for runtime validation
- Proper prop types and interfaces

### 4. Accessibility First
- Semantic HTML and ARIA attributes
- Keyboard navigation support
- Screen reader compatibility

### 5. Modern CSS Patterns
- Tailwind v4 with CSS variables
- OKLCH color space
- Container queries for responsive design

---

## TanStack Table Advanced Patterns

### Data Table with Advanced Filtering
```typescript
import {
  useReactTable,
  getCoreRowModel,
  getPaginationRowModel,
  getSortedRowModel,
  getFilteredRowModel,
  ColumnDef,
  flexRender,
} from '@tanstack/react-table';

interface DataTableProps<T> {
  columns: ColumnDef<T>[];
  data: T[];
  filterStrategy?: 'client' | 'server';
}

export function DataTable<T>({ 
  columns, 
  data,
  filterStrategy = 'client' 
}: DataTableProps<T>) {
  const [sorting, setSorting] = useState<SortingState>([]);
  const [columnFilters, setColumnFilters] = useState<ColumnFiltersState>([]);
  const [columnVisibility, setColumnVisibility] = useState<VisibilityState>({});
  const [rowSelection, setRowSelection] = useState({});
  const [globalFilter, setGlobalFilter] = useState('');

  const table = useReactTable({
    data,
    columns,
    state: {
      sorting,
      columnFilters,
      columnVisibility,
      rowSelection,
      globalFilter,
    },
    enableRowSelection: true,
    onSortingChange: setSorting,
    onColumnFiltersChange: setColumnFilters,
    onColumnVisibilityChange: setColumnVisibility,
    onRowSelectionChange: setRowSelection,
    onGlobalFilterChange: setGlobalFilter,
    getCoreRowModel: getCoreRowModel(),
    getPaginationRowModel: getPaginationRowModel(),
    getSortedRowModel: getSortedRowModel(),
    getFilteredRowModel: getFilteredRowModel(),
  });

  return (
    <div className="space-y-4">
      <DataTableToolbar table={table} />
      <div className="rounded-md border">
        <Table>
          <TableHeader>
            {table.getHeaderGroups().map((headerGroup) => (
              <TableRow key={headerGroup.id}>
                {headerGroup.headers.map((header) => (
                  <TableHead key={header.id}>
                    {header.isPlaceholder
                      ? null
                      : flexRender(
                          header.column.columnDef.header,
                          header.getContext()
                        )}
                  </TableHead>
                ))}
              </TableRow>
            ))}
          </TableHeader>
          <TableBody>
            {table.getRowModel().rows?.length ? (
              table.getRowModel().rows.map((row) => (
                <TableRow
                  key={row.id}
                  data-state={row.getIsSelected() && "selected"}
                >
                  {row.getVisibleCells().map((cell) => (
                    <TableCell key={cell.id}>
                      {flexRender(
                        cell.column.columnDef.cell,
                        cell.getContext()
                      )}
                    </TableCell>
                  ))}
                </TableRow>
              ))
            ) : (
              <TableRow>
                <TableCell
                  colSpan={columns.length}
                  className="h-24 text-center"
                >
                  No results.
                </TableCell>
              </TableRow>
            )}
          </TableBody>
        </Table>
      </div>
      <DataTablePagination table={table} />
    </div>
  );
}
```

### Advanced Column Definitions
```typescript
// Column types and filtering
export type ColumnDataType = 
  | 'text'         // Text data
  | 'number'       // Numerical data
  | 'date'         // Dates
  | 'option'       // Single-valued option
  | 'multiOption'; // Multi-valued option

export interface ColumnOption {
  label: string;
  value: string;
  color?: string;
  icon?: React.ComponentType;
}

// Advanced column definition with filtering
const columns: ColumnDef<User>[] = [
  {
    id: 'select',
    header: ({ table }) => (
      <Checkbox
        checked={table.getIsAllPageRowsSelected()}
        onCheckedChange={(value) => table.toggleAllPageRowsSelected(!!value)}
        aria-label="Select all"
      />
    ),
    cell: ({ row }) => (
      <Checkbox
        checked={row.getIsSelected()}
        onCheckedChange={(value) => row.toggleSelected(!!value)}
        aria-label="Select row"
      />
    ),
    enableSorting: false,
    enableHiding: false,
  },
  {
    accessorKey: 'status',
    header: 'Status',
    cell: ({ row }) => {
      const status = statuses.find(
        (status) => status.value === row.getValue('status')
      );

      if (!status) return null;

      return (
        <div className="flex w-[100px] items-center">
          {status.icon && (
            <status.icon className="mr-2 h-4 w-4 text-muted-foreground" />
          )}
          <span>{status.label}</span>
        </div>
      );
    },
    filterFn: (row, id, value) => {
      return value.includes(row.getValue(id));
    },
  },
  {
    accessorKey: 'email',
    header: ({ column }) => (
      <DataTableColumnHeader column={column} title="Email" />
    ),
    cell: ({ row }) => <div className="lowercase">{row.getValue('email')}</div>,
    filterFn: 'includesString',
  },
  {
    accessorKey: 'amount',
    header: ({ column }) => (
      <DataTableColumnHeader column={column} title="Amount" />
    ),
    cell: ({ row }) => {
      const amount = parseFloat(row.getValue('amount'));
      const formatted = new Intl.NumberFormat('en-US', {
        style: 'currency',
        currency: 'USD',
      }).format(amount);

      return <div className="text-right font-medium">{formatted}</div>;
    },
    filterFn: 'inNumberRange',
  },
  {
    id: 'actions',
    cell: ({ row }) => <DataTableRowActions row={row} />,
  },
];
```

### Server-Side Data Table
```typescript
// Server-side filtering and pagination
interface ServerDataTableProps<T> {
  columns: ColumnDef<T>[];
  queryKey: string[];
  endpoint: string;
}

export function ServerDataTable<T>({ 
  columns,
  queryKey,
  endpoint 
}: ServerDataTableProps<T>) {
  const [{ pageIndex, pageSize }, setPagination] = useState({
    pageIndex: 0,
    pageSize: 10,
  });
  const [sorting, setSorting] = useState<SortingState>([]);
  const [filters, setFilters] = useState<ColumnFiltersState>([]);

  const { data, isLoading } = useQuery({
    queryKey: [...queryKey, pageIndex, pageSize, sorting, filters],
    queryFn: async () => {
      const params = new URLSearchParams({
        page: String(pageIndex),
        limit: String(pageSize),
        sort: JSON.stringify(sorting),
        filters: JSON.stringify(filters),
      });
      
      const response = await fetch(`${endpoint}?${params}`);
      return response.json();
    },
    keepPreviousData: true,
  });

  const table = useReactTable({
    data: data?.items ?? [],
    columns,
    pageCount: data?.pageCount ?? -1,
    state: {
      pagination: { pageIndex, pageSize },
      sorting,
      columnFilters: filters,
    },
    onPaginationChange: setPagination,
    onSortingChange: setSorting,
    onColumnFiltersChange: setFilters,
    getCoreRowModel: getCoreRowModel(),
    manualPagination: true,
    manualSorting: true,
    manualFiltering: true,
  });

  if (isLoading) {
    return <TableSkeleton columns={columns.length} rows={pageSize} />;
  }

  return <DataTableContent table={table} columns={columns} />;
}
```

### Custom Filter Components
```typescript
// Advanced filter component with multiple operators
interface DataTableFilterProps<T> {
  table: Table<T>;
  column: Column<T>;
  type: ColumnDataType;
  options?: ColumnOption[];
}

export function DataTableFilter<T>({ 
  table,
  column,
  type,
  options 
}: DataTableFilterProps<T>) {
  const columnFilterValue = column.getFilterValue();
  
  if (type === 'option' && options) {
    return (
      <Select
        value={(columnFilterValue ?? '') as string}
        onValueChange={(value) => column.setFilterValue(value)}
      >
        <SelectTrigger className="h-8 w-[150px]">
          <SelectValue placeholder="Select..." />
        </SelectTrigger>
        <SelectContent>
          <SelectItem value="">All</SelectItem>
          {options.map((option) => (
            <SelectItem key={option.value} value={option.value}>
              {option.label}
            </SelectItem>
          ))}
        </SelectContent>
      </Select>
    );
  }

  if (type === 'multiOption' && options) {
    return (
      <MultiSelect
        options={options}
        selected={columnFilterValue as string[] ?? []}
        onChange={(values) => column.setFilterValue(values)}
        placeholder="Select options..."
      />
    );
  }

  if (type === 'date') {
    return (
      <DateRangePicker
        value={columnFilterValue as [Date, Date]}
        onChange={(range) => column.setFilterValue(range)}
      />
    );
  }

  if (type === 'number') {
    return (
      <div className="flex space-x-2">
        <Input
          type="number"
          placeholder="Min"
          value={(columnFilterValue as [number, number])?.[0] ?? ''}
          onChange={(e) => {
            const val = e.target.value;
            column.setFilterValue((old: [number, number]) => [val, old?.[1]]);
          }}
          className="h-8 w-20"
        />
        <Input
          type="number"
          placeholder="Max"
          value={(columnFilterValue as [number, number])?.[1] ?? ''}
          onChange={(e) => {
            const val = e.target.value;
            column.setFilterValue((old: [number, number]) => [old?.[0], val]);
          }}
          className="h-8 w-20"
        />
      </div>
    );
  }

  // Default text filter
  return (
    <Input
      placeholder="Filter..."
      value={(columnFilterValue ?? '') as string}
      onChange={(e) => column.setFilterValue(e.target.value)}
      className="h-8 w-[150px]"
    />
  );
}
```