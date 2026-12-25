<div align="center">

# ⚡ ProductsApi
### Clean Architecture & CQRS

**A Modern Product Management REST API Built with ASP.NET Core 10**

<br/>

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Backend-239120?style=for-the-badge&logo=csharp&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Web_API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-Database-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)

![Clean Architecture](https://img.shields.io/badge/Architecture-Clean-0891B2?style=for-the-badge)
![CQRS](https://img.shields.io/badge/Pattern-CQRS-2563EB?style=for-the-badge)
![MediatR](https://img.shields.io/badge/MediatR-Mediator-7C3AED?style=for-the-badge)
![FluentValidation](https://img.shields.io/badge/Validation-FluentValidation-0D9488?style=for-the-badge)

<br/>

**Clean Code. Clear Responsibilities. Maintainable Architecture.**

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Design Patterns](#-design-patterns)
- [API Endpoints](#-api-endpoints)
- [Request Validation](#-request-validation)
- [Request Lifecycle](#-request-lifecycle)
- [Database](#-database)
- [Getting Started](#-getting-started)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🚀 Overview

**ProductsApi** is a RESTful Web API designed to manage product data, built using **ASP.NET Core 10** and following **Clean Architecture** principles.

The application provides essential product management operations, allowing clients to create new products, retrieve all available products, and retrieve individual products by their IDs.

The project combines **CQRS**, **MediatR**, and **FluentValidation** to achieve a well-structured application with clear separation of concerns and centralized request validation.

Product data is persisted in Microsoft SQL Server using Entity Framework Core.

### 🎯 Project Objectives

- Apply Clean Architecture principles in a real-world backend application.
- Separate read and write operations using CQRS.
- Implement the Mediator Pattern with MediatR.
- Centralize request validation using FluentValidation.
- Decouple business logic from database implementation.
- Improve maintainability, testability, and code organization.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 📦 Product Management | Create and retrieve products. |
| 🏛️ Clean Architecture | Four independent architectural layers. |
| 🔀 CQRS | Separation of Commands and Queries. |
| 📡 MediatR | Decoupled communication between controllers and handlers. |
| ✅ FluentValidation | Centralized request validation. |
| 🔄 Pipeline Behavior | Automatic validation before request execution. |
| 🗄️ Entity Framework Core | ORM for database operations. |
| 🛢️ SQL Server | Persistent relational database. |
| 🔌 Repository Pattern | Abstracted data access. |
| 📋 DTOs | Structured data transfer between application components. |
| ⚠️ Exception Handling | Centralized handling of validation errors. |
| 📖 Swagger / OpenAPI | Interactive API documentation in development. |
| 💉 Dependency Injection | Loose coupling between application components. |

---

## 🛠️ Tech Stack

### Backend Development

| Technology | Purpose |
|---|---|
| C# | Main programming language |
| .NET 10 | Application framework |
| ASP.NET Core Web API | REST API development |
| Entity Framework Core 10 | Object-relational mapping |
| SQL Server | Relational database |

### Architecture & Design Patterns

- Clean Architecture
- CQRS (Command Query Responsibility Segregation)
- Mediator Pattern
- Repository Pattern
- Dependency Injection
- DTO Pattern
- Pipeline Behavior Pattern

### Libraries & Tools

| Library / Tool | Purpose |
|---|---|
| MediatR | Request and handler mediation |
| FluentValidation | Request validation |
| Entity Framework Core | Database operations |
| EF Core Migrations | Database schema management |
| Swagger / OpenAPI | API documentation and testing |

---

## 🏛️ Architecture

The application follows **Clean Architecture**, separating responsibilities into four layers.

This structure helps keep business logic independent of infrastructure and presentation concerns.

<div align="center">

```mermaid
flowchart TB
    API["🌐 API Layer"]
    APP["⚙️ Application Layer"]
    DOMAIN["💎 Domain Layer"]
    INFRA["🗄️ Infrastructure Layer"]
    DB[("SQL Server")]

    API --> APP
    APP --> DOMAIN
    INFRA --> APP
    INFRA --> DOMAIN
    INFRA --> DB

    style API fill:#153B63,color:#fff,stroke:#38BDF8
    style APP fill:#164E63,color:#fff,stroke:#22D3EE
    style DOMAIN fill:#234B3B,color:#fff,stroke:#4ADE80
    style INFRA fill:#443568,color:#fff,stroke:#A78BFA
    style DB fill:#633B32,color:#fff,stroke:#FB923C
```

</div>

### 1. 🌐 API Layer

The entry point of the application.

Responsibilities:

- Exposes RESTful endpoints through Controllers.
- Receives HTTP requests.
- Dispatches Commands and Queries through MediatR.
- Configures application services and dependency injection.
- Handles validation exceptions.

### 2. ⚙️ Application Layer

Contains the application's use cases and application logic.

Responsibilities:

- Defines Commands and Queries.
- Implements request Handlers.
- Contains DTOs.
- Defines repository interfaces.
- Implements FluentValidation validators.
- Contains the custom Validation Pipeline Behavior.

### 3. 💎 Domain Layer

The core of the application.

Responsibilities:

- Contains the core business entities.
- Represents the application's business model.
- Remains independent of infrastructure and presentation layers.

### 4. 🗄️ Infrastructure Layer

Responsible for data persistence and external technical concerns.

Responsibilities:

- Implements repository interfaces.
- Configures Entity Framework Core.
- Contains the database context.
- Manages database migrations.
- Communicates with SQL Server.

---

## 📂 Project Structure

The solution is organized into four main projects:

```text
ProductsApi-CleanArchitecture-CQRS/
│
├── ProductsApi.API/
│   ├── Controllers/
│   ├── Program.cs
│   ├── appsettings.json
│   └── ProductsApi.API.csproj
│
├── ProductsApi.Application/
│   ├── Commands/
│   ├── Queries/
│   ├── Handlers/
│   ├── DTOs/
│   ├── Validators/
│   ├── Behaviors/
│   └── Interfaces/
│
├── ProductsApi.Domain/
│   ├── Entities/
│   └── ProductsApi.Domain.csproj
│
├── ProductsApi.Infrastructure/
│   ├── Persistence/
│   ├── Repositories/
│   ├── Migrations/
│   └── ProductsApi.Infrastructure.csproj
│
└── ProductsApi.slnx
```

*The structure above represents the main architectural components.*

---

## 🧩 Design Patterns & Principles

### 🔀 1. CQRS

Command Query Responsibility Segregation separates application operations into two categories.

| Commands | Queries |
|---|---|
| Modify application state | Retrieve application data |
| Handle write operations | Handle read operations |
| Example: CreateProductCommand | Example: GetProductsQuery |

This separation makes application workflows easier to understand and maintain.

### 📡 2. Mediator Pattern

MediatR is used to decouple API controllers from application handlers.

Instead of directly calling business logic, controllers send requests through the mediator, which dispatches them to the appropriate handlers.

### 🗄️ 3. Repository Pattern

The repository abstraction separates data access logic from application workflows.

The Application layer defines the repository interface, while the Infrastructure layer provides its implementation.

### 🔄 4. Pipeline Behavior

A custom Validation Behavior integrates FluentValidation into the MediatR request pipeline.

It automatically validates incoming requests before they reach their handlers.

### 💉 5. Dependency Injection

Dependencies are registered and resolved through ASP.NET Core's built-in Dependency Injection container.

This promotes loose coupling and makes application components easier to maintain.

### 📋 6. DTO Pattern

Data Transfer Objects are used to transfer data between application components without unnecessarily exposing internal domain entities.

---

## 🔌 API Endpoints

The API currently provides three product management endpoints.

| HTTP Method | Endpoint | Description | Response |
|---|---|---|---|
| GET | `/api/products` | Retrieve all products | 200 OK |
| GET | `/api/products/{id}` | Retrieve a product by ID | 200 OK / 404 Not Found |
| POST | `/api/products` | Create a new product | 201 Created / 400 Bad Request |

### 📥 Create a Product

**POST** `/api/products`

Request Body:

```json
{
  "name": "Keyboard",
  "price": 250.50
}
```

Successful Response:

```json
{
  "id": 1,
  "name": "Keyboard",
  "price": 250.50
}
```

**Status Code:** `201 Created`

### 📤 Get All Products

**GET** `/api/products`

Retrieves all available products from the database.

**Status Code:** `200 OK`

### 🔍 Get Product By ID

**GET** `/api/products/1`

Retrieves a specific product using its ID.

Possible responses:

- `200 OK` — Product found.
- `404 Not Found` — Product does not exist.

---

## ✅ Request Validation

The project uses **FluentValidation** to validate incoming requests before executing application handlers.

### Product Validation Rules

| Property | Validation Rule |
|---|---|
| Name | Required |
| Name | Maximum length: 100 characters |
| Price | Must be greater than zero |

### Validation Pipeline Flow

```text
        Incoming HTTP Request
                 │
                 ▼
          API Controller
                 │
                 ▼
             MediatR
                 │
                 ▼
        ValidationBehavior
                 │
          ┌──────┴──────┐
          │             │
          ▼             ▼
       Invalid         Valid
       Request        Request
          │             │
          ▼             ▼
    Validation       Request
     Exception       Handler
          │             │
          ▼             ▼
    Exception        Repository
     Handling           │
          │             ▼
          ▼          SQL Server
    400 Bad Request
```

This approach keeps validation logic separate from business logic and avoids repeating validation code inside individual handlers.

---

## 🔁 Request Lifecycle

The following example demonstrates how a product creation request flows through the application.

1. The client sends a POST request to `ProductsController`.
2. The controller creates and dispatches a `CreateProductCommand`.
3. MediatR forwards the command through its request pipeline.
4. `ValidationBehavior` executes the registered FluentValidation validators.
5. If validation fails, a validation exception is raised and handled centrally.
6. If validation succeeds, the corresponding command handler executes.
7. The handler processes the product creation operation.
8. The repository persists the product through Entity Framework Core.
9. The API returns `201 Created` with the created product.

---

## 🗄️ Database

The application uses **Microsoft SQL Server** for persistent product storage.

Entity Framework Core handles database communication and schema management.

### Database Configuration

| Property | Value |
|---|---|
| Database Engine | Microsoft SQL Server |
| ORM | Entity Framework Core 10 |
| Schema Management | EF Core Migrations |
| Main Entity | Product |

### Product Entity

| Property | Type | Description |
|---|---|---|
| Id | int | Primary key |
| Name | string | Product name |
| Price | decimal | Product price |

---

## ⚙️ Getting Started

Follow these steps to run the project locally.

### 📋 Prerequisites

Make sure you have installed:

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [SQL Server](https://www.microsoft.com/en-us/sql-server)
- [Visual Studio](https://visualstudio.microsoft.com/) or [Visual Studio Code](https://code.visualstudio.com/)
- Entity Framework Core CLI

Install the EF Core CLI:

```bash
dotnet tool install --global dotnet-ef
```

### 1. Clone the Repository

```bash
git clone https://github.com/esraahamada260/ProductsApi-CleanArchitecture-CQRS.git
```

### 2. Navigate to the Project Directory

```bash
cd ProductsApi-CleanArchitecture-CQRS
```

### 3. Configure the Database Connection

Open `appsettings.json` inside the API project.

Update the SQL Server connection string to match your local SQL Server configuration.

### 4. Apply Database Migrations

Run the following command from the solution directory:

```bash
dotnet ef database update --project ProductsApi.Infrastructure --startup-project ProductsApi.API
```

### 5. Run the Application

```bash
dotnet run --project ProductsApi.API
```

### 6. Explore the API

Open Swagger in your browser using the application URL followed by:

```text
/swagger
```

You can now explore and test the available API endpoints.

---

## 🔮 Future Improvements

Potential enhancements to extend the project:

- [ ] Implement Update and Delete product operations.
- [ ] Add JWT Authentication and Authorization.
- [ ] Introduce Unit and Integration Tests.
- [ ] Add pagination, filtering, and searching.
- [ ] Improve API documentation.
- [ ] Add structured logging.
- [ ] Enhance database constraints and validation consistency.

---

## 👩‍💻 Author

<div align="center">

### Esraa Hamada

**Junior Full-Stack .NET Developer**

Passionate about building maintainable backend applications using ASP.NET Core and modern software architecture practices.

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-esraahamada260-181717?style=for-the-badge&logo=github)](https://github.com/esraahamada260)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/esraa-hamada-3494b6245/)

[![Portfolio](https://img.shields.io/badge/Portfolio-Explore-8B5CF6?style=for-the-badge&logo=googlechrome&logoColor=white)](https://esraahamada260.github.io/portfolio/)

<br/>

**Thank you for visiting!**

If you find this project useful, consider giving it a ⭐.

</div>
