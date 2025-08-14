# Architecture Patterns

## Overview
This document defines reusable architectural patterns that can be applied across different technology stacks. These patterns promote consistency, maintainability, and scalability.

## Architectural Styles

### 1. Clean Hexagonal Architecture

#### Core Structure
```
┌─────────────────────────────────────────────────────────┐
│                    Infrastructure                        │
│  ┌─────────────────────────────────────────────────┐   │
│  │                Application                      │   │
│  │  ┌─────────────────────────────────────────┐   │   │
│  │  │              Domain                     │   │   │
│  │  │  ┌─────────────────────────────────┐   │   │   │
│  │  │  │         Entities            │   │   │   │
│  │  │  │      Value Objects          │   │   │   │
│  │  │  │      Domain Services        │   │   │   │
│  │  │  └─────────────────────────────────┘   │   │   │
│  │  │                                         │   │   │
│  │  │  ┌─────────────────────────────────┐   │   │   │
│  │  │  │         Use Cases           │   │   │   │
│  │  │  │         Commands            │   │   │   │
│  │  │  │         Queries             │   │   │   │
│  │  │  └─────────────────────────────────┘   │   │   │
│  │  └─────────────────────────────────────────┘   │   │
│  │                                                 │   │
│  │  ┌─────────────────────────────────────────┐   │   │
│  │  │              Ports                      │   │   │
│  │  │      Repository Interfaces              │   │   │
│  │  │      Service Interfaces                 │   │   │
│  │  └─────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │              Adapters                           │   │
│  │      Database Implementations                   │   │
│  │      External Service Clients                   │   │
│  │      Web Frameworks                             │   │
│  │      Message Queues                             │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

#### Benefits
- **Testability**: Core business logic can be tested in isolation
- **Flexibility**: Easy to swap external dependencies
- **Maintainability**: Clear separation of concerns
- **Independence**: Domain logic independent of frameworks

#### Implementation Guidelines
1. **Domain Layer**: Pure business logic, no external dependencies
2. **Application Layer**: Orchestrates domain objects and external services
3. **Infrastructure Layer**: Implements external concerns (database, web, etc.)
4. **Dependency Direction**: Always points inward (Infrastructure → Application → Domain)

### 2. Event-Driven Architecture

#### Core Concepts
```
Producer → Event Store → Event Bus → Consumers
    ↓                                    ↓
Event Schema                      Event Handlers
```

#### Event Types
- **Domain Events**: Business-significant occurrences
- **Integration Events**: Cross-service communication
- **System Events**: Technical infrastructure events

#### Implementation Patterns
```typescript
// Event Definition
interface DomainEvent {
  eventId: string;
  eventType: string;
  aggregateId: string;
  aggregateType: string;
  eventData: Record<string, any>;
  occurredAt: Date;
  version: number;
}

// Event Handler
interface EventHandler<T extends DomainEvent> {
  handle(event: T): Promise<void>;
  canHandle(eventType: string): boolean;
}

// Event Bus
interface EventBus {
  publish(event: DomainEvent): Promise<void>;
  subscribe<T extends DomainEvent>(
    eventType: string, 
    handler: EventHandler<T>
  ): void;
}
```

### 3. CQRS (Command Query Responsibility Segregation)

#### Separation Pattern
```
Commands (Write Side)          Queries (Read Side)
      ↓                              ↓
Command Handlers              Query Handlers
      ↓                              ↓
Write Models                  Read Models
      ↓                              ↓
Write Database               Read Database
```

#### Benefits
- **Scalability**: Separate scaling of reads and writes
- **Performance**: Optimized data models for each use case
- **Complexity Management**: Simpler models for specific purposes
- **Flexibility**: Different technologies for reads vs writes

#### Implementation Guidelines
```typescript
// Command Pattern
interface Command {
  commandId: string;
  aggregateId: string;
  payload: Record<string, any>;
}

interface CommandHandler<T extends Command> {
  handle(command: T): Promise<void>;
}

// Query Pattern
interface Query {
  queryId: string;
  filters: Record<string, any>;
  pagination?: PaginationOptions;
}

interface QueryHandler<TQuery extends Query, TResult> {
  handle(query: TQuery): Promise<TResult>;
}
```

## Design Patterns

### 1. Repository Pattern

#### Interface Design
```typescript
interface Repository<T, ID> {
  save(entity: T): Promise<void>;
  findById(id: ID): Promise<T | null>;
  findAll(criteria?: SearchCriteria): Promise<T[]>;
  delete(id: ID): Promise<void>;
  exists(id: ID): Promise<boolean>;
}

interface SearchCriteria {
  filters: Record<string, any>;
  sorting?: SortOption[];
  pagination?: PaginationOptions;
}
```

#### Benefits
- **Testability**: Easy to mock for unit tests
- **Consistency**: Uniform data access patterns
- **Flexibility**: Easy to change data storage technology
- **Encapsulation**: Hides data access complexity

### 2. Factory Pattern

#### Use Cases
- **Object Creation**: Complex object instantiation
- **Configuration**: Environment-specific object creation
- **Dependency Management**: Managing object dependencies

#### Implementation
```typescript
interface EntityFactory<T> {
  create(data: CreateData): T;
  createFromSnapshot(snapshot: Snapshot): T;
}

class UserFactory implements EntityFactory<User> {
  create(data: CreateUserData): User {
    const email = new Email(data.email);
    const userId = UserId.generate();
    return new User(userId, email, data.name);
  }
  
  createFromSnapshot(snapshot: UserSnapshot): User {
    return new User(
      new UserId(snapshot.id),
      new Email(snapshot.email),
      snapshot.name
    );
  }
}
```

### 3. Observer Pattern

#### Event System
```typescript
interface Observer<T> {
  update(event: T): void;
}

interface Observable<T> {
  subscribe(observer: Observer<T>): void;
  unsubscribe(observer: Observer<T>): void;
  notify(event: T): void;
}

class EventPublisher<T> implements Observable<T> {
  private observers: Observer<T>[] = [];
  
  subscribe(observer: Observer<T>): void {
    this.observers.push(observer);
  }
  
  notify(event: T): void {
    this.observers.forEach(observer => observer.update(event));
  }
}
```

## Integration Patterns

### 1. API Gateway Pattern

#### Responsibilities
- **Request Routing**: Direct requests to appropriate services
- **Authentication**: Centralized authentication and authorization
- **Rate Limiting**: Protect backend services from overload
- **Request/Response Transformation**: Protocol translation
- **Monitoring**: Centralized logging and metrics

#### Benefits
- **Single Entry Point**: Simplified client interaction
- **Cross-Cutting Concerns**: Centralized handling of common concerns
- **Service Evolution**: Backend services can evolve independently
- **Security**: Centralized security enforcement

### 2. Circuit Breaker Pattern

#### States
```
Closed → Open → Half-Open → Closed
   ↑              ↓
   └── Success ←──┘
```

#### Implementation
```typescript
enum CircuitState {
  CLOSED = 'closed',
  OPEN = 'open',
  HALF_OPEN = 'half-open'
}

class CircuitBreaker<T> {
  private state = CircuitState.CLOSED;
  private failureCount = 0;
  private lastFailureTime?: Date;
  
  async execute(operation: () => Promise<T>): Promise<T> {
    if (this.state === CircuitState.OPEN) {
      if (this.shouldAttemptReset()) {
        this.state = CircuitState.HALF_OPEN;
      } else {
        throw new Error('Circuit breaker is open');
      }
    }
    
    try {
      const result = await operation();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
}
```

### 3. Saga Pattern

#### Orchestration vs Choreography
```
Orchestration (Centralized)
Saga Orchestrator → Service A → Service B → Service C

Choreography (Decentralized)
Service A → Event → Service B → Event → Service C
```

#### Benefits
- **Data Consistency**: Manages distributed transactions
- **Fault Tolerance**: Handles partial failures gracefully
- **Scalability**: No distributed locks required
- **Flexibility**: Services remain loosely coupled

## Performance Patterns

### 1. Caching Strategies

#### Cache Patterns
- **Cache-Aside**: Application manages cache
- **Write-Through**: Write to cache and database simultaneously
- **Write-Behind**: Write to cache immediately, database asynchronously
- **Refresh-Ahead**: Proactively refresh cache before expiration

#### Implementation Considerations
```typescript
interface CacheStrategy<K, V> {
  get(key: K): Promise<V | null>;
  set(key: K, value: V, ttl?: number): Promise<void>;
  delete(key: K): Promise<void>;
  clear(): Promise<void>;
}

class CacheAsideStrategy<K, V> implements CacheStrategy<K, V> {
  constructor(
    private cache: Cache<K, V>,
    private dataSource: DataSource<K, V>
  ) {}
  
  async get(key: K): Promise<V | null> {
    let value = await this.cache.get(key);
    if (value === null) {
      value = await this.dataSource.get(key);
      if (value !== null) {
        await this.cache.set(key, value);
      }
    }
    return value;
  }
}
```

### 2. Connection Pooling

#### Pool Management
```typescript
interface ConnectionPool<T> {
  acquire(): Promise<T>;
  release(connection: T): Promise<void>;
  destroy(): Promise<void>;
  stats(): PoolStats;
}

interface PoolConfig {
  min: number;
  max: number;
  acquireTimeoutMillis: number;
  idleTimeoutMillis: number;
}
```

## Security Patterns

### 1. Authentication Patterns

#### JWT Token Pattern
```typescript
interface AuthenticationService {
  authenticate(credentials: Credentials): Promise<AuthResult>;
  validateToken(token: string): Promise<UserContext>;
  refreshToken(refreshToken: string): Promise<TokenPair>;
}

interface AuthResult {
  success: boolean;
  tokens?: TokenPair;
  user?: UserContext;
  error?: string;
}
```

### 2. Authorization Patterns

#### Role-Based Access Control (RBAC)
```typescript
interface AuthorizationService {
  hasPermission(user: UserContext, resource: string, action: string): Promise<boolean>;
  getUserRoles(userId: string): Promise<Role[]>;
  getPermissions(role: Role): Promise<Permission[]>;
}

interface Permission {
  resource: string;
  actions: string[];
  conditions?: AccessCondition[];
}
```

## Testing Patterns

### 1. Test Doubles

#### Types and Usage
```typescript
// Fake: Working implementation with limited capability
class FakeUserRepository implements UserRepository {
  private users = new Map<string, User>();
  
  async save(user: User): Promise<void> {
    this.users.set(user.id, user);
  }
}

// Mock: Programmed with expectations
interface MockUserRepository {
  save: jest.Mock<Promise<void>, [User]>;
  findById: jest.Mock<Promise<User | null>, [string]>;
}

// Stub: Returns predetermined responses
class StubUserRepository implements UserRepository {
  async save(user: User): Promise<void> {
    // Do nothing
  }
  
  async findById(id: string): Promise<User | null> {
    return new User(id, 'test@example.com', 'Test User');
  }
}
```

### 2. Test Data Builders

#### Builder Pattern for Tests
```typescript
class UserTestDataBuilder {
  private data: Partial<CreateUserData> = {};
  
  withEmail(email: string): this {
    this.data.email = email;
    return this;
  }
  
  withName(name: string): this {
    this.data.name = name;
    return this;
  }
  
  build(): CreateUserData {
    return {
      email: this.data.email || 'default@example.com',
      name: this.data.name || 'Default User',
      ...this.data
    };
  }
}
```

## Version Management

### Changelog
- **v1.0.0** (2024-01-15): Initial architecture patterns definition
  - Defined Clean Hexagonal Architecture structure
  - Added Event-Driven Architecture and CQRS patterns
  - Created design patterns (Repository, Factory, Observer)
  - Added integration patterns (API Gateway, Circuit Breaker, Saga)
  - Included performance and security patterns
  - Established testing patterns and data builders

### Version
**Rules Version**: 1.0.0  
**Last Updated**: 2024-01-15  
**Next Review**: 2024-04-15  
**Compatibility**: Technology agnostic, applies to all implementation stacks