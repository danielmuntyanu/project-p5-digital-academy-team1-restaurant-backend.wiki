## System Context
**GitSushi** uses a **decoupled architecture**. This repository contains the backend REST API only, which is consumed by the frontend over HTTP/JSON.

* https://github.com/FactoriaF5-Asturias/project-p5-digital-academy-team1-restaurant-frontend[**Frontend Repository**]
* **Backend (This Repo):** Spring Boot REST API serving endpoints under the `api/v1` prefix.
* **Database Layer:** MySQL (Production environment running via Docker) / H2 (Local development in-memory database).

---

## Tech Stack

**Language**: Java 21 | Core programming language leveraging modern LTS features. 

**Framework**: Spring Boot 3.x / 4.x | Web MVC, Data JPA, Validation, and Security. 

**Database**: MySQL / H2 | MySQL (Prod) and H2 (Dev / In-memory testing). 

**Build Tool**: Maven | Dependency management and build automation. 

**Boilerplate**: Lombok | Used to eliminate boilerplate code (Getters, Setters, Constructors). 

**Containerization** | Docker Compose | Orchestrates the local MySQL database service. |

---

## Layered Architecture
The application follows a classic **Controller → Service → Repository** architectural pattern. Data Transfer Objects (DTOs) and mappers are explicitly used to isolate the data persistence model from the external API contract.

```mermaid
graph TD
    Client[Frontend / API Client] -->|HTTP JSON| Controller
    Controller -->|DTO In / Out| Service
    Service -->|Entity| Repository
    Repository -->|JPA / Hibernate| DB[(MySQL / H2 DB)]
    
    Service -.->|uses| Mapper[DTO ↔ Entity Mappers]
    Controller -.->|validated by| DTOValidation[Bean Validation]
    Controller -.->|errors handled by| GEH[Global Exception Handler]

    style Client fill:#f9f,stroke:#333,stroke-width:2px
    style DB fill:#bbf,stroke:#333,stroke-width:2px
```

### Architectural Components:
* **Controllers:** Expose REST endpoints under `api/v1`. They accept and return DTOs, delegate operations to services, and contain **zero business logic**.
* **Services:** House the core business logic. They implement generic contracts (`IGenericGetService<T>`, `IGenericEditService<T>`) defined in `dev.team1.contracts` to promote code reusability for standard CRUD shapes across different domains.
* **Repositories:** Spring Data JPA interfaces that manage database operations over the entities.
* **Mappers:** Handle conversions between domain entities and DTOs, successfully keeping database persistence details out of the API representation layer.
* **DTOs (Data Transfer Objects):** Separate request and response contracts per operation (e.g., `ProductDTORequest`, `ProductDTOPatchRequest`, `ProductDTOResponse`). This allows partial updates and data creation to enforce distinct validation rules.

---

##  Package Layout
Packages are organized cleanly by **domain/feature** rather than by technical layer to improve modularity and maintainability:

```text
dev.team1
├── App.java                 # Spring Boot application entry point
├── auth/                    # Login, authentication services and user details
├── config/                  # Shared configuration, including pagination JSON serialization
├── contracts/               # Service interfaces shared across domains
├── delivery/                # Delivery endpoints, delivery DTOs and delivery metrics
├── enums/                   # Shared order, payment and product enum types
├── globals/                 # Global REST exception handling
├── invoices/                # Invoice entity, repository, service, API, DTOs and exceptions
├── io/                      # PDF export utilities
├── kitchen/                 # Kitchen endpoints, order status updates and metrics
├── mappers/                 # Entity-to-DTO and DTO-to-entity mapping
├── offers/                  # Offers and user-specific coupon handling
├── orders/                  # Order domain, order API and shared order workflows
├── orders_products/         # Order-product join entity and composite identifier
├── payments/                # Payment and checkout endpoints, services and DTOs
├── products/                # Product catalog domain, API, DTOs and exceptions
├── roles/                   # User role entity and repository
├── security/                # Spring Security configuration, JWT and CSRF filters
├── tables/                  # Restaurant table domain, API, service and repository
├── tickets/                 # Order ticket endpoint and response DTO
└── users/                   # User accounts and profiles, API, service, repository and DTOs
```
