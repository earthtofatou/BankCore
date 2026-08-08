# BankCore

Desktop banking management application — an agency-scale mini-ERP, built in Java with a layered architecture, JavaFX for the graphical interface, and Hibernate/JPA + PostgreSQL for persistence.

Personal learning project, built with a professional-quality bar: justified architecture, meaningful design patterns, rigorous error handling, tests.

## Features

- **Authentication** — sign in, role management (Administrator / Employee)
- **Client management** — create, update, delete, search
- **Account management** — checking and savings accounts, statuses (Active / Blocked / Closed)
- **Banking operations** — deposits, withdrawals, transfers between accounts, with business-rule checks
- **History and search** — transactions filterable by date, type, client
- **Dashboard** — real-time key indicators

## Tech stack

| Component | Technology |
|---|---|
| Language | Java |
| GUI | JavaFX |
| Persistence | Hibernate / JPA |
| Database | PostgreSQL |
| Build | Maven |
| Tests | JUnit |

## Architecture

The project follows a strict layered architecture:

```
Presentation (JavaFX) → Service (business logic) → DAO (data access) → PostgreSQL
```

Each layer only communicates with its immediate neighbors, which isolates business logic from both the interface and persistence.

## Project status

Actively in development.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file.
