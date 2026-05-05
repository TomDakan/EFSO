# EFSO (Efficient Field Service Orchestration) Roadmap

EFSO is a sample application designed to demonstrate best practices in .NET development, including clean architecture, domain-driven design, and modern API development. The roadmap below outlines the phases of development for EFSO.
    
## Phase 1: Project Setup & Structure

### Initialize Repository

    - Create src/ and tests/ (optional if fully colocated) directories.
    - Run dotnet new sln.

### Generate the 8 Projects

    - src/EFSO.AppHost (.NET Aspire Host)
    - src/EFSO.ServiceDefaults (.NET Aspire Defaults)
    - src/EFSO.ApiService (ASP.NET Core Web API)
    - src/EFSO.Domain (Class Library)
    - src/EFSO.Application (Class Library)
    - src/EFSO.Infrastructure (Class Library)
    - src/EFSO.Domain/Tests (xUnit)
    - src/EFSO.Application/Tests (xUnit)

### Establish References

        Link projects following the Dependency Rule (ApiService ? Infrastructure ? Application ? Domain).

## Phase 2: Domain Layer (The Business Engine)

### Create Base Abstractions

    - Implement Entity.cs (Identity equality) in EFSO.Domain.Common.
    - Implement ValueObject.cs (Structural equality) for types like Address or GeoLocation.

### Define Core Entities

    - Draft Technician.cs with private setters and domain methods (e.g., UpdateSkills).
    - Draft ServiceRequest.cs as the Aggregate Root.

### Define Repository Interfaces

    - Create ITechnicianRepository.cs and IServiceRequestRepository.cs in EFSO.Domain.Repositories.

## Phase 3: Infrastructure Layer (Persistence)

### Setup Entity Framework Core

    - Install Npgsql.EntityFrameworkCore.PostgreSQL.

    - Implement AppDbContext.cs.

### Fluent API Configuration

    - Create EntityConfiguration files to map Domain Entities to PostgreSQL tables (keeping the Domain project "clean" of DB attributes).

### Repository Implementation

    - Implement the interfaces defined in the Domain using EF Core.

### Database Migration

    - Run dotnet ef migrations add InitialCreate targeting the Infrastructure project.

## Phase 4: Application Layer (Use Cases)

### Command/Query Setup

    - Install MediatR for decoupling.

    - Define DTOs (Data Transfer Objects) for input/output.

### Implement Business Logic

    - Create CreateServiceRequestCommandHandler.

    - Implement the Matching Algorithm as a Domain Service or within the Application layer.

### Validation

    - Integrate FluentValidation to ensure data integrity before it reaches the Domain.

## Phase 5: API & Aspire Orchestration

### Controller/Minimal API Development

    - Define endpoints in EFSO.ApiService (e.g., POST /service-requests).

    - Dependency Injection (DI) Registration

        - Create extension methods (e.g., AddInfrastructure, AddApplication) to keep Program.cs readable.

    - Aspire Integration

        - Wire the ApiService and a PostgresServer resource into EFSO.AppHost.

        - Reference ServiceDefaults for automated telemetry and health checks.

## Phase 6: Finalization & Execution

    ### Testing

       - Write unit tests in EFSO.Domain/Tests for the matching logic invariants.

       - Write integration tests in EFSO.Application/Tests to verify the "End-to-End" flow through the DB.

    ### First Run

       - Launch the AppHost to verify all services and the database spin up correctly.