# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a development rules repository containing comprehensive coding standards and best practices for modern web application development. The repository consists of rule files that define conventions for different technology stacks and development phases.

## Rule Files Structure

This repository contains the following rule files that should be referenced when working on projects:

- **frontend.md**: Frontend development standards using React 18+, Next.js 14+, TypeScript, Shadcn UI, Tailwind CSS, Zustand, TanStack Query, and React Hook Form
- **backend-go.md**: Go backend development using Clean Hexagonal Architecture, TDD methodology, and modern Go 1.21+ features
- **backend-api.md**: RESTful API design patterns, versioning strategies, OpenAPI documentation, and HTTP status code conventions
- **testing.md**: Comprehensive testing strategy including TDD, unit tests, integration tests, mocking, and test coverage guidelines
- **claude-main.md**: Central configuration system for Claude with response frameworks, rule management, and code generation guidelines

## Architecture Patterns

### Frontend Architecture
- **Framework**: React 18+ with Next.js 14+ App Router
- **TypeScript**: Strict typing with interfaces over types
- **State Management**: Zustand for global state, TanStack Query for server state, nuqs for URL state
- **Styling**: Tailwind CSS with component variants using class-variance-authority
- **Forms**: React Hook Form with Zod validation

### Backend Architecture
- **Language**: Go 1.21+ with Clean Hexagonal Architecture
- **Layers**: Domain (entities, value objects), Application (use cases), Infrastructure (external implementations)
- **Development Approach**: TDD with Red-Green-Refactor cycle
- **Error Handling**: Structured error types with wrapping and sentinel errors

### API Design
- **REST**: RESTful conventions with proper HTTP status codes
- **Versioning**: URL path versioning (/api/v1/, /api/v2/)
- **Documentation**: OpenAPI/Swagger with comprehensive annotations
- **Response Format**: Standardized JSON with pagination and error structures

## Testing Strategy

### Methodology
- **TDD**: Red-Green-Refactor cycle for all new features
- **Coverage**: Minimum 80% code coverage, target 90%
- **Test Types**: Unit tests, integration tests with test containers, E2E tests
- **Mocking**: Interface-based mocking with generated mocks

### Commands
Since this is a rules repository without executable code, there are no build/test/lint commands. However, when applying these rules to actual projects, refer to the specific technology documentation for appropriate commands.

## Rule Application

When working on projects that reference these rules:

1. **Frontend Projects**: Follow frontend.md for React/Next.js development
2. **Go Backend Projects**: Apply backend-go.md for Clean Architecture patterns
3. **API Development**: Use backend-api.md for REST API design
4. **Testing**: Implement testing.md strategies for comprehensive test coverage
5. **General Guidance**: Reference claude-main.md for overall development principles

## Code Quality Standards

- **TypeScript**: Strict mode enabled, proper type definitions
- **Go**: Follow gofmt, golint, and modern Go idioms
- **Documentation**: JSDoc for TypeScript, godoc for Go
- **Security**: Input validation, sanitization, no hardcoded secrets
- **Performance**: Optimize for Core Web Vitals, efficient algorithms

## Development Workflow

1. **Planning**: Break down complex tasks into smaller steps
2. **Implementation**: Apply TDD methodology
3. **Code Review**: Ensure adherence to established patterns
4. **Testing**: Maintain high test coverage
5. **Documentation**: Update relevant documentation

## Important Notes

- This repository contains development guidelines, not executable code
- Rules should be applied contextually based on the specific project
- Security and performance take priority over other considerations
- Follow the principle of "tidy first" - structure before behavior
- Maintain consistency with existing codebase patterns

---

## Version Management

### Changelog
- **v1.0.0** (2024-01-15): Initial creation of CLAUDE.md and rules repository
  - Created comprehensive development rules repository
  - Added frontend.md for React/Next.js development standards
  - Added backend-go.md for Go Clean Architecture patterns
  - Added backend-api.md for REST API design conventions
  - Added testing.md for TDD and testing strategies
  - Added claude-main.md for central configuration management
  - Established version management system for all rule files

### Version
**Rules Version**: 1.0.0  
**Last Updated**: 2024-01-15  
**Next Review**: 2024-04-15  
**Compatible with**: React 18+, Next.js 14+, Go 1.21+, TypeScript 5+