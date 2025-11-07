# Seam-Driven Development (SDD) v2.0: Enhanced Implementation Guide

## Executive Summary

Seam-Driven Development is a contract-first methodology that eliminates the 70% integration wall by defining all data boundaries (seams) as immutable TypeScript contracts BEFORE implementation. This enables parallel development, guarantees type-safe integration, and achieves 95%+ first-try integration success.

**v2.0 Enhancements**: Added granularity guidelines, evolution protocols, real-time patterns, distributed systems support, performance contracts, team coordination workflows, and observability integration.

---

## Part 1: Core Methodology

### The 8-Step Process

1. **UNDERSTAND** - Parse requirements/PRD/user stories
2. **IDENTIFY** - Extract ALL data boundaries between components
3. **DEFINE** - Create TypeScript interfaces for every seam
4. **TEST CONTRACTS** - Validate contract compilation and completeness
5. **BUILD UI** - Implement frontend with mock data
6. **TEST MOCKS** - Verify mock data matches contracts exactly
7. **IMPLEMENT** - Build backend services matching contracts
8. **INTEGRATE** - Switch from mocks to real services (works immediately)

### Key Principles

- **Contract Immutability**: Once frozen, contracts don't change during implementation
- **Mock-First Development**: Never blocked waiting for dependencies
- **Type Safety Throughout**: No `any` types, full TypeScript coverage
- **Regeneration Over Debugging**: Fix contract → regenerate both sides
- **Requirements Traceability**: Every contract traces back to a requirement
- **Parallel Development**: Frontend and backend work simultaneously

---

## Part 2: Seam Granularity Guidelines (NEW)

### Rule 1: One Business Operation = One Seam

```typescript
// ✅ GOOD: Separate seams per operation
interface CreateUserSeam {
  request: { email: string; password: string; };
  response: { userId: string; };
}

interface UpdateUserSeam {
  request: { userId: string; updates: Partial<User>; };
  response: { user: User; };
}

interface DeleteUserSeam {
  request: { userId: string; };
  response: { success: boolean; };
}

// ❌ BAD: Combined operations become unwieldy
interface UserCRUDSeam {
  operation: 'create' | 'update' | 'delete';
  data: any; // Type safety lost!
}
```

### Rule 2: Query Variations = Parameters, Not New Seams

```typescript
// ✅ GOOD: One seam with flexible filters
interface GetUsersSeam {
  request: {
    filters?: {
      role?: string[];
      active?: boolean;
      search?: string;
      dateRange?: { start: Date; end: Date; };
    };
    pagination: {
      page: number;
      pageSize: number;
    };
    sort?: {
      field: keyof User;
      direction: 'asc' | 'desc';
    };
  };
  response: {
    users: User[];
    pagination: {
      total: number;
      hasMore: boolean;
    };
  };
}

// ❌ BAD: Seam explosion
interface GetActiveUsersSeam { ... }
interface GetAdminUsersSeam { ... }
interface SearchUsersSeam { ... }
interface GetUsersByDateSeam { ... }
// 100s of variants...
```

### Rule 3: UI-Driven Granularity

**Principle**: If UI has separate screens/components with distinct data needs, they need separate seams.

```typescript
// Dashboard screen needs summary data
interface DashboardDataSeam {
  response: {
    userCount: number;
    recentActivity: Activity[];
    metrics: Metric[];
  };
}

// Profile screen needs detailed user data
interface ProfileDataSeam {
  request: { userId: string; };
  response: {
    user: DetailedUser;
    preferences: UserPreferences;
    history: UserHistory;
  };
}

// Don't combine into DashboardAndProfileSeam
```

### Rule 4: Domain Boundaries Define Seams

```typescript
// ✅ GOOD: Respect domain boundaries
interface AuthSeam { ... }      // Authentication domain
interface UserSeam { ... }      // User management domain
interface OrderSeam { ... }     // Order domain
interface PaymentSeam { ... }   // Payment domain

// Compose at UI layer when needed
interface CheckoutViewModel {
  user: UserSeam['response'];
  order: OrderSeam['response'];
  payment: PaymentSeam['response'];
}
```

---

## Part 3: Contract Evolution Protocol (NEW)

### Additive Changes (Safe - No Breaking)

```typescript
// Version 1: Initial contract
interface UserSeamV1 {
  id: string;
  name: string;
}

// Version 1.1: Add optional fields (backward compatible)
interface UserSeam extends UserSeamV1 {
  email?: string;        // Optional = safe
  avatar?: string;       // Optional = safe
  preferences?: {        // Optional nested = safe
    theme: 'light' | 'dark';
  };
}

// Backend must support:
// - Old clients (send only V1 fields)
// - New clients (send V1 + new fields)
```

### Breaking Changes (Requires Versioning)

```typescript
// Version 1
interface UserSeamV1 {
  id: string;
  name: string;
}

// Version 2: Breaking change
interface UserSeamV2 {
  id: string;
  fullName: string;      // Renamed: name → fullName (BREAKING)
  email: string;         // Required: optional → required (BREAKING)
}

// Migration Protocol:
// 1. Deploy V2 endpoint at /api/v2/users
// 2. Keep V1 endpoint at /api/v1/users for 2 sprints
// 3. Frontend migrates to V2
// 4. Deprecate V1 after grace period
```

### Emergency Mid-Sprint Changes

```markdown
## Emergency Contract Change Process

**Scenario**: Requirements change mid-sprint, contract must update.

**Protocol**:
1. **Assess**: Is this additive or breaking?
2. **If Additive**:
   - Update contract immediately
   - Update backend to support new fields
   - Frontend can adopt when ready (optional fields)
3. **If Breaking**:
   - Create GitHub issue: "Emergency Contract Change: [SeamName]"
   - Get approval from Tech Lead + Product Owner
   - Create V2 contract
   - Backend supports both V1 + V2
   - Schedule frontend migration
4. **Update Requirement Tracing**:
   - Add comment explaining why changed
   - Reference new requirement ID
```

### Deprecation Strategy

```typescript
interface UserSeam {
  id: string;
  name: string;

  /**
   * @deprecated Since 2025-01-15. Use `preferences.contactTime` instead.
   * Will be removed in v3.0 (2025-04-01).
   * @requirement PROF-015 (deprecated per JIRA-4521)
   */
  preferredContactTime?: string;
}
```

---

## Part 4: External API Integration Pattern (NEW)

### Problem: You Don't Control Third-Party APIs

Stripe, Auth0, Google Maps don't follow your seam conventions.

### Solution: Adapter Pattern with Internal Contracts

```typescript
// Step 1: Define YOUR internal contract (what your app needs)
interface PaymentSeam {
  request: {
    amount: number;      // In dollars
    currency: string;
    userId: string;
  };
  response: {
    success: boolean;
    transactionId: string;
    receiptUrl: string;
  };
  errors: {
    INSUFFICIENT_FUNDS: { balance: number; };
    CARD_DECLINED: { reason: string; };
    NETWORK_ERROR: { retryable: boolean; };
  };
}

// Step 2: Create adapter that maps external API → your contract
class StripePaymentAdapter implements IPaymentGateway<PaymentSeam> {
  async process(req: PaymentSeam['request']): Promise<ApiResponse<PaymentSeam['response']>> {
    try {
      // Map YOUR contract → Stripe's API
      const stripeResult = await stripe.charges.create({
        amount: req.amount * 100,  // Stripe uses cents
        currency: req.currency,
        customer: req.userId,
        // ... other Stripe-specific fields
      });

      // Map Stripe's response → YOUR contract
      return {
        success: true,
        data: {
          success: stripeResult.status === 'succeeded',
          transactionId: stripeResult.id,
          receiptUrl: stripeResult.receipt_url,
        },
      };
    } catch (error: any) {
      // Map Stripe errors → YOUR error contract
      if (error.code === 'insufficient_funds') {
        return {
          success: false,
          error: {
            code: 'INSUFFICIENT_FUNDS',
            message: 'Payment failed due to insufficient funds',
            balance: error.balance,
          },
        };
      }
      // ... handle other Stripe error codes
    }
  }
}

// Step 3: Mock adapter for development
class MockPaymentAdapter implements IPaymentGateway<PaymentSeam> {
  async process(req: PaymentSeam['request']): Promise<ApiResponse<PaymentSeam['response']>> {
    await delay(500); // Simulate network

    // Simulate success/failure based on amount
    if (req.amount > 10000) {
      return {
        success: false,
        error: {
          code: 'INSUFFICIENT_FUNDS',
          message: 'Mock: Amount too large',
          balance: 5000,
        },
      };
    }

    return {
      success: true,
      data: {
        success: true,
        transactionId: `mock_${Date.now()}`,
        receiptUrl: 'https://mock.receipt/123',
      },
    };
  }
}

// Step 4: Test adapter independently
describe('StripePaymentAdapter', () => {
  it('maps internal contract to Stripe API correctly', async () => {
    const adapter = new StripePaymentAdapter();
    const result = await adapter.process({
      amount: 100,
      currency: 'USD',
      userId: 'user123',
    });

    expect(result.success).toBe(true);
    expect(result.data?.transactionId).toBeDefined();
  });

  it('handles Stripe errors and maps to contract errors', async () => {
    // Mock Stripe to throw error
    stripe.charges.create = jest.fn().mockRejectedValue({
      code: 'insufficient_funds',
      balance: 50,
    });

    const adapter = new StripePaymentAdapter();
    const result = await adapter.process({ amount: 100, currency: 'USD', userId: 'user123' });

    expect(result.success).toBe(false);
    expect(result.error?.code).toBe('INSUFFICIENT_FUNDS');
  });
});
```

### Key Principle: External APIs Get Adapters, Not Seams

- **Don't**: Create `StripeSeam` that mimics Stripe's API
- **Do**: Create `PaymentSeam` that defines what YOUR app needs
- **Do**: Adapter translates between your contract and Stripe

---

## Part 5: Real-Time & Event-Driven Seams (NEW)

### WebSocket Seam Pattern

```typescript
interface RealtimeSeam<TEvents> {
  // Connection lifecycle
  connection: {
    connect: () => Promise<void>;
    disconnect: () => void;
    state: 'disconnected' | 'connecting' | 'connected' | 'reconnecting';
    reconnectionStrategy: {
      maxAttempts: number;
      backoff: 'linear' | 'exponential';
      baseDelay: number; // ms
    };
  };

  // Event definitions (all possible events)
  events: TEvents;

  // Subscription management
  subscribe: <K extends keyof TEvents>(
    event: K,
    handler: (data: TEvents[K]) => void
  ) => UnsubscribeFn;

  // Publishing (if bidirectional)
  publish?: <K extends keyof TEvents>(
    event: K,
    data: TEvents[K]
  ) => Promise<void>;
}

// Example: Chat application
interface ChatSeam extends RealtimeSeam<{
  // Inbound events
  'message:received': {
    id: string;
    from: string;
    content: string;
    timestamp: Date;
  };
  'user:joined': {
    userId: string;
    username: string;
  };
  'user:left': {
    userId: string;
  };
  'typing:indicator': {
    userId: string;
    isTyping: boolean;
  };
}> {}

// Mock implementation
class MockChatService implements ChatSeam {
  private handlers = new Map<string, Set<Function>>();
  connection = {
    state: 'disconnected' as const,
    connect: async () => {
      this.connection.state = 'connecting';
      await delay(100);
      this.connection.state = 'connected';
    },
    disconnect: () => {
      this.connection.state = 'disconnected';
    },
    reconnectionStrategy: {
      maxAttempts: 5,
      backoff: 'exponential' as const,
      baseDelay: 1000,
    },
  };

  subscribe<K extends keyof ChatSeam['events']>(
    event: K,
    handler: (data: ChatSeam['events'][K]) => void
  ): UnsubscribeFn {
    if (!this.handlers.has(event as string)) {
      this.handlers.set(event as string, new Set());
    }
    this.handlers.get(event as string)!.add(handler);

    return () => {
      this.handlers.get(event as string)?.delete(handler);
    };
  }

  // Test helper: Simulate receiving events
  simulateEvent<K extends keyof ChatSeam['events']>(
    event: K,
    data: ChatSeam['events'][K]
  ) {
    const handlers = this.handlers.get(event as string);
    handlers?.forEach(handler => handler(data));
  }
}

// Usage in tests
describe('ChatComponent', () => {
  it('displays messages when received', async () => {
    const mockChat = new MockChatService();
    const component = new ChatComponent(mockChat);

    await mockChat.connection.connect();

    mockChat.simulateEvent('message:received', {
      id: '1',
      from: 'Alice',
      content: 'Hello!',
      timestamp: new Date(),
    });

    expect(component.messages).toHaveLength(1);
    expect(component.messages[0].content).toBe('Hello!');
  });
});
```

### Server-Sent Events (SSE) Seam

```typescript
interface SSESeam<TEvents> {
  // One-way: server → client
  connect: (url: string) => Promise<EventSource>;
  disconnect: () => void;

  events: TEvents;

  onEvent: <K extends keyof TEvents>(
    event: K,
    handler: (data: TEvents[K]) => void
  ) => void;

  onError: (handler: (error: Error) => void) => void;
}

// Example: Stock price updates
interface StockPriceSeam extends SSESeam<{
  'price:update': {
    symbol: string;
    price: number;
    change: number;
    timestamp: Date;
  };
  'market:closed': {
    closingTime: Date;
  };
}> {}
```

### Event Bus Seam (Microservices)

```typescript
interface EventBusSeam<TEventSchema> {
  eventName: string;
  schema: TEventSchema;

  // Publisher contract
  publish: (data: TEventSchema) => Promise<void>;

  // Subscriber contract
  subscribe: (handler: (data: TEventSchema) => Promise<void>) => UnsubscribeFn;

  // Delivery guarantees
  delivery: 'at-most-once' | 'at-least-once' | 'exactly-once';
  ordering: 'unordered' | 'per-key' | 'global';

  // Dead letter queue
  dlq?: {
    enabled: boolean;
    maxRetries: number;
  };
}

// Example: Order processing
interface OrderCreatedEvent extends EventBusSeam<{
  orderId: string;
  userId: string;
  items: Array<{ productId: string; quantity: number; }>;
  total: number;
  timestamp: Date;
}> {
  eventName: 'order.created';
  delivery: 'at-least-once';
  ordering: 'per-key'; // per userId
}
```

---

## Part 6: Performance Contracts (NEW)

### Define Performance Expectations in Seams

```typescript
interface SeamPerformanceProfile {
  // Latency expectations
  latency: {
    p50: number;  // 50th percentile in ms
    p95: number;  // 95th percentile in ms
    p99: number;  // 99th percentile in ms
    timeout: number; // Max acceptable time
  };

  // Caching strategy
  caching: {
    enabled: boolean;
    ttl?: number; // seconds
    invalidationKeys?: string[]; // What invalidates cache
    strategy?: 'cache-first' | 'network-first' | 'stale-while-revalidate';
  };

  // Operation characteristics
  idempotent: boolean;  // Can safely retry?
  batchable: boolean;   // Can batch multiple calls?
  paginated: boolean;   // Supports pagination?

  // Rate limiting
  rateLimit?: {
    requestsPerSecond: number;
    burst: number; // Max burst size
  };

  // Cost profile (for paid APIs)
  cost?: {
    perRequest: number; // USD
    freeTier?: number;  // Free requests per month
  };
}

// Attach to seams
interface GetUserSeam {
  request: { userId: string; };
  response: User;

  performance: SeamPerformanceProfile; // Add this!
}

const getUserPerf: SeamPerformanceProfile = {
  latency: { p50: 50, p95: 200, p99: 500, timeout: 5000 },
  caching: {
    enabled: true,
    ttl: 300, // 5 minutes
    strategy: 'stale-while-revalidate',
    invalidationKeys: ['user.updated', 'user.deleted'],
  },
  idempotent: true,   // GET is idempotent
  batchable: true,    // Can batch multiple user fetches
  paginated: false,
  rateLimit: {
    requestsPerSecond: 100,
    burst: 200,
  },
};

// Mock services simulate realistic performance
class MockUserService {
  async getUser(id: string): Promise<User> {
    // Simulate p50 latency (50ms)
    await delay(getUserPerf.latency.p50);

    // Occasionally simulate p95 latency
    if (Math.random() < 0.05) {
      await delay(getUserPerf.latency.p95 - getUserPerf.latency.p50);
    }

    return mockUserData;
  }
}

// Integration tests validate performance contracts
describe('GetUserSeam Performance', () => {
  it('meets p95 latency target', async () => {
    const start = Date.now();
    await realUserService.getUser('123');
    const duration = Date.now() - start;

    expect(duration).toBeLessThan(getUserPerf.latency.p95);
  });

  it('respects caching strategy', async () => {
    // First call: cache miss
    await realUserService.getUser('123');

    // Second call: should hit cache
    const start = Date.now();
    await realUserService.getUser('123');
    const duration = Date.now() - start;

    expect(duration).toBeLessThan(10); // Cache hit is <10ms
  });
});
```

---

## Part 7: Team Coordination Protocol (NEW)

### Phase 1: Seam Discovery Workshop (1-2 hours)

**Attendees**: Frontend lead, Backend lead, Product Owner, QA lead

**Process**:
1. Review user stories/PRD together
2. Draw data flow diagrams on whiteboard
3. Identify every boundary where data crosses components
4. Name each boundary (future seam name)
5. Estimate complexity (S/M/L)
6. Assign owner for each seam definition

**Output**: Seam registry spreadsheet or Notion doc

| Seam Name | Owner | Frontend Consumer | Backend Provider | Complexity | Status |
|-----------|-------|-------------------|------------------|------------|--------|
| LoginSeam | Alice | LoginForm | AuthService | S | Defined |
| GetUsersSeam | Bob | UserList | UserService | M | Draft |

### Phase 2: Contract Drafting (Async, 1-2 days)

**Owner** (assigned in workshop) creates PR with:

```typescript
/**
 * LoginSeam: Handles user authentication
 *
 * @requirement AUTH-001: Email/password login
 * @requirement AUTH-002: Return JWT token on success
 * @owner Alice
 * @frontend LoginForm, AuthContext
 * @backend AuthService
 */
interface LoginSeam {
  request: {
    email: string;
    password: string;
    rememberMe?: boolean;
  };
  response: {
    user: {
      id: string;
      email: string;
      name: string;
    };
    token: string;
    expiresAt: Date;
  };
  errors: {
    INVALID_CREDENTIALS: {};
    ACCOUNT_LOCKED: { unlockAt: Date; };
    EMAIL_NOT_VERIFIED: { resendUrl: string; };
  };
}
```

Plus:
- Example mock data
- Performance profile
- Tests (shape validation)

### Phase 3: Contract Review (1 day)

**Reviewers**: Both frontend & backend engineers

**Checklist**:
- [ ] Can frontend build full UI from this contract alone?
- [ ] Can backend implement without additional questions?
- [ ] Are all error cases defined?
- [ ] Are edge cases covered (empty, loading, pagination)?
- [ ] Is performance profile realistic?
- [ ] Does it match our naming conventions?
- [ ] Are requirement IDs correct?

### Phase 4: Contract Freeze

Once approved and merged:
- Contract is **FROZEN** for this sprint
- Both teams can start parallel development
- Changes require "Emergency Contract Change" process

### Phase 5: Implementation (Parallel)

Frontend:
- Build UI with mock service
- Test all user flows
- Test error scenarios
- Test loading states

Backend:
- Implement service matching contract
- Write unit tests
- Validate response shapes match contract
- Performance test against contract targets

### Phase 6: Integration Checkpoint

**Before switching `USE_MOCKS = false`:**

```typescript
// Run automated checkpoint
await runIntegrationCheckpoint({
  validateContractShapes: true,
  validateMockData: true,
  performanceBenchmark: true,
  errorScenarios: true,
  authFlow: true,
});

// Output:
// ✅ Contract shapes: 15/15 passed
// ✅ Mock data quality: 15/15 passed
// ✅ Performance: 14/15 passed (GetUsersSeam p95: 230ms, target: 200ms)
// ⚠️  Error scenarios: 13/15 passed (Missing: NETWORK_TIMEOUT, SERVER_ERROR)
// ✅ Auth flow: Passed
//
// 🚫 Integration NOT ready. Fix issues above.
```

Only proceed when all checks pass.

### Conflict Resolution Protocol

**Scenario**: Frontend wants field X, backend says it's impossible.

**Process**:
1. Schedule 15-min sync (frontend + backend + tech lead)
2. Frontend explains why needed (user story, mockup)
3. Backend explains why difficult (technical constraint)
4. Options:
   - **A**: Backend finds alternative approach
   - **B**: Frontend adjusts design to work without field X
   - **C**: Field X becomes "Phase 2" (optional in contract)
5. Tech lead makes final call if no consensus
6. Update contract and document decision

---

## Part 8: Distributed Systems Extensions (NEW)

### Service-to-Service Seams

```typescript
interface ServiceSeam<TRequest, TResponse> {
  service: {
    name: string;           // 'user-service'
    version: string;        // 'v2'
    environment: string;    // 'production'
  };

  protocol: 'rest' | 'grpc' | 'graphql' | 'messaging';
  endpoint: string;         // '/api/v2/users'

  authentication: {
    type: 'jwt' | 'api-key' | 'mutual-tls' | 'service-account';
    required: boolean;
  };

  request: TRequest;
  response: TResponse;

  // Service mesh / circuit breaker config
  resilience: {
    timeout: number;
    retries: number;
    circuitBreaker: {
      enabled: boolean;
      threshold: number;      // Failures before open
      resetTimeout: number;   // ms
    };
  };
}

// Example: Order service calls Payment service
interface PaymentServiceSeam extends ServiceSeam<
  { orderId: string; amount: number; },
  { transactionId: string; }
> {
  service: { name: 'payment-service'; version: 'v1'; environment: 'production'; };
  protocol: 'rest';
  endpoint: '/api/v1/payments';
  authentication: { type: 'service-account'; required: true; };
  resilience: {
    timeout: 5000,
    retries: 3,
    circuitBreaker: { enabled: true; threshold: 5, resetTimeout: 30000 },
  };
}
```

### Saga Seam (Distributed Transactions)

```typescript
interface SagaStep {
  name: string;
  action: () => Promise<void>;
  compensation: () => Promise<void>; // Rollback if later step fails
}

interface SagaSeam {
  steps: SagaStep[];
  execute: () => Promise<SagaResult>;
}

// Example: Order placement saga
const orderSaga: SagaSeam = {
  steps: [
    {
      name: 'Reserve Inventory',
      action: async () => inventoryService.reserve(items),
      compensation: async () => inventoryService.release(items),
    },
    {
      name: 'Process Payment',
      action: async () => paymentService.charge(total),
      compensation: async () => paymentService.refund(transactionId),
    },
    {
      name: 'Create Order',
      action: async () => orderService.create(orderData),
      compensation: async () => orderService.cancel(orderId),
    },
    {
      name: 'Send Confirmation',
      action: async () => emailService.sendConfirmation(userId),
      compensation: async () => {}, // No compensation for email
    },
  ],
  execute: async () => {
    // Execute steps in order
    // If any fails, run compensations in reverse
  },
};
```

---

## Part 9: Observability & Monitoring Seams (NEW)

### Observable Seam Wrapper

```typescript
interface ObservableSeam<T> {
  contract: T; // Original seam

  // Metrics hooks
  metrics: {
    onRequest: (req: any, metadata: { userId?: string; traceId: string }) => void;
    onResponse: (res: any, duration: number, metadata: { userId?: string; traceId: string }) => void;
    onError: (err: Error, metadata: { userId?: string; traceId: string }) => void;
  };

  // Structured logging
  logging: {
    level: 'debug' | 'info' | 'warn' | 'error';
    includeRequest: boolean;
    includeResponse: boolean;
    sensitiveFields: string[]; // Fields to redact
  };

  // Distributed tracing (OpenTelemetry)
  tracing: {
    spanName: string;
    attributes: Record<string, string | number | boolean>;
  };
}

// Usage: Wrap seams with observability
const observableLoginSeam = withObservability(LoginSeam, {
  metrics: {
    onRequest: (req, meta) => {
      metrics.increment('auth.login.requests', {
        tags: { traceId: meta.traceId },
      });
    },
    onResponse: (res, duration, meta) => {
      metrics.timing('auth.login.duration', duration);
      metrics.increment('auth.login.success');
    },
    onError: (err, meta) => {
      metrics.increment('auth.login.errors', {
        tags: { errorCode: err.code, traceId: meta.traceId },
      });
    },
  },
  logging: {
    level: 'info',
    includeRequest: true,
    includeResponse: false, // Contains token
    sensitiveFields: ['password', 'token'],
  },
  tracing: {
    spanName: 'user.login',
    attributes: {
      service: 'auth-service',
      version: 'v2',
    },
  },
});
```

### Health Check Seams

```typescript
interface HealthCheckSeam {
  status: 'healthy' | 'degraded' | 'unhealthy';
  checks: Record<string, {
    status: 'pass' | 'fail';
    latency?: number;
    error?: string;
  }>;
  metadata: {
    version: string;
    uptime: number;
    timestamp: Date;
  };
}

// Example implementation
class ServiceHealthCheck implements HealthCheckSeam {
  async check(): Promise<HealthCheckSeam> {
    const dbCheck = await this.checkDatabase();
    const cacheCheck = await this.checkCache();
    const apiCheck = await this.checkExternalAPI();

    return {
      status: this.calculateOverallStatus([dbCheck, cacheCheck, apiCheck]),
      checks: {
        database: dbCheck,
        cache: cacheCheck,
        externalAPI: apiCheck,
      },
      metadata: {
        version: process.env.VERSION,
        uptime: process.uptime(),
        timestamp: new Date(),
      },
    };
  }
}
```

---

## Part 10: Tooling & Automation

### 1. Seam Maturity Scorecard

```typescript
interface SeamMaturityScore {
  // Level 1: Basic (Required to merge)
  hasTypeDefinition: boolean;        // TS interface exists
  hasRequestResponse: boolean;       // Request + response defined
  hasMockImplementation: boolean;    // Mock service exists

  // Level 2: Robust (Recommended)
  hasErrorCases: boolean;            // Error scenarios defined
  hasEdgeCases: boolean;             // Empty, loading states
  hasRequirementTracing: boolean;    // @requirement comments
  hasValidationTests: boolean;       // Contract shape tests

  // Level 3: Production-Ready (Best Practice)
  hasPerformanceProfile: boolean;    // Latency, caching defined
  hasBehaviorTests: boolean;         // Business logic tests
  hasDocumentation: boolean;         // JSDoc comments
  hasVersioning: boolean;            // Versioned if breaking changes

  // Level 4: Elite (Gold Standard)
  hasObservability: boolean;         // Metrics, logging, tracing
  hasContractTests: boolean;         // Pact/contract testing
  hasRealWorldData: boolean;         // Mocks from prod samples
  hasAutomatedGeneration: boolean;   // Generated from schema
}

// CI check: Enforce minimum score
function auditSeam(seam: Seam): SeamMaturityScore {
  // Calculate score...
  return score;
}

// In CI/CD pipeline:
// npm run audit-seams --min-score=8
// Fails if any seam scores < 8/16
```

### 2. Contract Validation Tests (Auto-Generated)

```typescript
// Generate test suites from contracts
function generateContractTests(seam: Seam) {
  describe(`${seam.name} Contract Tests`, () => {
    it('mock data matches request shape', () => {
      const mockReq = mockService.generateRequest();
      expect(mockReq).toMatchTypeShape(seam.request);
    });

    it('mock data matches response shape', () => {
      const mockRes = mockService.generateResponse();
      expect(mockRes).toMatchTypeShape(seam.response);
    });

    it('no extra fields in mock', () => {
      const mockRes = mockService.generateResponse();
      const extraFields = Object.keys(mockRes)
        .filter(k => !(k in seam.response));
      expect(extraFields).toEqual([]);
    });

    it('all error cases have mocks', () => {
      const errorCodes = Object.keys(seam.errors);
      errorCodes.forEach(code => {
        const mockError = mockService.generateError(code);
        expect(mockError).toBeDefined();
      });
    });
  });
}

// Run for all seams
SEAMS.forEach(seam => generateContractTests(seam));
```

### 3. Mock Data Generator

```typescript
// Auto-generate realistic mock data from contracts
function generateFromContract<T>(
  contract: TypeDef<T>,
  options: {
    count?: number;          // Number of items
    seed?: number;           // For deterministic generation
    overrides?: Partial<T>;  // Override specific fields
    locale?: string;         // For faker.js locale
  }
): T[] {
  // Introspect contract, generate data
  // Respects: email format, enum values, min/max, etc.
}

// Usage
const mockUsers = generateFromContract(UserSeam.response, {
  count: 100,
  seed: 42,
  overrides: {
    email: () => faker.internet.email(),
  },
});
```

### 4. Integration Readiness Validator

```typescript
async function validateIntegrationReadiness(seams: Seam[]): Promise<ChecklistResult> {
  const checks = [
    validateContractShapes(seams),
    validateMockDataQuality(seams),
    benchmarkResponseTimes(seams),
    testErrorScenarios(seams),
    verifyAuthFlow(seams),
    checkContractVersions(seams),
  ];

  const results = await Promise.all(checks);

  return {
    passed: results.filter(r => r.passed).length,
    total: checks.length,
    details: results,
    ready: results.every(r => r.passed),
  };
}

// Run before switching to real services
const result = await validateIntegrationReadiness(ALL_SEAMS);
if (!result.ready) {
  throw new Error(`Integration not ready: ${result.passed}/${result.total} checks passed`);
}
```

### 5. Seam Visualization Tool

```bash
# Generate Mermaid diagram of all seams
npm run seams:visualize

# Output: seams-graph.md
graph TD
  UI[Frontend UI]
  API[Backend API]
  DB[(Database)]
  EXT[External APIs]

  UI -->|LoginSeam| API
  UI -->|GetUsersSeam| API
  API -->|UserDbSeam| DB
  API -->|PaymentSeam| EXT
```

### 6. Contract Regression Tests

```typescript
// Test backward compatibility of contract versions
function testContractCompatibility(oldVersion: Seam, newVersion: Seam) {
  describe(`${newVersion.name} Compatibility`, () => {
    it('is backward compatible with previous version', () => {
      // Old request should work with new version
      const oldRequest = generateFromContract(oldVersion.request);
      expect(() => validateContract(newVersion, oldRequest)).not.toThrow();
    });

    it('new version doesn\'t remove required fields', () => {
      const oldRequired = getRequiredFields(oldVersion.response);
      const newRequired = getRequiredFields(newVersion.response);

      oldRequired.forEach(field => {
        expect(newRequired).toContain(field);
      });
    });
  });
}
```

### 7. Seam Template Generator

```bash
# Generate boilerplate for common patterns
npm run seam:new --type=crud --entity=Product

# Generates:
# - seams/product.seam.ts
# - mocks/product.mock.ts
# - tests/product.seam.test.ts
# - docs/product.seam.md

# Templates:
# - crud: Create, Read, Update, Delete
# - auth: Login, Logout, Refresh Token
# - list: Paginated list with filters
# - realtime: WebSocket seam
# - external: External API adapter
```

---

## Part 11: Emergency Protocols

### When Integration Fails Despite SDD

Run this checklist systematically:

```markdown
## Integration Debugging Checklist

### 1. Contract Version Mismatch
- [ ] Frontend: `npm ls @contracts/user` → Version?
- [ ] Backend: `npm ls @contracts/user` → Version?
- [ ] Versions match? If not, sync and redeploy.

### 2. Mock Data Validation
- [ ] Run: `npm test -- --testPathPattern=contract`
- [ ] All tests pass? If not, fix mocks to match contract.

### 3. Hidden Type Escapes
- [ ] Search: `git grep -n "as any"`
- [ ] Found? Replace with proper types.
- [ ] Search: `git grep -n "any"`
- [ ] Found in seam-related code? Fix types.

### 4. Manual Transformations
- [ ] Search: `git grep -n "map\|adapt\|transform"`
- [ ] Found outside adapter layer? Remove transformations.

### 5. Contract → Code Regeneration
- [ ] Run: `npm run codegen`
- [ ] Regenerated both frontend + backend?
- [ ] Redeploy both sides.

### 6. Validate Contract Shape at Runtime
```typescript
// Add runtime validation in dev mode
if (process.env.NODE_ENV === 'development') {
  const isValid = validateContract(UserSeam, responseData);
  if (!isValid) {
    console.error('Contract violation detected:', responseData);
  }
}
```

### 7. Check Network/CORS Issues
- [ ] Open browser DevTools Network tab
- [ ] Check response status code
- [ ] Check response body (matches contract?)
- [ ] CORS errors? Check backend CORS config.

### 8. Verify Environment Variables
- [ ] `USE_MOCKS` set correctly?
- [ ] API endpoint URLs correct?
- [ ] Authentication tokens valid?

### If All Checks Pass and Still Breaks:
🚨 **You found a bug in SDD itself!**
1. Document the failure case
2. Create minimal reproduction
3. File issue or update methodology
```

---

## Part 12: Success Metrics & KPIs

### Track These Metrics to Measure SDD Effectiveness

| Metric | Traditional Dev | SDD Target | How to Measure |
|--------|----------------|------------|----------------|
| Time to First Integration | 2-3 weeks | 3-5 days | Days from kickoff to `USE_MOCKS=false` |
| Integration Success Rate | 45-60% | 95%+ | % of integrations that work first try |
| Integration Debugging Time | 40% of dev time | < 5% of dev time | Time spent on integration bugs |
| Contract Change Frequency | N/A | < 10% of contracts | % of contracts changed after freeze |
| Requirement Traceability | Low | 100% | % of contract fields with `@requirement` |
| Mock-Real Parity | N/A | 100% | % of mocks that match real service exactly |
| Parallel Development | Blocked | Enabled | Can frontend/backend work simultaneously? |
| Onboarding Time | 2 weeks | 3 days | Time for new dev to be productive |

### Sample Dashboard

```typescript
interface SDDMetrics {
  sprints: {
    sprintId: string;
    seamsCreated: number;
    seamsChanged: number; // After freeze
    integrationSuccessRate: number;
    averageIntegrationTime: number; // days
    bugsDueToIntegration: number;
  }[];

  seams: {
    name: string;
    maturityScore: number;
    timesChanged: number;
    integrationAttempts: number;
    integrationSuccesses: number;
  }[];
}
```

---

## Part 13: Lessons from the Field (Expanded)

### Project: Song Lyric Tool

**Team Size**: 3 developers (1 frontend, 1 backend, 1 full-stack)
**Duration**: 6 weeks
**Seams Created**: 18
**Integration Success Rate**: 94% (17/18 worked first try)

#### Key Discoveries

1. **UI State Seams Are Critical**
   - Initially only defined API seams
   - UI broke because loading/error states undefined
   - Solution: Added `ComponentStateSeam` interfaces

2. **Async Operation Lifecycle**
   - Evolved through 4 versions to get right
   - Final version includes: loading, data, error, lastFetch, isStale, invalidate

3. **Contract Drift Detection**
   - Developer added field without updating contract
   - Solution: Auto-generated contract tests caught drift

4. **Mock Everything or Nothing**
   - Partial mocking created integration hell
   - Solution: `MockServiceFactory` generates complete mocks

5. **Mock Data Generators Saved 90% Time**
   - Hand-writing mock data didn't scale
   - Solution: Generate from contracts with `faker.js`

#### What We'd Do Differently

1. Define performance profiles from day 1
2. Add observability hooks earlier
3. Run integration checkpoint every sprint
4. Invest in tooling (code generation) sooner

---

## Part 14: FAQ

### Q: Doesn't upfront contract definition slow us down?

**A**: Counterintuitive, but no. You save 5x the time during integration. Total time to production is faster.

### Q: What if requirements change mid-sprint?

**A**: Use the "Emergency Contract Change" process. If additive, update contract immediately. If breaking, create V2 and migrate.

### Q: How do we handle legacy code without contracts?

**A**: Incrementally adopt SDD. New features use seams. Gradually refactor legacy code to use contracts (start with high-churn areas).

### Q: Can this work with REST, GraphQL, gRPC?

**A**: Yes. The seam is protocol-agnostic. Define the contract, implement in whatever protocol your service uses.

### Q: What about micro-frontends?

**A**: Seams between micro-frontends too! Each app exports seams, others import and mock them.

### Q: How do we version contracts in monorepo vs separate repos?

**A**:
- **Monorepo**: Contracts in `/packages/contracts`, imported by frontend + backend
- **Separate repos**: Publish contracts as npm package, both consume

### Q: What if backend says a field is "impossible"?

**A**: Run conflict resolution protocol. Options: backend finds alternative, frontend adjusts, or defer to Phase 2.

---

## Part 15: Quick Reference

### Minimum Viable Seam

```typescript
/**
 * [SeamName]: [Purpose]
 * @requirement [REQ-ID]: [Description]
 */
interface [Name]Seam {
  request: {
    // Input fields
  };
  response: {
    // Output fields
  };
  errors: {
    ERROR_CODE: { /* error shape */ };
  };
}
```

### Mock Service Template

```typescript
class Mock[Name]Service implements I[Name]Service {
  async [method](req: [Name]Seam['request']): Promise<ApiResponse<[Name]Seam['response']>> {
    await delay(100); // Simulate network

    // Simulate success
    return {
      success: true,
      data: { /* mock data */ },
    };
  }
}
```

### Integration Checklist

- [ ] All seams defined and frozen
- [ ] Mock services implemented
- [ ] Contract tests passing
- [ ] Frontend built with mocks
- [ ] Backend implemented
- [ ] Integration checkpoint passed
- [ ] Switch `USE_MOCKS = false`
- [ ] Integration smoke tests passing
- [ ] Production monitoring enabled

---

## Conclusion

Seam-Driven Development v2.0 is battle-tested methodology that eliminates integration failures by front-loading boundary definition. With the enhancements in v2.0—granularity guidelines, evolution protocols, real-time patterns, performance contracts, and team coordination workflows—you have everything needed to achieve 95%+ integration success rates.

**Remember**: The hardest part isn't the technical implementation. It's disciplining yourself to STOP coding until contracts are defined. Enforce this, and integration becomes deterministic.

---

**Version**: 2.0
**Last Updated**: 2025-11-07
**Maintainer**: Your Team
**License**: MIT
