---
name: advanced-integrations-patterns
description: Specialized tool integrations including Context7 MCP, Playwright MCP, and advanced development workflows
triggers: ["context7", "mcp", "research", "playwright", "integration", "tool", "workflow", "automation"]
consolidates: ["context7-mcp-patterns.md", "playwright-mcp-patterns.md"]
optimization_impact: "~16KB → ~12KB (25% reduction)"
---

# Advanced Integration Patterns

**Smart Loading**: This pattern loads for specialized tool integration and advanced workflows
**Consolidated from**: context7-mcp-patterns.md, playwright-mcp-patterns.md

---

## 🚨 MANDATORY: Context7 MCP-First Research Protocol

### CRITICAL RULE: Context7 Primary Research Strategy
**Trigger**: ANY research, documentation lookup, or technical investigation
**Required Sequence**:
1. **Context7 MCP First** - Always attempt Context7 before any other research method
2. **Evaluate Results** - Assess completeness, accuracy, and relevance to current tech stack
3. **Decision Matrix**:
   - **Context7 Success**: Use as primary source, supplement with targeted follow-ups if needed
   - **Context7 Partial**: Combine with WebSearch for comprehensive coverage  
   - **Context7 Failure**: Fall back to WebSearch with Context7 retry scheduled
   - **Context7 Unavailable**: Use WebSearch with status notification to user

### Context7 Superior Capabilities
**Understanding**: Context7 MCP provides advanced research through:
- **Vectorization & RAG**: Semantic understanding with superior retrieval accuracy
- **Framework-Specific Context**: Optimized for development and technical documentation
- **Enhanced Precision**: Better relevance than generic web search for technical queries
- **Performance Advantage**: Faster, more targeted results with contextual understanding

### Research Quality Optimization Strategy
**Implementation Guidelines**:
- Use specific technical terminology and framework versions in queries
- Request implementation patterns and best practices for current tech stack
- Ask for comparative analysis of different technical approaches
- Seek troubleshooting guidance for specific error scenarios
- Request code examples that match project architecture

---

## Context7 Integration Workflows

### Development Research Pattern
```yaml
Research_Scenario: "How to implement authentication in Next.js 15?"

Context7_Query_Strategy:
  primary_query: "Next.js 15 authentication implementation patterns App Router"
  follow_up_queries:
    - "Next.js 15 middleware authentication best practices"
    - "NextAuth.js vs Supabase Auth vs Auth0 comparison 2024"
    - "Next.js App Router session management patterns"
  
Evaluation_Criteria:
  framework_relevance: "Does response address Next.js 15 specifically?"
  implementation_detail: "Are complete code examples provided?"
  current_practices: "Reflects latest 2024 best practices?"
  project_applicability: "Fits our tech stack and architecture?"
  
Fallback_Decision_Tree:
  context7_success:
    action: "Use as primary source"
    supplement: "Target specific gaps with follow-up queries"
    
  context7_partial:
    action: "Combine with WebSearch"
    focus: "Fill knowledge gaps identified in Context7 response"
    
  context7_failure:
    action: "Fall back to WebSearch"
    retry: "Schedule Context7 retry with refined query"
    notification: "Inform user of research method used"
```

### Technical Troubleshooting Pattern
```yaml
Debug_Scenario: "Error: Cannot read property 'id' of undefined in React component"

Context7_Debug_Strategy:
  error_analysis: "React undefined property error debugging patterns"
  specific_context: "TypeScript React component prop validation"
  solution_focus: "Error boundary implementation best practices"
  prevention_patterns: "React TypeScript safety patterns"

Research_Depth_Levels:
  level_1_immediate: "Quick error resolution and common causes"
  level_2_comprehensive: "Error prevention and TypeScript patterns"
  level_3_architectural: "Component design patterns that prevent such errors"
  
Context7_Advantages_For_Debugging:
  - Contextual understanding of error relationships
  - Framework-specific debugging patterns
  - Best practice recommendations
  - Preventive architecture guidance
```

### Technology Comparison Research
```yaml
Comparison_Scenario: "Compare state management solutions for large React app"

Context7_Comparison_Strategy:
  frameworks_to_compare: 
    - "Zustand vs Redux Toolkit vs Jotai comparison"
    - "React state management performance benchmarks"
    - "Large scale React application state architecture"
    
  evaluation_criteria:
    - Performance implications for large datasets
    - Developer experience and learning curve
    - TypeScript integration quality
    - Testing strategies for each solution
    - Migration complexity from existing solutions
    
  decision_framework:
    technical_requirements: "Bundle size, performance, complexity"
    team_considerations: "Learning curve, maintenance overhead"
    project_fit: "Architecture alignment, scalability needs"
    
Context7_Research_Advantage:
  - Nuanced understanding of trade-offs
  - Current community consensus and trends
  - Real-world implementation experiences
  - Performance data and benchmarks
```

---

## 🚨 MANDATORY: Playwright MCP-First Testing Protocol

### CRITICAL RULE: AI-Powered Test Generation
**Trigger**: ANY frontend testing, component validation, or user workflow testing
**Required MCP Integration**:
1. **Use Playwright MCP** for natural language test scenario conversion
2. **Generate Comprehensive Tests** from user stories and acceptance criteria
3. **Leverage AI Exploration** for discovering edge cases and user paths
4. **Ensure Accessibility Compliance** through automated accessibility testing

### Playwright MCP Testing Categories

#### 1. Component Testing with AI Generation
```typescript
// Natural language to test conversion example
// Input: "User should be able to create a workspace and invite team members"
// Playwright MCP generates comprehensive test suite

// Generated test structure:
describe('Workspace Management Workflow', () => {
  test('creates workspace with valid data and invites team members', async ({ page }) => {
    // MCP-generated: Navigation and form interaction
    await page.goto('/dashboard');
    await page.click('[data-testid=create-workspace-button]');
    
    // MCP-generated: Form validation and submission
    await page.fill('[data-testid=workspace-name]', 'Test Workspace');
    await page.selectOption('[data-testid=workspace-plan]', 'pro');
    await page.click('[data-testid=create-workspace-submit]');
    
    // MCP-generated: Verification of successful creation
    await expect(page.locator('h1')).toContainText('Test Workspace');
    await expect(page).toHaveURL(/\/workspaces\/[\w-]+$/);
    
    // MCP-generated: Team member invitation flow
    await page.click('[data-testid=invite-member-button]');
    await page.fill('[data-testid=member-email]', 'colleague@example.com');
    await page.selectOption('[data-testid=member-role]', 'admin');
    await page.click('[data-testid=send-invitation]');
    
    // MCP-generated: Invitation confirmation
    await expect(page.locator('[data-testid=success-message]'))
      .toContainText('Invitation sent to colleague@example.com');
  });
  
  test('validates required fields and handles errors gracefully', async ({ page }) => {
    // MCP-generated: Error scenario testing
    await page.goto('/workspaces/new');
    await page.click('[data-testid=create-workspace-submit]');
    
    // MCP-generated: Validation error checks
    await expect(page.locator('[data-testid=name-error]'))
      .toContainText('Workspace name is required');
      
    // MCP-generated: Edge case testing
    await page.fill('[data-testid=workspace-name]', 'a'); // Too short
    await page.click('[data-testid=create-workspace-submit]');
    
    await expect(page.locator('[data-testid=name-error]'))
      .toContainText('Workspace name must be at least 3 characters');
  });
});
```

#### 2. Accessibility-First Testing Integration
```typescript
// MCP-generated accessibility test suite
import AxeBuilder from '@axe-core/playwright';

describe('Accessibility Compliance', () => {
  test('workspace dashboard meets WCAG 2.1 AA standards', async ({ page }) => {
    await page.goto('/dashboard');
    
    // MCP-generated: Comprehensive accessibility audit
    const accessibilityScanResults = await new AxeBuilder({ page })
      .withTags(['wcag2a', 'wcag2aa', 'wcag21aa'])
      .exclude('.third-party-widget') // Exclude external components
      .analyze();
    
    expect(accessibilityScanResults.violations).toEqual([]);
  });

  test('keyboard navigation works throughout application', async ({ page }) => {
    await page.goto('/dashboard');
    
    // MCP-generated: Comprehensive keyboard navigation test
    const focusableElements = [
      'button',
      'a[href]',
      'input:not([disabled])',
      'select:not([disabled])',
      'textarea:not([disabled])',
      '[tabindex]:not([tabindex="-1"])'
    ];
    
    // Test tab navigation order
    let currentIndex = -1;
    while (currentIndex < 20) { // Test first 20 tabbable elements
      await page.keyboard.press('Tab');
      currentIndex++;
      
      const focusedElement = await page.evaluate(() => {
        const el = document.activeElement;
        return {
          tagName: el?.tagName,
          type: el?.type,
          role: el?.getAttribute('role'),
          ariaLabel: el?.getAttribute('aria-label'),
          textContent: el?.textContent?.trim().substring(0, 50)
        };
      });
      
      // Verify element has accessible name
      const hasAccessibleName = focusedElement.ariaLabel || 
                               focusedElement.textContent ||
                               focusedElement.type === 'submit';
      expect(hasAccessibleName).toBeTruthy();
    }
  });

  test('screen reader compatibility with semantic structure', async ({ page }) => {
    await page.goto('/workspaces');
    
    // MCP-generated: Semantic structure validation
    const headings = await page.locator('h1, h2, h3, h4, h5, h6').all();
    const headingLevels = await Promise.all(
      headings.map(h => h.evaluate(el => parseInt(el.tagName.charAt(1))))
    );
    
    // Verify logical heading hierarchy
    for (let i = 1; i < headingLevels.length; i++) {
      const levelDiff = headingLevels[i] - headingLevels[i - 1];
      expect(levelDiff).toBeLessThanOrEqual(1); // No skipped heading levels
    }
    
    // MCP-generated: ARIA labels and landmarks validation
    const landmarks = await page.locator('[role="main"], [role="navigation"], [role="banner"], [role="contentinfo"]').count();
    expect(landmarks).toBeGreaterThan(0); // Ensure semantic landmarks exist
  });
});
```

#### 3. AI-Powered Exploratory Testing
```typescript
// MCP-generated exploratory testing scenarios
describe('Exploratory User Journey Testing', () => {
  test('discovers and tests critical user paths', async ({ page, context }) => {
    // MCP-generated: Real user behavior simulation
    const userScenarios = [
      'new_user_onboarding',
      'power_user_workflow',
      'error_recovery_flow',
      'mobile_responsive_usage'
    ];
    
    for (const scenario of userScenarios) {
      // MCP generates scenario-specific test logic
      await testUserScenario(page, scenario);
    }
  });

  async function testUserScenario(page: Page, scenario: string) {
    switch (scenario) {
      case 'new_user_onboarding':
        // MCP-generated: Complete onboarding flow testing
        await simulateNewUserJourney(page);
        break;
        
      case 'power_user_workflow':
        // MCP-generated: Advanced feature usage patterns
        await simulatePowerUserWorkflow(page);
        break;
        
      case 'error_recovery_flow':
        // MCP-generated: Error handling and recovery testing
        await simulateErrorScenarios(page);
        break;
        
      case 'mobile_responsive_usage':
        // MCP-generated: Mobile-specific interaction patterns
        await simulateMobileUsage(page);
        break;
    }
  }
});
```

#### 4. Performance Testing Integration
```typescript
// MCP-enhanced performance testing
describe('Performance and Core Web Vitals', () => {
  test('measures and validates Core Web Vitals', async ({ page }) => {
    // MCP-generated: Comprehensive performance measurement
    const performanceMetrics = await page.evaluate(() => {
      return new Promise((resolve) => {
        const metrics = {
          fcp: 0,
          lcp: 0,
          cls: 0,
          fid: 0,
          ttfb: 0
        };
        
        // First Contentful Paint
        new PerformanceObserver((list) => {
          const entries = list.getEntries();
          const fcpEntry = entries.find(entry => entry.name === 'first-contentful-paint');
          if (fcpEntry) metrics.fcp = fcpEntry.startTime;
        }).observe({ entryTypes: ['paint'] });
        
        // Largest Contentful Paint
        new PerformanceObserver((list) => {
          const entries = list.getEntries();
          const lastEntry = entries[entries.length - 1];
          metrics.lcp = lastEntry.startTime;
        }).observe({ entryTypes: ['largest-contentful-paint'] });
        
        // Cumulative Layout Shift
        let clsValue = 0;
        new PerformanceObserver((list) => {
          for (const entry of list.getEntries()) {
            if (!entry.hadRecentInput) {
              clsValue += entry.value;
            }
          }
          metrics.cls = clsValue;
        }).observe({ entryTypes: ['layout-shift'] });
        
        // Time to First Byte
        const navigationEntry = performance.getEntriesByType('navigation')[0] as PerformanceNavigationTiming;
        metrics.ttfb = navigationEntry.responseStart - navigationEntry.requestStart;
        
        setTimeout(() => resolve(metrics), 3000);
      });
    });
    
    // MCP-generated: Performance thresholds validation
    expect(performanceMetrics.fcp).toBeLessThan(1800); // FCP < 1.8s
    expect(performanceMetrics.lcp).toBeLessThan(2500); // LCP < 2.5s
    expect(performanceMetrics.cls).toBeLessThan(0.1);  // CLS < 0.1
    expect(performanceMetrics.ttfb).toBeLessThan(600); // TTFB < 600ms
  });
});
```

---

## Advanced Workflow Integration Patterns

### Multi-Tool Research Workflow
```typescript
// Integrated research workflow using multiple MCP tools
interface ResearchWorkflow {
  query: string;
  context: 'technical' | 'business' | 'competitive';
  depth: 'quick' | 'comprehensive' | 'exhaustive';
}

async function executeResearchWorkflow(workflow: ResearchWorkflow) {
  const results = {
    context7: null,
    webSearch: null,
    synthesis: null,
    confidence: 0
  };
  
  // Step 1: Context7 MCP primary research
  try {
    results.context7 = await queryContext7(workflow.query);
    results.confidence = evaluateContext7Results(results.context7);
  } catch (error) {
    console.warn('Context7 unavailable, falling back to web search');
  }
  
  // Step 2: Conditional web search supplementation
  if (results.confidence < 0.8 || workflow.depth === 'exhaustive') {
    results.webSearch = await performWebSearch(workflow.query);
  }
  
  // Step 3: Synthesis and validation
  results.synthesis = await synthesizeFindings(
    results.context7, 
    results.webSearch, 
    workflow.context
  );
  
  return results;
}

function evaluateContext7Results(results: any): number {
  // Evaluate completeness, accuracy, and relevance
  let score = 0;
  
  if (results?.codeExamples?.length > 0) score += 0.3;
  if (results?.frameworkSpecific) score += 0.3;
  if (results?.currentYear === 2024) score += 0.2;
  if (results?.bestPractices?.length > 0) score += 0.2;
  
  return score;
}
```

### Test Automation Integration
```typescript
// Playwright MCP + Context7 research integration for test generation
interface TestGenerationWorkflow {
  userStory: string;
  acceptanceCriteria: string[];
  components: string[];
  apiEndpoints: string[];
}

async function generateComprehensiveTestSuite(workflow: TestGenerationWorkflow) {
  // Step 1: Research testing patterns for components
  const testingPatterns = await queryContext7(
    `testing patterns for ${workflow.components.join(', ')} React components`
  );
  
  // Step 2: Generate component tests with Playwright MCP
  const componentTests = await generatePlaywrightTests({
    type: 'component',
    scenarios: workflow.acceptanceCriteria,
    patterns: testingPatterns
  });
  
  // Step 3: Generate E2E tests for user workflows
  const e2eTests = await generatePlaywrightTests({
    type: 'e2e',
    userStory: workflow.userStory,
    endpoints: workflow.apiEndpoints
  });
  
  // Step 4: Generate accessibility tests
  const a11yTests = await generateAccessibilityTests({
    components: workflow.components,
    userFlows: extractUserFlows(workflow.userStory)
  });
  
  return {
    componentTests,
    e2eTests,
    a11yTests,
    performanceTests: generatePerformanceTests(workflow)
  };
}
```

### Continuous Learning Integration
```typescript
// Self-improving research and testing patterns
interface LearningMetrics {
  researchAccuracy: number;
  testCoverage: number;
  falsePositiveRate: number;
  userSatisfaction: number;
}

class AdaptiveIntegrationSystem {
  private metrics: LearningMetrics;
  private patterns: Map<string, any> = new Map();
  
  async optimizeResearchStrategy(query: string, domain: string) {
    // Learn from past research effectiveness
    const historicalData = this.getHistoricalData(domain);
    
    if (historicalData.context7SuccessRate > 0.85) {
      // High confidence in Context7 for this domain
      return this.executeContext7First(query);
    } else if (historicalData.hybridApproachSuccessRate > 0.9) {
      // Hybrid approach works best
      return this.executeHybridResearch(query);
    }
    
    // Default to comprehensive approach
    return this.executeComprehensiveResearch(query);
  }
  
  async adaptTestGeneration(testResults: TestResult[]) {
    // Learn from test effectiveness
    const failurePatterns = this.analyzeTestFailures(testResults);
    
    // Update test generation patterns
    this.updateGenerationPatterns(failurePatterns);
    
    // Suggest improvements to test coverage
    return this.suggestCoverageImprovements(testResults);
  }
  
  private analyzeTestFailures(results: TestResult[]) {
    return results
      .filter(r => r.status === 'failed')
      .reduce((patterns, result) => {
        patterns[result.category] = (patterns[result.category] || 0) + 1;
        return patterns;
      }, {} as Record<string, number>);
  }
}
```

---

## Tool Configuration & Optimization

### Context7 MCP Configuration
```json
{
  "context7": {
    "queryOptimization": {
      "includeVersionNumbers": true,
      "prioritizeRecentContent": true,
      "frameworkSpecificResults": true,
      "codeExamplePreference": "complete"
    },
    "resultEvaluation": {
      "minimumRelevanceScore": 0.7,
      "preferredContentAge": "6 months",
      "requiredElementsForSuccess": [
        "code examples",
        "best practices", 
        "current patterns"
      ]
    },
    "fallbackStrategy": {
      "enableWebSearchFallback": true,
      "retryWithRefinedQuery": true,
      "notifyUserOfMethodUsed": true
    }
  }
}
```

### Playwright MCP Configuration
```json
{
  "playwright": {
    "testGeneration": {
      "defaultTestTypes": ["unit", "integration", "e2e", "accessibility"],
      "includePerformanceTests": true,
      "generateNegativeTests": true,
      "mobileTestingEnabled": true
    },
    "accessibilityTesting": {
      "wcagLevel": "AA",
      "includeColorContrast": true,
      "keyboardNavigationTesting": true,
      "screenReaderCompatibility": true
    },
    "performanceTesting": {
      "coreWebVitalsThresholds": {
        "FCP": 1800,
        "LCP": 2500,
        "CLS": 0.1,
        "FID": 100
      },
      "networkThrottling": true,
      "deviceEmulation": ["desktop", "tablet", "mobile"]
    }
  }
}
```

---

## Key Principles

### 1. Context7 MCP-First Research
- Always attempt Context7 before other research methods
- Evaluate results for completeness and technical accuracy  
- Use intelligent fallback to web search when needed
- Learn from research effectiveness to optimize strategies

### 2. Playwright MCP AI-Powered Testing
- Generate comprehensive test suites from natural language
- Ensure accessibility compliance in all testing
- Include performance validation in test generation
- Use exploratory testing to discover edge cases

### 3. Intelligent Tool Integration
- Combine multiple MCP tools for comprehensive workflows
- Adapt strategies based on domain and historical success
- Synthesize findings from multiple sources
- Continuously improve integration patterns

### 4. Quality Assurance Through Automation
- Automate accessibility and performance testing
- Generate tests that match user behavior patterns
- Include edge case and error scenario coverage
- Maintain high test coverage with efficient generation

### 5. Continuous Learning & Optimization
- Track tool effectiveness across different domains
- Adapt strategies based on success metrics
- Update patterns based on real-world results
- Optimize tool usage for maximum efficiency