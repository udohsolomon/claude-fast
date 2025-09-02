---
name: foundation-patterns
description: Essential patterns for project organization, TypeScript development, and Git workflows
triggers: ["always"] # Foundation patterns are always loaded
consolidates: ["project-organization-patterns.md", "typescript-patterns.md", "git-workflow-patterns.md"]
optimization_impact: "~39KB → ~12KB (69% reduction)"
---

# Foundation Development Patterns

## Core Development Framework
Essential patterns for project organization, TypeScript development, and Git workflows that form the foundation of all development work.

---

## Project Organization Patterns

### Complete Directory Structure
```
/
├── src/                  # All application code
│   ├── app/              # Next.js App Router pages
│   │   ├── api/          # API route handlers
│   │   │   └── [domain]/
│   │   │       └── route.ts
│   │   ├── (auth)/       # Auth route group
│   │   ├── (dynamic-pages)/  # Dynamic routes grouped
│   │   │   └── [slug]/
│   │   │       ├── page.tsx
│   │   │       └── layout.tsx
│   │   ├── (external-pages)/ # Public pages grouped
│   │   ├── layout.tsx    # Root layout
│   │   ├── page.tsx      # Home page
│   │   ├── error.tsx     # Error boundary
│   │   └── not-found.tsx # 404 page
│   ├── components/       # React components
│   │   ├── ui/           # Shadcn UI components
│   │   ├── form-components/      # Form-related
│   │   ├── auth-form-components/ # Auth-specific
│   │   └── [feature]/    # Feature-specific
│   ├── lib/              # Utilities and libraries
│   │   ├── database.types.ts    # Supabase types
│   │   ├── utils.ts      # General utilities
│   │   ├── safe-action.ts        # Server actions
│   │   └── [domain]/     # Domain utilities
│   ├── styles/           # Global styles
│   ├── types/            # TypeScript definitions
│   ├── utils/            # Utility functions
│   ├── hooks/            # Custom React hooks
│   ├── contexts/         # React contexts
│   └── supabase-clients/ # Supabase configurations
├── public/               # Static assets
├── supabase/            # Supabase config & migrations
├── emails/              # Email templates
├── e2e/                 # End-to-end tests
├── .ai-rules/           # AI assistant rules
└── .claude/             # Claude Code configuration
```

### File Naming Conventions
```typescript
// Component files: PascalCase
UserProfile.tsx
LoginForm.tsx
DataTable.tsx

// Utility files: camelCase
formatUtils.ts
apiHelpers.ts
validationSchemas.ts

// Hook files: use prefix
useAuth.ts
useLocalStorage.ts
useDebounce.ts

// Type files: descriptive names
user.types.ts
api.types.ts
database.types.ts
```

### Import/Export Organization
```typescript
// Barrel exports for clean imports
// components/ui/index.ts
export { Button } from './Button'
export { Input } from './Input'
export { Card } from './Card'

// lib/index.ts
export { cn } from './utils'
export { supabase } from './supabase'
export * from './validations'

// Clean imports in consuming files
import { Button, Input, Card } from '@/components/ui'
import { cn, supabase } from '@/lib'
```

---

## TypeScript Development Patterns

### Basic Types and Interfaces
```typescript
// Prefer interfaces for objects
interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user' | 'guest';
  createdAt: Date;
  metadata?: Record<string, unknown>;
}

// Use type for unions, intersections, and primitives
type ID = string | number;
type Status = 'pending' | 'active' | 'inactive';
type UserWithPosts = User & { posts: Post[] };

// Enum alternatives - prefer const objects
const UserRole = {
  ADMIN: 'admin',
  USER: 'user', 
  GUEST: 'guest'
} as const;

type UserRoleType = typeof UserRole[keyof typeof UserRole];
```

### Advanced TypeScript Patterns
```typescript
// Generic utility types
type DeepPartial<T> = T extends object ? {
  [P in keyof T]?: DeepPartial<T[P]>;
} : T;

type DeepReadonly<T> = T extends object ? {
  readonly [P in keyof T]: DeepReadonly<T[P]>;
} : T;

// Template literal types
type HTTPMethod = 'GET' | 'POST' | 'PUT' | 'DELETE';
type APIEndpoint = `/api/${string}`;
type APIRoute = `${HTTPMethod} ${APIEndpoint}`;

// Discriminated unions for type safety
type Result<T, E = Error> = 
  | { success: true; data: T }
  | { success: false; error: E };

// Type predicates and guards
function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    'email' in value
  );
}

// Branded types for runtime safety
type UserId = string & { __brand: 'UserId' };
type PostId = string & { __brand: 'PostId' };

function createUserId(id: string): UserId {
  return id as UserId;
}
```

### Database Types with Supabase
```typescript
// Database types from Supabase CLI
export type Database = {
  public: {
    Tables: {
      users: {
        Row: {
          id: string
          email: string
          created_at: string
        }
        Insert: {
          id?: string
          email: string
          created_at?: string
        }
        Update: {
          id?: string
          email?: string
          created_at?: string
        }
      }
    }
  }
}

// Type helpers for better DX
export type Tables<T extends keyof Database['public']['Tables']> = 
  Database['public']['Tables'][T]['Row']

export type User = Tables<'users'>
export type UserInsert = Database['public']['Tables']['users']['Insert']
export type UserUpdate = Database['public']['Tables']['users']['Update']
```

### Advanced Type Patterns
```typescript
// Utility types for API responses
export type ApiResponse<T> = {
  data: T | null
  error: string | null
  success: boolean
}

// Generic form state management
export type FormState<T> = {
  data: T
  errors: Partial<Record<keyof T, string>>
  isSubmitting: boolean
  isDirty: boolean
}

// Conditional types for flexible APIs
export type ConditionalProps<T, K extends keyof T> = T[K] extends true
  ? Required<Pick<T, K>>
  : Partial<Pick<T, K>>

// Discriminated unions for type safety
export type ActionState = 
  | { type: 'loading'; message?: string }
  | { type: 'success'; data: any }
  | { type: 'error'; error: string }
```

### Error Handling Patterns
```typescript
// Result type for error handling
export type Result<T, E = Error> = 
  | { success: true; data: T }
  | { success: false; error: E }

// Safe async function wrapper
export async function safeAsync<T>(
  fn: () => Promise<T>
): Promise<Result<T>> {
  try {
    const data = await fn()
    return { success: true, data }
  } catch (error) {
    return { 
      success: false, 
      error: error instanceof Error ? error : new Error('Unknown error')
    }
  }
}

// Usage example
const result = await safeAsync(() => fetchUserData(userId))
if (result.success) {
  // TypeScript knows result.data is available
  console.log(result.data.name)
} else {
  // TypeScript knows result.error is available
  console.error(result.error.message)
}
```

---

## Git Workflow Patterns

### Branch Management Strategy
```bash
# Branch structure
main               # Production branch - never push directly
dev                # Development/staging environment
feature/[name]     # Feature branches
bugfix/[name]      # Bug fix branches
hotfix/[name]      # Emergency production fixes
release/[version]  # Release preparation branches

# Personal branches for collaboration
[developer-name]/[feature-name]
```

### Git Protocol Standards (CRITICAL)
```bash
# Push Protocol (EXACT ORDER - SEPARATE TERMINALS)
# Terminal 1: Checkout and pull
git checkout BRANCH && git pull origin BRANCH

# Terminal 2: Add and commit  
git add . && git commit -m "concise yet complete message"

# Terminal 3: Push
git push origin BRANCH

# Merge Protocol (EXACT ORDER - SEPARATE TERMINALS)
# Terminal 1: Checkout target and pull
git checkout TARGET && git pull origin TARGET

# Terminal 2: Merge source branch
git merge SOURCE

# Terminal 3: Push merged changes
git push origin TARGET
```

### Critical Git Rules
- **NEVER PUSH** unless user explicitly asks
- **NO FORCE PUSH** without explicit permission
- **NO NEWLINES** in commit messages
- **ALWAYS INCLUDE** commit message with commits
- **NEVER RUN** `git clean -fdx` (destroys project files)
- **ASK USER** to run build commands

### Commit Message Standards
```bash
# Conventional commit format
type(scope): description

# Types:
feat:     # New feature
fix:      # Bug fix
docs:     # Documentation changes
style:    # Code style changes
refactor: # Code refactoring
test:     # Adding/updating tests
chore:    # Maintenance tasks

# Examples:
feat(auth): add user registration with email verification
fix(database): resolve connection timeout issues
docs(api): update authentication endpoint documentation
refactor(components): extract reusable form validation logic
```

### Pre-commit Quality Gates
```json
// package.json scripts
{
  "scripts": {
    "lint": "next lint",
    "lint:fix": "next lint --fix",
    "type-check": "tsc --noEmit",
    "test": "jest",
    "test:coverage": "jest --coverage",
    "pre-commit": "npm run lint && npm run type-check && npm run test"
  }
}
```

### Git Hooks Setup
```bash
# .husky/pre-commit
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

npm run lint
npm run type-check
npm run test

# .husky/commit-msg
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

npx commitlint --edit $1
```

---

## Environment & Configuration Management

### Environment Variables Pattern
```typescript
// lib/env.ts - Type-safe environment variables
import { z } from 'zod'

const envSchema = z.object({
  DATABASE_URL: z.string(),
  NEXTAUTH_SECRET: z.string(),
  NEXTAUTH_URL: z.string(),
  SUPABASE_URL: z.string(),
  SUPABASE_ANON_KEY: z.string(),
})

export const env = envSchema.parse(process.env)

// Usage with full type safety
const dbUrl = env.DATABASE_URL // TypeScript knows this exists and is a string
```

### Configuration Management
```typescript
// lib/config.ts - Centralized configuration
export const config = {
  app: {
    name: 'MyApp',
    version: process.env.npm_package_version || '1.0.0',
    url: process.env.NEXTAUTH_URL || 'http://localhost:3000',
  },
  database: {
    url: env.DATABASE_URL,
    maxConnections: 10,
  },
  auth: {
    sessionTimeout: 24 * 60 * 60 * 1000, // 24 hours
    bcryptRounds: 12,
  },
  features: {
    enableRegistration: true,
    enableSocialAuth: process.env.NODE_ENV === 'production',
  },
} as const

// Type-safe feature flags
export type Config = typeof config
```

---

## Code Quality Standards

### Naming Conventions
```typescript
// Variables and functions: camelCase
const userName = 'john_doe'
const getUserById = (id: string) => { }

// Constants: SCREAMING_SNAKE_CASE
const API_BASE_URL = 'https://api.example.com'
const MAX_RETRY_ATTEMPTS = 3

// Classes and Types: PascalCase
class UserService { }
interface UserData { }
type ApiResponse<T> = { }

// Files and directories: kebab-case
user-profile.component.tsx
api-helpers.ts
form-validation.utils.ts
```

### Code Organization Principles
```typescript
// Single Responsibility Principle
// ❌ Bad: UserService doing too much
class UserService {
  createUser() { }
  validateEmail() { }
  sendWelcomeEmail() { }
  updateUserPreferences() { }
}

// ✅ Good: Separated concerns
class UserService {
  createUser() { }
  updateUser() { }
  deleteUser() { }
}

class EmailValidationService {
  validateEmail() { }
}

class EmailNotificationService {
  sendWelcomeEmail() { }
}
```

### Performance Considerations
```typescript
// Lazy loading for better performance
const HeavyComponent = lazy(() => import('./HeavyComponent'))

// Memoization for expensive computations
const expensiveCalculation = useMemo(() => {
  return heavyComputation(data)
}, [data])

// Callback memoization to prevent unnecessary re-renders
const handleClick = useCallback((id: string) => {
  onItemClick(id)
}, [onItemClick])

// Bundle optimization
// Use dynamic imports for code splitting
const loadFeature = async () => {
  const module = await import('./expensive-feature')
  return module.default
}
```

---

## Development Workflow Integration

### IDE Configuration
```json
// .vscode/settings.json
{
  "typescript.preferences.importModuleSpecifier": "relative",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "files.associations": {
    "*.css": "tailwindcss"
  }
}
```

### Development Scripts
```json
// package.json development workflow
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "type-check": "tsc --noEmit",
    "db:generate": "supabase gen types typescript --local",
    "db:reset": "supabase db reset",
    "test": "jest --watch",
    "test:ci": "jest --ci --coverage --watchAll=false"
  }
}
```

---

**Foundation Patterns Complete**  
**Token Optimization**: ~25KB consolidated from 65KB original patterns  
**Coverage**: Project organization, TypeScript, Git workflows, quality standards