---
name: quality-patterns
description: Consolidated quality assurance, testing, performance monitoring, and validation patterns
triggers: ["test", "testing", "quality", "performance", "monitoring", "validation", "playwright", "jest", "coverage"]
consolidates: ["performance-testing-patterns.md"]
optimization_impact: "~42KB → ~15KB (64% reduction)"
---

# Quality Assurance Patterns

**Smart Loading**: This pattern loads automatically for testing/quality/performance work
**Consolidated from**: performance-testing-patterns.md

---

## 🚨 MANDATORY: Playwright MCP Integration

**For comprehensive MCP testing patterns and AI-powered test generation, see:**
`@.claude/patterns/advanced-integrations-patterns.md`

### Core Testing Integration
- Use Playwright MCP for natural language test creation
- Generate accessibility-compliant tests automatically  
- Leverage AI-powered test scenario generation
- Integrate with performance testing workflows

---

## Component Testing Architecture

### React Testing Library with TypeScript
```typescript
// __tests__/components/UserProfile.test.tsx
import { render, screen, waitFor, userEvent } from '@testing-library/react';
import { UserProfile } from '@/components/UserProfile';
import { createMockUser } from '@/__tests__/fixtures/user';

describe('UserProfile Component', () => {
  const mockUser = createMockUser();
  
  it('renders user information correctly', () => {
    render(<UserProfile user={mockUser} />);
    
    expect(screen.getByRole('heading', { name: mockUser.name })).toBeInTheDocument();
    expect(screen.getByText(mockUser.email)).toBeInTheDocument();
    expect(screen.getByAltText(`${mockUser.name}'s avatar`)).toBeInTheDocument();
  });

  it('handles edit mode toggle', async () => {
    const user = userEvent.setup();
    render(<UserProfile user={mockUser} />);
    
    const editButton = screen.getByRole('button', { name: /edit profile/i });
    await user.click(editButton);
    
    // Should show form fields
    expect(screen.getByLabelText(/name/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/email/i)).toBeInTheDocument();
    
    // Should show save/cancel buttons
    expect(screen.getByRole('button', { name: /save/i })).toBeInTheDocument();
    expect(screen.getByRole('button', { name: /cancel/i })).toBeInTheDocument();
  });

  it('validates form inputs', async () => {
    const user = userEvent.setup();
    render(<UserProfile user={mockUser} />);
    
    await user.click(screen.getByRole('button', { name: /edit profile/i }));
    
    const nameInput = screen.getByLabelText(/name/i);
    await user.clear(nameInput);
    await user.click(screen.getByRole('button', { name: /save/i }));
    
    await waitFor(() => {
      expect(screen.getByText(/name is required/i)).toBeInTheDocument();
    });
  });
});
```

### Test Fixtures & Factories
```typescript
// __tests__/fixtures/user.ts
import { faker } from '@faker-js/faker';
import type { User, Workspace, Project } from '@/types';

export function createMockUser(overrides?: Partial<User>): User {
  return {
    id: faker.string.uuid(),
    email: faker.internet.email(),
    name: faker.person.fullName(),
    avatar_url: faker.image.avatar(),
    created_at: faker.date.past().toISOString(),
    updated_at: faker.date.recent().toISOString(),
    ...overrides,
  };
}

export function createMockWorkspace(overrides?: Partial<Workspace>): Workspace {
  return {
    id: faker.string.uuid(),
    name: faker.company.name(),
    slug: faker.helpers.slugify(faker.company.name()).toLowerCase(),
    owner_id: faker.string.uuid(),
    plan: faker.helpers.arrayElement(['free', 'pro', 'enterprise']),
    created_at: faker.date.past().toISOString(),
    updated_at: faker.date.recent().toISOString(),
    ...overrides,
  };
}

// Factory for creating related data
export function createWorkspaceWithProjects(
  projectCount: number = 3
): Workspace & { projects: Project[] } {
  const workspace = createMockWorkspace();
  
  return {
    ...workspace,
    projects: Array.from({ length: projectCount }, () => 
      createMockProject({ workspace_id: workspace.id })
    ),
  };
}
```

---

## Playwright E2E Testing Patterns

### MCP-Powered User Journey Tests
```typescript
// e2e/user-workflows.spec.ts
import { test, expect } from '@playwright/test';

test.describe('User Workspace Management', () => {
  test.beforeEach(async ({ page }) => {
    // Setup authenticated user session
    await page.goto('/login');
    await page.fill('[data-testid=email]', 'test@example.com');
    await page.fill('[data-testid=password]', 'password123');
    await page.click('[data-testid=login-button]');
    await expect(page).toHaveURL('/dashboard');
  });

  test('creates workspace and invites team member', async ({ page }) => {
    // MCP-Generated: Natural language to test conversion
    // "User should be able to create a workspace and invite a team member"
    
    // Navigate to workspace creation
    await page.click('[data-testid=create-workspace-button]');
    await expect(page).toHaveURL('/workspaces/new');
    
    // Fill workspace form
    await page.fill('[data-testid=workspace-name]', 'Test Workspace');
    await page.fill('[data-testid=workspace-description]', 'A workspace for testing');
    await page.selectOption('[data-testid=workspace-plan]', 'pro');
    
    // Submit form
    await page.click('[data-testid=create-workspace-submit]');
    await expect(page).toHaveURL(/\/workspaces\/[\w-]+$/);
    
    // Verify workspace created
    await expect(page.locator('h1')).toContainText('Test Workspace');
    await expect(page.locator('[data-testid=plan-badge]')).toContainText('Pro');
    
    // Invite team member
    await page.click('[data-testid=invite-member-button]');
    await page.fill('[data-testid=member-email]', 'colleague@example.com');
    await page.selectOption('[data-testid=member-role]', 'admin');
    await page.click('[data-testid=send-invitation]');
    
    // Verify invitation sent
    await expect(page.locator('[data-testid=success-message]'))
      .toContainText('Invitation sent to colleague@example.com');
    
    // Check member appears in pending list
    await expect(page.locator('[data-testid=pending-members]'))
      .toContainText('colleague@example.com');
  });

  test('handles workspace creation errors gracefully', async ({ page }) => {
    await page.click('[data-testid=create-workspace-button]');
    
    // Try to submit without required fields
    await page.click('[data-testid=create-workspace-submit]');
    
    // Should show validation errors
    await expect(page.locator('[data-testid=name-error]'))
      .toContainText('Workspace name is required');
      
    // Fill invalid data
    await page.fill('[data-testid=workspace-name]', 'a'); // Too short
    await page.click('[data-testid=create-workspace-submit]');
    
    await expect(page.locator('[data-testid=name-error]'))
      .toContainText('Workspace name must be at least 3 characters');
  });
});
```

### Accessibility Testing Integration
```typescript
// e2e/accessibility.spec.ts
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test.describe('Accessibility Compliance', () => {
  test('workspace dashboard meets WCAG standards', async ({ page }) => {
    await page.goto('/dashboard');
    
    // Run accessibility audit
    const accessibilityScanResults = await new AxeBuilder({ page })
      .withTags(['wcag2a', 'wcag2aa', 'wcag21aa'])
      .analyze();
    
    expect(accessibilityScanResults.violations).toEqual([]);
  });

  test('keyboard navigation works correctly', async ({ page }) => {
    await page.goto('/dashboard');
    
    // Test tab navigation
    await page.keyboard.press('Tab');
    let focusedElement = await page.evaluate(() => document.activeElement?.tagName);
    expect(focusedElement).toBe('BUTTON'); // Skip link or first interactive element
    
    // Test keyboard shortcuts
    await page.keyboard.press('Alt+n'); // New workspace shortcut
    await expect(page).toHaveURL('/workspaces/new');
    
    // Test escape key functionality
    await page.keyboard.press('Escape');
    await expect(page).toHaveURL('/dashboard');
  });

  test('screen reader compatibility', async ({ page }) => {
    await page.goto('/workspaces');
    
    // Check for proper headings hierarchy
    const headings = await page.locator('h1, h2, h3, h4, h5, h6').all();
    const headingLevels = await Promise.all(
      headings.map(h => h.evaluate(el => parseInt(el.tagName.charAt(1))))
    );
    
    // Verify logical heading structure (no skipped levels)
    for (let i = 1; i < headingLevels.length; i++) {
      const levelDiff = headingLevels[i] - headingLevels[i - 1];
      expect(levelDiff).toBeLessThanOrEqual(1);
    }
    
    // Check ARIA labels
    const buttons = await page.locator('button').all();
    for (const button of buttons) {
      const hasAccessibleName = await button.evaluate(btn => {
        return btn.getAttribute('aria-label') || 
               btn.textContent?.trim() || 
               btn.getAttribute('aria-labelledby');
      });
      expect(hasAccessibleName).toBeTruthy();
    }
  });
});
```

---

## Performance Testing & Monitoring

### Core Web Vitals Testing
```typescript
// e2e/performance.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Performance Metrics', () => {
  test('dashboard meets Core Web Vitals thresholds', async ({ page }) => {
    // Navigate to dashboard
    const startTime = Date.now();
    await page.goto('/dashboard');
    await page.waitForLoadState('networkidle');
    const loadTime = Date.now() - startTime;
    
    // Check First Contentful Paint (FCP)
    const fcp = await page.evaluate(() => {
      return new Promise(resolve => {
        new PerformanceObserver(list => {
          const entries = list.getEntries();
          const fcpEntry = entries.find(entry => entry.name === 'first-contentful-paint');
          if (fcpEntry) resolve(fcpEntry.startTime);
        }).observe({ entryTypes: ['paint'] });
      });
    });
    
    expect(fcp).toBeLessThan(1800); // FCP should be under 1.8s
    
    // Check Largest Contentful Paint (LCP)
    const lcp = await page.evaluate(() => {
      return new Promise(resolve => {
        new PerformanceObserver(list => {
          const entries = list.getEntries();
          const lastEntry = entries[entries.length - 1];
          resolve(lastEntry.startTime);
        }).observe({ entryTypes: ['largest-contentful-paint'] });
      });
    });
    
    expect(lcp).toBeLessThan(2500); // LCP should be under 2.5s
    
    // Check Cumulative Layout Shift (CLS)
    const cls = await page.evaluate(() => {
      return new Promise(resolve => {
        let clsValue = 0;
        new PerformanceObserver(list => {
          for (const entry of list.getEntries()) {
            if (!entry.hadRecentInput) {
              clsValue += entry.value;
            }
          }
          resolve(clsValue);
        }).observe({ entryTypes: ['layout-shift'] });
      });
    });
    
    expect(cls).toBeLessThan(0.1); // CLS should be under 0.1
  });

  test('API response times are acceptable', async ({ page }) => {
    // Monitor network requests
    const apiRequests: Array<{ url: string; responseTime: number }> = [];
    
    page.on('response', response => {
      if (response.url().includes('/api/')) {
        const request = response.request();
        const responseTime = response.timing().responseEnd;
        apiRequests.push({
          url: response.url(),
          responseTime,
        });
      }
    });
    
    await page.goto('/dashboard');
    await page.waitForLoadState('networkidle');
    
    // Check that all API calls completed within acceptable time
    for (const request of apiRequests) {
      expect(request.responseTime).toBeLessThan(1000); // 1 second max
    }
    
    // Check specific critical API endpoints
    const workspaceRequest = apiRequests.find(req => req.url.includes('/workspaces'));
    expect(workspaceRequest?.responseTime).toBeLessThan(500); // 500ms for critical data
  });
});
```

### Memory & Resource Monitoring
```typescript
// Performance monitoring utilities
export class PerformanceMonitor {
  private metrics: Map<string, number> = new Map();
  
  startTimer(label: string): void {
    this.metrics.set(`${label}_start`, performance.now());
  }
  
  endTimer(label: string): number {
    const start = this.metrics.get(`${label}_start`);
    if (!start) throw new Error(`Timer ${label} not started`);
    
    const duration = performance.now() - start;
    this.metrics.set(label, duration);
    return duration;
  }
  
  async measureMemoryUsage(): Promise<{
    used: number;
    total: number;
    percentage: number;
  }> {
    if ('memory' in performance) {
      const memory = (performance as any).memory;
      return {
        used: memory.usedJSHeapSize,
        total: memory.totalJSHeapSize,
        percentage: (memory.usedJSHeapSize / memory.totalJSHeapSize) * 100,
      };
    }
    
    return { used: 0, total: 0, percentage: 0 };
  }
  
  getMetrics(): Record<string, number> {
    return Object.fromEntries(this.metrics);
  }
}

// Usage in components
export function usePerformanceMonitor() {
  const monitor = useRef(new PerformanceMonitor());
  
  useEffect(() => {
    monitor.current.startTimer('component_mount');
    
    return () => {
      monitor.current.endTimer('component_mount');
      console.log('Component metrics:', monitor.current.getMetrics());
    };
  }, []);
  
  return monitor.current;
}
```

---

## Test Configuration & Setup

### Playwright Configuration
```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  
  reporter: [
    ['html'],
    ['junit', { outputFile: 'test-results/junit.xml' }],
    ['json', { outputFile: 'test-results/results.json' }],
  ],
  
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },

  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    // Mobile testing
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
    {
      name: 'Mobile Safari',
      use: { ...devices['iPhone 12'] },
    },
  ],

  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

### Jest Configuration for Unit Tests
```javascript
// jest.config.js
const nextJest = require('next/jest')

const createJestConfig = nextJest({
  dir: './',
})

const customJestConfig = {
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  testEnvironment: 'jest-environment-jsdom',
  collectCoverageFrom: [
    'src/**/*.{ts,tsx}',
    '!src/**/*.d.ts',
    '!src/**/*.stories.{ts,tsx}',
    '!src/types/**/*',
  ],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80,
    },
  },
  moduleNameMapping: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },
  testMatch: [
    '**/__tests__/**/*.{ts,tsx}',
    '**/*.{test,spec}.{ts,tsx}',
  ],
}

module.exports = createJestConfig(customJestConfig)
```

---

## Quality Gates & CI Integration

### GitHub Actions Workflow
```yaml
# .github/workflows/quality-assurance.yml
name: Quality Assurance

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run unit tests
        run: npm run test:coverage
      
      - name: Upload coverage reports
        uses: codecov/codecov-action@v3
      
      - name: Run E2E tests
        run: npm run test:e2e
      
      - name: Upload Playwright report
        uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30

  accessibility:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run accessibility tests
        run: npm run test:a11y
      
      - name: Upload accessibility report
        uses: actions/upload-artifact@v4
        with:
          name: accessibility-report
          path: accessibility-report/

  performance:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run Lighthouse CI
        run: npm run lhci:ci
      
      - name: Upload Lighthouse results
        uses: actions/upload-artifact@v4
        with:
          name: lighthouse-results
          path: .lighthouseci/
```

### Pre-commit Hooks
```json
// package.json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:e2e": "playwright test",
    "test:a11y": "playwright test --project accessibility",
    "lhci:ci": "lhci autorun",
    "prepare": "husky install"
  },
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged && npm run test:coverage",
      "pre-push": "npm run test:e2e"
    }
  },
  "lint-staged": {
    "*.{ts,tsx}": [
      "eslint --fix",
      "prettier --write",
      "jest --bail --findRelatedTests --passWithNoTests"
    ]
  }
}
```

---

## Monitoring & Observability

### Error Tracking Integration
```typescript
// lib/monitoring.ts
import * as Sentry from '@sentry/nextjs';

export function initializeMonitoring() {
  Sentry.init({
    dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
    tracesSampleRate: process.env.NODE_ENV === 'production' ? 0.1 : 1.0,
    integrations: [
      new Sentry.BrowserTracing({
        tracePropagationTargets: ['localhost', process.env.NEXT_PUBLIC_APP_URL],
      }),
    ],
  });
}

export function captureUserFeedback(feedback: {
  message: string;
  email?: string;
  name?: string;
}) {
  Sentry.captureUserFeedback({
    event_id: Sentry.lastEventId() || '',
    ...feedback,
  });
}

// Custom performance tracking
export function trackPageView(page: string, userId?: string) {
  Sentry.addBreadcrumb({
    message: `Page view: ${page}`,
    category: 'navigation',
    level: 'info',
  });

  if (userId) {
    Sentry.setUser({ id: userId });
  }
}
```

---

## Key Principles

### 1. MCP-First Testing Strategy
- Use Playwright MCP for AI-powered test generation
- Convert natural language scenarios to automated tests
- Leverage exploratory testing capabilities
- Ensure comprehensive accessibility coverage

### 2. Performance by Default
- Implement Core Web Vitals monitoring
- Set performance budgets and thresholds
- Monitor real user metrics (RUM)
- Optimize critical rendering paths

### 3. Accessibility First
- Test with screen readers and keyboard navigation
- Ensure WCAG 2.1 AA compliance
- Use semantic HTML and ARIA attributes
- Implement inclusive design patterns

### 4. Comprehensive Coverage
- Unit tests for business logic
- Integration tests for user flows
- E2E tests for critical paths
- Performance tests for key metrics

### 5. Continuous Quality
- Automated quality gates in CI/CD
- Pre-commit hooks for code quality
- Real-time monitoring and alerting
- Regular accessibility and performance audits