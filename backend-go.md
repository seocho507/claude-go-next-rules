# Go Backend Development Guide

## Development Principles

### Core Standards
- **Clean Architecture**: Hexagonal architecture with clear layer separation
- **Test-Driven Development**: Red-Green-Refactor cycle for all features
- **Code Quality**: Maintainable, readable, idiomatic Go code
- **Error Handling**: Explicit error handling with structured error types
- **Performance**: Efficient algorithms, proper concurrency patterns

### Technology Specifications
**Language**: Go 1.21+  
**Architecture**: Clean Hexagonal Architecture  
**Methodology**: Test-Driven Development  
**Approach**: Tidy First (structure before behavior)  

## Clean Hexagonal Architecture

### Architecture Overview
```
┌─────────────────────────────────────────────────────────┐
│                    Infrastructure Layer                     │  ← HTTP, gRPC, Database
│  ┌─────────────────────────────────────────────┐   │
│  │                Application Layer                 │   │  ← Use Cases, Commands, Queries
│  │  ┌─────────────────────────────────────┐  │   │
│  │  │             Domain Layer              │  │   │  ← Business Logic, Entities
│  │  └─────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

### Layer Implementation in Go

#### 1. Domain Layer (Core Business Logic)
- **Entities**: Core business objects with business rules
- **Value Objects**: Immutable objects representing concepts
- **Domain Services**: Business logic spanning multiple entities
- **Domain Events**: Business events for decoupling
- **Repository Interfaces**: Contracts for data persistence

```go
// domain/entities/user.go
type User struct {
    ID        UserID
    Email     Email      // Value object
    Name      string
    CreatedAt time.Time
}

func (u *User) ChangeEmail(email Email) error {
    if u.Email.Equals(email) {
        return ErrSameEmail
    }
    u.Email = email
    u.UpdatedAt = time.Now()
    return nil
}

// domain/value_objects/email.go
type Email struct {
    value string
}

func NewEmail(value string) (Email, error) {
    if !isValidEmail(value) {
        return Email{}, ErrInvalidEmail
    }
    return Email{value: strings.ToLower(value)}, nil
}

func (e Email) String() string { return e.value }
func (e Email) Equals(other Email) bool { return e.value == other.value }
```

#### 2. Application Layer (Use Cases)
- **Commands**: Write operations
- **Queries**: Read operations  
- **Ports**: Interfaces for external services
- **DTOs**: Data transfer objects
- **Use Cases**: Application-specific business rules

```go
// application/commands/create_user.go
type CreateUserCommand struct {
    Email string
    Name  string
}

type CreateUserHandler struct {
    userRepo   ports.UserRepository
    eventBus   ports.EventPublisher
    validator  ports.Validator
}

func (h *CreateUserHandler) Handle(ctx context.Context, cmd CreateUserCommand) (*UserDTO, error) {
    // Validate command
    if err := h.validator.Validate(cmd); err != nil {
        return nil, fmt.Errorf("validation failed: %w", err)
    }
    
    // Create domain objects
    email, err := domain.NewEmail(cmd.Email)
    if err != nil {
        return nil, err
    }
    
    // Check uniqueness
    existing, _ := h.userRepo.FindByEmail(ctx, email)
    if existing != nil {
        return nil, ErrUserAlreadyExists
    }
    
    // Create user
    user := domain.NewUser(email, cmd.Name)
    
    // Persist
    if err := h.userRepo.Save(ctx, user); err != nil {
        return nil, fmt.Errorf("failed to save user: %w", err)
    }
    
    // Publish event
    event := domain.NewUserCreatedEvent(user)
    _ = h.eventBus.Publish(ctx, event)
    
    return toUserDTO(user), nil
}
```

#### 3. Infrastructure Layer (External Implementations)
- **Persistence**: Database repositories
- **Messaging**: Event bus, message queues
- **HTTP/gRPC**: API handlers
- **External Services**: Third-party integrations

```go
// infrastructure/persistence/postgres_user_repository.go
type PostgresUserRepository struct {
    db *sql.DB
}

func (r *PostgresUserRepository) Save(ctx context.Context, user *domain.User) error {
    query := `
        INSERT INTO users (id, email, name, created_at, updated_at)
        VALUES ($1, $2, $3, $4, $5)
        ON CONFLICT (id) DO UPDATE SET
            email = EXCLUDED.email,
            name = EXCLUDED.name,
            updated_at = EXCLUDED.updated_at
    `
    
    _, err := r.db.ExecContext(ctx, query,
        user.ID.String(),
        user.Email.String(),
        user.Name,
        user.CreatedAt,
        user.UpdatedAt,
    )
    
    return err
}
```

## Project Structure

```
project/
├── cmd/                         # Application entrypoints
│   ├── api/                    # HTTP API server
│   ├── worker/                  # Background workers
│   └── migrate/                 # Database migrations
├── internal/
│   ├── domain/                  # Core business logic (no dependencies)
│   │   ├── entities/
│   │   ├── value_objects/
│   │   ├── services/           # Domain services
│   │   ├── events/
│   │   └── errors/
│   ├── application/             # Use cases and orchestration
│   │   ├── commands/           # Write operations
│   │   ├── queries/            # Read operations
│   │   ├── ports/              # Interface definitions
│   │   └── dto/                # Data transfer objects
│   └── infrastructure/          # External implementations
│       ├── persistence/         # Database repositories
│       │   ├── postgres/
│       │   └── migrations/
│       ├── messaging/           # Event bus, queues
│       │   ├── kafka/
│       │   └── rabbitmq/
│       ├── http/               # HTTP handlers and middleware
│       │   ├── handlers/
│       │   ├── middleware/
│       │   └── routes/
│       ├── grpc/               # gRPC services
│       └── config/             # Configuration management
├── pkg/                         # Shared packages (can be extracted)
│   ├── logger/
│   ├── validator/
│   └── errors/
├── api/                         # API specifications
│   ├── openapi/                # OpenAPI/Swagger specs
│   └── proto/                  # Protocol buffer definitions
├── deployments/                 # Deployment configurations
│   ├── docker/
│   └── kubernetes/
├── scripts/                     # Build and utility scripts
├── test/                       # Integration and E2E tests
│   ├── integration/
│   └── e2e/
├── .golangci.yml               # Linter configuration
├── Makefile                    # Build automation
├── go.mod
└── go.sum
```

## Development Patterns

### Dependency Injection
```go
// cmd/api/main.go
func main() {
    // Load configuration
    cfg := config.Load()
    
    // Setup infrastructure
    db := setupDatabase(cfg.Database)
    cache := setupCache(cfg.Cache)
    eventBus := setupEventBus(cfg.Events)
    
    // Create repositories
    userRepo := postgres.NewUserRepository(db)
    
    // Create use cases
    createUser := commands.NewCreateUserHandler(userRepo, eventBus)
    getUser := queries.NewGetUserHandler(userRepo, cache)
    
    // Setup HTTP server
    router := http.NewRouter(createUser, getUser)
    
    // Start server
    server := &http.Server{
        Addr:    cfg.Server.Address,
        Handler: router,
    }
    
    log.Fatal(server.ListenAndServe())
}
```

### Functional Options Pattern
```go
type ServerOption func(*Server)

func WithTimeout(d time.Duration) ServerOption {
    return func(s *Server) {
        s.timeout = d
    }
}

func WithMiddleware(mw ...Middleware) ServerOption {
    return func(s *Server) {
        s.middleware = append(s.middleware, mw...)
    }
}

func NewServer(addr string, opts ...ServerOption) *Server {
    s := &Server{
        addr:    addr,
        timeout: 30 * time.Second,
    }
    
    for _, opt := range opts {
        opt(s)
    }
    
    return s
}

// Usage
server := NewServer(":8080",
    WithTimeout(60*time.Second),
    WithMiddleware(LoggingMiddleware(), AuthMiddleware()),
)
```

### Error Handling
```go
// domain/errors/errors.go
type DomainError struct {
    Code    string
    Message string
    Err     error
}

func (e DomainError) Error() string {
    if e.Err != nil {
        return fmt.Sprintf("%s: %s: %v", e.Code, e.Message, e.Err)
    }
    return fmt.Sprintf("%s: %s", e.Code, e.Message)
}

func (e DomainError) Unwrap() error { return e.Err }

// Sentinel errors
var (
    ErrUserNotFound      = DomainError{Code: "USER_001", Message: "user not found"}
    ErrUserAlreadyExists = DomainError{Code: "USER_002", Message: "user already exists"}
    ErrInvalidEmail      = DomainError{Code: "USER_003", Message: "invalid email format"}
)

// Error wrapping
func (s *UserService) GetUser(ctx context.Context, id string) (*User, error) {
    user, err := s.repo.FindByID(ctx, id)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            return nil, ErrUserNotFound
        }
        return nil, fmt.Errorf("failed to get user %s: %w", id, err)
    }
    return user, nil
}
```

### Context Usage
```go
// Always pass context as first parameter
func (s *Service) DoWork(ctx context.Context, params Params) (Result, error) {
    // Check for cancellation
    select {
    case <-ctx.Done():
        return Result{}, ctx.Err()
    default:
    }
    
    // Use context for timeouts
    ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()
    
    // Pass context through the call chain
    return s.repository.Execute(ctx, params)
}

// Context with values
type contextKey string

const userIDKey contextKey = "user_id"

func WithUserID(ctx context.Context, userID string) context.Context {
    return context.WithValue(ctx, userIDKey, userID)
}

func UserIDFromContext(ctx context.Context) (string, bool) {
    userID, ok := ctx.Value(userIDKey).(string)
    return userID, ok
}
```

## Testing in Go

### TDD Methodology
1. **Red**: Write failing test that describes expected behavior
2. **Green**: Write minimal Go code to make test pass
3. **Refactor**: Improve code structure while keeping tests green

### Go Testing Standards
- **Unit Tests**: 90%+ coverage using `testing` package
- **Integration Tests**: Real database/external service testing
- **Benchmarks**: Performance testing with `go test -bench`
- **Test Containers**: Isolated testing with Docker containers

### Go-Specific TDD Implementation

#### 1. RED: Write Failing Test
```go
func TestUserService_CreateUser_ShouldSucceed(t *testing.T) {
    // Given
    repo := mocks.NewMockUserRepository(t)
    service := NewUserService(repo)
    
    repo.EXPECT().
        Save(mock.Anything, mock.AnythingOfType("*domain.User")).
        Return(nil)
    
    // When
    user, err := service.CreateUser(context.Background(), CreateUserRequest{
        Email: "test@example.com",
        Name:  "Test User",
    })
    
    // Then
    assert.NoError(t, err)
    assert.NotNil(t, user)
    assert.Equal(t, "test@example.com", user.Email)
}
```

#### 2. GREEN: Minimum Code to Pass
```go
func (s *UserService) CreateUser(ctx context.Context, req CreateUserRequest) (*User, error) {
    user := &domain.User{
        Email: req.Email,
        Name:  req.Name,
    }
    
    if err := s.repo.Save(ctx, user); err != nil {
        return nil, err
    }
    
    return user, nil
}
```

#### 3. REFACTOR: Improve Code Quality
```go
func (s *UserService) CreateUser(ctx context.Context, req CreateUserRequest) (*User, error) {
    // Add validation
    if err := req.Validate(); err != nil {
        return nil, fmt.Errorf("invalid request: %w", err)
    }
    
    // Use value objects
    email, err := domain.NewEmail(req.Email)
    if err != nil {
        return nil, fmt.Errorf("invalid email: %w", err)
    }
    
    // Create domain entity
    user := domain.NewUser(email, req.Name)
    
    // Persist with proper error handling
    if err := s.repo.Save(ctx, user); err != nil {
        return nil, fmt.Errorf("failed to save user: %w", err)
    }
    
    return user, nil
}
```

### Table-Driven Tests
```go
func TestEmail_Validation(t *testing.T) {
    tests := []struct {
        name    string
        input   string
        wantErr bool
        errMsg  string
    }{
        {
            name:    "valid email",
            input:   "user@example.com",
            wantErr: false,
        },
        {
            name:    "missing @",
            input:   "userexample.com",
            wantErr: true,
            errMsg:  "invalid email format",
        },
        {
            name:    "empty string",
            input:   "",
            wantErr: true,
            errMsg:  "email cannot be empty",
        },
        {
            name:    "multiple @",
            input:   "user@@example.com",
            wantErr: true,
            errMsg:  "invalid email format",
        },
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            _, err := domain.NewEmail(tt.input)
            
            if tt.wantErr {
                assert.Error(t, err)
                if tt.errMsg != "" {
                    assert.Contains(t, err.Error(), tt.errMsg)
                }
            } else {
                assert.NoError(t, err)
            }
        })
    }
}
```

## Tidy First Approach

### Change Classification

#### Structural Changes (Commit First)
```bash
# Refactoring without behavior change
git commit -m "tidy: extract validation logic into separate package"
git commit -m "tidy: rename UserDTO to UserResponse for clarity"
git commit -m "tidy: move error definitions to domain layer"
git commit -m "tidy: reorganize imports and remove unused dependencies"
```

#### Behavioral Changes (After Structure)
```bash
# Adding features or fixing bugs
git commit -m "feat: add email verification on user registration"
git commit -m "fix: handle concurrent user creation race condition"
git commit -m "perf: optimize user query with indexed search"
```

### Implementation Strategy
1. **Identify needed changes**: List structural and behavioral changes
2. **Tidy first**: Make structural improvements
3. **Test continuously**: Ensure tests remain green
4. **Add behavior**: Implement new features on clean structure
5. **Document changes**: Clear commit messages and PR descriptions

## Code Quality Standards

### Naming Conventions
```go
// Packages: lowercase, no underscores
package userservice

// Interfaces: noun + "er" suffix or descriptive name
type UserRepository interface {}
type Validator interface {}

// Structs: PascalCase
type UserService struct {}

// Functions/Methods: PascalCase for exported, camelCase for private
func NewUserService() *UserService {}
func (s *UserService) CreateUser() {}
func (s *UserService) validateEmail() {}

// Constants: PascalCase or SCREAMING_SNAKE_CASE
const MaxRetries = 3
const DEFAULT_TIMEOUT = 30

// Variables: camelCase
var userCount int
var isEnabled bool
```

### Go Idioms
```go
// Accept interfaces, return structs
func NewService(repo Repository) *Service {
    return &Service{repo: repo}
}

// Make the zero value useful
type Config struct {
    Timeout time.Duration // defaults to 0, means no timeout
    MaxRetries int        // defaults to 0, means no retries
}

// Prefer early returns
func Process(data []byte) error {
    if len(data) == 0 {
        return ErrEmptyData
    }
    
    if !isValid(data) {
        return ErrInvalidData
    }
    
    // Happy path
    return processData(data)
}

// Channel ownership
func producer() <-chan int {  // Return receive-only channel
    ch := make(chan int)
    go func() {
        defer close(ch)  // Producer closes channel
        for i := 0; i < 10; i++ {
            ch <- i
        }
    }()
    return ch
}
```

## Concurrency Patterns

### Worker Pool
```go
type WorkerPool struct {
    workers   int
    jobQueue  chan Job
    results   chan Result
    wg        sync.WaitGroup
}

func (p *WorkerPool) Start(ctx context.Context) {
    for i := 0; i < p.workers; i++ {
        p.wg.Add(1)
        go p.worker(ctx)
    }
}

func (p *WorkerPool) worker(ctx context.Context) {
    defer p.wg.Done()
    
    for {
        select {
        case job, ok := <-p.jobQueue:
            if !ok {
                return
            }
            result := p.processJob(job)
            
            select {
            case p.results <- result:
            case <-ctx.Done():
                return
            }
            
        case <-ctx.Done():
            return
        }
    }
}
```

### Fan-Out/Fan-In
```go
func FanOutFanIn(ctx context.Context, input <-chan Data) <-chan Result {
    // Fan-out to multiple workers
    numWorkers := runtime.NumCPU()
    workers := make([]<-chan Result, numWorkers)
    
    for i := 0; i < numWorkers; i++ {
        workers[i] = worker(ctx, input)
    }
    
    // Fan-in results
    return merge(ctx, workers...)
}

func merge(ctx context.Context, channels ...<-chan Result) <-chan Result {
    out := make(chan Result)
    var wg sync.WaitGroup
    
    wg.Add(len(channels))
    for _, ch := range channels {
        go func(c <-chan Result) {
            defer wg.Done()
            for {
                select {
                case res, ok := <-c:
                    if !ok {
                        return
                    }
                    select {
                    case out <- res:
                    case <-ctx.Done():
                        return
                    }
                case <-ctx.Done():
                    return
                }
            }
        }(ch)
    }
    
    go func() {
        wg.Wait()
        close(out)
    }()
    
    return out
}
```

## Modern Go Features (1.18+)

### Generics
```go
// Generic repository interface
type Repository[T any, ID comparable] interface {
    Save(ctx context.Context, entity T) error
    FindByID(ctx context.Context, id ID) (T, error)
    FindAll(ctx context.Context) ([]T, error)
    Delete(ctx context.Context, id ID) error
}

// Generic result type
type Result[T any] struct {
    Data  T
    Error error
}

func Ok[T any](data T) Result[T] {
    return Result[T]{Data: data}
}

func Err[T any](err error) Result[T] {
    return Result[T]{Error: err}
}

// Generic slice utilities
func Map[T, U any](slice []T, fn func(T) U) []U {
    result := make([]U, len(slice))
    for i, v := range slice {
        result[i] = fn(v)
    }
    return result
}

func Filter[T any](slice []T, fn func(T) bool) []T {
    var result []T
    for _, v := range slice {
        if fn(v) {
            result = append(result, v)
        }
    }
    return result
}
```

### Error Handling (errors.Join)
```go
func ValidateUser(user *User) error {
    var errs []error
    
    if user.Name == "" {
        errs = append(errs, errors.New("name is required"))
    }
    
    if user.Email == "" {
        errs = append(errs, errors.New("email is required"))
    } else if !isValidEmail(user.Email) {
        errs = append(errs, errors.New("invalid email format"))
    }
    
    if user.Age < 0 || user.Age > 150 {
        errs = append(errs, errors.New("invalid age"))
    }
    
    return errors.Join(errs...)
}
```

### Structured Logging (slog)
```go
// Setup structured logger
logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
    Level: slog.LevelInfo,
    ReplaceAttr: func(groups []string, a slog.Attr) slog.Attr {
        if a.Key == slog.TimeKey {
            return slog.Attr{Key: "timestamp", Value: a.Value}
        }
        return a
    },
}))

// Use with context
logger.InfoContext(ctx, "user created",
    slog.String("user_id", user.ID),
    slog.String("email", user.Email),
    slog.Duration("duration", time.Since(start)),
    slog.Group("metrics",
        slog.Int("attempts", 3),
        slog.Float64("success_rate", 0.95),
    ),
)
```

## Version
**Rules Version**: 1.2.0  
**Last Updated**: 2025-08-14  
**Compatible with**: Go 1.21+, Gin, GORM, Clean Architecture, TDD