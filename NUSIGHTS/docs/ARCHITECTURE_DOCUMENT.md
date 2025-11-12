# NUSIGHTS Platform - Architecture Document

## Document Information
- **Version:** 1.0
- **Last Updated:** November 12, 2025
- **Author:** NUSIGHTS Development Team
- **Status:** Active

---

## Table of Contents
1. [System Overview](#system-overview)
2. [Architecture Principles](#architecture-principles)
3. [High-Level Architecture](#high-level-architecture)
4. [Frontend Architecture](#frontend-architecture)
5. [Backend Architecture](#backend-architecture)
6. [Database Architecture](#database-architecture)
7. [Security Architecture](#security-architecture)
8. [Integration Architecture](#integration-architecture)
9. [Deployment Architecture](#deployment-architecture)
10. [Scalability & Performance](#scalability--performance)

---

## 1. System Overview

### 1.1 Platform Summary
NUSIGHTS is a cloud-native, multi-tenant educational platform built on Microsoft Azure, leveraging a micro-frontend architecture for the client-side and a RESTful API backend powered by .NET Core 8.0.

### 1.2 Key Characteristics
- **Multi-Tenant:** Supports multiple organizations with isolated data
- **Micro-Frontend:** Modular, independently deployable frontend modules
- **Cloud-Native:** Designed for Azure, utilizing PaaS and serverless services
- **API-First:** RESTful API as the primary interface
- **Real-Time:** WebSocket support for live collaboration features

### 1.3 Architecture Goals
- **Modularity:** Independent deployment of features
- **Scalability:** Horizontal scaling for high load
- **Maintainability:** Clean separation of concerns
- **Cost-Efficiency:** Leverage free tiers and serverless computing
- **Security:** Zero-trust architecture with defense in depth

---

## 2. Architecture Principles

### 2.1 Design Principles
1. **Separation of Concerns**
   - Clear boundaries between frontend, backend, and data layers
   - Each micro-frontend is self-contained
   - Backend follows layered architecture

2. **Domain-Driven Design**
   - Organized around business domains (Users, Organizations, Classes, Products, Cart)
   - Rich domain models with business logic
   - Repository pattern for data access

3. **API-First Development**
   - All functionality exposed through RESTful APIs
   - Versioned API endpoints
   - Comprehensive API documentation

4. **Security by Design**
   - Authentication at every layer
   - Authorization based on roles and permissions
   - Data encryption in transit and at rest

5. **Cloud-Native Patterns**
   - Stateless services for easy scaling
   - Event-driven architecture where applicable
   - Managed services over custom infrastructure

---

## 3. High-Level Architecture

### 3.1 System Context Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         NUSIGHTS Platform                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Frontend (Azure Static Web Apps)            │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │  │
│  │  │  Shell   │  │  Admin   │  │ Catalog  │  │  Cart   │ │  │
│  │  │   App    │  │   MFE    │  │   MFE    │  │  MFE    │ │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │  │
│  └───────────────────────┬──────────────────────────────────┘  │
│                          │ HTTPS/WebSocket                     │
│  ┌───────────────────────▼──────────────────────────────────┐  │
│  │           Backend API (.NET Core 8.0)                    │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │  │
│  │  │   Auth   │  │   User   │  │   Org    │  │ Product │ │  │
│  │  │Controller│  │Controller│  │Controller│  │Controller│ │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │  │
│  │  │  Class   │  │   Cart   │  │  SignalR │              │  │
│  │  │Controller│  │Controller│  │   Hubs   │              │  │
│  │  └──────────┘  └──────────┘  └──────────┘              │  │
│  └───────────────────────┬──────────────────────────────────┘  │
│                          │                                     │
│  ┌───────────────────────▼──────────────────────────────────┐  │
│  │         Database (Azure Cosmos DB - NoSQL)               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │  │
│  │  │  Users   │  │   Orgs   │  │ Products │  │  Carts  │ │  │
│  │  │Container │  │Container │  │Container │  │Container│ │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │  │
│  │  ┌──────────┐  ┌──────────┐                             │  │
│  │  │ Classes  │  │ Orders   │                             │  │
│  │  │Container │  │Container │                             │  │
│  │  └──────────┘  └──────────┘                             │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

External Services:
- Azure AD B2C (Optional: Advanced Auth)
- SendGrid (Email Notifications)
- Azure Monitor (Logging & Monitoring)
```

### 3.2 Component Interaction Flow

```
User → Shell App → Route to MFE → API Call → Controller → Service → Repository → Cosmos DB
                                                    ↓
                                              JWT Validation
                                                    ↓
                                            Role Authorization
```

---

## 4. Frontend Architecture

### 4.1 Micro-Frontend Architecture

#### 4.1.1 Shell Application (Host)
- **Technology:** Angular 17+
- **Responsibilities:**
  - Application bootstrap
  - Routing and navigation
  - Header/footer layout
  - Authentication state management
  - MFE module loading
  - Theme management

#### 4.1.2 Admin MFE
- **Port:** 4203
- **Routes:** `/admin/*`
- **Features:**
  - User management (CRUD)
  - Role assignment
  - Organization management
  - Class management
  - Dashboard analytics

#### 4.1.3 Catalog MFE
- **Port:** 4201
- **Routes:** `/products/*`
- **Features:**
  - Product browsing
  - Category filtering
  - Product search
  - Product details

#### 4.1.4 Cart MFE
- **Port:** 4202
- **Routes:** `/cart/*`, `/blockly/*`
- **Features:**
  - Shopping cart management
  - Blockly workspace
  - Block programming interface
  - Order checkout

### 4.2 Frontend Communication

#### 4.2.1 Inter-MFE Communication
```typescript
// Event Bus Pattern
window.dispatchEvent(new CustomEvent('cart:updated', { 
  detail: { itemCount: 5 } 
}));

// Shared State (LocalStorage)
localStorage.setItem('user', JSON.stringify(userData));
localStorage.setItem('token', jwtToken);
```

#### 4.2.2 API Communication
```typescript
// HTTP Client with Interceptors
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler) {
    const token = localStorage.getItem('token');
    const authReq = req.clone({
      headers: req.headers.set('Authorization', `Bearer ${token}`)
    });
    return next.handle(authReq);
  }
}
```

### 4.3 State Management
- **Local State:** Component-level state using Angular signals
- **Shared State:** LocalStorage for cross-MFE data
- **Session State:** SessionStorage for temporary data
- **Server State:** Direct API calls with caching

### 4.4 Routing Architecture
```
/ (Shell)
├── /login (Shell - Auth)
├── /register (Shell - Auth)
├── /admin (Admin MFE)
│   ├── /admin/users
│   ├── /admin/classes
│   └── /admin/dashboard
├── /products (Catalog MFE)
│   ├── /products/:id
│   └── /products/category/:category
├── /cart (Cart MFE)
├── /blockly (Cart MFE)
└── /checkout (Cart MFE)
```

---

## 5. Backend Architecture

### 5.1 Layered Architecture

```
┌─────────────────────────────────────────────────┐
│           Presentation Layer                    │
│  ┌──────────────────────────────────────────┐  │
│  │         API Controllers                  │  │
│  │  • AuthController                        │  │
│  │  • UserController                        │  │
│  │  • OrganizationController                │  │
│  │  • ProductController                     │  │
│  │  • CartController                        │  │
│  │  • ClassController                       │  │
│  └──────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────┐  │
│  │         SignalR Hubs                     │  │
│  │  • NotificationHub                       │  │
│  │  • CollaborationHub                      │  │
│  └──────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│           Business Logic Layer                  │
│  ┌──────────────────────────────────────────┐  │
│  │         Services                         │  │
│  │  • AuthService                           │  │
│  │  • UserService                           │  │
│  │  • OrganizationService                   │  │
│  │  • ProductService                        │  │
│  │  • CartService                           │  │
│  │  • EmailService                          │  │
│  └──────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│           Data Access Layer                     │
│  ┌──────────────────────────────────────────┐  │
│  │         Repositories                     │  │
│  │  • ICosmosRepository<T>                  │  │
│  │  • CosmosRepository<T>                   │  │
│  │  • UserRepository                        │  │
│  │  • OrganizationRepository                │  │
│  └──────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│           Database Layer                        │
│         Azure Cosmos DB (NoSQL)                 │
└─────────────────────────────────────────────────┘
```

### 5.2 API Design

#### 5.2.1 RESTful Endpoints
```
Authentication:
POST   /api/auth/login
POST   /api/auth/register
POST   /api/auth/refresh
POST   /api/auth/logout

Users:
GET    /api/admin/users
GET    /api/admin/users/{id}
POST   /api/admin/users
PUT    /api/admin/users/{id}
DELETE /api/admin/users/{id}
PUT    /api/admin/users/{id}/roles

Organizations:
GET    /api/organization
GET    /api/organization/{id}
POST   /api/organization
PUT    /api/organization/{id}
DELETE /api/organization/{id}
POST   /api/organization/{orgId}/assign-user/{userId}
DELETE /api/organization/{orgId}/remove-user/{userId}

Products:
GET    /api/products
GET    /api/products/{id}
POST   /api/products
PUT    /api/products/{id}
DELETE /api/products/{id}

Cart:
GET    /api/cart/{userId}
POST   /api/cart/{userId}/add
PUT    /api/cart/{userId}/update/{itemId}
DELETE /api/cart/{userId}/remove/{itemId}

Classes:
GET    /api/class
GET    /api/class/{id}
POST   /api/class
PUT    /api/class/{id}
DELETE /api/class/{id}
```

#### 5.2.2 Response Format
```json
{
  "success": true,
  "data": { ... },
  "message": "Operation completed successfully",
  "timestamp": "2025-11-12T10:30:00Z"
}
```

#### 5.2.3 Error Response Format
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      { "field": "email", "message": "Invalid email format" }
    ]
  },
  "timestamp": "2025-11-12T10:30:00Z"
}
```

### 5.3 Middleware Pipeline

```
Request Flow:
1. CORS Middleware
2. Authentication Middleware (JWT Validation)
3. Authorization Middleware (Role Checking)
4. Exception Handling Middleware
5. Logging Middleware
6. Controller Action
7. Response Compression
8. Response
```

### 5.4 Dependency Injection

```csharp
// Program.cs Service Registration
services.AddScoped<ICosmosRepository<User>, CosmosRepository<User>>();
services.AddScoped<ICosmosRepository<Organization>, CosmosRepository<Organization>>();
services.AddScoped<ICosmosRepository<Product>, CosmosRepository<Product>>();
services.AddSingleton<IAuthService, AuthService>();
services.AddSingleton<IEmailService, EmailService>();
```

---

## 6. Database Architecture

### 6.1 Azure Cosmos DB Design

#### 6.1.1 Container Strategy
- **Partition Key Strategy:** Optimized for query patterns
- **Indexing Policy:** Custom indexes for frequently queried fields
- **TTL Policy:** Auto-expire temporary data
- **Consistency Level:** Session consistency (default)

#### 6.1.2 Containers

**Users Container**
- Partition Key: `/userId`
- Expected Size: 10,000 items per org
- RU/s: 400 (shared across containers)

**Organizations Container**
- Partition Key: `/organizationId`
- Expected Size: 100 items
- RU/s: Shared

**Products Container**
- Partition Key: `/categoryId`
- Expected Size: 1,000 items
- RU/s: Shared

**Carts Container**
- Partition Key: `/userId`
- TTL: 30 days
- Expected Size: 5,000 items

**Orders Container**
- Partition Key: `/userId`
- Expected Size: 50,000 items
- Indexing: Composite index on userId + orderDate

**Classes Container**
- Partition Key: `/classId`
- Expected Size: 500 items

### 6.2 Data Access Patterns

#### 6.2.1 Query Optimization
```csharp
// Good: Partition key in query
SELECT * FROM c WHERE c.userId = @userId

// Avoid: Cross-partition query when possible
SELECT * FROM c WHERE c.email = @email

// Use Query with partition key filter
var query = $"SELECT * FROM c WHERE c.id = '{id}'";
var results = await repository.QueryAsync(query);
```

#### 6.2.2 Caching Strategy
- **In-Memory Cache:** Frequently accessed reference data
- **Distributed Cache:** User sessions (optional)
- **Response Caching:** Static content

---

## 7. Security Architecture

### 7.1 Authentication Flow

```
1. User Login
   ↓
2. Validate Credentials
   ↓
3. Generate JWT Token
   ↓
4. Return Token + User Info
   ↓
5. Client Stores Token (LocalStorage)
   ↓
6. Include Token in API Requests (Authorization Header)
   ↓
7. Server Validates Token
   ↓
8. Grant/Deny Access
```

### 7.2 JWT Token Structure

```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user-id-123",
    "email": "user@example.com",
    "roles": ["Teacher", "OrgAdmin"],
    "organizationId": "org-456",
    "exp": 1699876543,
    "iat": 1699790143
  },
  "signature": "..."
}
```

### 7.3 Role-Based Access Control (RBAC)

```
Roles Hierarchy:
- AppAdmin (Platform Administrator)
  → Full system access
  
- OrgAdmin (Organization Administrator)
  → Manage users within organization
  → Manage classes
  → View reports
  
- Teacher
  → Manage assigned classes
  → View enrolled students
  → Create/edit content
  
- Student
  → Access enrolled classes
  → View content
  → Submit assignments
  
- Guest
  → Browse public content
  → Register for account
```

### 7.4 Security Measures

1. **Data Encryption**
   - TLS 1.2+ for data in transit
   - Azure Cosmos DB encryption at rest
   - Password hashing with BCrypt

2. **Input Validation**
   - Server-side validation for all inputs
   - SQL injection prevention (parameterized queries)
   - XSS protection

3. **CORS Configuration**
   - Whitelist allowed origins
   - Restrict HTTP methods
   - Credential support

4. **Rate Limiting**
   - API rate limits per user/IP
   - Brute force protection on login

---

## 8. Integration Architecture

### 8.1 External Services

#### 8.1.1 Email Service (SendGrid)
```csharp
public interface IEmailService {
    Task SendWelcomeEmailAsync(string email, string name);
    Task SendPasswordResetEmailAsync(string email, string resetToken);
    Task SendOrderConfirmationAsync(string email, Order order);
}
```

#### 8.1.2 Monitoring (Azure Monitor)
- Application Insights for telemetry
- Log Analytics for centralized logging
- Alerts for critical errors

### 8.2 WebSocket Communication (SignalR)

```
Client (Browser)
    ↓ WebSocket Connection
SignalR Hub
    ↓ Real-time Updates
Connected Clients

Use Cases:
- Live notifications
- Collaborative editing
- Real-time chat
```

---

## 9. Deployment Architecture

### 9.1 Azure Resources

```
Resource Group: nusights-rg
├── Static Web App (Frontend)
│   ├── Shell App (main)
│   ├── Admin MFE
│   ├── Catalog MFE
│   └── Cart MFE
│
├── App Service (Backend API)
│   ├── Runtime: .NET 8.0
│   ├── Plan: Free (F1) or Basic (B1)
│   └── Always On: Enabled (B1+)
│
├── Cosmos DB Account
│   ├── Database: nusights-db
│   ├── Containers: Users, Orgs, Products, Carts, Orders, Classes
│   ├── Throughput: 400 RU/s (shared)
│   └── Backup: Continuous (7 days)
│
└── Application Insights
    ├── Telemetry Collection
    └── Performance Monitoring
```

### 9.2 Deployment Pipeline (GitHub Actions)

```yaml
name: Deploy NUSIGHTS

on:
  push:
    branches: [main]

jobs:
  build-frontend:
    runs-on: ubuntu-latest
    steps:
      - Checkout code
      - Build Angular apps
      - Deploy to Static Web Apps

  build-backend:
    runs-on: ubuntu-latest
    steps:
      - Checkout code
      - Build .NET API
      - Deploy to App Service
```

### 9.3 Environment Configuration

```
Development:
- Frontend: http://localhost:4200
- Backend: http://localhost:5295
- Database: Cosmos DB Emulator

Staging:
- Frontend: https://staging.nusights.app
- Backend: https://api-staging.nusights.app
- Database: Cosmos DB (Staging)

Production:
- Frontend: https://nusights.app
- Backend: https://api.nusights.app
- Database: Cosmos DB (Production)
```

---

## 10. Scalability & Performance

### 10.1 Horizontal Scaling

**Frontend:**
- Static Web Apps auto-scale globally via CDN
- No server-side rendering = no compute costs

**Backend:**
- App Service can scale out to multiple instances
- Stateless design enables easy scaling
- Load balancer distributes traffic

**Database:**
- Cosmos DB auto-scales with RU consumption
- Partition strategy prevents hot partitions

### 10.2 Performance Optimizations

1. **Frontend**
   - Lazy loading of MFEs
   - Code splitting
   - Asset optimization (minification, compression)
   - Browser caching

2. **Backend**
   - Response compression (Gzip, Brotli)
   - Output caching for static responses
   - Async/await throughout
   - Connection pooling

3. **Database**
   - Indexed queries
   - Partition key in all queries
   - Query result limiting
   - Cross-partition query avoidance

### 10.3 Monitoring & Observability

**Metrics Tracked:**
- API response times
- Error rates
- RU consumption
- Active user count
- Request throughput

**Logging:**
- Structured logging (JSON)
- Correlation IDs for request tracing
- Log levels: Error, Warning, Info, Debug

**Alerts:**
- API downtime
- High error rate (>5%)
- RU consumption spike
- Database throttling

---

## 11. Disaster Recovery

### 11.1 Backup Strategy

**Cosmos DB:**
- Continuous backup (7-day retention)
- Point-in-time restore capability
- Geo-redundant backup

**Application Code:**
- Git repository (GitHub)
- Multiple branches
- Tag releases

### 11.2 Recovery Procedures

**Data Loss:**
1. Identify restore point
2. Create support ticket
3. Restore from backup
4. Validate data integrity

**Service Outage:**
1. Check Azure status
2. Review Application Insights
3. Restart App Service if needed
4. Notify users

---

## Document Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-11-12 | NUSIGHTS Team | Initial architecture document |

---

**End of Architecture Document**
