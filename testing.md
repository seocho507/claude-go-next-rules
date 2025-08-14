# Testing Guide

## Testing Principles

### Core Standards
- **Test-Driven Development**: Red-Green-Refactor cycle drives design
- **Quality Focus**: Maintainable tests that serve as documentation
- **Fast Feedback**: Quick test execution for rapid development
- **Comprehensive Coverage**: 80%+ unit tests, critical path E2E coverage
- **Test Isolation**: No shared state, parallel execution safe

## Complete Testing Reference

This guide provides everything needed to implement effective testing strategies.

## Test-Driven Development (TDD)

### Red-Green-Refactor Cycle
**Foundation**: TDD drives better design and higher confidence

```
1. RED: Write a failing test that describes desired behavior
2. GREEN: Write minimal code to make the test pass
3. REFACTOR: Improve code quality while keeping tests green
```

### Universal TDD Principles
- **Test First**: Tests drive the design of the system
- **Small Steps**: Make the smallest possible change to pass tests
- **Fast Feedback**: Tests should run quickly and frequently
- **Living Documentation**: Tests serve as executable specifications

## Test Types and Hierarchy

### 1. Unit Tests
**Purpose**: Test individual components in isolation
**Scope**: Single function, method, or class
**Speed**: Very fast (< 100ms)
**Coverage Target**: 90%+

#### Characteristics
- No external dependencies (database, network, file system)
- Use test doubles (mocks, stubs, fakes) for dependencies
- Focus on business logic and edge cases
- Should be deterministic and repeatable

#### Best Practices
```
// Generic test structure (language agnostic)
GIVEN: Initial state or preconditions
WHEN: Action or behavior being tested  
THEN: Expected outcome or assertions

// Implementation follows AAA pattern:
Arrange: Set up test data and dependencies
Act: Execute the code under test
Assert: Verify the expected outcome
```

### 2. Integration Tests
**Purpose**: Test interaction between components
**Scope**: Multiple modules working together
**Speed**: Medium (< 5 seconds)
**Coverage Target**: 70%+

#### Focus Areas
- Database interactions with real database instances
- External service integrations
- Message queue interactions
- File system operations
- Configuration loading and validation

#### Test Environment
- Use test containers for external dependencies
- Isolated test databases
- Test-specific configuration
- Cleanup between tests

### 3. End-to-End Tests
**Purpose**: Test complete user workflows
**Scope**: Full application stack
**Speed**: Slow (< 30 seconds each)
**Coverage Target**: Critical paths only

#### Characteristics
- Test from user perspective
- Use production-like environment
- Minimal test doubles
- Focus on happy paths and critical error scenarios

## Test Organization Principles

### 1. Test Structure
```
test/
├── unit/                    # Unit tests
│   ├── domain/             # Domain logic tests
│   ├── application/        # Use case tests
│   └── infrastructure/     # Infrastructure component tests
├── integration/            # Integration tests
│   ├── persistence/        # Database integration
│   ├── external/          # External service integration
│   └── messaging/         # Message queue integration
├── e2e/                   # End-to-end tests
│   ├── user-workflows/    # Complete user scenarios
│   └── api-contracts/     # API contract tests
├── fixtures/              # Test data and factories
├── builders/              # Test data builders
└── helpers/               # Test utilities
```

### 2. Test Data Management

#### Test Data Builders
```typescript
// Language-agnostic pattern
interface TestDataBuilder<T> {
  with<K extends keyof T>(field: K, value: T[K]): TestDataBuilder<T>;
  build(): T;
}

// Example usage pattern:
const user = new UserBuilder()
  .withEmail('test@example.com')
  .withName('Test User')
  .build();
```

#### Test Fixtures
- **Static Fixtures**: Predefined test data for consistent scenarios
- **Dynamic Fixtures**: Generated test data for property-based testing
- **Fixture Management**: Automated setup and teardown

### 3. Test Isolation

#### Database Testing
- **Transaction Rollback**: Wrap tests in transactions, rollback after each test
- **Database Per Test**: Create isolated database instance per test
- **Test Containers**: Use containerized databases for integration tests

#### State Management
- **No Shared State**: Tests should not depend on execution order
- **Clean Slate**: Each test starts with known, clean state
- **Parallel Execution**: Tests should be safe to run in parallel

## Mocking and Test Doubles

### 1. Test Double Types

#### Mock Objects
- **Purpose**: Verify interactions with dependencies
- **Usage**: When testing command operations
- **Verification**: Assert method calls and parameters

#### Stub Objects
- **Purpose**: Provide predetermined responses
- **Usage**: When testing query operations
- **Focus**: Return specific values for test scenarios

#### Fake Objects
- **Purpose**: Working implementation with limited capabilities
- **Usage**: When real implementation is too complex or slow
- **Examples**: In-memory database, file system simulation

### 2. Dependency Injection for Testing

#### Interface-Based Design
```typescript
// Production code depends on abstractions
interface UserRepository {
  save(user: User): Promise<void>;
  findById(id: string): Promise<User | null>;
}

// Test can inject any implementation
class TestUserService {
  constructor(private userRepo: UserRepository) {}
}

// In tests, inject test double
const mockRepo = new MockUserRepository();
const service = new TestUserService(mockRepo);
```

## Test Coverage and Quality

### 1. Coverage Metrics
- **Line Coverage**: Percentage of code lines executed by tests
- **Branch Coverage**: Percentage of conditional branches tested
- **Function Coverage**: Percentage of functions called by tests
- **Statement Coverage**: Percentage of statements executed

### 2. Coverage Standards
- **Unit Tests**: 90%+ line coverage, 85%+ branch coverage
- **Integration Tests**: 70%+ of integration points covered
- **Critical Paths**: 100% coverage for security and data integrity code

### 3. Quality Over Quantity
```
Good test characteristics:
✓ Fast execution
✓ Reliable (no flaky tests)
✓ Easy to understand
✓ Single assertion focus
✓ Minimal setup complexity

Avoid:
✗ Testing implementation details
✗ Brittle tests that break on refactoring
✗ Tests that test the framework
✗ Overly complex test scenarios
```

## Performance Testing

### 1. Benchmark Testing
- **Baseline Establishment**: Measure current performance
- **Regression Detection**: Identify performance degradation
- **Optimization Validation**: Verify performance improvements

### 2. Load Testing
- **Normal Load**: Expected traffic patterns
- **Peak Load**: Maximum expected traffic
- **Stress Testing**: Beyond normal capacity
- **Endurance Testing**: Sustained load over time

### 3. Performance Metrics
- **Response Time**: Time to complete operations
- **Throughput**: Operations per second
- **Resource Usage**: CPU, memory, network utilization
- **Error Rate**: Percentage of failed operations

## Test Automation

### 1. Continuous Integration
```yaml
# CI Pipeline stages
stages:
  - lint: Code quality checks
  - unit-tests: Fast unit test execution
  - integration-tests: Integration test execution
  - e2e-tests: End-to-end test execution
  - coverage: Coverage analysis and reporting
  - performance: Performance benchmark execution
```

### 2. Test Feedback Loops
- **Pre-commit Hooks**: Run unit tests before commits
- **Pull Request Checks**: Full test suite on code changes
- **Deployment Pipeline**: Automated testing before production
- **Production Monitoring**: Real-time error detection

### 3. Test Environment Management
- **Environment Isolation**: Separate environments for different test types
- **Data Management**: Automated test data provisioning
- **Service Virtualization**: Mock external dependencies in test environments

## Testing Anti-Patterns

### Common Pitfalls to Avoid
1. **Ice Cream Cone**: Too many E2E tests, not enough unit tests
2. **Testing Implementation**: Testing how code works instead of what it does
3. **Fragile Tests**: Tests that break on minor code changes
4. **Slow Tests**: Tests that take too long to provide feedback
5. **Non-Deterministic Tests**: Flaky tests that pass/fail randomly
6. **Test Interdependence**: Tests that depend on other tests

### Test Smells
```
Warning signs of poor tests:
- Tests consistently failing on CI but passing locally
- Tests that need to be run in specific order
- Tests with extensive setup/teardown
- Tests that occasionally fail for unknown reasons
- Tests that test multiple behaviors at once
- Tests harder to understand than production code
```

## Technology-Specific Implementations

### Frontend Testing
### Frontend Testing
- **Component Testing**: React Testing Library for user-centric tests
- **Hook Testing**: Custom hook behavior validation
- **Integration Testing**: Component interaction and API integration

### Backend Testing
- **Unit Testing**: Business logic, domain entities, use cases
- **Integration Testing**: Database, external services, message queues
- **Contract Testing**: API endpoint validation

### API Testing
- **Contract Validation**: OpenAPI schema compliance
- **Integration Testing**: End-to-end API workflows
- **Performance Testing**: Load testing and benchmarking

## Version Management

### Changelog
- **v1.0.0** (2024-01-15): Initial testing strategy definition
  - Established TDD principles and test hierarchy
  - Defined test organization and data management
  - Created mocking strategies and test double patterns
  - Added performance testing and automation guidelines
  - Defined coverage standards and quality metrics
  - Identified testing anti-patterns and smells

### Version
**Rules Version**: 1.0.0  
**Last Updated**: 2024-01-15  
**Next Review**: 2024-04-15  
**Compatibility**: Technology agnostic, applies to all implementation stacks