# EFSO Roadmap: Enterprise Field Service Orchestrator

## Mission Statement
To build a highly scalable, maintainable, and testable field service orchestration system using .NET 8 and .NET Aspire, following Domain-Driven Design (DDD) and Clean Architecture principles.

---

## Current Status: Phase 1 - Foundations
**Target Date:** Q2 2026  
**Focus:** Project scaffolding, domain modeling, and base abstractions.

### Phase 1: Project Scaffolding & Domain Core
- [x] Solution initialization with `src/` directory structure.
- [x] Scaffold 8-project architecture (AppHost, ServiceDefaults, ApiService, Domain, Application, Infrastructure, Tests).
- [x] Standardize on .NET 8.0 Target Framework.
- [x] Implement `Entity.cs` base class for identity equality.
- [ ] Implement `ValueObject.cs` for structural equality.
- [ ] Define `Technician` and `ServiceRequest` Aggregate Roots.
- [ ] Establish `IRepository` interfaces in `EFSO.Domain.Repositories`.

### Phase 2: Persistence & Infrastructure
- [ ] Integrate Entity Framework Core (Npgsql) for PostgreSQL.
- [ ] Map Domain Entities using Fluent API in the Infrastructure layer.
- [ ] Implement Repository patterns for data access.
- [ ] Generate and verify the Initial Database Migration.

### Phase 3: Application Logic (CQRS)
- [ ] Set up MediatR for Command/Query responsibility segregation.
- [ ] Implement DTOs (Data Transfer Objects) and AutoMapper/Manual Mappings.
- [ ] Integrate FluentValidation for request-level validation.
- [ ] Implement the first Use Case: `CreateServiceRequestCommand`.

### Phase 4: Orchestration & Connectivity
- [ ] Configure `.NET Aspire AppHost` to manage PostgreSQL and ApiService.
- [ ] Implement Minimal API endpoints in `EFSO.ApiService`.
- [ ] Finalize Dependency Injection (DI) extension methods for all layers.
- [ ] Enable OpenTelemetry and Health Checks via `ServiceDefaults`.

### Phase 5: The Matching Engine (Core Value)
- [ ] Implement the Technician-to-Request matching algorithm.
- [ ] Define Domain Events for state changes (e.g., `RequestAssigned`, `WorkStarted`).
- [ ] Implement background processing for automated scheduling.

### Phase 6: Hardening & MVP Launch
- [ ] Achieve >80% test coverage for Domain and Application layers.
- [ ] Implement Integration Tests using Testcontainers/Aspire.
- [ ] Finalize documentation (README, ADRs, and API docs).
- [ ] Deploy MVP to staging environment.

---

## Architecture Principles
1. **Dependency Rule:** All dependencies point inward toward the `Domain` layer.
2. **Persistence Ignorance:** The `Domain` layer has no knowledge of PostgreSQL or EF Core.
3. **Bounded Contexts:** Each project represents a clear boundary of responsibility.
4. **Testability:** High decoupling ensures everything can be unit tested without side effects.

---

## Strategic References
- [Clean Architecture with .NET 8](https://www.youtube.com/watch?v=yF9SwL0p0Y0)
- [.NET Aspire Documentation](https://learn.microsoft.com/en-us/dotnet/aspire/)
- [DDD: Aggregate Roots and Entities](https://martinfowler.com/bliki/DDD_Aggregate.html)