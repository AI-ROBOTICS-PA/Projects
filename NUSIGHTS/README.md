# NUSIGHTS Educational Platform

## Overview

NUSIGHTS is a comprehensive multi-tenant educational platform designed for robotics and programming education. The platform combines modern web technologies with educational tools to provide an engaging learning experience for students, teachers, and educational organizations.

## Key Features

### 🎓 Educational Management
- **Multi-tenant Architecture** - Support for multiple schools/organizations
- **Role-Based Access Control** - 5 user roles (Guest, Student, Teacher, OrgAdmin, AppAdmin)
- **Class Management** - Create and manage classes with enrollment tracking
- **Real-time Communication** - SignalR-powered chat and notifications

### 🛒 E-Commerce Platform
- **Product Catalog** - Robotics components and educational materials
- **Shopping Cart** - Persistent cart with real-time updates
- **Order Management** - Complete order processing and tracking
- **Inventory Management** - Stock tracking and alerts

### 💻 Visual Programming
- **Blockly Integration** - Drag-and-drop programming environment
- **Robot Control** - LEGO Mindstorms EV3 support
- **Code Generation** - Visual blocks to executable code
- **Project Management** - Save and share programming projects

## Technology Stack

### Frontend
- **Angular 17+** with Standalone Components
- **Micro-Frontend Architecture** (Shell + 3 MFEs)
- **Module Federation** for dynamic loading
- **TypeScript** for type safety
- **SCSS** with custom theming (orange theme)

### Backend
- **.NET Core 8.0** with minimal APIs
- **ASP.NET Core** RESTful API
- **SignalR** for real-time features
- **JWT Authentication** with BCrypt password hashing
- **Layered Architecture** (Presentation → Business → Data Access)

### Database
- **Azure Cosmos DB** (NoSQL)
- **6 Containers** (Users, Organizations, Products, Carts, Orders, Classes)
- **Partition Strategy** optimized for query patterns
- **Automatic Indexing** with custom composite indexes

### Cloud Platform
- **Azure Static Web Apps** (Frontend)
- **Azure App Service** (Backend)
- **Azure Cosmos DB** (Database)
- **GitHub Actions** (CI/CD)

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (Angular 17+)                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  Shell App  │  │  Admin MFE  │  │ Catalog MFE │         │
│  │  (Port 4200)│  │ (Port 4203) │  │ (Port 4201) │         │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
│         │                │                │                  │
│         └────────────────┴────────────────┘                  │
│                          │                                   │
└──────────────────────────┼───────────────────────────────────┘
                           │ HTTPS/REST
┌──────────────────────────▼───────────────────────────────────┐
│              Backend API (.NET Core 8.0)                     │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Controllers → Services → Repositories → Cosmos DB   │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│              Azure Cosmos DB (NoSQL)                         │
│  Users │ Organizations │ Products │ Carts │ Orders │ Classes │
└──────────────────────────────────────────────────────────────┘
```

## Documentation

### 📘 [Design Document](./docs/DESIGN_DOCUMENT.md)
Comprehensive design documentation covering:
- Design philosophy and principles
- UI/UX design with orange theme system
- System architecture overview
- Database schema design
- Security and performance design
- Technology stack decisions

### 🏗️ [Architecture Document](./docs/ARCHITECTURE_DOCUMENT.md)
Technical architecture details including:
- High-level system architecture
- Frontend micro-frontend architecture
- Backend layered architecture
- Database architecture and partitioning
- Security architecture (JWT, RBAC)
- Deployment architecture on Azure
- Scalability and disaster recovery

### 🗄️ [Database ER Diagram](./docs/DATABASE_ER_DIAGRAM.md)
Database schema documentation with:
- Entity-Relationship diagrams
- All 6 Cosmos DB container definitions
- Relationships and cardinality
- Sample documents and queries
- Indexing and optimization strategies

### 📖 [User Manual](./docs/USER_MANUAL.md)
End-user documentation featuring:
- Getting started guide
- Role-specific user guides (5 roles)
- E-commerce feature guides
- Blockly programming tutorials
- Troubleshooting and FAQ
- Support resources

## User Roles

| Role | Description | Key Permissions |
|------|-------------|-----------------|
| **Guest** | Unauthenticated visitor | Browse products |
| **Student** | Registered learner | Shop, join classes |
| **Teacher** | Educator | Create classes, manage students |
| **OrgAdmin** | Organization administrator | Manage organization users and classes |
| **AppAdmin** | Platform administrator | Full system access |

## Getting Started

### Prerequisites
- Node.js 18+
- .NET 8.0 SDK
- Azure Cosmos DB account
- Git

### Local Development Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/AlokSgupta/NUSIGHTS_AG.git
   cd NUSIGHTS_AG
   ```

2. **Backend Setup**
   ```bash
   cd backend/NuSights.API
   dotnet restore
   dotnet run
   ```

3. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   npm run serve:all
   ```

4. **Access the application**
   - Shell App: http://localhost:4200
   - Admin MFE: http://localhost:4203
   - Backend API: http://localhost:5295

### Environment Configuration

Create `appsettings.Development.json` in `backend/NuSights.API/`:
```json
{
  "CosmosDb": {
    "ConnectionString": "your-cosmos-db-connection-string",
    "DatabaseName": "nusights"
  },
  "Jwt": {
    "SecretKey": "your-secret-key",
    "Issuer": "nusights-api",
    "Audience": "nusights-client"
  }
}
```

## Deployment

### Azure Deployment
The platform is deployed on Microsoft Azure:

- **Frontend**: Azure Static Web Apps
- **Backend**: Azure App Service (.NET 8.0)
- **Database**: Azure Cosmos DB (400 RU/s shared)

For detailed deployment instructions, see the [Architecture Document](./docs/ARCHITECTURE_DOCUMENT.md#deployment-architecture).

## Features Roadmap

- [ ] Mobile native apps (iOS/Android)
- [ ] Advanced analytics dashboard
- [ ] LMS platform integrations
- [ ] Co-teaching support
- [ ] Live video for classes
- [ ] Enhanced Blockly blocks for multiple robot types

## Contributing

Contributions are welcome! Please read the documentation before submitting pull requests.

## Support

- **Email**: support@nusights.app
- **Documentation**: See [docs/](./docs/) directory
- **Issues**: GitHub Issues

## License

See [LICENSE](../LICENSE) file for details.

---

**Last Updated**: November 12, 2025  
**Version**: 1.0  
**Maintainer**: NUSIGHTS Development Team
