# API Design Guide

## Core API Principles

### Quality Standards
- **Consistency**: Uniform naming, response formats, error handling
- **Simplicity**: Intuitive endpoints that follow REST conventions
- **Security**: Authentication, authorization, input validation
- **Performance**: Efficient queries, caching, rate limiting
- **Documentation**: Complete, accurate, up-to-date API docs

## Complete API Design Reference

This guide provides everything needed to design and implement REST APIs.

## RESTful API Design Principles

### 1. Resource-Oriented Design
**Architecture**: Clean separation between API layer, business logic, and data access

#### Resource Identification
```http
# Collections (plural nouns)
GET    /api/v1/users              # List users
POST   /api/v1/users              # Create user
GET    /api/v1/users/{id}         # Get specific user
PUT    /api/v1/users/{id}         # Update entire user
PATCH  /api/v1/users/{id}         # Partial update
DELETE /api/v1/users/{id}         # Delete user

# Nested resources
GET    /api/v1/users/{id}/orders  # User's orders
POST   /api/v1/users/{id}/orders  # Create order for user

# Actions (when REST doesn't fit)
POST   /api/v1/users/{id}/activate     # Activate user
POST   /api/v1/orders/{id}/cancel      # Cancel order
POST   /api/v1/auth/refresh            # Refresh token
```

#### Resource Naming Conventions
- **Collections**: Use plural nouns (`users`, `orders`, `products`)
- **Documents**: Use singular nouns for specific instances
- **Actions**: Use verbs only when REST doesn't naturally fit
- **Consistency**: Maintain consistent naming across the API

### 2. HTTP Methods and Semantics

#### Method Characteristics
```http
GET    - Safe, Idempotent, Cacheable
POST   - Not Safe, Not Idempotent, Not Cacheable
PUT    - Not Safe, Idempotent, Not Cacheable
PATCH  - Not Safe, Not Idempotent, Not Cacheable
DELETE - Not Safe, Idempotent, Not Cacheable
HEAD   - Safe, Idempotent, Cacheable
OPTIONS- Safe, Idempotent, Cacheable
```

#### Proper Usage
- **GET**: Retrieve data, no side effects
- **POST**: Create resources, trigger actions
- **PUT**: Complete resource replacement
- **PATCH**: Partial resource updates
- **DELETE**: Remove resources

## HTTP Status Codes

### Success Responses
```http
200 OK              # GET, PUT, PATCH success with response body
201 Created         # POST success with resource creation
202 Accepted        # Async operation started
204 No Content      # DELETE success or PUT with no response body
```

### Client Error Responses
```http
400 Bad Request     # Invalid request format or parameters
401 Unauthorized    # Missing or invalid authentication
403 Forbidden       # Authenticated but not authorized for action
404 Not Found       # Resource doesn't exist
405 Method Not Allowed # HTTP method not supported for resource
409 Conflict        # Resource state conflict (e.g., duplicate)
422 Unprocessable Entity # Validation errors
429 Too Many Requests    # Rate limit exceeded
```

### Server Error Responses
```http
500 Internal Server Error # Unexpected server error
502 Bad Gateway          # Upstream service error
503 Service Unavailable  # Service temporarily unavailable
504 Gateway Timeout      # Upstream service timeout
```

## Request and Response Formats

### 1. Standard Request Structure
```typescript
// Input validation and transformation
interface CreateUserRequest {
  email: string;        // Required, valid email format
  name: string;         // Required, 2-100 characters
  password: string;     // Required, minimum 8 characters
  phone?: string;       // Optional, E.164 format
  preferences?: {       // Optional nested object
    newsletter: boolean;
    language: string;
  };
}

// Request validation
const requestSchema = {
  email: { required: true, format: 'email' },
  name: { required: true, minLength: 2, maxLength: 100 },
  password: { required: true, minLength: 8 },
  phone: { optional: true, format: 'e164' }
};
```

### 2. Standard Response Structure
```typescript
// Successful resource response
interface UserResponse {
  id: string;
  email: string;
  name: string;
  phone?: string;
  preferences?: UserPreferences;
  createdAt: string;    // ISO 8601 format
  updatedAt: string;    // ISO 8601 format
  _links?: {            // HATEOAS links
    self: { href: string };
    orders: { href: string };
  };
}

// Collection response with pagination
interface PaginatedResponse<T> {
  data: T[];
  pagination: {
    page: number;
    per_page: number;
    total: number;
    total_pages: number;
    has_next: boolean;
    has_prev: boolean;
  };
  _links?: {
    first: { href: string };
    prev?: { href: string };
    next?: { href: string };
    last: { href: string };
  };
}

// Error response
interface ErrorResponse {
  error: {
    code: string;           # Machine-readable error code
    message: string;        # Human-readable error message
    details?: {             # Field-specific errors
      [field: string]: string;
    };
    trace_id?: string;      # For debugging and support
  };
}
```

## API Versioning Strategy

### 1. URL Path Versioning
> **Reference**: Follows architectural pattern for API evolution

```typescript
// Version-specific route registration
interface APIRouter {
  registerV1Routes(): void;
  registerV2Routes(): void;
  registerV3Routes(): void;
}

// Implementation example
class APIRouterImpl implements APIRouter {
  registerV1Routes(): void {
    this.router.use('/api/v1', v1Routes);
  }
  
  registerV2Routes(): void {
    this.router.use('/api/v2', v2Routes);
  }
}
```

### 2. Backward Compatibility Rules
```typescript
// ✅ SAFE CHANGES (maintain compatibility)
interface UserResponseV2 extends UserResponseV1 {
  phone_number?: string;     // Adding optional fields
  preferences?: UserPrefs;   // Adding new optional objects
}

// ❌ BREAKING CHANGES (require new version)
interface UserResponseBreaking {
  // Removing fields
  // Changing field types
  // Making optional fields required
  // Changing field semantics
}

// Deprecation strategy
interface DeprecationHeaders {
  'Sunset': string;          // RFC 8594 - deprecation date
  'Deprecation': string;     // RFC 8594 - deprecation notice
  'Link': string;           // Link to migration guide
}
```

### 3. Version Negotiation
```typescript
// Header-based version negotiation
interface VersionMiddleware {
  determineVersion(request: Request): string;
  setVersionContext(request: Request, version: string): void;
}

// Content negotiation
const acceptedVersions = [
  'application/vnd.api+json;version=1',
  'application/vnd.api+json;version=2'
];
```

## Authentication and Authorization

### 1. JWT Authentication Implementation
**Security Foundation**: Defense in depth with multiple validation layers

```typescript
interface AuthenticationService {
  authenticate(credentials: Credentials): Promise<AuthResult>;
  validateToken(token: string): Promise<UserContext>;
  refreshToken(refreshToken: string): Promise<TokenPair>;
}

interface JWTPayload {
  sub: string;              // Subject (user ID)
  iss: string;              // Issuer
  aud: string;              // Audience
  exp: number;              // Expiration time
  iat: number;              // Issued at
  jti: string;              // JWT ID
  scope: string[];          // User permissions/roles
}

// Token validation middleware
class JWTAuthMiddleware {
  async validateRequest(request: Request): Promise<UserContext> {
    const authHeader = request.headers.authorization;
    if (!authHeader?.startsWith('Bearer ')) {
      throw new UnauthorizedError('Missing or invalid authorization header');
    }
    
    const token = authHeader.substring(7);
    return this.validateToken(token);
  }
}
```

### 2. Role-Based Access Control
```typescript
interface AuthorizationService {
  hasPermission(
    user: UserContext, 
    resource: string, 
    action: string
  ): Promise<boolean>;
  
  checkResourceAccess(
    user: UserContext,
    resourceType: string,
    resourceId: string,
    action: string
  ): Promise<boolean>;
}

// Usage in route handlers
class UserController {
  @RequireAuth()
  @RequirePermission('users', 'read')
  async getUser(request: AuthenticatedRequest): Promise<UserResponse> {
    const userId = request.params.id;
    
    // Additional resource-level authorization
    if (!await this.canAccessUser(request.user, userId)) {
      throw new ForbiddenError('Cannot access this user');
    }
    
    return this.userService.getUser(userId);
  }
}
```

## Rate Limiting and Throttling

### 1. Rate Limiting Strategies
```typescript
interface RateLimiter {
  checkLimit(clientId: string, endpoint: string): Promise<RateLimitResult>;
  resetLimit(clientId: string, endpoint: string): Promise<void>;
}

interface RateLimitResult {
  allowed: boolean;
  remaining: number;
  resetTime: Date;
  retryAfter?: number;  // Seconds to wait before retry
}

// Token bucket implementation
class TokenBucketRateLimiter implements RateLimiter {
  async checkLimit(clientId: string, endpoint: string): Promise<RateLimitResult> {
    const bucket = await this.getBucket(clientId, endpoint);
    
    if (bucket.tokens >= 1) {
      bucket.tokens -= 1;
      await this.updateBucket(clientId, endpoint, bucket);
      
      return {
        allowed: true,
        remaining: bucket.tokens,
        resetTime: bucket.nextRefill
      };
    }
    
    return {
      allowed: false,
      remaining: 0,
      resetTime: bucket.nextRefill,
      retryAfter: this.calculateRetryAfter(bucket.nextRefill)
    };
  }
}
```

### 2. Rate Limit Headers
```http
# Standard rate limit headers
X-RateLimit-Limit: 1000        # Total requests allowed per window
X-RateLimit-Remaining: 999     # Requests remaining in current window
X-RateLimit-Reset: 1640995200  # Unix timestamp when window resets
Retry-After: 60                # Seconds to wait before retry (429 only)
```

## API Documentation

### 1. OpenAPI Specification
```yaml
openapi: 3.0.3
info:
  title: User Management API
  version: 1.0.0
  description: Comprehensive user management system API
  contact:
    name: API Support
    url: https://example.com/support
    email: support@example.com
  license:
    name: Apache 2.0
    url: https://www.apache.org/licenses/LICENSE-2.0.html

servers:
  - url: https://api.example.com/v1
    description: Production server
  - url: https://api-staging.example.com/v1
    description: Staging server

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

### 2. Documentation Standards
```typescript
// Comprehensive endpoint documentation
/**
 * @openapi
 * /users:
 *   post:
 *     summary: Create a new user
 *     description: |
 *       Creates a new user account with the provided information.
 *       Email addresses must be unique across the system.
 *     tags: [Users]
 *     security:
 *       - BearerAuth: []
 *     requestBody:
 *       required: true
 *       content:
 *         application/json:
 *           schema:
 *             $ref: '#/components/schemas/CreateUserRequest'
 *           examples:
 *             basic:
 *               summary: Basic user creation
 *               value:
 *                 email: "john.doe@example.com"
 *                 name: "John Doe"
 *                 password: "SecurePassword123!"
 *     responses:
 *       201:
 *         description: User created successfully
 *         content:
 *           application/json:
 *             schema:
 *               $ref: '#/components/schemas/UserResponse'
 *       400:
 *         $ref: '#/components/responses/BadRequest'
 *       409:
 *         $ref: '#/components/responses/Conflict'
 *       422:
 *         $ref: '#/components/responses/ValidationError'
 */
```

## API Testing Strategies

### 1. Contract Testing
> **Reference**: See [Testing Strategy](./testing-strategy.md) for comprehensive testing approaches

```typescript
// API contract validation
interface ContractTest {
  validateRequest(endpoint: string, method: string, data: any): ValidationResult;
  validateResponse(endpoint: string, method: string, response: any): ValidationResult;
}

// OpenAPI schema validation
class OpenAPIContractTest implements ContractTest {
  constructor(private schema: OpenAPISchema) {}
  
  validateRequest(endpoint: string, method: string, data: any): ValidationResult {
    const schema = this.getRequestSchema(endpoint, method);
    return this.validator.validate(data, schema);
  }
}
```

### 2. Integration Testing
```typescript
// API integration test example
describe('User API Integration', () => {
  let testServer: TestServer;
  let authToken: string;
  
  beforeAll(async () => {
    testServer = await createTestServer();
    authToken = await getTestAuthToken();
  });
  
  afterAll(async () => {
    await testServer.close();
  });
  
  describe('POST /api/v1/users', () => {
    it('should create user with valid data', async () => {
      const userData = {
        email: 'test@example.com',
        name: 'Test User',
        password: 'SecurePass123!'
      };
      
      const response = await testServer
        .request()
        .post('/api/v1/users')
        .set('Authorization', `Bearer ${authToken}`)
        .send(userData)
        .expect(201);
      
      expect(response.body).toMatchObject({
        id: expect.any(String),
        email: userData.email,
        name: userData.name,
        createdAt: expect.any(String),
        updatedAt: expect.any(String)
      });
      
      // Verify password is not returned
      expect(response.body.password).toBeUndefined();
    });
  });
});
```

## Error Handling Patterns

### 1. Structured Error Responses
**Error Philosophy**: Fail fast, provide clear feedback, maintain system stability

```typescript
// Error hierarchy
abstract class APIError extends Error {
  abstract statusCode: number;
  abstract code: string;
  
  constructor(message: string, public details?: Record<string, any>) {
    super(message);
  }
}

class ValidationError extends APIError {
  statusCode = 422;
  code = 'VALIDATION_ERROR';
  
  constructor(errors: Record<string, string>) {
    super('Validation failed');
    this.details = errors;
  }
}

class NotFoundError extends APIError {
  statusCode = 404;
  code = 'RESOURCE_NOT_FOUND';
}

class ConflictError extends APIError {
  statusCode = 409;
  code = 'RESOURCE_CONFLICT';
}
```

### 2. Global Error Handler
```typescript
interface ErrorHandler {
  handleError(error: Error, request: Request, response: Response): void;
}

class APIErrorHandler implements ErrorHandler {
  handleError(error: Error, request: Request, response: Response): void {
    // Log error with context
    this.logger.error('API Error', {
      error: error.message,
      stack: error.stack,
      requestId: request.id,
      method: request.method,
      url: request.url,
      userAgent: request.get('User-Agent'),
      ip: request.ip
    });
    
    if (error instanceof APIError) {
      return this.handleAPIError(error, response);
    }
    
    // Handle unexpected errors
    return this.handleUnexpectedError(error, response);
  }
  
  private handleAPIError(error: APIError, response: Response): void {
    response.status(error.statusCode).json({
      error: {
        code: error.code,
        message: error.message,
        details: error.details
      }
    });
  }
}
```

## Performance and Caching

### 1. Caching Strategies
```typescript
// Cache control headers
interface CacheConfig {
  maxAge?: number;        // Cache duration in seconds
  sMaxAge?: number;       // Shared cache duration
  noCache?: boolean;      // Force revalidation
  noStore?: boolean;      # Prevent storage
  mustRevalidate?: boolean;
  etag?: string;          // Entity tag for validation
  lastModified?: Date;    // Last modification time
}

class CacheMiddleware {
  setCacheHeaders(response: Response, config: CacheConfig): void {
    const directives: string[] = [];
    
    if (config.maxAge !== undefined) {
      directives.push(`max-age=${config.maxAge}`);
    }
    
    if (config.noCache) {
      directives.push('no-cache');
    }
    
    response.set('Cache-Control', directives.join(', '));
    
    if (config.etag) {
      response.set('ETag', config.etag);
    }
  }
}
```

### 2. Compression and Content Encoding
```http
# Request headers
Accept-Encoding: gzip, deflate, br

# Response headers
Content-Encoding: gzip
Vary: Accept-Encoding
```

## API Monitoring and Observability

### 1. Request/Response Logging
```typescript
interface APIMetrics {
  requestCount: number;
  responseTime: number;
  errorRate: number;
  statusCodeDistribution: Record<number, number>;
}

class MetricsCollector {
  recordRequest(request: Request, response: Response, duration: number): void {
    this.metrics.increment('api.requests.total', {
      method: request.method,
      endpoint: this.normalizeEndpoint(request.path),
      status_code: response.statusCode.toString()
    });
    
    this.metrics.histogram('api.request.duration', duration, {
      method: request.method,
      endpoint: this.normalizeEndpoint(request.path)
    });
  }
}
```

### 2. Health Check Endpoints
```typescript
interface HealthCheckService {
  checkDatabase(): Promise<HealthStatus>;
  checkExternalServices(): Promise<HealthStatus>;
  checkOverallHealth(): Promise<OverallHealth>;
}

// Standard health check endpoint
app.get('/health', async (req, res) => {
  const health = await healthCheckService.checkOverallHealth();
  
  const statusCode = health.status === 'healthy' ? 200 : 503;
  res.status(statusCode).json(health);
});
```

## Version Management

### Changelog
- **v1.0.0** (2024-01-15): Initial API implementation guide
  - Established RESTful API design principles
  - Defined HTTP status code usage and request/response formats
  - Created versioning strategy and backward compatibility rules
  - Added authentication, authorization, and rate limiting patterns
  - Included comprehensive documentation and testing strategies
  - Established error handling and performance optimization guidelines

### Version
**Rules Version**: 1.0.0  
**Last Updated**: 2024-01-15  
**Next Review**: 2024-04-15  
**Compatibility**: REST APIs, OpenAPI 3.0+, HTTP/1.1 and HTTP/2