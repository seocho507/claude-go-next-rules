# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a development rules repository containing self-contained, immediately actionable coding standards for modern web application development.

## Rule System (Self-Contained Guides)

Choose the guide you need - each contains everything required for that technology:

### Core Implementation Guides
- **[frontend.md](./frontend.md)**: Complete React/Next.js/TypeScript development
- **[backend-go.md](./backend-go.md)**: Complete Go + Gin + GORM backend development  
- **[api-design.md](./api-design.md)**: Complete REST API design and implementation
- **[testing.md](./testing.md)**: Complete testing methodologies and practices

### Optional Reference
- **[core-principles.md](./core-principles.md)**: Essential development standards (minimal)
- **[claude-main.md](./claude-main.md)**: Claude Code configuration

## Technology Stack

### Frontend
- **Framework**: Next.js 14+ (App Router)
- **Language**: TypeScript 5+
- **UI**: Shadcn UI + Tailwind CSS
- **State**: Zustand + TanStack Query + nuqs

### Backend  
- **Language**: Go 1.21+
- **Framework**: Gin web framework
- **Database**: GORM + PostgreSQL
- **Architecture**: Clean Hexagonal Architecture

### API Design
- **Style**: RESTful APIs
- **Auth**: JWT authentication
- **Docs**: OpenAPI/Swagger
- **Testing**: Contract + Integration testing

## Usage Instructions

### Simple Workflow
1. **Choose your guide** based on current task
2. **Follow the complete examples** in that guide
3. **Reference core-principles.md** only if needed

### Benefits
- **No file hopping**: Everything needed in one place
- **Immediate action**: Start coding right away  
- **Complete patterns**: Full implementation examples
- **Consistent quality**: Same standards across all guides

## Development Principles

- **Self-Contained**: Each guide contains everything needed
- **Practical First**: Immediate implementation over theory
- **Security Priority**: Security and performance never compromised
- **Consistency**: Follow existing codebase patterns
- **TDD Approach**: Red-Green-Refactor cycle

## Quality Standards

- **Code Quality**: Maintainable, readable, performant
- **Test Coverage**: 80%+ with TDD methodology  
- **Security**: Input validation, authentication, authorization
- **Documentation**: Self-documenting code with clear API contracts

---

## Version
**Rules Version**: 1.2.0  
**Last Updated**: 2025-08-14  
**Compatible with**: React 18+, Next.js 14+, Go 1.21+, TypeScript 5+