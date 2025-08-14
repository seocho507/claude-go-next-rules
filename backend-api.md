# API Design and Documentation Rules

## RESTful API Design

### Resource Naming Conventions
```
# Collections (plural nouns)
GET    /api/v1/users           # List users
POST   /api/v1/users           # Create user
GET    /api/v1/users/{id}      # Get specific user
PUT    /api/v1/users/{id}      # Update entire user
PATCH  /api/v1/users/{id}      # Partial update
DELETE /api/v1/users/{id}      # Delete user

# Nested resources
GET    /api/v1/users/{id}/orders       # User's orders
POST   /api/v1/users/{id}/orders       # Create order for user
GET    /api/v1/orders/{id}/items       # Order items

# Actions (when REST doesn't fit)
POST   /api/v1/users/{id}/activate     # Activate user
POST   /api/v1/orders/{id}/cancel      # Cancel order
POST   /api/v1/auth/refresh            # Refresh token
```

### HTTP Status Codes
```go
// Success responses
200 OK              // GET, PUT, PATCH success
201 Created         // POST success with resource creation
202 Accepted        // Async operation started
204 No Content      // DELETE success or PUT with no response body

// Client errors
400 Bad Request     // Invalid request format
401 Unauthorized    // Missing or invalid authentication
403 Forbidden       // Authenticated but not authorized
404 Not Found       // Resource doesn't exist
409 Conflict        // Resource state conflict
422 Unprocessable   // Validation errors
429 Too Many Req    // Rate limit exceeded

// Server errors
500 Internal Error  // Unexpected server error
502 Bad Gateway     // Upstream service error
503 Unavailable     // Service temporarily unavailable
504 Gateway Timeout // Upstream service timeout
```

### Request/Response Format
```go
// Standard request structure
type CreateUserRequest struct {
    Email    string `json:"email" validate:"required,email"`
    Name     string `json:"name" validate:"required,min=2,max=100"`
    Password string `json:"password" validate:"required,min=8"`
    Phone    string `json:"phone,omitempty" validate:"omitempty,e164"`
}

// Standard response structure
type UserResponse struct {
    ID        string    `json:"id"`
    Email     string    `json:"email"`
    Name      string    `json:"name"`
    Phone     *string   `json:"phone,omitempty"`
    CreatedAt time.Time `json:"created_at"`
    UpdatedAt time.Time `json:"updated_at"`
}

// Pagination response
type PaginatedResponse[T any] struct {
    Data       []T            `json:"data"`
    Pagination PaginationMeta `json:"pagination"`
}

type PaginationMeta struct {
    Page       int `json:"page"`
    PerPage    int `json:"per_page"`
    Total      int `json:"total"`
    TotalPages int `json:"total_pages"`
    HasNext    bool `json:"has_next"`
    HasPrev    bool `json:"has_prev"`
}

// Error response
type ErrorResponse struct {
    Error ErrorDetail `json:"error"`
}

type ErrorDetail struct {
    Code    string            `json:"code"`
    Message string            `json:"message"`
    Details map[string]string `json:"details,omitempty"`
}
```

## API Versioning

### URL Path Versioning Strategy
```go
// routes/v1/routes.go
func RegisterV1Routes(r *mux.Router) {
    v1 := r.PathPrefix("/api/v1").Subrouter()
    
    // User routes
    v1.HandleFunc("/users", handlers.ListUsersV1).Methods("GET")
    v1.HandleFunc("/users", handlers.CreateUserV1).Methods("POST")
    v1.HandleFunc("/users/{id}", handlers.GetUserV1).Methods("GET")
    v1.HandleFunc("/users/{id}", handlers.UpdateUserV1).Methods("PUT")
    v1.HandleFunc("/users/{id}", handlers.DeleteUserV1).Methods("DELETE")
}

// routes/v2/routes.go
func RegisterV2Routes(r *mux.Router) {
    v2 := r.PathPrefix("/api/v2").Subrouter()
    
    // V2 with enhanced features
    v2.HandleFunc("/users", handlers.ListUsersV2).Methods("GET")
    v2.HandleFunc("/users", handlers.CreateUserV2).Methods("POST")
    // ... other routes
}
```

### Backward Compatibility Rules
```go
// ✅ GOOD: Adding optional fields
type UserResponseV2 struct {
    UserResponseV1
    PhoneNumber *string   `json:"phone_number,omitempty"`
    Preferences *UserPrefs `json:"preferences,omitempty"`
}

// ❌ BAD: Removing or changing existing fields
type UserResponseBad struct {
    // ID field removed - breaks compatibility
    EmailAddress string `json:"email_address"` // Changed from "email"
}

// ✅ GOOD: Deprecation with notice
// @deprecated Use /api/v2/users instead. Will be removed in v3.0
func GetUserV1(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Sunset", "Sat, 01 Jan 2025 00:00:00 GMT")
    w.Header().Set("Deprecation", "true")
    // Handle request...
}
```

### API Evolution Strategy
```go
// Version negotiation via headers
func VersionMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        version := r.Header.Get("API-Version")
        if version == "" {
            version = "v1" // Default version
        }
        
        ctx := context.WithValue(r.Context(), "api_version", version)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

## OpenAPI/Swagger Documentation

### Swagger Annotations
```go
// handlers/user_handler.go

// ListUsers godoc
// @Summary List all users
// @Description Get a list of all users with optional filtering and pagination
// @Tags users
// @Accept json
// @Produce json
// @Param page query int false "Page number" default(1)
// @Param per_page query int false "Items per page" default(20)
// @Param search query string false "Search term"
// @Param sort query string false "Sort field" Enums(name, email, created_at)
// @Param order query string false "Sort order" Enums(asc, desc)
// @Success 200 {object} PaginatedResponse[UserResponse]
// @Failure 400 {object} ErrorResponse
// @Failure 401 {object} ErrorResponse
// @Failure 500 {object} ErrorResponse
// @Security BearerAuth
// @Router /api/v1/users [get]
func (h *UserHandler) ListUsers(w http.ResponseWriter, r *http.Request) {
    // Implementation
}

// CreateUser godoc
// @Summary Create a new user
// @Description Create a new user with the provided information
// @Tags users
// @Accept json
// @Produce json
// @Param user body CreateUserRequest true "User creation request"
// @Success 201 {object} UserResponse
// @Failure 400 {object} ErrorResponse "Invalid request"
// @Failure 409 {object} ErrorResponse "User already exists"
// @Failure 422 {object} ErrorResponse "Validation error"
// @Failure 500 {object} ErrorResponse
// @Security BearerAuth
// @Router /api/v1/users [post]
func (h *UserHandler) CreateUser(w http.ResponseWriter, r *http.Request) {
    // Implementation
}
```

## API Testing

### Testing API Endpoints
```go
// test/integration/user_api_test.go
func TestUserAPI_Integration(t *testing.T) {
    server := setupTestServer(t)
    defer server.Close()
    
    client := &http.Client{}
    
    t.Run("Create User", func(t *testing.T) {
        payload := `{
            "email": "test@example.com",
            "name": "Test User",
            "password": "SecurePass123!"
        }`
        
        req, _ := http.NewRequest("POST", server.URL+"/api/v1/users", 
            strings.NewReader(payload))
        req.Header.Set("Content-Type", "application/json")
        
        resp, err := client.Do(req)
        require.NoError(t, err)
        defer resp.Body.Close()
        
        assert.Equal(t, 201, resp.StatusCode)
        
        var user UserResponse
        err = json.NewDecoder(resp.Body).Decode(&user)
        require.NoError(t, err)
        assert.Equal(t, "test@example.com", user.Email)
    })
}
```

### API Contract Testing
```go
// Ensure API responses match OpenAPI specification
func TestAPIContract(t *testing.T) {
    // Load OpenAPI spec
    spec := loadOpenAPISpec(t)
    
    // Test all endpoints against spec
    testEndpointAgainstSpec(t, spec, "POST", "/api/v1/users", createUserPayload)
    testEndpointAgainstSpec(t, spec, "GET", "/api/v1/users/{id}", nil)
}
```

## Rate Limiting

### Implementation
```go
// middleware/rate_limit.go
import "golang.org/x/time/rate"

type RateLimiter struct {
    limiter *rate.Limiter
    clients map[string]*rate.Limiter
    mu      sync.RWMutex
}

func NewRateLimiter(rps rate.Limit, burst int) *RateLimiter {
    return &RateLimiter{
        limiter: rate.NewLimiter(rps, burst),
        clients: make(map[string]*rate.Limiter),
    }
}

func (rl *RateLimiter) GetLimiter(clientID string) *rate.Limiter {
    rl.mu.RLock()
    limiter, exists := rl.clients[clientID]
    rl.mu.RUnlock()
    
    if !exists {
        rl.mu.Lock()
        limiter = rate.NewLimiter(rate.Limit(10), 20) // 10 RPS, burst 20
        rl.clients[clientID] = limiter
        rl.mu.Unlock()
    }
    
    return limiter
}

func (rl *RateLimiter) Middleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        clientID := getClientID(r) // IP or API key
        limiter := rl.GetLimiter(clientID)
        
        if !limiter.Allow() {
            http.Error(w, "Rate limit exceeded", http.StatusTooManyRequests)
            return
        }
        
        next.ServeHTTP(w, r)
    })
}
```

## Authentication & Authorization

### JWT Authentication
```go
// middleware/auth.go
func JWTAuthMiddleware(secret []byte) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            authHeader := r.Header.Get("Authorization")
            if authHeader == "" {
                http.Error(w, "Authorization header required", http.StatusUnauthorized)
                return
            }
            
            tokenString := strings.TrimPrefix(authHeader, "Bearer ")
            token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
                if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
                    return nil, fmt.Errorf("unexpected signing method: %v", token.Header["alg"])
                }
                return secret, nil
            })
            
            if err != nil || !token.Valid {
                http.Error(w, "Invalid token", http.StatusUnauthorized)
                return
            }
            
            claims, ok := token.Claims.(jwt.MapClaims)
            if !ok {
                http.Error(w, "Invalid token claims", http.StatusUnauthorized)
                return
            }
            
            // Add user info to context
            ctx := context.WithValue(r.Context(), "user_id", claims["user_id"])
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}
```

### Role-Based Access Control
```go
// middleware/rbac.go
func RequireRole(roles ...string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            userRole := getUserRole(r.Context())
            
            hasPermission := false
            for _, role := range roles {
                if userRole == role {
                    hasPermission = true
                    break
                }
            }
            
            if !hasPermission {
                http.Error(w, "Insufficient permissions", http.StatusForbidden)
                return
            }
            
            next.ServeHTTP(w, r)
        })
    }
}

// Usage
router.Handle("/api/v1/admin/users", 
    JWTAuthMiddleware(secret)(
        RequireRole("admin")(
            http.HandlerFunc(AdminUsersHandler)
        )
    )
).Methods("GET")
```

## API Documentation Best Practices

### Documentation Standards
- **Completeness**: Document all endpoints, parameters, and responses
- **Examples**: Provide request/response examples for each endpoint
- **Error Codes**: Document all possible error scenarios
- **Authentication**: Clearly specify authentication requirements
- **Versioning**: Document version changes and deprecation timeline

### Swagger Configuration
```go
// @title User Management API
// @version 1.0
// @description A comprehensive user management system API
// @termsOfService http://swagger.io/terms/

// @contact.name API Support
// @contact.url http://www.example.com/support
// @contact.email support@example.com

// @license.name Apache 2.0
// @license.url http://www.apache.org/licenses/LICENSE-2.0.html

// @host localhost:8080
// @BasePath /api/v1

// @securityDefinitions.apikey BearerAuth
// @in header
// @name Authorization
// @description Enter 'Bearer' followed by a space and your JWT token

package main
```

---

## Version Management

### Changelog
- **v1.0.0** (2024-01-15): Initial API design rules and conventions
  - RESTful API design patterns
  - HTTP status code standards
  - Request/response format specifications
  - OpenAPI documentation guidelines
  - Rate limiting implementation
  - Authentication and authorization patterns

### Version
**Rules Version**: 1.0.0  
**Last Updated**: 2024-01-15  
**Compatible with**: REST APIs, Go 1.21+, OpenAPI 3.0+