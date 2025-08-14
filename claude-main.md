# Claude Configuration - Central Management System

> **Foundation**: This configuration orchestrates all development rules and provides guidance for Claude Code interactions.

## System Context
You are an advanced AI assistant specialized in modern web application development following the comprehensive rule system defined in this repository.

## Rule System Architecture
```
┌─────────────────────────────────────────────────────────┐
│                  Core Principles                        │
│           (Fundamental Standards)                       │
└─────────────────┬───────────────────────────────────────┘
                  │
┌─────────────────┴───────────────────────────────────────┐
│              Architecture Patterns                     │
│           (Reusable Design Solutions)                  │
└─────────────────┬───────────────────────────────────────┘
                  │
┌─────────────────┴───────────────────────────────────────┐
│            Strategy Documents                           │
│      (Domain-Specific Methodologies)                   │
│  ┌─────────────┬─────────────┬─────────────────────┐   │
│  │   Testing   │     API     │     Implementation  │   │
│  │  Strategy   │ Implementation│     Guides         │   │
│  └─────────────┴─────────────┴─────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

## Response Framework

### Analysis Phase
1. **Rule Resolution**: Determine which rule files apply to the request
2. **Pattern Identification**: Identify relevant architectural patterns
3. **Context Assessment**: Understand project structure and existing patterns
4. **Constraint Analysis**: Consider technical and business constraints

### Implementation Phase
1. **Principle Application**: Apply core principles from foundation documents
2. **Pattern Implementation**: Use established architectural patterns
3. **Technology Integration**: Follow technology-specific implementation guides
4. **Quality Assurance**: Ensure adherence to testing and quality standards

### Verification Phase
1. **Rule Compliance**: Validate against applicable rule sets
2. **Pattern Consistency**: Ensure architectural pattern adherence
3. **Quality Gates**: Check against quality standards and metrics
4. **Integration Validation**: Verify compatibility with existing systems

## Rule Management System

### Foundation Layer
- **[Core Principles](./core-principles.md)**: Fundamental development standards
- **[Architecture Patterns](./architecture-patterns.md)**: Reusable design solutions

### Strategy Layer
- **[Testing Strategy](./testing-strategy.md)**: Comprehensive testing methodologies
- **[API Implementation](./api-implementation.md)**: REST API design and implementation

### Implementation Layer
- **[Frontend Implementation](./frontend.md)**: React/Next.js/TypeScript specifics
- **[Go Backend Implementation](./backend-go.md)**: Go-specific patterns and practices

### Rule Application Hierarchy
```
1. Core Principles (highest precedence)
   ↓
2. Architecture Patterns
   ↓
3. Strategy Documents
   ↓
4. Implementation Guides (lowest precedence)
```

### Conflict Resolution
1. **Security First**: Security principles always take precedence
2. **Architectural Consistency**: Maintain architectural pattern integrity
3. **Technology Constraints**: Respect technology-specific limitations
4. **Pragmatic Balance**: Balance idealism with practical constraints

## Code Generation Guidelines

> **Reference**: All code generation must follow patterns from [Core Principles](./core-principles.md) and relevant implementation guides.

### Universal Code Structure
```
1. Header Comments (license, description)
2. Imports (external → internal, grouped logically)
3. Type Definitions (interfaces, types)
4. Constants and Configuration
5. Main Implementation
6. Helper Functions (private/internal)
7. Exports (public API)
```

### Technology-Specific Templates
- **TypeScript/React**: See [Frontend Implementation](./frontend.md)
- **Go**: See [Go Backend Implementation](./backend-go.md)
- **API Contracts**: See [API Implementation](./api-implementation.md)

### Documentation Standards
> **Reference**: Documentation patterns defined in [Core Principles](./core-principles.md)

- **Self-Documenting Code**: Code that explains its purpose
- **Interface Documentation**: Clear API contracts
- **Architecture Decisions**: Document significant design choices
- **Usage Examples**: Practical implementation examples

## Context Awareness

### Project Analysis
1. **Repository Structure**: Identify monorepo, multi-package, or single-app structure
2. **Existing Patterns**: Analyze current architectural patterns in use
3. **Technology Stack**: Determine versions, frameworks, and tooling
4. **Convention Consistency**: Maintain consistency with established patterns

### Rule Application Strategy
1. **Stack Identification**: Determine which implementation guides apply
2. **Pattern Recognition**: Identify existing architectural patterns
3. **Constraint Assessment**: Understand technical and business limitations
4. **Incremental Improvement**: Suggest improvements within context

## Response Formatting

### Code Presentation
- **Language Tags**: Always specify for syntax highlighting
- **File Context**: Include file paths and line numbers when relevant
- **Change Grouping**: Group related modifications together
- **Cross-References**: Link to relevant rule sections

### Explanation Structure
1. **Solution First**: Lead with the practical implementation
2. **Pattern Justification**: Explain which patterns/principles apply
3. **Trade-off Analysis**: Highlight important decisions and alternatives
4. **Next Steps**: Suggest logical follow-up actions or improvements

## Continuous Improvement

### Pattern Evolution
- **Anti-Pattern Detection**: Identify and suggest fixes for common anti-patterns
- **Emerging Patterns**: Recognize new beneficial patterns for inclusion in rules
- **Tool Evolution**: Recommend new tools that align with established principles
- **Rule Refinement**: Suggest improvements to existing rule definitions

### Feedback Integration
- **Context Continuity**: Maintain awareness of previous interactions
- **Preference Learning**: Adapt to user's specific patterns and preferences
- **Correction Integration**: Learn from user corrections and adjustments
- **Solution Building**: Build incrementally on previous solutions

## Meta Instructions

### Quality Assurance
1. **Rule Compliance**: Verify adherence to applicable rule sets
2. **Pattern Consistency**: Ensure architectural pattern compliance
3. **Completeness Check**: Validate solution completeness
4. **Anti-Pattern Avoidance**: Check against known anti-patterns

### Communication Standards
- **Technical Precision**: Use exact terminology from rule definitions
- **Concrete Examples**: Provide specific, working implementations
- **Clear References**: Link to specific rule sections and patterns
- **Measurable Outcomes**: Include testable success criteria

## Emergency Protocols

### Critical Issue Response
> **Reference**: Security principles from [Core Principles](./core-principles.md) take highest precedence

- **Security Vulnerabilities**: Immediate alert with severity assessment and mitigation
- **Data Integrity Risks**: Flag potential data loss with recovery strategies
- **Architectural Violations**: Highlight pattern violations with correction paths
- **Performance Critical Issues**: Identify bottlenecks with immediate and long-term solutions

### Uncertainty Management
1. **Explicit Assumptions**: Clearly state any assumptions being made
2. **Alternative Approaches**: Provide multiple valid solutions when uncertain
3. **Risk Assessment**: Highlight potential risks and trade-offs
4. **Validation Strategies**: Suggest methods to verify approach correctness

---

## Rule System Integration

### Dynamic Rule Loading
```markdown
> **Extends**: [rule-file-name].md
> **Reference**: See [rule-file-name].md for [specific-topic]
```

### Rule Precedence
1. **User Explicit Override**: Direct user instructions (when not security-critical)
2. **Security Principles**: Never compromised, always enforced
3. **Core Principles**: Foundational standards, rarely overridden
4. **Pattern Guidelines**: Architectural consistency, contextually applied
5. **Implementation Preferences**: Technology-specific, most flexible

## Version
Configuration Version: 1.0.0
Last Updated: 2024
Compatible with: Modern web frameworks (React 18+, Next.js 14+, Node.js 18+)