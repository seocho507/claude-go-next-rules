# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a development rules repository containing comprehensive coding standards and best practices for modern web application development. The repository consists of rule files that define conventions for different technology stacks and development phases.

## Modular Rule System

This repository follows a hierarchical, modular architecture designed for high cohesion within each module and low coupling between modules:

### Foundation Layer (Core Abstractions)
- **[core-principles.md](./core-principles.md)**: Fundamental development principles that apply across all technology stacks
- **[architecture-patterns.md](./architecture-patterns.md)**: Reusable architectural patterns and design solutions

### Strategy Layer (Domain-Specific Methodologies)
- **[testing-strategy.md](./testing-strategy.md)**: Comprehensive testing methodologies and quality assurance
- **[api-implementation.md](./api-implementation.md)**: REST API design, implementation, and documentation standards

### Implementation Layer (Technology-Specific Guides)
- **[frontend.md](./frontend.md)**: React 18+, Next.js 14+, TypeScript implementation guide
- **[backend-go.md](./backend-go.md)**: Go 1.21+ backend implementation with Clean Architecture

### Configuration Layer (System Management)
- **[claude-main.md](./claude-main.md)**: Central configuration and rule orchestration system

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

### Hierarchical Application
```
1. Apply Core Principles (foundational standards)
   ↓
2. Select Architecture Patterns (design solutions)
   ↓
3. Follow Strategy Documents (domain methodologies)
   ↓
4. Implement Technology Guides (specific implementations)
```

### Context-Driven Selection
- **New Projects**: Start with [Core Principles](./core-principles.md) and [Architecture Patterns](./architecture-patterns.md)
- **Frontend Development**: [Core Principles](./core-principles.md) → [Architecture Patterns](./architecture-patterns.md) → [Frontend Implementation](./frontend.md)
- **Backend Development**: [Core Principles](./core-principles.md) → [Architecture Patterns](./architecture-patterns.md) → [Go Backend Implementation](./backend-go.md)
- **API Development**: [Core Principles](./core-principles.md) → [Architecture Patterns](./architecture-patterns.md) → [API Implementation](./api-implementation.md)
- **Testing Implementation**: [Core Principles](./core-principles.md) → [Testing Strategy](./testing-strategy.md) → Technology-specific guides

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
- **v1.0.0** (2024-01-15): Initial modular rule system creation
  - Established hierarchical modular architecture with high cohesion, low coupling
  - Created foundation layer: core-principles.md and architecture-patterns.md
  - Developed strategy layer: testing-strategy.md and api-implementation.md
  - Restructured implementation guides: frontend.md and backend-go.md
  - Redesigned claude-main.md as central orchestration system
  - Implemented cross-reference system with clear dependency hierarchy
  - Eliminated content duplication through modular design

### Version
**Rules Version**: 1.0.0  
**Last Updated**: 2024-01-15  
**Next Review**: 2024-04-15  
**Compatible with**: React 18+, Next.js 14+, Go 1.21+, TypeScript 5+