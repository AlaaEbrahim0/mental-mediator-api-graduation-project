# Nexus — Mental Health Support Platform

ASP.NET Core 8 Web API powering **Nexus**, a full-stack mental-health support platform that connects patients with doctors through appointments, community discussions, and real-time communication.

[![CI](https://github.com/AlaaEbrahim0/mental-mediator-api-graduation-project/actions/workflows/ci_cd_pipeline.yml/badge.svg)](https://github.com/AlaaEbrahim0/mental-mediator-api-graduation-project/actions/workflows/ci_cd_pipeline.yml)
[![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE.txt)

**Live API:** [nexus-api.runasp.net](https://nexus-api.runasp.net/) · **API explorer:** [Swagger UI](https://nexus-api.runasp.net/swagger)

| Application | Live demo | Source |
|---|---|---|
| Patient portal | [Open patient portal](https://mental-health-ochre-xi.vercel.app) | [Repository](https://github.com/AlaaEbrahim0/mental_mediator_patient_ui_graduation_project-) |
| Doctor portal | [Open doctor portal](https://mental-mediator-doctor-ui-graduation-project.vercel.app) | [Repository](https://github.com/AlaaEbrahim0/mental_mediator_doctor_ui_graduation_project) |

---

## Project overview

Nexus provides a shared platform for patients and mental-health professionals. Patients can manage appointments, participate in moderated community discussions, communicate in chat rooms, and access screening tools. Doctors can manage their availability, appointments, profiles, and patient-facing activity.

This repository contains the backend API and supporting application, domain, and infrastructure layers. The project was developed as an **A+ computer science graduation project**.

## Engineering highlights

- **Layered architecture:** Clean/Onion Architecture with separation between API, Application, Domain, Infrastructure, and Shared projects.
- **Authentication and authorization:** ASP.NET Core Identity, JWT bearer authentication, Google sign-in, and role-based access.
- **Appointment scheduling:** Weekly doctor availability, time-off periods, consultation durations, and slot calculation that accounts for existing appointments.
- **Real-time communication:** SignalR hubs for chat and in-app notifications.
- **Community features:** Posts, comments, replies, reactions, audience rules, anonymous publishing, and content moderation integration.
- **External integrations:** Cloudinary media storage, transactional email, news feed, and external ML services for content moderation and screening.
- **Data access:** Entity Framework Core with SQL Server, explicit entity configurations, migrations, indexes, and repository abstractions.
- **Reliability and validation:** FluentValidation, a Result pattern for operation outcomes, centralized exception handling, and structured logging.
- **Delivery:** Docker support and GitHub Actions workflows for build, test, and deployment.

## Open-source recognition

A C# contribution to this repository was **selected for inclusion in the [XERJ Corpus Hub](https://hub.xerj.org/contributors/AlaaEbrahim0)**, a public code reference corpus used by AI coding agents.

The selected contribution covers **22 files and 1,066 lines** across the Infrastructure, Application, and API layers, focused on security hardening and configuration improvements. Inclusion is published with author attribution and MIT licence clearance.

This is recognition of a selected contribution—not a certification or code-quality award.  
[View the XERJ contributor profile](https://hub.xerj.org/contributors/AlaaEbrahim0).

## Technology stack

| Area | Technologies |
|---|---|
| Backend | C#, ASP.NET Core 8 Web API |
| Data | Entity Framework Core 8, SQL Server |
| Identity & security | ASP.NET Core Identity, JWT, Google Authentication |
| Real-time | SignalR |
| Validation & mapping | FluentValidation, AutoMapper |
| Integrations | Cloudinary, Resend / SMTP, News API, external ML services |
| Testing | xUnit, EF Core InMemory |
| Tooling & delivery | Docker, GitHub Actions, WebDeploy |

## Architecture

The solution is organized around clear responsibilities:

```text
MentalMediator.sln
├── API/             HTTP endpoints, middleware, authentication, dependency injection
├── Application/     Use-case services, contracts, DTOs, validation, options
├── Domain/          Entities, enums, domain errors, repository contracts
├── Infrastructure/  EF Core, repositories, external clients, email, storage, SignalR
├── Shared/          Result types, paging, shared abstractions and extensions
└── Tests/           Automated application and domain behavior tests
```

Key design practices include dependency inversion, constructor injection, repository and unit-of-work abstractions, explicit application contracts, and separation of domain rules from infrastructure concerns.

## Run locally

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server 2019 or later
- Git

Some integrations (email, Cloudinary, news, and ML services) require their own credentials. They are optional for running the core API; features that depend on an unconfigured integration may be unavailable.

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/AlaaEbrahim0/mental-mediator-api-graduation-project.git
   cd mental-mediator-api-graduation-project
   ```

2. Create your local environment file from the template and configure the database connection and JWT signing key. Add integration credentials only when you need those features:

   ```bash
   cp .env.example .env
   ```

   Keep real credentials in local environment configuration or user secrets. **Never commit secrets.**

3. Restore dependencies and apply database migrations:

   ```bash
   dotnet restore
   dotnet ef database update --project Infrastructure --startup-project API
   ```

4. Start the API:

   ```bash
   dotnet run --project API
   ```

5. Run the automated tests:

   ```bash
   dotnet test
   ```

The API URL and Swagger address are printed when the application starts. Local configuration may use a different port from the deployed instance.

## API documentation

The deployed API exposes Swagger UI at [nexus-api.runasp.net/swagger](https://nexus-api.runasp.net/swagger). It documents the available endpoints, request models, and response schemas.

Core API areas include authentication, profiles, doctor scheduling, appointments, community posts, chat rooms, messages, and notifications.

## Deployment

The repository includes a multi-stage Docker build and a GitHub Actions workflow. The workflow restores dependencies, builds the solution, runs tests, and supports publishing/deployment to the configured hosting environment.

Deployment credentials and production configuration are supplied through GitHub Actions secrets and are not stored in the repository.

## License

This project is licensed under the [MIT License](LICENSE.txt).
