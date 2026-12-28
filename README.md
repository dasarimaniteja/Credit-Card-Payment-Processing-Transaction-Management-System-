# Credit Card Processing System

A Spring Boot backend that simulates core credit card operations — user registration/login, card issuance, balance top-ups, and payment processing — built around three classic design patterns (Strategy, Factory, Observer) rather than a monolithic service class.

**Live demo:** _https://credit-card-processing-system.onrender.com/_

> Note: hosted on Render's free tier, which spins down after 15 minutes of inactivity. The first request after idling can take 30–60 seconds to respond while the server wakes up.

---

## Features

- **User accounts** — registration and login (`/api/users`)
- **Card management** — issue new cards to a user, list a user's cards, top up card balance (`/api/cards`)
- **Payment processing** — validate and process a payment against a card (`/api/payments`)
- **Transaction logging** — payment events are observed and logged automatically via the Observer pattern

## Tech Stack

- **Java 21**
- **Spring Boot 3.2** (Spring Web, Spring Data JPA)
- **MySQL** (via `mysql-connector-j`)
- **Lombok**
- **Maven**
- **H2** (in-memory DB, used for tests)

## Architecture & Design Patterns

This project intentionally uses three design patterns to keep payment logic extensible:

| Pattern | Where | Purpose |
|---|---|---|
| **Strategy** | `strategy/` — `PaymentStrategy`, `BalanceCheckStrategy`, `CardExpiryStrategy` | Swappable validation rules (e.g. checking balance vs. checking expiry) applied before a payment goes through, without hardcoding the checks into one method |
| **Factory** | `factory/` — `PaymentProcessorFactory`, `PaymentProcessor`, `CreditCardProcessor` | Produces the correct payment processor implementation without the caller needing to know the concrete class |
| **Observer** | `observer/` — `PaymentEventPublisher`, `PaymentObserver`, `TransactionLogger` | Decouples "a payment happened" from "what should happen next" (currently: transaction logging) — new listeners can be added without touching the payment flow itself |

### Project structure

```
src/main/java/com/example/creditcard/
├── controller/     # REST endpoints (User, Card, Payment)
├── entity/         # JPA entities: User, Card, Transaction
├── repository/     # Spring Data JPA repositories
├── service/        # Business logic (UserService, CardService, PaymentService)
├── strategy/       # Payment validation strategies
├── factory/         # Payment processor factory
└── observer/       # Payment event publishing/logging
```

## Data Model

- **User** — `userId`, `name`, `email` (unique), `password`
- **Card** — `cardId`, linked `User`, `cardNumber`, `expiryDate`, `cvv`, `creditLimit`, `availableBalance`
- **Transaction** — `transactionId`, linked `Card`, `amount`, `status`, `description`, `timestamp`

Tables are auto-created/updated on startup via `spring.jpa.hibernate.ddl-auto=update` — no manual schema migration needed.

## API Endpoints

### Users
| Method | Endpoint | Body | Description |
|---|---|---|---|
| POST | `/api/users/register` | `User` JSON | Register a new user |
| POST | `/api/users/login` | `{ "email": "", "password": "" }` | Log in; returns 401 on bad credentials |

### Cards
| Method | Endpoint | Body | Description |
|---|---|---|---|
| POST | `/api/cards/add/{userId}` | `Card` JSON | Issue a new card to a user |
| GET | `/api/cards/user/{userId}` | — | List all cards for a user |
| PUT | `/api/cards/topup` | `{ "cardNumber": "", "amount": 0 }` | Top up a card's available balance |

### Payments
| Method | Endpoint | Params | Description |
|---|---|---|---|
| POST | `/api/payments/process` | `cardNumber`, `amount` (query params) | Runs payment strategies, processes the payment, and publishes the event to observers |

## Running Locally

### Prerequisites
- Java 21
- Maven (or use the included `mvnw` wrapper)
- A local MySQL instance running on `localhost:3306`

### Setup

1. Create a local database:
   ```sql
   CREATE DATABASE credit_card_db;
   ```

2. Set the required environment variables (never hardcode these — see [Configuration](#configuration) below):
   ```bash
   export SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/credit_card_db
   export SPRING_DATASOURCE_USERNAME=root
   export SPRING_DATASOURCE_PASSWORD=your_local_password
   ```
   On Windows (PowerShell):
   ```powershell
   $env:SPRING_DATASOURCE_URL="jdbc:mysql://localhost:3306/credit_card_db"
   $env:SPRING_DATASOURCE_USERNAME="root"
   $env:SPRING_DATASOURCE_PASSWORD="your_local_password"
   ```

3. Run the app:
   ```bash
   ./mvnw spring-boot:run
   ```
   The app starts on `http://localhost:8080` by default (configurable via the `PORT` env var).

## Configuration

Database credentials are **never committed** to this repo. `application.properties` reads them from environment variables:

```properties
spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
server.port=${PORT:8080}
```

| Variable | Required | Description |
|---|---|---|
| `SPRING_DATASOURCE_URL` | Yes | Full JDBC URL, e.g. `jdbc:mysql://host:port/dbname?sslMode=REQUIRED` |
| `SPRING_DATASOURCE_USERNAME` | Yes | Database username |
| `SPRING_DATASOURCE_PASSWORD` | Yes | Database password |
| `PORT` | No | Defaults to `8080`; set automatically by most hosting platforms |

## Deployment

This project is containerized with the included `Dockerfile` (multi-stage Maven build → slim JRE runtime image) and deployed as:

- **Backend:** [Render](https://render.com) — free web service, deployed directly from this repo via Docker
- **Database:** [Aiven](https://aiven.io) — free managed MySQL instance

To deploy your own copy:
1. Fork/clone this repo
2. Spin up a MySQL instance (Aiven's free tier works well)
3. Create a Render Web Service pointing at your repo — it will detect the `Dockerfile` automatically
4. Set `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, and `SPRING_DATASOURCE_PASSWORD` as environment variables in Render's dashboard
5. Deploy

## Roadmap / Possible Improvements

- [ ] Password hashing (currently stored as plain text — fine for a portfolio demo, not production-safe)
- [ ] JWT-based auth instead of stateless login checks
- [ ] Input validation (`@Valid` / Bean Validation) on request bodies
- [ ] Pagination on card/transaction list endpoints
- [ ] Unit tests for strategy and factory logic

## License

This project is for educational/portfolio purposes.