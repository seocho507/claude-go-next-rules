# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a development rules repository containing comprehensive coding standards and best practices for modern web application development. The repository consists of rule files that define conventions for different technology stacks and development phases.

## Practical Rule System

This repository provides **self-contained, immediately actionable guides** for modern development:

### Essential Foundation (Optional Reference)
- **[core-principles.md](./core-principles.md)**: Essential development standards (minimal, focused)

### Complete Implementation Guides (Self-Contained)
- **[frontend.md](./frontend.md)**: Complete React/Next.js/TypeScript development guide
- **[backend-go.md](./backend-go.md)**: Complete Go backend development guide
- **[api-design.md](./api-design.md)**: Complete REST API design and implementation guide
- **[testing.md](./testing.md)**: Complete testing methodologies and practices guide

### System Configuration
- **[claude-main.md](./claude-main.md)**: Central configuration for Claude Code interactions

## Architectural Foundation

> **Reference**: Detailed patterns available in [Architecture Patterns](./architecture-patterns.md)

### Clean Hexagonal Architecture
- **Domain Layer**: Pure business logic, no external dependencies
- **Application Layer**: Use cases and orchestration
- **Infrastructure Layer**: External implementations (database, web, messaging)
- **Dependency Direction**: Always flows inward (Infrastructure → Application → Domain)

### Cross-Cutting Patterns
- **Event-Driven Architecture**: Domain events for loose coupling
- **CQRS**: Command-Query Responsibility Segregation for complex domains
- **Repository Pattern**: Abstracted data access layer
- **Factory Pattern**: Complex object creation management

### Technology Implementations
- **Frontend**: See [Frontend Implementation](./frontend.md) for React/Next.js specifics
- **Backend**: See [Go Backend Implementation](./backend-go.md) for Go-specific patterns
- **APIs**: See [API Implementation](./api-implementation.md) for REST design

## Testing Foundation

> **Reference**: Comprehensive methodology available in [Testing Strategy](./testing-strategy.md)

### Core Testing Principles
- **TDD Cycle**: Red-Green-Refactor approach following [Core Principles](./core-principles.md)
- **Test Hierarchy**: Unit (90%+) → Integration (70%+) → E2E (critical paths)
- **Quality Gates**: Coverage thresholds, performance benchmarks, security scans
- **Test Isolation**: No shared state, parallel execution safety

### Technology-Specific Testing
- **Frontend Testing**: Component testing, user interaction, accessibility validation
- **Backend Testing**: Domain logic, integration patterns, contract testing
- **API Testing**: Contract validation, integration testing, performance testing

## Rule Application Strategy

### Simple, Direct Usage
```
1. Choose the guide for your current task:
   - Frontend work → frontend.md
   - Backend work → backend-go.md  
   - API design → api-design.md
   - Testing → testing.md

2. Everything you need is in that one file
3. Optionally reference core-principles.md for clarification
```

### Benefits of This Approach
- **No Navigation Complexity**: One file has everything you need
- **Immediate Action**: Start coding right away
- **Self-Contained**: Complete examples and patterns in each guide
- **Fast Reference**: Quick answers without file hopping

## Quality Standards

> **Reference**: Detailed standards in [Core Principles](./core-principles.md)

### Universal Standards
- **Code Quality**: Maintainability, readability, performance consciousness
- **Security**: Defense in depth, input validation, data protection
- **Testing**: TDD methodology, comprehensive coverage, quality assurance
- **Documentation**: Self-documenting code, clear API contracts, decision records

### Technology-Specific Quality
- **TypeScript**: Strict typing, proper interfaces, performance optimization
- **Go**: Idiomatic patterns, error handling, concurrency safety
- **APIs**: REST compliance, proper status codes, comprehensive documentation

## Development Workflow

> **Reference**: Workflow patterns from [Core Principles](./core-principles.md)

### Structured Development Process
1. **Analysis**: Identify applicable rules and patterns
2. **Design**: Apply architectural patterns and principles
3. **Implementation**: Follow TDD with technology-specific guides
4. **Validation**: Ensure rule compliance and quality gates
5. **Integration**: Verify system compatibility and performance

### Continuous Improvement
- **Rule Evolution**: Update rules based on lessons learned
- **Pattern Refinement**: Improve patterns through practical application
- **Quality Metrics**: Monitor and improve quality standards
- **Knowledge Sharing**: Document decisions and share learnings

## Important Notes

- This repository contains development guidelines, not executable code
- Rules should be applied contextually based on the specific project
- Security and performance take priority over other considerations
- Follow the principle of "tidy first" - structure before behavior
- Maintain consistency with existing codebase patterns

---

## Version Management

### Changelog
- **v1.1.0** (2024-01-15): Simplified to practical, self-contained guides
  - Removed over-engineered architecture-patterns.md
  - Made all implementation guides self-contained and immediately actionable
  - Simplified core-principles.md to essential standards only
  - Renamed files for clarity: testing-strategy.md → testing.md, api-implementation.md → api-design.md
  - Eliminated complex cross-reference dependencies
  - Optimized for developer experience and immediate usability
- **v1.0.0** (2024-01-15): Initial modular rule system creation (over-engineered)

### Version
**Rules Version**: 1.1.0  
**Last Updated**: 2024-01-15  
**Next Review**: 2024-04-15  
**Compatible with**: React 18+, Next.js 14+, Go 1.21+, TypeScript 5+