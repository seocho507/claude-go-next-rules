# Frontend Development Guide

## Development Principles

### Core Standards
- **Code Quality**: Maintainable, readable, performant code
- **Test-Driven Development**: Red-Green-Refactor cycle, 80%+ coverage
- **Component Architecture**: Separation of concerns, reusable components
- **Error Handling**: Graceful error boundaries and user feedback
- **Security**: Input validation, XSS prevention, secure authentication

## Technology Stack
**Core**: TypeScript, React 18+, Next.js 14+ (App Router)  
**UI Framework**: Shadcn UI, Radix UI  
**Styling**: Tailwind CSS  
**State Management**: Zustand, TanStack Query, nuqs (URL state)  
**Validation**: Zod  
**Forms**: React Hook Form  

## Architecture Patterns

### Clean Component Architecture
```
┌─────────────────────────────────┐
│         Presentation Layer      │  ← React Components, UI
├─────────────────────────────────┤
│         Business Logic          │  ← Custom Hooks, State Management
├─────────────────────────────────┤
│         Data Access Layer       │  ← API clients, TanStack Query
└─────────────────────────────────┘
```

### Component Architecture
```typescript
// Directory structure
src/
  components/
    ui/           // Shadcn UI components
    features/     // Feature-specific components
    layouts/      // Layout components
  hooks/          // Custom React hooks
  lib/            // Utilities and configurations
  types/          // Shared TypeScript types
  app/            // Next.js App Router
```

### Component Structure Template
```typescript
// components/feature-name/feature-component.tsx
import { type FC } from 'react';

interface FeatureComponentProps {
  // Props interface
}

export const FeatureComponent: FC<FeatureComponentProps> = ({
  // Destructured props
}) => {
  // Hooks at the top
  // Derived state
  // Event handlers
  // Effects (minimize usage)
  
  return (
    // JSX with proper semantic HTML
  );
};

// Subcomponents (if needed)
const SubComponent: FC<SubComponentProps> = () => {};

// Helper functions
function helperFunction() {}

// Static content
const staticData = {};

// Type definitions
interface LocalType {}
```

## TypeScript Standards

### Type Definitions
```typescript
// Prefer interfaces for object shapes
interface User {
  id: string;
  name: string;
  email: string;
}

// Use type for unions, intersections, and primitives
type Status = 'idle' | 'loading' | 'success' | 'error';
type ID = string | number;

// Avoid enums, use const assertions
const Status = {
  IDLE: 'idle',
  LOADING: 'loading',
  SUCCESS: 'success',
  ERROR: 'error',
} as const;

type StatusType = typeof Status[keyof typeof Status];
```

### Generic Patterns
```typescript
// Flexible generic components
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
  keyExtractor: (item: T) => string;
}

// Constrained generics
interface FormProps<T extends Record<string, any>> {
  initialValues: T;
  onSubmit: (values: T) => void | Promise<void>;
}
```

## React Patterns

### Server Components (Default)
```typescript
// app/products/page.tsx
async function ProductsPage() {
  const products = await fetchProducts(); // Direct async/await
  
  return (
    <div>
      {products.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}
```

### Client Components (When Necessary)
```typescript
'use client';

// Only for:
// - Interactivity (onClick, onChange)
// - Browser APIs (localStorage, window)
// - React hooks (useState, useEffect)
// - Third-party client libraries

import { useState } from 'react';

export function InteractiveComponent() {
  const [state, setState] = useState();
  // Minimal client-side logic
}
```

### Custom Hooks
```typescript
// hooks/use-debounce.ts
export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);
  
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  
  return debouncedValue;
}
```

## State Management

### URL State (nuqs)
```typescript
'use client';

import { useQueryState } from 'nuqs';

export function SearchFilter() {
  const [search, setSearch] = useQueryState('search');
  const [category, setCategory] = useQueryState('category');
  
  return (
    // URL-synchronized filter UI
  );
}
```

### Global State (Zustand)
```typescript
// stores/use-app-store.ts
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

interface AppStore {
  user: User | null;
  setUser: (user: User | null) => void;
  clearUser: () => void;
}

export const useAppStore = create<AppStore>()(
  devtools(
    persist(
      (set) => ({
        user: null,
        setUser: (user) => set({ user }),
        clearUser: () => set({ user: null }),
      }),
      { name: 'app-store' }
    )
  )
);
```

### Server State (TanStack Query)
```typescript
// hooks/use-products.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

export function useProducts() {
  return useQuery({
    queryKey: ['products'],
    queryFn: fetchProducts,
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
}

export function useCreateProduct() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: createProduct,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['products'] });
    },
  });
}
```

## Styling Guidelines

### Tailwind CSS Patterns
```tsx
// Responsive and mobile-first
<div className="p-4 md:p-6 lg:p-8">
  {/* Mobile: p-4, Tablet: p-6, Desktop: p-8 */}
</div>

// Conditional styling with cn (class-variance-authority)
import { cn } from '@/lib/utils';

<button
  className={cn(
    "px-4 py-2 rounded-md transition-colors",
    "bg-primary text-primary-foreground",
    "hover:bg-primary/90",
    {
      "opacity-50 cursor-not-allowed": disabled,
      "bg-destructive text-destructive-foreground": variant === 'destructive',
    }
  )}
/>

// Component variants with cva
import { cva, type VariantProps } from 'class-variance-authority';

const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
        outline: "border border-input bg-background hover:bg-accent",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
        lg: "h-11 rounded-md px-8",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
);
```

## Form Handling

### React Hook Form + Zod
```typescript
// schemas/product-schema.ts
import { z } from 'zod';

export const productSchema = z.object({
  name: z.string().min(1, 'Name is required').max(100),
  price: z.number().positive('Price must be positive'),
  description: z.string().optional(),
  category: z.enum(['electronics', 'clothing', 'food']),
});

export type ProductFormData = z.infer<typeof productSchema>;

// components/product-form.tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';

export function ProductForm({ onSubmit }: { onSubmit: (data: ProductFormData) => void }) {
  const form = useForm<ProductFormData>({
    resolver: zodResolver(productSchema),
    defaultValues: {
      name: '',
      price: 0,
      category: 'electronics',
    },
  });
  
  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)}>
        <FormField
          control={form.control}
          name="name"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Name</FormLabel>
              <FormControl>
                <Input {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        {/* Other fields */}
      </form>
    </Form>
  );
}
```

## Performance Optimization

### Image Optimization
```tsx
import Image from 'next/image';

<Image
  src="/hero.webp"
  alt="Hero image"
  width={1920}
  height={1080}
  priority // For above-the-fold images
  placeholder="blur"
  blurDataURL={blurDataUrl}
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
/>
```

### Dynamic Imports
```typescript
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(
  () => import('@/components/heavy-component'),
  {
    loading: () => <Skeleton />,
    ssr: false, // If client-only
  }
);
```

### Suspense Boundaries
```tsx
import { Suspense } from 'react';

export default function Page() {
  return (
    <Suspense fallback={<LoadingSkeleton />}>
      <AsyncComponent />
    </Suspense>
  );
}
```

## Data Fetching Patterns

### Server-Side (Preferred)
```typescript
// Parallel fetching
async function Page() {
  const [users, posts] = await Promise.all([
    fetchUsers(),
    fetchPosts(),
  ]);
  
  return <>{/* Render */}</>;
}

// Sequential when dependent
async function UserProfile({ userId }: { userId: string }) {
  const user = await fetchUser(userId);
  const posts = await fetchUserPosts(user.id);
  
  return <>{/* Render */}</>;
}
```

### Client-Side (When Necessary)
```typescript
'use client';

// Use TanStack Query for client-side fetching
function ClientComponent() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['data'],
    queryFn: fetchData,
  });
  
  if (isLoading) return <Skeleton />;
  if (error) return <ErrorBoundary error={error} />;
  
  return <>{/* Render data */}</>;
}
```

## Error Handling

### Error Boundaries
```typescript
// app/error.tsx
'use client';

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div className="flex min-h-screen flex-col items-center justify-center">
      <h2 className="text-2xl font-bold">Something went wrong!</h2>
      <button onClick={reset} className="mt-4">
        Try again
      </button>
    </div>
  );
}
```

### Form Validation Errors
```typescript
// Display field-level errors
{form.formState.errors.email && (
  <p className="text-sm text-destructive">
    {form.formState.errors.email.message}
  </p>
)}

// Global error handling
const onSubmit = async (data: FormData) => {
  try {
    await submitForm(data);
    toast.success('Success!');
  } catch (error) {
    toast.error(error.message || 'Something went wrong');
  }
};
```

## Accessibility (a11y)

### ARIA Patterns
```tsx
// Proper labeling
<label htmlFor="email" className="sr-only">
  Email address
</label>
<input
  id="email"
  type="email"
  aria-label="Email address"
  aria-required="true"
  aria-invalid={!!errors.email}
  aria-describedby={errors.email ? "email-error" : undefined}
/>
{errors.email && (
  <p id="email-error" role="alert" className="text-sm text-destructive">
    {errors.email.message}
  </p>
)}

// Keyboard navigation
<button
  onKeyDown={(e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      handleClick();
    }
  }}
/>
```

### Focus Management
```typescript
// Focus trapping in modals
import { FocusTrap } from '@radix-ui/react-focus-trap';

<FocusTrap>
  <Dialog>
    {/* Modal content */}
  </Dialog>
</FocusTrap>
```

## Testing Strategy

### TDD for Frontend
1. **Red**: Write failing test for component behavior
2. **Green**: Implement minimal code to pass
3. **Refactor**: Improve component structure

### Test Hierarchy
- **Unit Tests (80%+)**: Individual components, hooks, utilities
- **Integration Tests (15%)**: Component interactions, API integration
- **E2E Tests (5%)**: Critical user workflows

### Component Testing
```typescript
// Follows TDD principles from core-principles.md
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

describe('Component', () => {
  it('should handle user interaction', async () => {
    const user = userEvent.setup();
    const onSubmit = jest.fn();
    
    render(<Component onSubmit={onSubmit} />);
    
    await user.type(screen.getByLabelText(/email/i), 'test@example.com');
    await user.click(screen.getByRole('button', { name: /submit/i }));
    
    await waitFor(() => {
      expect(onSubmit).toHaveBeenCalledWith({
        email: 'test@example.com',
      });
    });
  });
});
```

## Security Considerations

### Input Sanitization
```typescript
// Always validate and sanitize user input
import DOMPurify from 'isomorphic-dompurify';

const sanitizedHTML = DOMPurify.sanitize(userInput);

// Use dangerouslySetInnerHTML sparingly
<div dangerouslySetInnerHTML={{ __html: sanitizedHTML }} />
```

### Environment Variables
```typescript
// .env.local
NEXT_PUBLIC_API_URL=https://api.example.com
SECRET_API_KEY=secret_key # Server-only

// Usage
const apiUrl = process.env.NEXT_PUBLIC_API_URL; // Client-safe
const apiKey = process.env.SECRET_API_KEY; // Server-only
```

## Code Quality Checklist

### Before Committing
- [ ] TypeScript errors resolved
- [ ] No console.log statements
- [ ] Props properly typed
- [ ] Error boundaries in place
- [ ] Loading states handled
- [ ] Responsive design tested
- [ ] Accessibility checked
- [ ] Performance profiled
- [ ] Security reviewed
- [ ] Tests passing

### Performance Metrics
- LCP < 2.5s
- FID < 100ms
- CLS < 0.1
- TTI < 3.8s
- Bundle size monitored

## Common Patterns Library

### Infinite Scroll
```typescript
import { useInfiniteQuery } from '@tanstack/react-query';
import { useInView } from 'react-intersection-observer';

export function InfiniteList() {
  const { ref, inView } = useInView();
  
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useInfiniteQuery({
    queryKey: ['items'],
    queryFn: fetchItems,
    getNextPageParam: (lastPage) => lastPage.nextCursor,
  });
  
  useEffect(() => {
    if (inView && hasNextPage) {
      fetchNextPage();
    }
  }, [inView, fetchNextPage, hasNextPage]);
  
  return (
    <>
      {/* Render items */}
      <div ref={ref} />
    </>
  );
}
```

### Optimistic Updates
```typescript
const mutation = useMutation({
  mutationFn: updateItem,
  onMutate: async (newItem) => {
    await queryClient.cancelQueries({ queryKey: ['items'] });
    const previousItems = queryClient.getQueryData(['items']);
    
    queryClient.setQueryData(['items'], (old) => [...old, newItem]);
    
    return { previousItems };
  },
  onError: (err, newItem, context) => {
    queryClient.setQueryData(['items'], context.previousItems);
  },
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: ['items'] });
  },
});
```

---

## Version
**Rules Version**: 1.2.0  
**Last Updated**: 2025-08-14  
**Compatible with**: React 18+, Next.js 14+, TypeScript 5+