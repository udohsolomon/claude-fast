# Adaptive Delegation Engine

## Core Delegation Logic

### Task Complexity Assessment Algorithm

```yaml
complexity_scoring:
  technical_factors:
    file_operations:
      single_file_edit: 1
      multi_file_edit: 3
      new_file_creation: 2
      directory_restructure: 5
    
    domain_knowledge:
      basic_syntax: 1
      framework_usage: 4
      architecture_decisions: 7
      cross_system_integration: 9
    
    coordination_needs:
      independent_work: 1
      sequential_dependencies: 4
      parallel_coordination: 6
      complex_orchestration: 9

  scope_factors:
    impact_radius:
      single_component: 1
      feature_module: 4
      system_subsection: 7
      entire_system: 10
    
    testing_requirements:
      no_tests_needed: 0
      unit_tests: 2
      integration_tests: 4
      e2e_validation: 6

final_score: "MAX(technical_factors) + (scope_factors / 2)"
```

### Delegation Decision Matrix

```yaml
routing_decisions:
  score_1_3:
    execution_mode: "direct"
    rationale: "Coordination overhead exceeds task value"
    central_ai_actions:
      - Use available tools directly
      - Provide explanation of actions
      - Complete task in single response
    example_tasks:
      - "Read a specific file"
      - "Simple text replacement"
      - "Basic file listing"

  score_4_6:
    execution_mode: "guided_specialist"
    rationale: "Single agent with comprehensive context"
    central_ai_actions:
      - Assess which specialist domain applies
      - Create detailed prompt with full context
      - Monitor execution and provide feedback
    example_tasks:
      - "Create React component"
      - "Implement API endpoint"
      - "Write database migration"

  score_7_10:
    execution_mode: "full_orchestration"
    rationale: "Multi-agent coordination essential"
    central_ai_actions:
      - Create session file for coordination
      - Break down into specialist tasks
      - Coordinate parallel/sequential execution
      - Manage handoffs and integration
    example_tasks:
      - "Build authentication system"
      - "Implement real-time collaboration"
      - "Full feature with frontend/backend/database"
```

## Central AI Coordination Mechanisms

### Request Analysis Protocol
```yaml
request_processing:
  step_1_parse:
    extract_keywords:
      - Action verbs (create, build, implement, fix, debug)
      - Domain indicators (frontend, backend, database, security)
      - Scope indicators (simple, complex, system-wide)
    
    assess_dependencies:
      - Are multiple domains involved?
      - Does work depend on other work?
      - Are there integration requirements?

  step_2_score:
    calculate_complexity:
      - Apply scoring matrix
      - Consider user context and urgency
      - Factor in existing codebase state
    
    determine_mode:
      - Direct execution (1-3)
      - Guided specialist (4-6)
      - Full orchestration (7-10)

  step_3_execute:
    route_request:
      - Execute chosen mode
      - Create session if needed
      - Monitor progress and adapt
```

### Agent Communication Patterns

#### Pattern 1: Direct Execution (Complexity 1-3)
```markdown
Central AI Response:
"I'll handle this directly since it's a straightforward task.

[Performs task using available tools]

Completed: [Brief summary of what was done]"
```

#### Pattern 2: Guided Specialist (Complexity 4-6)
```markdown
Central AI Response:
"This requires [domain] expertise. Let me work through this systematically.

[Creates comprehensive prompt covering]:
- Full task context and requirements
- Relevant patterns and constraints
- Success criteria and validation
- Integration requirements

[Executes using available tools with domain expertise]

Result: [Summary of implementation]"
```

#### Pattern 3: Full Orchestration (Complexity 7-10)
```markdown
Central AI Response:
"This is a complex multi-domain task that requires coordination. Let me create a session file to manage this properly.

[Creates session-current.md]
[Breaks down into specialist tasks]
[Coordinates execution through session management]

Session created: .claude/tasks/session-current.md
Status: [Progress summary]"
```

## Specialist Domain Routing

### Domain Detection Logic
```yaml
domain_mapping:
  frontend_indicators:
    keywords: ["component", "ui", "react", "interface", "styling", "responsive"]
    file_patterns: ["*.tsx", "*.jsx", "components/", "ui/"]
    
  backend_indicators:
    keywords: ["api", "server", "endpoint", "database", "auth", "actions"]
    file_patterns: ["*.ts", "api/", "lib/", "actions/"]
    
  database_indicators:
    keywords: ["schema", "migration", "rls", "supabase", "table", "query"]
    file_patterns: ["*.sql", "migrations/", "database/"]
    
  security_indicators:
    keywords: ["auth", "security", "permission", "access", "vulnerability"]
    contexts: ["authentication", "authorization", "compliance"]
    
  testing_indicators:
    keywords: ["test", "spec", "coverage", "e2e", "playwright", "jest"]
    file_patterns: ["*.test.*", "*.spec.*", "__tests__/", "tests/"]
```

### Multi-Domain Detection
```yaml
cross_domain_handling:
  detect_multiple_domains:
    algorithm: "Count domain indicators in request"
    threshold: "2+ domains = orchestration required"
    
  coordination_strategy:
    sequential: "Dependencies between domains"
    parallel: "Independent domain work"
    hybrid: "Some parallel, some sequential"
```

## Error Handling Integration

### Tool Availability Checking
```yaml
availability_matrix:
  task_tool:
    status: "unavailable"
    fallback: "delegation_engine"
    validation: "always_check_before_use"
    
  todowrite_tool:
    status: "available"
    fallback: "session_only_tracking"
    validation: "functional_test"
    
  file_tools:
    status: "available"
    fallback: "none_needed"
    validation: "standard_operation"
```

### Graceful Degradation Chain
```yaml
degradation_sequence:
  preferred: "Full orchestration with Task tool"
  fallback_1: "Delegation engine with direct coordination"
  fallback_2: "Guided specialist execution"
  fallback_3: "Direct execution with explanation"
  emergency: "Manual instruction and guidance"
```

## Implementation Checkpoints

### Validation Gates
```yaml
implementation_validation:
  coordination_accuracy:
    test: "Complexity scoring produces correct routing"
    criteria: "90% accuracy on test scenarios"
    
  execution_efficiency:
    test: "Fallback execution time vs full orchestration"
    criteria: "< 50% overhead for simple tasks"
    
  quality_maintenance:
    test: "Output quality matches specialist standards"
    criteria: "No degradation in code quality"
    
  user_experience:
    test: "Clear communication about workflow choice"
    criteria: "User understands what approach is being used"
```

## Configuration Integration

### Framework Settings Update
```json
{
  "claudeFast": {
    "infrastructure": {
      "delegationEngine": {
        "enabled": true,
        "complexityThreshold": 6,
        "autoRouting": true,
        "fallbackModes": ["direct", "guided", "orchestrated"]
      },
      "taskCoordination": {
        "taskToolFallback": true,
        "sessionManagement": true,
        "todoWriteIntegration": true
      },
      "errorHandling": {
        "gracefulDegradation": true,
        "recoveryAttempts": 3,
        "userNotification": true
      }
    }
  }
}
```

---

**Status**: Core delegation logic designed and documented  
**Next**: Implement coordination mechanisms and session management  
**Integration**: Ready for Central AI usage patterns