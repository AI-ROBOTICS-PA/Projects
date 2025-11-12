# NUSIGHTS Platform - Database ER Diagram & Schema

## Document Information
- **Version:** 1.0
- **Last Updated:** November 12, 2025
- **Author:** NUSIGHTS Development Team
- **Status:** Active
- **Database:** Azure Cosmos DB (NoSQL)

---

## Table of Contents
1. [Database Overview](#database-overview)
2. [Entity-Relationship Diagram](#entity-relationship-diagram)
3. [Container Definitions](#container-definitions)
4. [Relationships](#relationships)
5. [Indexes & Optimization](#indexes--optimization)
6. [Sample Documents](#sample-documents)

---

## 1. Database Overview

### 1.1 Database Type
**Azure Cosmos DB** - NoSQL Document Database
- **API:** Core (SQL)
- **Consistency Level:** Session (default)
- **Multi-Region:** Disabled (cost optimization)
- **Throughput:** 400 RU/s (shared across containers)

### 1.2 Key Characteristics
- **Schema-Free:** Flexible JSON documents
- **Partition Strategy:** Optimized for query patterns
- **Global Distribution:** Ready for multi-region deployment
- **Automatic Indexing:** All fields indexed by default
- **TTL Support:** Auto-expire temporary data

---

## 2. Entity-Relationship Diagram

### 2.1 High-Level ER Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         NUSIGHTS Data Model                              │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────┐            ┌──────────────────┐
│   Organization   │            │      User        │
│                  │            │                  │
│ • id (PK)        │◄──────────►│ • id (PK)        │
│ • name           │  1     *   │ • email          │
│ • orgCode        │            │ • firstName      │
│ • createdDate    │            │ • lastName       │
│ • isActive       │            │ • organizationId │
│                  │            │ • roles[]        │
└────────┬─────────┘            │ • isActive       │
         │                      └────────┬─────────┘
         │ 1                             │
         │                               │ 1
         │                               │
         │ *                             │ *
┌────────▼─────────┐            ┌────────▼─────────┐
│      Class       │            │      Cart        │
│                  │            │                  │
│ • id (PK)        │            │ • id (PK)        │
│ • name           │            │ • userId (FK)    │
│ • organizationId │            │ • items[]        │
│ • teacherId      │            │   - productId    │
│ • students[]     │            │   - quantity     │
│ • createdDate    │            │   - addedDate    │
└──────────────────┘            │ • totalPrice     │
                                │ • createdDate    │
┌──────────────────┐            │ • updatedDate    │
│     Product      │            └──────────────────┘
│                  │                     │
│ • id (PK)        │◄────────────────────┘
│ • name           │         *
│ • description    │
│ • price          │
│ • categoryId     │◄───────┐
│ • imageUrl       │        │
│ • stock          │        │
│ • isActive       │        │
└──────────────────┘        │
                            │
┌──────────────────┐        │
│    Category      │────────┘
│                  │   1
│ • id (PK)        │
│ • name           │
│ • description    │
│ • displayOrder   │
└──────────────────┘

┌──────────────────┐
│      Order       │
│                  │
│ • id (PK)        │
│ • userId (FK)    │
│ • items[]        │
│   - productId    │
│   - name         │
│   - price        │
│   - quantity     │
│ • totalAmount    │
│ • status         │
│ • orderDate      │
│ • shippingInfo   │
└──────────────────┘
```

### 2.2 Relationship Summary

| Relationship | Type | Description |
|--------------|------|-------------|
| Organization → User | 1:N | One organization has many users |
| Organization → Class | 1:N | One organization has many classes |
| User → Cart | 1:1 | Each user has one cart |
| User → Order | 1:N | Each user can have multiple orders |
| User → Class (Teacher) | 1:N | Teacher teaches multiple classes |
| User → Class (Student) | N:N | Students enrolled in multiple classes |
| Product → Category | N:1 | Many products belong to one category |
| Cart → Product | N:N | Cart contains multiple products (via items array) |
| Order → Product | N:N | Order contains multiple products (via items array) |

---

## 3. Container Definitions

### 3.1 Users Container

**Partition Key:** `/userId`

**Schema:**
```json
{
  "id": "string (GUID)",
  "userId": "string (same as id, for partitioning)",
  "email": "string (unique, indexed)",
  "passwordHash": "string (BCrypt)",
  "firstName": "string",
  "lastName": "string",
  "phone": "string (optional)",
  "organizationId": "string (nullable)",
  "organizationCode": "string (nullable)",
  "roles": ["string"], // e.g., ["Teacher", "OrgAdmin"]
  "isActive": "boolean",
  "emailVerified": "boolean",
  "createdDate": "datetime (ISO 8601)",
  "updatedDate": "datetime (ISO 8601)",
  "lastLoginDate": "datetime (nullable)",
  "preferences": {
    "theme": "string",
    "notifications": "boolean"
  }
}
```

**Indexes:**
- Default: All fields
- Custom: Composite index on `email` + `isActive`

**Sample Document:**
```json
{
  "id": "user-123e4567-e89b-12d3-a456-426614174000",
  "userId": "user-123e4567-e89b-12d3-a456-426614174000",
  "email": "john.doe@school.edu",
  "passwordHash": "$2b$10$...",
  "firstName": "John",
  "lastName": "Doe",
  "phone": "+1-555-0123",
  "organizationId": "org-abc123",
  "organizationCode": "SCH001",
  "roles": ["Teacher", "OrgAdmin"],
  "isActive": true,
  "emailVerified": true,
  "createdDate": "2025-11-01T10:00:00Z",
  "updatedDate": "2025-11-12T15:30:00Z",
  "lastLoginDate": "2025-11-12T09:00:00Z",
  "preferences": {
    "theme": "orange",
    "notifications": true
  }
}
```

---

### 3.2 Organizations Container

**Partition Key:** `/organizationId`

**Schema:**
```json
{
  "id": "string (GUID)",
  "organizationId": "string (same as id)",
  "name": "string (required)",
  "orgCode": "string (6 chars, unique, uppercase)",
  "description": "string",
  "type": "string", // "School", "University", "Company"
  "contactEmail": "string",
  "contactPhone": "string",
  "address": {
    "street": "string",
    "city": "string",
    "state": "string",
    "zipCode": "string",
    "country": "string"
  },
  "settings": {
    "maxUsers": "number",
    "maxClasses": "number",
    "features": ["string"]
  },
  "adminUserIds": ["string"],
  "isActive": "boolean",
  "createdDate": "datetime",
  "updatedDate": "datetime"
}
```

**Indexes:**
- Unique: `orgCode`
- Composite: `isActive` + `createdDate`

**Sample Document:**
```json
{
  "id": "org-abc123",
  "organizationId": "org-abc123",
  "name": "Riverside High School",
  "orgCode": "RHS001",
  "description": "Public high school serving grades 9-12",
  "type": "School",
  "contactEmail": "admin@riverside.edu",
  "contactPhone": "+1-555-9876",
  "address": {
    "street": "123 Main Street",
    "city": "Springfield",
    "state": "IL",
    "zipCode": "62701",
    "country": "USA"
  },
  "settings": {
    "maxUsers": 500,
    "maxClasses": 50,
    "features": ["blockly", "ecommerce", "analytics"]
  },
  "adminUserIds": ["user-123e4567-e89b-12d3-a456-426614174000"],
  "isActive": true,
  "createdDate": "2025-01-15T08:00:00Z",
  "updatedDate": "2025-11-12T10:00:00Z"
}
```

---

### 3.3 Products Container

**Partition Key:** `/categoryId`

**Schema:**
```json
{
  "id": "string (GUID)",
  "productId": "string (same as id)",
  "categoryId": "string (partition key)",
  "name": "string",
  "description": "string",
  "longDescription": "string (HTML)",
  "price": "number (decimal)",
  "currency": "string (USD)",
  "imageUrl": "string (URL)",
  "images": ["string (URLs)"],
  "stock": "number (integer)",
  "sku": "string (unique)",
  "tags": ["string"],
  "specifications": {
    "key": "value"
  },
  "isActive": "boolean",
  "isFeatured": "boolean",
  "createdDate": "datetime",
  "updatedDate": "datetime"
}
```

**Sample Document:**
```json
{
  "id": "prod-789xyz",
  "productId": "prod-789xyz",
  "categoryId": "cat-motors",
  "name": "LEGO Mindstorms EV3 Large Motor",
  "description": "High-performance motor for robotics projects",
  "longDescription": "<p>The LEGO Mindstorms EV3 Large Motor...</p>",
  "price": 29.99,
  "currency": "USD",
  "imageUrl": "https://cdn.nusights.app/products/ev3-motor.jpg",
  "images": [
    "https://cdn.nusights.app/products/ev3-motor-1.jpg",
    "https://cdn.nusights.app/products/ev3-motor-2.jpg"
  ],
  "stock": 50,
  "sku": "LEGO-EV3-MOTOR-L",
  "tags": ["motor", "robotics", "lego", "ev3"],
  "specifications": {
    "voltage": "9V",
    "rpm": "160-170",
    "torque": "20 N·cm"
  },
  "isActive": true,
  "isFeatured": true,
  "createdDate": "2025-10-01T12:00:00Z",
  "updatedDate": "2025-11-10T14:00:00Z"
}
```

---

### 3.4 Carts Container

**Partition Key:** `/userId`  
**TTL:** 30 days (auto-cleanup inactive carts)

**Schema:**
```json
{
  "id": "string (GUID)",
  "userId": "string (partition key)",
  "items": [
    {
      "productId": "string",
      "name": "string",
      "price": "number",
      "quantity": "number",
      "imageUrl": "string",
      "addedDate": "datetime"
    }
  ],
  "subtotal": "number",
  "tax": "number",
  "shipping": "number",
  "totalPrice": "number",
  "currency": "string",
  "createdDate": "datetime",
  "updatedDate": "datetime",
  "ttl": "number (seconds)"
}
```

**Sample Document:**
```json
{
  "id": "cart-user-123",
  "userId": "user-123e4567-e89b-12d3-a456-426614174000",
  "items": [
    {
      "productId": "prod-789xyz",
      "name": "LEGO Mindstorms EV3 Large Motor",
      "price": 29.99,
      "quantity": 2,
      "imageUrl": "https://cdn.nusights.app/products/ev3-motor.jpg",
      "addedDate": "2025-11-12T10:00:00Z"
    },
    {
      "productId": "prod-456def",
      "name": "EV3 Color Sensor",
      "price": 24.99,
      "quantity": 1,
      "imageUrl": "https://cdn.nusights.app/products/color-sensor.jpg",
      "addedDate": "2025-11-12T10:15:00Z"
    }
  ],
  "subtotal": 84.97,
  "tax": 7.65,
  "shipping": 5.00,
  "totalPrice": 97.62,
  "currency": "USD",
  "createdDate": "2025-11-12T10:00:00Z",
  "updatedDate": "2025-11-12T10:15:00Z",
  "ttl": 2592000
}
```

---

### 3.5 Orders Container

**Partition Key:** `/userId`

**Schema:**
```json
{
  "id": "string (GUID)",
  "orderId": "string (ORD-XXXXXX)",
  "userId": "string (partition key)",
  "items": [
    {
      "productId": "string",
      "name": "string",
      "price": "number",
      "quantity": "number",
      "subtotal": "number"
    }
  ],
  "subtotal": "number",
  "tax": "number",
  "shipping": "number",
  "totalAmount": "number",
  "currency": "string",
  "status": "string", // "Pending", "Processing", "Shipped", "Delivered", "Cancelled"
  "paymentStatus": "string", // "Pending", "Paid", "Failed", "Refunded"
  "shippingInfo": {
    "firstName": "string",
    "lastName": "string",
    "address": "string",
    "city": "string",
    "state": "string",
    "zipCode": "string",
    "country": "string",
    "phone": "string"
  },
  "trackingNumber": "string (nullable)",
  "orderDate": "datetime",
  "shippedDate": "datetime (nullable)",
  "deliveredDate": "datetime (nullable)",
  "notes": "string"
}
```

**Indexes:**
- Composite: `userId` + `orderDate`
- Single: `status`

**Sample Document:**
```json
{
  "id": "order-987zyx",
  "orderId": "ORD-001234",
  "userId": "user-123e4567-e89b-12d3-a456-426614174000",
  "items": [
    {
      "productId": "prod-789xyz",
      "name": "LEGO Mindstorms EV3 Large Motor",
      "price": 29.99,
      "quantity": 2,
      "subtotal": 59.98
    },
    {
      "productId": "prod-456def",
      "name": "EV3 Color Sensor",
      "price": 24.99,
      "quantity": 1,
      "subtotal": 24.99
    }
  ],
  "subtotal": 84.97,
  "tax": 7.65,
  "shipping": 5.00,
  "totalAmount": 97.62,
  "currency": "USD",
  "status": "Shipped",
  "paymentStatus": "Paid",
  "shippingInfo": {
    "firstName": "John",
    "lastName": "Doe",
    "address": "456 Oak Avenue",
    "city": "Springfield",
    "state": "IL",
    "zipCode": "62702",
    "country": "USA",
    "phone": "+1-555-0123"
  },
  "trackingNumber": "1Z999AA10123456784",
  "orderDate": "2025-11-12T11:00:00Z",
  "shippedDate": "2025-11-13T09:00:00Z",
  "deliveredDate": null,
  "notes": "Please deliver to front door"
}
```

---

### 3.6 Classes Container

**Partition Key:** `/classId`

**Schema:**
```json
{
  "id": "string (GUID)",
  "classId": "string (same as id)",
  "name": "string",
  "description": "string",
  "organizationId": "string",
  "teacherId": "string",
  "teacherName": "string",
  "students": [
    {
      "userId": "string",
      "name": "string",
      "email": "string",
      "enrolledDate": "datetime"
    }
  ],
  "schedule": {
    "days": ["string"], // ["Monday", "Wednesday", "Friday"]
    "startTime": "string", // "09:00"
    "endTime": "string", // "10:30"
    "room": "string"
  },
  "semester": "string", // "Fall 2025"
  "year": "number", // 2025
  "capacity": "number",
  "isActive": "boolean",
  "createdDate": "datetime",
  "updatedDate": "datetime"
}
```

**Sample Document:**
```json
{
  "id": "class-abc123",
  "classId": "class-abc123",
  "name": "Introduction to Robotics",
  "description": "Learn the basics of robotics programming using LEGO Mindstorms",
  "organizationId": "org-abc123",
  "teacherId": "user-123e4567-e89b-12d3-a456-426614174000",
  "teacherName": "John Doe",
  "students": [
    {
      "userId": "user-student-001",
      "name": "Alice Smith",
      "email": "alice.smith@student.edu",
      "enrolledDate": "2025-09-01T08:00:00Z"
    },
    {
      "userId": "user-student-002",
      "name": "Bob Johnson",
      "email": "bob.johnson@student.edu",
      "enrolledDate": "2025-09-01T08:00:00Z"
    }
  ],
  "schedule": {
    "days": ["Monday", "Wednesday", "Friday"],
    "startTime": "09:00",
    "endTime": "10:30",
    "room": "Lab 205"
  },
  "semester": "Fall 2025",
  "year": 2025,
  "capacity": 24,
  "isActive": true,
  "createdDate": "2025-08-15T10:00:00Z",
  "updatedDate": "2025-11-12T12:00:00Z"
}
```

---

### 3.7 Categories Container (Embedded in Products)

**Note:** Categories can be stored as a separate container or embedded within products. For this system, we use a separate small collection.

**Schema:**
```json
{
  "id": "string",
  "categoryId": "string",
  "name": "string",
  "description": "string",
  "parentCategoryId": "string (nullable)",
  "imageUrl": "string",
  "displayOrder": "number",
  "isActive": "boolean"
}
```

**Sample Categories:**
```json
[
  {
    "id": "cat-motors",
    "categoryId": "cat-motors",
    "name": "Motors",
    "description": "Electric motors for robotics",
    "parentCategoryId": null,
    "imageUrl": "https://cdn.nusights.app/categories/motors.jpg",
    "displayOrder": 1,
    "isActive": true
  },
  {
    "id": "cat-sensors",
    "categoryId": "cat-sensors",
    "name": "Sensors",
    "description": "Various sensors for robot sensing",
    "parentCategoryId": null,
    "imageUrl": "https://cdn.nusights.app/categories/sensors.jpg",
    "displayOrder": 2,
    "isActive": true
  }
]
```

---

## 4. Relationships

### 4.1 One-to-Many Relationships

**Organization → Users**
```json
// Organization document contains admin IDs
{
  "id": "org-abc123",
  "adminUserIds": ["user-123", "user-456"]
}

// User document references organization
{
  "id": "user-123",
  "organizationId": "org-abc123"
}
```

**Organization → Classes**
```json
// Class references organization
{
  "id": "class-abc",
  "organizationId": "org-abc123"
}
```

**User → Orders**
```json
// Order references user (partition key)
{
  "id": "order-789",
  "userId": "user-123"
}
```

### 4.2 One-to-One Relationships

**User → Cart**
```json
// Cart uses userId as partition key and reference
{
  "id": "cart-user-123",
  "userId": "user-123"
}
```

### 4.3 Many-to-Many Relationships

**Classes ↔ Students**
```json
// Class embeds student array
{
  "id": "class-abc",
  "students": [
    { "userId": "student-001", "name": "Alice", "enrolledDate": "2025-09-01" },
    { "userId": "student-002", "name": "Bob", "enrolledDate": "2025-09-01" }
  ]
}
```

**Cart ↔ Products** (via items array)
```json
// Cart embeds product references
{
  "id": "cart-123",
  "items": [
    { "productId": "prod-789", "name": "Motor", "quantity": 2 },
    { "productId": "prod-456", "name": "Sensor", "quantity": 1 }
  ]
}
```

---

## 5. Indexes & Optimization

### 5.1 Indexing Policy

**Default Policy:**
- Automatic indexing on all paths
- Range indexes for strings and numbers
- Spatial index for GeoJSON (not used currently)

**Custom Indexes:**

**Users Container:**
```json
{
  "indexingMode": "consistent",
  "automatic": true,
  "includedPaths": [
    { "path": "/*" }
  ],
  "excludedPaths": [
    { "path": "/passwordHash/?" }
  ],
  "compositeIndexes": [
    [
      { "path": "/email", "order": "ascending" },
      { "path": "/isActive", "order": "ascending" }
    ]
  ]
}
```

**Orders Container:**
```json
{
  "compositeIndexes": [
    [
      { "path": "/userId", "order": "ascending" },
      { "path": "/orderDate", "order": "descending" }
    ]
  ]
}
```

### 5.2 Query Optimization Tips

1. **Always include partition key in queries**
   ```sql
   SELECT * FROM c WHERE c.userId = @userId AND c.status = 'Active'
   ```

2. **Use ORDER BY with composite index**
   ```sql
   SELECT * FROM c 
   WHERE c.userId = @userId 
   ORDER BY c.orderDate DESC
   ```

3. **Limit result sets**
   ```sql
   SELECT TOP 10 * FROM c WHERE c.categoryId = @categoryId
   ```

4. **Avoid cross-partition queries**
   - Prefer queries within a single partition
   - Use pagination for large result sets

---

## 6. Sample Queries

### 6.1 User Queries

**Get user by email:**
```sql
SELECT * FROM c WHERE c.email = 'john.doe@school.edu'
```

**Get all users in an organization:**
```sql
SELECT * FROM c WHERE c.organizationId = 'org-abc123'
```

**Get active teachers:**
```sql
SELECT * FROM c 
WHERE c.isActive = true 
AND ARRAY_CONTAINS(c.roles, 'Teacher')
```

### 6.2 Product Queries

**Get products by category:**
```sql
SELECT * FROM c WHERE c.categoryId = 'cat-motors' AND c.isActive = true
```

**Search products:**
```sql
SELECT * FROM c 
WHERE CONTAINS(LOWER(c.name), 'motor') 
OR CONTAINS(LOWER(c.description), 'motor')
```

**Get featured products:**
```sql
SELECT TOP 10 * FROM c 
WHERE c.isFeatured = true AND c.isActive = true
ORDER BY c.createdDate DESC
```

### 6.3 Order Queries

**Get user orders:**
```sql
SELECT * FROM c 
WHERE c.userId = 'user-123' 
ORDER BY c.orderDate DESC
```

**Get pending orders:**
```sql
SELECT * FROM c WHERE c.status = 'Pending'
```

---

## Document Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-11-12 | NUSIGHTS Team | Initial ER diagram and schema documentation |

---

**End of ER Diagram Document**
