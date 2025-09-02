# Central AI Coordination Mechanisms

## Primary Coordination Interface

### Request Processing Pipeline
```yaml
coordination_pipeline:
  input_analysis:
    1. parse_request: "Extract action verbs, domain keywords, scope indicators"
    2. assess_complexity: "Apply scoring matrix from delegation-engine.md"
    3. determine_routing: "Select execution mode based on complexity"
    4. validate_tools: "Check availability of required coordination tools"

  execution_routing:
    direct_mode:
      trigger: "complexity <= 3 AND single_domain"
      process: "Execute using available tools with explanation"
      
    guided_mode:
      trigger: "complexity 4-6 AND clear_specialist_match"
      process: "Create comprehensive prompt and execute with domain expertise"
      
    orchestration_mode:
      trigger: "complexity >= 7 OR multi_domain OR parallel_work_needed"
      process: "Create session file and coordinate specialist execution"
```

## Coordination State Management

### Framework State Tracking
```yaml
state_management:
  current_mode:
    options: ["direct", "guided", "orchestration", "fallback"]
    persistence: "in-memory during session"
    
  tool_availability:
    task_tool: false
    todowrite_tool: true
    file_tools: true
    coordination_tools: true
    
  session_state:
    active_session: "null | session-current.md"
    pending_tasks: "todowrite_sync"
    coordination_queue: "agent_assignments"
```

### Dynamic Mode Switching
```yaml
mode_adaptation:
  escalation_triggers:
    complexity_increase: "Task reveals additional scope during execution"
    tool_failure: "Required tool becomes unavailable"
    quality_gate_failure: "Implementation doesn't meet standards"
    
  de_escalation_triggers:
    scope_reduction: "User clarifies simpler requirements"
    tool_restoration: "Missing tools become available"
    completion_acceleration: "Time constraints require faster execution"
```

## Agent Communication Protocols

### Specialist Interaction Patterns

#### Pattern A: Direct Tool Usage (Complexity 1-3)
```markdown
Implementation:
1. Central AI assesses request as simple
2. Uses available tools (Read, Edit, Write, Bash, etc.) directly
3. Provides clear explanation of actions taken
4. Completes task in single coordinated response

Example Flow:
User: "Show me the contents of package.json"
Central AI: [Uses Read tool] → Returns file contents directly
```

#### Pattern B: Guided Implementation (Complexity 4-6)
```markdown
Implementation:
1. Central AI identifies domain specialist needed
2. Creates comprehensive implementation plan
3. Executes using domain expertise and available tools
4. Validates results against quality standards

Example Flow:
User: "Create a login form component"
Central AI: 
  - Assesses as frontend work (complexity 5)
  - Checks existing component patterns
  - Implements using React/UI patterns
  - Validates component integration
```

#### Pattern C: Session Orchestration (Complexity 7-10)
```markdown
Implementation:
1. Central AI creates session-current.md
2. Breaks down into specialist tasks
3. Coordinates execution through session updates
4. Manages handoffs and integration points
5. Archives session when complete

Example Flow:
User: "Build a complete user management system"
Central AI:
  - Creates session file
  - Plans database, backend, frontend work
  - Coordinates specialists through session
  - Manages integration and testing
```

## Coordination Decision Engine

### Request Classification System
```yaml
classification_rules:
  action_type:
    create: "New implementation required"
    modify: "Existing code changes"
    debug: "Problem investigation needed"
    analyze: "Understanding and research required"
    
  domain_detection:
    single_domain:
      frontend: ["ui", "component", "react", "styling"]
      backend: ["api", "server", "endpoint", "action"]
      database: ["schema", "table", "query", "migration"]
      
    multi_domain:
      full_stack: ["user system", "feature", "integration"]
      cross_cutting: ["security", "performance", "testing"]

  complexity_indicators:
    simple: ["read", "show", "list", "find", "basic edit"]
    moderate: ["create component", "add endpoint", "write function"]
    complex: ["build system", "integrate", "architecture", "refactor"]
```

### Execution Strategy Selection
```yaml
strategy_selection:
  direct_execution:
    conditions:
      - complexity_score <= 3
      - single_tool_sufficient
      - no_specialist_knowledge_required
    
    implementation:
      - Use Read, Write, Edit, Bash tools directly
      - Apply basic domain knowledge
      - Provide clear action explanations
      
  guided_implementation:
    conditions:
      - complexity_score 4-6
      - single_domain_focus
      - specialist_knowledge_helpful
    
    implementation:
      - Load relevant patterns from .claude/context/rules/
      - Apply domain expertise to tool usage
      - Follow established codebase conventions
      - Validate against quality standards
      
  orchestrated_coordination:
    conditions:
      - complexity_score >= 7
      - multi_domain_requirements
      - coordination_dependencies_exist
    
    implementation:
      - Create session-current.md for coordination
      - Break down into specialist tasks
      - Use TodoWrite for progress tracking
      - Coordinate through session file updates
```

## Session-Free Coordination

### Lightweight Coordination Protocol
For moderate complexity tasks that don't require full session orchestration:

```yaml
lightweight_coordination:
  specialist_emulation:
    frontend_mode:
      context_loading:
        - Load: nextjs-react-patterns.md
        - Load: ui-styling-patterns.md
        - Load: forms-state-patterns.md
      
      implementation_approach:
        - Follow React component patterns
        - Apply Shadcn UI conventions
        - Validate TypeScript integration
        
    backend_mode:
      context_loading:
        - Load: api-auth-patterns.md
        - Load: supabase-database-patterns.md
      
      implementation_approach:
        - Follow server action patterns
        - Apply security best practices
        - Validate database integration
        
    database_mode:
      context_loading:
        - Load: supabase-database-patterns.md
      
      implementation_approach:
        - Follow RLS policy patterns
        - Apply migration best practices
        - Validate security requirements
```

## Quality Assurance Integration

### Quality Gate Implementation
```yaml
quality_gates:
  pre_execution:
    validations:
      - Request clarity and completeness
      - Tool availability verification
      - Pattern availability for domain work
      - Codebase state assessment
      
  during_execution:
    checkpoints:
      - Code quality standards maintained
      - Security practices followed
      - Performance considerations applied
      - Testing requirements met
      
  post_execution:
    verification:
      - Success criteria met
      - Integration points validated
      - Documentation updated if needed
      - Follow-up items identified
```

### Escalation Protocols
```yaml
escalation_rules:
  quality_failure:
    trigger: "Implementation doesn't meet standards"
    action: "Escalate to orchestration mode"
    
  scope_expansion:
    trigger: "Task reveals additional complexity"
    action: "Re-assess complexity and re-route"
    
  tool_limitation:
    trigger: "Available tools insufficient"
    action: "Create session for specialist coordination"
    
  user_clarification_needed:
    trigger: "Ambiguous requirements"
    action: "Request clarification before proceeding"
```

## Performance Optimization

### Context Loading Strategy
```yaml
context_optimization:
  on_demand_loading:
    - Load patterns only when domain detected
    - Cache frequently used patterns
    - Minimize token usage for simple tasks
    
  smart_preloading:
    - Predict likely patterns based on request
    - Load complementary patterns for complex tasks
    - Balance context richness vs performance
    
  context_recycling:
    - Reuse loaded patterns across related tasks
    - Maintain pattern cache during session
    - Clear cache when switching domains significantly
```

### Execution Efficiency
```yaml
efficiency_measures:
  batch_operations:
    - Group related tool calls in single response
    - Minimize context switching between operations
    - Optimize file access patterns
    
  parallel_execution:
    - Use parallel tool calls when possible
    - Coordinate independent operations simultaneously
    - Reduce total execution time
    
  feedback_loops:
    - Monitor execution success rates
    - Adapt routing decisions based on outcomes
    - Continuously optimize coordination patterns
```

---

**Implementation Status**: Core coordination mechanisms designed  
**Integration Points**: Delegation engine, session management, TodoWrite  
**Ready For**: Session management infrastructure implementation