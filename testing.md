# Testing Strategy Rules

## Test-Driven Development (TDD)

### Red-Green-Refactor Cycle
```go
// Step 1: RED - Write a failing test
func TestCalculator_Add_ShouldReturnSum(t *testing.T) {
    calc := NewCalculator()
    result := calc.Add(2, 3)
    assert.Equal(t, 5, result) // This will fail initially
}

// Step 2: GREEN - Write minimal code to pass
type Calculator struct{}

func (c *Calculator) Add(a, b int) int {
    return a + b // Simplest implementation
}

// Step 3: REFACTOR - Improve code quality
type Calculator struct {
    precision int
}

func (c *Calculator) Add(a, b float64) float64 {
    result := a + b
    return math.Round(result*math.Pow(10, float64(c.precision))) / math.Pow(10, float64(c.precision))
}
```

### Test Organization
```go
// Follow AAA pattern: Arrange, Act, Assert
func TestUserService_CreateUser(t *testing.T) {
    // Arrange
    mockRepo := mocks.NewMockUserRepository(t)
    service := NewUserService(mockRepo)
    request := CreateUserRequest{
        Email: "test@example.com",
        Name:  "Test User",
    }
    
    mockRepo.EXPECT().
        Save(mock.Anything, mock.AnythingOfType("*domain.User")).
        Return(nil)
    
    // Act
    user, err := service.CreateUser(context.Background(), request)
    
    // Assert
    assert.NoError(t, err)
    assert.NotNil(t, user)
    assert.Equal(t, request.Email, user.Email)
}
```

## Test Types and Coverage

### Unit Tests
```go
// domain/entities/user_test.go
func TestUser_Validate(t *testing.T) {
    tests := []struct {
        name    string
        user    User
        wantErr bool
        errMsg  string
    }{
        {
            name: "valid user",
            user: User{
                Email: "valid@email.com",
                Name:  "John Doe",
                Age:   25,
            },
            wantErr: false,
        },
        {
            name: "invalid email",
            user: User{
                Email: "invalid-email",
                Name:  "John Doe",
                Age:   25,
            },
            wantErr: true,
            errMsg:  "invalid email format",
        },
        {
            name: "empty name",
            user: User{
                Email: "valid@email.com",
                Name:  "",
                Age:   25,
            },
            wantErr: true,
            errMsg:  "name is required",
        },
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := tt.user.Validate()
            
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

### Integration Tests
```go
// test/integration/user_repository_test.go
func TestPostgresUserRepository_Integration(t *testing.T) {
    if testing.Short() {
        t.Skip("Skipping integration test")
    }
    
    // Setup test container
    ctx := context.Background()
    container, db := setupTestPostgres(t)
    defer container.Terminate(ctx)
    
    // Run migrations
    runMigrations(t, db)
    
    // Create repository
    repo := postgres.NewUserRepository(db)
    
    t.Run("Save and Find", func(t *testing.T) {
        // Create user
        user := &domain.User{
            ID:    uuid.New().String(),
            Email: "test@example.com",
            Name:  "Test User",
        }
        
        // Save
        err := repo.Save(ctx, user)
        require.NoError(t, err)
        
        // Find
        found, err := repo.FindByID(ctx, user.ID)
        require.NoError(t, err)
        assert.Equal(t, user.Email, found.Email)
        assert.Equal(t, user.Name, found.Name)
    })
    
    t.Run("Find non-existent", func(t *testing.T) {
        _, err := repo.FindByID(ctx, "non-existent")
        assert.ErrorIs(t, err, domain.ErrUserNotFound)
    })
}
```

### End-to-End Tests
```go
// test/e2e/user_flow_test.go
func TestUserFlow_E2E(t *testing.T) {
    if testing.Short() {
        t.Skip("Skipping E2E test")
    }
    
    // Start application
    app := startTestApplication(t)
    defer app.Stop()
    
    client := app.Client()
    
    // Register user
    t.Run("Register", func(t *testing.T) {
        resp, err := client.Post("/api/v1/auth/register", map[string]string{
            "email":    "newuser@example.com",
            "password": "SecurePass123!",
            "name":     "New User",
        })
        
        require.NoError(t, err)
        assert.Equal(t, 201, resp.StatusCode)
        
        var result map[string]interface{}
        json.NewDecoder(resp.Body).Decode(&result)
        assert.Contains(t, result, "token")
    })
    
    // Login
    var token string
    t.Run("Login", func(t *testing.T) {
        resp, err := client.Post("/api/v1/auth/login", map[string]string{
            "email":    "newuser@example.com",
            "password": "SecurePass123!",
        })
        
        require.NoError(t, err)
        assert.Equal(t, 200, resp.StatusCode)
        
        var result map[string]string
        json.NewDecoder(resp.Body).Decode(&result)
        token = result["token"]
    })
    
    // Access protected resource
    t.Run("Access Profile", func(t *testing.T) {
        req, _ := http.NewRequest("GET", "/api/v1/users/profile", nil)
        req.Header.Set("Authorization", "Bearer "+token)
        
        resp, err := client.Do(req)
        require.NoError(t, err)
        assert.Equal(t, 200, resp.StatusCode)
    })
}
```

## Test Fixtures and Helpers

### Test Data Builders
```go
// test/builders/user_builder.go
type UserBuilder struct {
    user domain.User
}

func NewUserBuilder() *UserBuilder {
    return &UserBuilder{
        user: domain.User{
            ID:        uuid.New().String(),
            Email:     "default@example.com",
            Name:      "Default User",
            CreatedAt: time.Now(),
        },
    }
}

func (b *UserBuilder) WithEmail(email string) *UserBuilder {
    b.user.Email = email
    return b
}

func (b *UserBuilder) WithName(name string) *UserBuilder {
    b.user.Name = name
    return b
}

func (b *UserBuilder) WithID(id string) *UserBuilder {
    b.user.ID = id
    return b
}

func (b *UserBuilder) Build() *domain.User {
    return &b.user
}

// Usage
user := NewUserBuilder().
    WithEmail("custom@example.com").
    WithName("Custom User").
    Build()
```

### Test Fixtures
```go
// test/fixtures/fixtures.go
type Fixtures struct {
    Users    []*domain.User
    Orders   []*domain.Order
    Products []*domain.Product
}

func LoadFixtures() *Fixtures {
    return &Fixtures{
        Users: []*domain.User{
            {ID: "user-1", Email: "user1@example.com", Name: "User One"},
            {ID: "user-2", Email: "user2@example.com", Name: "User Two"},
        },
        Products: []*domain.Product{
            {ID: "prod-1", Name: "Product One", Price: 99.99},
            {ID: "prod-2", Name: "Product Two", Price: 149.99},
        },
    }
}

func (f *Fixtures) SeedDatabase(db *sql.DB) error {
    // Insert users
    for _, user := range f.Users {
        _, err := db.Exec(
            "INSERT INTO users (id, email, name) VALUES ($1, $2, $3)",
            user.ID, user.Email, user.Name,
        )
        if err != nil {
            return err
        }
    }
    return nil
}
```

## Mocking Strategies

### Interface Mocking
```go
//go:generate mockgen -source=ports/user_repository.go -destination=mocks/user_repository_mock.go -package=mocks

// ports/user_repository.go
type UserRepository interface {
    Save(ctx context.Context, user *domain.User) error
    FindByID(ctx context.Context, id string) (*domain.User, error)
}

// Using mock in tests
func TestUserService_GetUser(t *testing.T) {
    ctrl := gomock.NewController(t)
    defer ctrl.Finish()
    
    mockRepo := mocks.NewMockUserRepository(ctrl)
    service := NewUserService(mockRepo)
    
    expectedUser := &domain.User{
        ID:    "123",
        Email: "test@example.com",
    }
    
    mockRepo.EXPECT().
        FindByID(gomock.Any(), "123").
        Return(expectedUser, nil)
    
    user, err := service.GetUser(context.Background(), "123")
    
    assert.NoError(t, err)
    assert.Equal(t, expectedUser, user)
}

### Custom Test Doubles
```go
// test/doubles/fake_user_repository.go
type FakeUserRepository struct {
    users map[string]*domain.User
    mu    sync.RWMutex
}

func NewFakeUserRepository() *FakeUserRepository {
    return &FakeUserRepository{
        users: make(map[string]*domain.User),
    }
}

func (r *FakeUserRepository) Save(ctx context.Context, user *domain.User) error {
    r.mu.Lock()
    defer r.mu.Unlock()
    
    if user.ID == "" {
        user.ID = uuid.New().String()
    }
    
    r.users[user.ID] = user
    return nil
}

func (r *FakeUserRepository) FindByID(ctx context.Context, id string) (*domain.User, error) {
    r.mu.RLock()
    defer r.mu.RUnlock()
    
    user, exists := r.users[id]
    if !exists {
        return nil, domain.ErrUserNotFound
    }
    
    return user, nil
}
```

### HTTP Client Mocking
```go
// test/mocks/http_client.go
type MockHTTPClient struct {
    DoFunc func(req *http.Request) (*http.Response, error)
}

func (m *MockHTTPClient) Do(req *http.Request) (*http.Response, error) {
    return m.DoFunc(req)
}

// Usage in tests
func TestExternalAPIClient(t *testing.T) {
    mockClient := &MockHTTPClient{
        DoFunc: func(req *http.Request) (*http.Response, error) {
            // Verify request
            assert.Equal(t, "GET", req.Method)
            assert.Contains(t, req.URL.String(), "/api/users")
            
            // Return mock response
            response := `{"id": "123", "name": "Test User"}`
            return &http.Response{
                StatusCode: 200,
                Body:       io.NopCloser(strings.NewReader(response)),
            }, nil
        },
    }
    
    client := NewAPIClient(mockClient)
    user, err := client.GetUser("123")
    
    assert.NoError(t, err)
    assert.Equal(t, "Test User", user.Name)
}
```

## Test Containers

### Database Container Setup
```go
// test/containers/postgres.go
func SetupPostgresContainer(t *testing.T) (*postgres.Container, *sql.DB) {
    ctx := context.Background()
    
    // Start container
    container, err := postgres.RunContainer(ctx,
        testcontainers.WithImage("postgres:15"),
        postgres.WithDatabase("testdb"),
        postgres.WithUsername("testuser"),
        postgres.WithPassword("testpass"),
        testcontainers.WithWaitStrategy(
            wait.ForLog("database system is ready to accept connections").
                WithOccurrence(2).
                WithStartupTimeout(30*time.Second),
        ),
    )
    require.NoError(t, err)
    
    // Get connection string
    connStr, err := container.ConnectionString(ctx, "sslmode=disable")
    require.NoError(t, err)
    
    // Connect to database
    db, err := sql.Open("postgres", connStr)
    require.NoError(t, err)
    
    // Cleanup function
    t.Cleanup(func() {
        db.Close()
        container.Terminate(ctx)
    })
    
    return container, db
}
```

### Redis Container Setup
```go
// test/containers/redis.go
func SetupRedisContainer(t *testing.T) (*redis.Container, *redis.Client) {
    ctx := context.Background()
    
    container, err := redis.RunContainer(ctx,
        testcontainers.WithImage("redis:7"),
        redis.WithSnapshotting(10, 1),
        redis.WithLogLevel(redis.LogLevelVerbose),
    )
    require.NoError(t, err)
    
    // Get connection details
    host, err := container.Host(ctx)
    require.NoError(t, err)
    
    port, err := container.MappedPort(ctx, "6379")
    require.NoError(t, err)
    
    // Create client
    client := redis.NewClient(&redis.Options{
        Addr: fmt.Sprintf("%s:%s", host, port.Port()),
    })
    
    // Test connection
    _, err = client.Ping(ctx).Result()
    require.NoError(t, err)
    
    t.Cleanup(func() {
        client.Close()
        container.Terminate(ctx)
    })
    
    return container, client
}
```

## Benchmarking

### Performance Benchmarks
```go
// domain/services/calculator_bench_test.go
func BenchmarkCalculator_Add(b *testing.B) {
    calc := NewCalculator()
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _ = calc.Add(100, 200)
    }
}

func BenchmarkCalculator_Complex(b *testing.B) {
    calc := NewCalculator()
    
    // Test different input sizes
    sizes := []int{10, 100, 1000, 10000}
    
    for _, size := range sizes {
        b.Run(fmt.Sprintf("size-%d", size), func(b *testing.B) {
            data := generateTestData(size)
            
            b.ResetTimer()
            b.ReportAllocs()
            
            for i := 0; i < b.N; i++ {
                _ = calc.ProcessBatch(data)
            }
        })
    }
}
```

### Memory Benchmarks
```go
func BenchmarkMemoryAllocation(b *testing.B) {
    b.Run("with-pool", func(b *testing.B) {
        pool := &sync.Pool{
            New: func() interface{} {
                return make([]byte, 1024)
            },
        }
        
        b.ResetTimer()
        b.ReportAllocs()
        
        for i := 0; i < b.N; i++ {
            buf := pool.Get().([]byte)
            // Use buffer
            _ = buf[:10]
            pool.Put(buf)
        }
    })
    
    b.Run("without-pool", func(b *testing.B) {
        b.ResetTimer()
        b.ReportAllocs()
        
        for i := 0; i < b.N; i++ {
            buf := make([]byte, 1024)
            // Use buffer
            _ = buf[:10]
        }
    })
}
```

## Test Coverage

### Coverage Commands
```bash
# Run tests with coverage
go test -coverprofile=coverage.out ./...

# Generate HTML report
go tool cover -html=coverage.out -o coverage.html

# View coverage in terminal
go tool cover -func=coverage.out

# Coverage with race detection
go test -race -coverprofile=coverage.out ./...

# Coverage for specific package
go test -coverprofile=coverage.out -covermode=atomic ./internal/domain/...
```

### Coverage Configuration
```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - uses: actions/setup-go@v4
      with:
        go-version: '1.21'
    
    - name: Run tests with coverage
      run: |
        go test -v -race -coverprofile=coverage.out -covermode=atomic ./...
        go tool cover -func=coverage.out
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.out
        fail_ci_if_error: true
    
    - name: Check coverage threshold
      run: |
        COVERAGE=$(go tool cover -func=coverage.out | grep total | awk '{print $3}' | sed 's/%//')
        echo "Coverage: $COVERAGE%"
        if (( $(echo "$COVERAGE < 80" | bc -l) )); then
          echo "Coverage is below 80%"
          exit 1
        fi
```

## Property-Based Testing

### Using gopter
```go
// domain/entities/user_properties_test.go
import "github.com/leanovate/gopter"

func TestUserProperties(t *testing.T) {
    properties := gopter.NewProperties(nil)
    
    // Property: Email should always be lowercase
    properties.Property("email is always lowercase", prop.ForAll(
        func(email string) bool {
            if !isValidEmail(email) {
                return true // Skip invalid emails
            }
            
            user, err := NewUser(email, "Name")
            if err != nil {
                return false
            }
            
            return user.Email == strings.ToLower(email)
        },
        gen.AlphaString(),
    ))
    
    // Property: Age validation
    properties.Property("age must be between 0 and 150", prop.ForAll(
        func(age int) bool {
            user := &User{Age: age}
            err := user.ValidateAge()
            
            if age < 0 || age > 150 {
                return err != nil
            }
            return err == nil
        },
        gen.Int(),
    ))
    
    properties.TestingRun(t)
}
```

## Mutation Testing

### Using go-mutesting
```bash
# Install mutation testing tool
go install github.com/zimmski/go-mutesting/cmd/go-mutesting@latest

# Run mutation testing
go-mutesting ./internal/domain/...

# Generate HTML report
go-mutesting --html=mutation-report.html ./internal/domain/...
```

## Test Utilities

### Test Helpers
```go
// test/helpers/database.go
func TruncateTables(t *testing.T, db *sql.DB, tables ...string) {
    t.Helper()
    
    for _, table := range tables {
        _, err := db.Exec(fmt.Sprintf("TRUNCATE TABLE %s CASCADE", table))
        require.NoError(t, err)
    }
}

func AssertJSONEqual(t *testing.T, expected, actual string) {
    t.Helper()
    
    var expectedObj, actualObj interface{}
    
    err := json.Unmarshal([]byte(expected), &expectedObj)
    require.NoError(t, err)
    
    err = json.Unmarshal([]byte(actual), &actualObj)
    require.NoError(t, err)
    
    assert.Equal(t, expectedObj, actualObj)
}

func WaitForCondition(t *testing.T, timeout time.Duration, condition func() bool) {
    t.Helper()
    
    deadline := time.Now().Add(timeout)
    ticker := time.NewTicker(100 * time.Millisecond)
    defer ticker.Stop()
    
    for {
        select {
        case <-ticker.C:
            if condition() {
                return
            }
            if time.Now().After(deadline) {
                t.Fatal("timeout waiting for condition")
            }
        }
    }
}
```

### Golden Files
```go
// test/golden/golden_test.go
var updateGolden = flag.Bool("update-golden", false, "update golden files")

func TestGoldenFile(t *testing.T) {
    // Generate output
    output := generateComplexOutput()
    
    // Golden file path
    goldenFile := filepath.Join("testdata", "output.golden")
    
    if *updateGolden {
        // Update golden file
        err := os.WriteFile(goldenFile, []byte(output), 0644)
        require.NoError(t, err)
        return
    }
    
    // Compare with golden file
    expected, err := os.ReadFile(goldenFile)
    require.NoError(t, err)
    
    assert.Equal(t, string(expected), output)
}
```

## Test Organization Best Practices

### Test File Structure
```go
// parallel_test.go - Run tests in parallel
func TestUserService_Parallel(t *testing.T) {
    t.Parallel() // Mark test as parallel
    
    tests := []struct {
        name string
        fn   func(t *testing.T)
    }{
        {"CreateUser", testCreateUser},
        {"UpdateUser", testUpdateUser},
        {"DeleteUser", testDeleteUser},
    }
    
    for _, tt := range tests {
        tt := tt // Capture range variable
        t.Run(tt.name, func(t *testing.T) {
            t.Parallel() // Run subtests in parallel
            tt.fn(t)
        })
    }
}
```

### Test Tags
```go
// +build integration

package integration

// This test only runs with: go test -tags=integration
func TestDatabaseIntegration(t *testing.T) {
    // Integration test code
}
```

### Test Skip Conditions
```go
func TestRequiresDocker(t *testing.T) {
    if !hasDocker() {
        t.Skip("Docker not available")
    }
    // Test with Docker
}

func TestLongRunning(t *testing.T) {
    if testing.Short() {
        t.Skip("Skipping long-running test")
    }
    // Long test
}
```

## Testing Checklist

### Before Committing
- [ ] All tests pass locally
- [ ] Test coverage >= 80%
- [ ] No skipped tests without reason
- [ ] Integration tests pass
- [ ] No test pollution (tests clean up after themselves)
- [ ] Benchmarks show no regression
- [ ] Race detector finds no issues
- [ ] Mock generation is up to date
- [ ] Test documentation is current

### Test Quality Metrics
- **Coverage**: Minimum 80%, target 90%
- **Execution Time**: Unit tests < 1s, Integration < 10s
- **Flakiness**: Zero tolerance for flaky tests
- **Isolation**: Tests must not depend on execution order
- **Clarity**: Test names clearly describe what is being tested

## Version
Rules Version: 1.0.0
Compatible with: Go 1.21+, supports TDD, BDD, and property-based testing