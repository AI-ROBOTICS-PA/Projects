# NUSIGHTS Platform - Design Document

## Document Information
- **Version:** 1.0
- **Last Updated:** November 12, 2025
- **Author:** NUSIGHTS Development Team
- **Status:** Active

---

## Table of Contents
1. [Introduction](#introduction)
2. [Design Philosophy](#design-philosophy)
3. [System Design](#system-design)
4. [UI/UX Design](#uiux-design)
5. [Architecture Design](#architecture-design)
6. [Database Design](#database-design)
7. [Security Design](#security-design)
8. [Performance Design](#performance-design)
9. [Technology Stack](#technology-stack)
10. [Design Decisions](#design-decisions)

---

## 1. Introduction

### 1.1 Purpose
NUSIGHTS is a modern, multi-tenant e-learning and e-commerce platform designed to provide educational institutions and organizations with a comprehensive, cost-effective solution for managing users, content, and transactions.

### 1.2 Scope
This design document covers the complete system design, including:
- Frontend micro-frontend architecture
- Backend API design
- Database schema design
- Security implementation
- User experience design
- Deployment architecture

### 1.3 Goals
- **Cost-Effective:** Leverage Azure FREE tiers to minimize hosting costs ($0-20/month)
- **Scalable:** Support multiple organizations with 100+ users each
- **Modern:** Use latest technologies and best practices
- **User-Friendly:** Intuitive interface for all user roles
- **Secure:** Enterprise-grade security with JWT and role-based access control

---

## 2. Design Philosophy

### 2.1 Core Principles

#### 2.1.1 Modularity
- **Micro-Frontend Architecture:** Independent, deployable frontend modules
- **Separation of Concerns:** Clear boundaries between layers
- **Reusability:** Shared components and services

#### 2.1.2 Scalability
- **Horizontal Scaling:** Stateless API design
- **Database Partitioning:** Cosmos DB partition keys for optimal distribution
- **Serverless Architecture:** Azure Functions for background tasks

#### 2.1.3 Cost Optimization
- **Free Tier Usage:** Azure Cosmos DB (1000 RU/s, 25 GB)
- **Static Hosting:** GoDaddy for frontend assets
- **Efficient Queries:** Minimized RU consumption

#### 2.1.4 User-Centric Design
- **Role-Based UI:** Customized experience for each user role
- **Responsive Design:** Mobile-first approach
- **Accessibility:** WCAG 2.1 AA compliance

---

## 3. System Design

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                        │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │  Shell MFE │  │ Admin MFE  │  │ Cart MFE   │            │
│  └────────────┘  └────────────┘  └────────────┘            │
│  ┌────────────┐  ┌────────────┐                             │
│  │Catalog MFE │  │  Auth MFE  │                             │
│  └────────────┘  └────────────┘                             │
└─────────────────────────────────────────────────────────────┘
                          ↓ HTTPS
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                         │
│                  .NET Core 8.0 Web API                       │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Auth │ Users │ Orgs │ Products │ Orders │ Cart      │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│                      DATA LAYER                              │
│              Azure Cosmos DB (NoSQL)                         │
│  ┌──────┐  ┌──────┐  ┌─────────┐  ┌──────┐  ┌──────┐      │
│  │Users │  │ Orgs │  │Products │  │Orders│  │Carts │      │
│  └──────┘  └──────┘  └─────────┘  └──────┘  └──────┘      │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Component Design

#### 3.2.1 Frontend Components

**Shell Application**
- **Purpose:** Main container and router for micro-frontends
- **Responsibilities:**
  - Module federation orchestration
  - Global state management
  - Authentication state
  - Navigation and routing

**Admin MFE**
- **Purpose:** Administrative interface
- **Key Features:**
  - User management (CRUD operations)
  - Organization management
  - Module permissions
  - User-to-organization assignment
  - Role management

**Catalog MFE**
- **Purpose:** Product browsing and search
- **Key Features:**
  - Product listing with filters
  - Search functionality
  - Category navigation
  - Product details view

**Cart MFE**
- **Purpose:** Shopping cart management
- **Key Features:**
  - Add/remove items
  - Quantity adjustment
  - Price calculations
  - Checkout flow

#### 3.2.2 Backend Components

**Controllers**
- `AuthController`: Authentication and registration
- `UserController`: User CRUD operations
- `OrganizationController`: Organization management
- `ProductController`: Product catalog management
- `OrderController`: Order processing
- `CartController`: Shopping cart operations

**Services**
- `CosmosRepository<T>`: Generic Cosmos DB operations
- `JwtService`: Token generation and validation
- `PasswordService`: Secure password hashing
- `EmailService`: Notification handling

**Middleware**
- `JwtAuthenticationMiddleware`: Token validation
- `ErrorHandlingMiddleware`: Global exception handling
- `LoggingMiddleware`: Request/response logging

---

## 4. UI/UX Design

### 4.1 Design System

#### 4.1.1 Color Palette
```
Primary Colors:
- Primary: #FF6B35 (Orange - Action buttons, highlights)
- Secondary: #004E89 (Blue - Headers, links)
- Accent: #1A659E (Teal - Info messages)

Neutral Colors:
- Dark: #1F2937 (Text primary)
- Medium: #6B7280 (Text secondary)
- Light: #F3F4F6 (Backgrounds)
- White: #FFFFFF

Status Colors:
- Success: #10B981 (Green)
- Warning: #F59E0B (Amber)
- Error: #EF4444 (Red)
- Info: #3B82F6 (Blue)
```

#### 4.1.2 Typography
```
Font Family: Inter, system-ui, sans-serif

Headings:
- H1: 32px / 2rem, Bold (700)
- H2: 24px / 1.5rem, Semi-bold (600)
- H3: 20px / 1.25rem, Semi-bold (600)
- H4: 18px / 1.125rem, Medium (500)

Body:
- Large: 16px / 1rem, Regular (400)
- Normal: 14px / 0.875rem, Regular (400)
- Small: 12px / 0.75rem, Regular (400)
```

#### 4.1.3 Spacing System
```
Base unit: 4px (0.25rem)

Scale:
- xs: 4px (0.25rem)
- sm: 8px (0.5rem)
- md: 16px (1rem)
- lg: 24px (1.5rem)
- xl: 32px (2rem)
- 2xl: 48px (3rem)
```

### 4.2 User Flows

#### 4.2.1 Registration Flow
```
1. User visits registration page
2. Enters personal information (name, email, password)
3. Optionally enters Organization Code (6-digit alphanumeric)
4. System validates organization code
   - If valid: Assigns user to organization
   - If invalid/empty: Creates as Guest user
5. User receives confirmation email
6. User can login with credentials
```

#### 4.2.2 Admin User Assignment Flow
```
1. Admin logs in and navigates to User Management
2. Filters/searches for unassigned users (Guest role)
3. Clicks "Assign to Organization" button
4. Selects organization from dropdown
   - AppAdmin: Sees all organizations
   - OrgAdmin: Sees only their organization
5. Confirms assignment
6. System updates user record:
   - Sets organizationId and orgCode
   - Removes Guest role
7. User receives notification of assignment
```

#### 4.2.3 Shopping Flow
```
1. User browses catalog
2. Views product details
3. Adds product to cart
4. Reviews cart
5. Proceeds to checkout
6. Enters shipping information
7. Selects payment method
8. Confirms order
9. Receives order confirmation
```

### 4.3 Responsive Design

#### 4.3.1 Breakpoints
```
Mobile: < 640px
Tablet: 640px - 1024px
Desktop: > 1024px
Wide Desktop: > 1440px
```

#### 4.3.2 Mobile-First Approach
- Base styles for mobile devices
- Progressive enhancement for larger screens
- Touch-friendly UI elements (minimum 44px tap targets)
- Simplified navigation on mobile

---

## 5. Architecture Design

### 5.1 Micro-Frontend Architecture

#### 5.1.1 Module Federation
```typescript
// Shell App Configuration
new ModuleFederationPlugin({
  name: 'shell',
  remotes: {
    admin: 'admin@http://localhost:4201/remoteEntry.js',
    catalog: 'catalog@http://localhost:4202/remoteEntry.js',
    cart: 'cart@http://localhost:4203/remoteEntry.js'
  },
  shared: {
    '@angular/core': { singleton: true },
    '@angular/common': { singleton: true },
    '@angular/router': { singleton: true }
  }
})
```

#### 5.1.2 Communication Between MFEs
- **Event Bus:** Custom event system for cross-MFE communication
- **Shared State:** Minimal shared state via services
- **Router Events:** Navigation coordination

### 5.2 Backend Architecture

#### 5.2.1 Layered Architecture
```
┌─────────────────────────────────────┐
│      Presentation Layer              │
│  (Controllers, DTOs, Middleware)     │
├─────────────────────────────────────┤
│      Business Logic Layer            │
│  (Services, Validators, Mappers)     │
├─────────────────────────────────────┤
│      Data Access Layer               │
│  (Repositories, Cosmos Client)       │
├─────────────────────────────────────┤
│      Infrastructure Layer            │
│  (Logging, Caching, External APIs)   │
└─────────────────────────────────────┘
```

#### 5.2.2 Repository Pattern
```csharp
public interface ICosmosRepository<T>
{
    Task<T> GetByIdAsync(string id, string partitionKey);
    Task<IEnumerable<T>> GetAllAsync();
    Task<T> CreateAsync(T entity);
    Task<T> UpdateAsync(T entity);
    Task DeleteAsync(string id, string partitionKey);
    Task<IEnumerable<T>> QueryAsync(string query);
}
```

---

## 6. Database Design

### 6.1 Cosmos DB Container Strategy

#### 6.1.1 Container: Users
- **Partition Key:** `/userId`
- **Purpose:** Store user accounts and profiles
- **Indexing:** Email, organizationId, roles

#### 6.1.2 Container: Organizations
- **Partition Key:** `/organizationId`
- **Purpose:** Store organization details
- **Indexing:** orgCode (unique), organizationName

#### 6.1.3 Container: Products
- **Partition Key:** `/categoryId`
- **Purpose:** Store product catalog
- **Indexing:** name, brand, tags, isActive

#### 6.1.4 Container: Orders
- **Partition Key:** `/userId`
- **Purpose:** Store customer orders
- **Indexing:** orderNumber, status, createdAt

#### 6.1.5 Container: Carts
- **Partition Key:** `/userId`
- **Purpose:** Store shopping carts
- **TTL:** 30 days for abandoned carts

### 6.2 Data Modeling Decisions

#### 6.2.1 Embedded vs. Referenced
- **Embedded:** OrderItems within Order (always accessed together)
- **Referenced:** User references Organization (separate lifecycle)

#### 6.2.2 Denormalization
- Store `organizationName` and `orgCode` in User document for quick access
- Store `productName` and `imageUrl` in OrderItem for historical accuracy

---

## 7. Security Design

### 7.1 Authentication

#### 7.1.1 JWT Token Structure
```json
{
  "sub": "user-id-12345",
  "email": "user@example.com",
  "roles": ["OrgAdmin"],
  "organizationId": "org-id-67890",
  "exp": 1699833600,
  "iat": 1699747200
}
```

#### 7.1.2 Token Lifecycle
- **Access Token:** 1 hour expiration
- **Refresh Token:** 7 days expiration
- **Storage:** HttpOnly cookies (backend) or localStorage (SPA)

### 7.2 Authorization

#### 7.2.1 Role Hierarchy
```
AppAdmin (Superuser)
  └─ OrganizationAdmin (Organization-specific admin)
      └─ Teacher (Content creator)
          └─ Student (End user)
              └─ Guest (Unassigned user)
```

#### 7.2.2 Permission Matrix

| Feature | AppAdmin | OrgAdmin | Teacher | Student | Guest |
|---------|----------|----------|---------|---------|-------|
| Manage All Organizations | ✓ | ✗ | ✗ | ✗ | ✗ |
| Manage Own Organization | ✓ | ✓ | ✗ | ✗ | ✗ |
| Assign Users to Org | ✓ | ✓* | ✗ | ✗ | ✗ |
| Create Products | ✓ | ✓ | ✓ | ✗ | ✗ |
| View Products | ✓ | ✓ | ✓ | ✓ | ✓ |
| Place Orders | ✓ | ✓ | ✓ | ✓ | ✗ |

*OrgAdmin can only assign to their own organization

### 7.3 Data Protection

#### 7.3.1 Password Security
- **Algorithm:** BCrypt with salt rounds = 12
- **Requirements:** 
  - Minimum 8 characters
  - At least one uppercase letter
  - At least one number
  - At least one special character

#### 7.3.2 Data Encryption
- **In Transit:** TLS 1.3 for all API calls
- **At Rest:** Cosmos DB automatic encryption
- **Sensitive Fields:** Email addresses hashed for search indexes

---

## 8. Performance Design

### 8.1 Frontend Optimization

#### 8.1.1 Lazy Loading
- Route-based code splitting
- Image lazy loading
- Component lazy loading

#### 8.1.2 Caching Strategy
```typescript
Cache Levels:
1. Browser Cache: Static assets (1 year)
2. Service Worker: API responses (1 hour)
3. IndexedDB: Offline data (7 days)
4. Memory Cache: Component state (session)
```

### 8.2 Backend Optimization

#### 8.2.1 Query Optimization
- Use partition keys in all queries
- Limit result sets (default: 50 items)
- Use continuation tokens for pagination

#### 8.2.2 Response Caching
```csharp
// Cache product catalog for 5 minutes
[ResponseCache(Duration = 300, VaryByQueryKeys = new[] { "category", "page" })]
public async Task<IActionResult> GetProducts()
```

### 8.3 Database Optimization

#### 8.3.1 Request Unit (RU) Management
- **Target:** Stay within 1000 RU/s free tier
- **Monitoring:** Track RU consumption per query
- **Optimization:** Use composite indexes

#### 8.3.2 Indexing Strategy
```json
{
  "indexingMode": "consistent",
  "automatic": true,
  "includedPaths": [
    { "path": "/email/?" },
    { "path": "/organizationId/?" },
    { "path": "/status/?" }
  ],
  "excludedPaths": [
    { "path": "/passwordHash/?" },
    { "path": "/_etag/?" }
  ]
}
```

---

## 9. Technology Stack

### 9.1 Frontend

| Category | Technology | Version | Purpose |
|----------|-----------|---------|---------|
| Framework | Angular | 17+ | UI framework |
| Language | TypeScript | 5.2+ | Type-safe JavaScript |
| Build Tool | Webpack | 5.x | Module bundling |
| MFE | Module Federation | 2.x | Micro-frontend architecture |
| UI Library | Angular Material | 17+ | Component library |
| State Management | RxJS | 7.x | Reactive state management |
| HTTP Client | HttpClient | Built-in | API communication |
| Forms | Reactive Forms | Built-in | Form handling |

### 9.2 Backend

| Category | Technology | Version | Purpose |
|----------|-----------|---------|---------|
| Framework | .NET Core | 8.0 | Web API framework |
| Language | C# | 12.0 | Programming language |
| API Style | REST | - | API architecture |
| Authentication | JWT | - | Token-based auth |
| Database | Cosmos DB | - | NoSQL database |
| ORM | Cosmos SDK | 3.x | Database client |
| Validation | FluentValidation | 11.x | Input validation |
| Logging | Serilog | 3.x | Structured logging |

### 9.3 DevOps

| Category | Technology | Purpose |
|----------|-----------|---------|
| Version Control | Git | Source control |
| CI/CD | GitHub Actions | Automated deployment |
| Hosting (Frontend) | GoDaddy/Azure Static Web Apps | Static file hosting |
| Hosting (Backend) | Azure App Service | API hosting |
| Monitoring | Application Insights | Performance monitoring |

---

## 10. Design Decisions

### 10.1 Why Micro-Frontends?

**Decision:** Use micro-frontend architecture with Module Federation

**Rationale:**
- **Independent Deployment:** Each MFE can be deployed separately
- **Team Autonomy:** Different teams can work on different modules
- **Technology Flexibility:** Can use different Angular versions per MFE
- **Scalability:** Easier to scale development across teams
- **Maintainability:** Smaller, focused codebases

**Trade-offs:**
- **Complexity:** More complex build configuration
- **Bundle Size:** Potential for duplicate dependencies
- **Testing:** Integration testing is more complex

### 10.2 Why Cosmos DB?

**Decision:** Use Azure Cosmos DB as primary database

**Rationale:**
- **Free Tier:** 1000 RU/s and 25 GB free forever
- **Global Distribution:** Multi-region replication available
- **Scalability:** Automatic horizontal scaling
- **Performance:** Single-digit millisecond latency
- **Multi-Model:** Supports document, key-value, graph, and column-family

**Trade-offs:**
- **Learning Curve:** Different from traditional SQL databases
- **Query Limitations:** No joins, limited aggregations
- **Cost Scaling:** Can get expensive beyond free tier
- **RU Management:** Need to optimize queries for RU consumption

### 10.3 Why JWT Authentication?

**Decision:** Use JWT tokens for stateless authentication

**Rationale:**
- **Stateless:** No server-side session storage required
- **Scalable:** Easy to scale horizontally
- **Cross-Domain:** Works across different domains
- **Mobile-Friendly:** Easy to use in mobile apps
- **Self-Contained:** Token contains all necessary information

**Trade-offs:**
- **Token Size:** Larger than session IDs
- **Revocation:** Difficult to revoke before expiration
- **Security:** Need to protect against XSS attacks

### 10.4 Why Organization Code System?

**Decision:** Use 6-digit alphanumeric codes for organization assignment

**Rationale:**
- **User-Friendly:** Easy to remember and communicate
- **Unique:** 2.2 billion possible combinations (36^6)
- **Simple Registration:** Users can join organization during signup
- **Flexibility:** Can assign users post-registration if needed
- **No Email Dependency:** Doesn't require organization email domains

**Implementation:**
```csharp
// Organization code generation
private string GenerateOrgCode()
{
    const string chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
    var random = new Random();
    return new string(Enumerable.Range(0, 6)
        .Select(_ => chars[random.Next(chars.Length)])
        .ToArray());
}
```

### 10.5 Why Role-Based Access Control (RBAC)?

**Decision:** Implement hierarchical role-based access control

**Rationale:**
- **Flexibility:** Easy to add new roles and permissions
- **Security:** Fine-grained access control
- **Multi-Tenancy:** Supports organization-specific admins
- **Scalability:** Can support complex permission scenarios
- **Maintainability:** Clear separation of responsibilities

**Implementation:**
```csharp
[Authorize(Roles = "AppAdmin,OrgAdmin")]
public async Task<IActionResult> AssignUserToOrganization(
    string organizationId, string userId)
{
    // OrgAdmin can only assign to their own organization
    if (User.IsInRole("OrgAdmin"))
    {
        var currentOrgId = User.FindFirst("organizationId")?.Value;
        if (currentOrgId != organizationId)
            return Forbid();
    }
    // Implementation...
}
```

---

## Conclusion

This design document provides a comprehensive overview of the NUSIGHTS platform design. The system is built with modern technologies, following best practices for scalability, security, and user experience. The micro-frontend architecture enables independent development and deployment, while the Azure-based backend provides cost-effective, scalable infrastructure.

### Key Achievements
- ✅ Cost-optimized architecture leveraging free tiers
- ✅ Scalable micro-frontend architecture
- ✅ Secure JWT-based authentication
- ✅ Multi-tenant organization support
- ✅ Role-based access control
- ✅ Responsive, user-friendly interface

### Future Enhancements
- Real-time notifications with SignalR
- Advanced analytics and reporting
- Payment gateway integration
- Mobile applications (iOS/Android)
- Internationalization (i18n) support
- Advanced search with Elasticsearch

---

**Document Revision History**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Nov 12, 2025 | Dev Team | Initial version |

