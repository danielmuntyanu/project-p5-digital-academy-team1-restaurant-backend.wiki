## Requirements

- Java 21
- The repository's Maven Wrapper (`mvnw` / `mvnw.cmd`)

### Run tests:
./mvnw test

No extra environment variables are needed to run the tests. The mail settings in
`application.properties` have default values, so the application context starts without a `.env` file.


## Test types

| Type | How it is written | Tests | What it checks |
|---|---|---|---|
| **Unit** | JUnit 5 + Mockito (`@ExtendWith(MockitoExtension.class)`) | 205 | One class in isolation (services, entities, mappers, value objects). Repositories and other dependencies are mocked. |
| **MVC / controller** | `@WebMvcTest` + `MockMvc` with the real `SecurityConfiguration` | 84 | HTTP routes, JSON responses, status codes (200/400/403/404) and role-based access. The service layer is mocked. |
| **Integration** | `@SpringBootTest` + `MockMvc`, H2 database, `@Transactional` | 38 | The whole application with no mocks: controller → service → repository → database, plus the real JWT filter and security rules. Each test creates its own data and is rolled back afterwards. |

**Total: 327 tests.**

### End-to-end integration flows

| Flow | Test class |
|---|---|
| A customer creates an order → the kitchen sees it → the cook marks it as ready | `KitchenOrderFlowIntegrationTest` |
| An online card order only reaches the kitchen after payment; channel filter and counters | `KitchenOrderFlowIntegrationTest` |
| A customer places orders → sees their history newest-first and paginated → "repeat order" returns available products at their current price | `OrderHistoryIntegrationTest` |
| A customer cannot see or repeat another customer's orders (403); login is required (401) | `OrderHistoryIntegrationTest` |
| Login, logout, refresh token and `/auth/me` | `AuthIntegrationTest` |
| Role-based access, public endpoints and CSRF cookie | `SecurityIntegrationTest`, `PublicEndpointsIntegrationTest`, `CsrfCookieIntegrationTest` |
| Sales KPIs | `SalesKpiIntegrationTest` |

## Tests by area

| Area | Test classes |
|---|---|
| Application startup | `AppTests` |
| Authentication and security | `AuthIntegrationTest`, `SecurityIntegrationTest`, `PublicEndpointsIntegrationTest`, `CsrfCookieIntegrationTest` |
| Users and profiles | `UserControllerTest`, `UserServiceTest`, `UserServiceUpdateTest`, `UserProfileServiceTest` |
| Roles and mapping | `RoleEntityTest`, `UserMapperTest` |
| Orders | `OrderControllerTest`, `OrderServiceTest`, `OrderProductIdTest` |
| Order history and repeat order | `OrderHistoryControllerTest`, `OrderHistoryIntegrationTest` |
| Tickets | `TicketControllerTest` |
| Kitchen | `KitchenControllerTest`, `KitchenOrderFlowIntegrationTest` |
| Delivery | `DeliveryControllerTest` |
| Products | `ProductControllerTest`, `ProductServiceTest`, `ProductEntityTest` |
| Tables | `TableControllerTest`, `TableServiceTest`, `TableEntityTest` |
| Invoices | `InvoiceControllerTest`, `InvoiceServiceTest`, `InvoiceEntityTest` |
| Reports | `ReportControllerTest`, `SalesReportServiceTest`, `SalesReportPdfGeneratorTest`, `ReportPeriodTest` |
| Sales KPIs | `SalesKpiServiceTest`, `SalesKpiIntegrationTest` |


<img width="1372" height="417" alt="image" src="https://github.com/user-attachments/assets/e8a97c4d-b891-48e3-b7d9-b6d0632630d5" />


<img width="947" height="816" alt="image" src="https://github.com/user-attachments/assets/4c242e08-294d-409c-886a-0e5152284e01" />


### Coverage report
Current coverage: 81.2% of lines, 66.3% of branches (minimum required: 70%).

<img width="1107" height="886" alt="image" src="https://github.com/user-attachments/assets/94ab898e-5214-4c1a-a7bf-b866c4e2779f" />

