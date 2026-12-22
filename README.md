<p align="center">
  <img src="./profile-header.svg" alt="Alexey Bobkov — Backend engineering, Go and systems" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/AlexeyBobkovDev/tripmate"><strong>TripMate</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/AlexeyBobkovDev?tab=repositories">Repositories</a>
</p>

## About

I'm a student developer focused on **backend engineering with Go**. I like working close to the fundamentals: designing APIs, modeling data, understanding service boundaries, and figuring out how software behaves as it grows.

My main project is **[TripMate](https://github.com/AlexeyBobkovDev/tripmate)** — a route-planning platform I'm building end to end. It gives me a place to apply backend engineering to a real product, from domain modeling and PostgreSQL to gRPC contracts, testing, and containerized services.

## What I'm building

### [TripMate](https://github.com/AlexeyBobkovDev/tripmate)

A travel-planning platform that turns trip constraints into structured day itineraries. The initial scope is **Nizhny Novgorod**: start location, interests, available time, opening hours, and meal windows all influence the plan.

**What exists in the current development branch**

- Go application API with user, trip, and route workflows.
- A separate Go route-generator service connected to the application over gRPC.
- Versioned Protocol Buffer contracts shared by both services.
- PostgreSQL for application data and PostGIS-backed storage for geographic places.
- An early one-day itinerary generation flow that selects candidate places and accounts for opening-hour and meal windows.
- Docker Compose development environment, database migrations, automated tests, linting, and GitHub Actions workflows.

**What is still being developed**

The planner is not a production navigation engine. Travel legs and timing are still simplified; real road-network routing, broader place coverage, and more robust scheduling are ongoing work. The project is actively evolving, and its repository documents the current implementation in more detail.

## Under the hood

The system is split around two main responsibilities: the application owns users, trips, and route lifecycle; the route-generator owns itinerary generation. Both services use explicit gRPC contracts rather than sharing internal application code.

```mermaid
flowchart LR
    Client[Client] -->|HTTP / JSON| API[Go application API]
    API -->|SQL| AppDB[(Application PostgreSQL)]
    API -->|gRPC| Planner[Go route generator]
    Planner -->|SQL| GeoDB[(PostGIS place data)]

    Contracts[Protocol Buffers] -. shared API contract .-> API
    Contracts -. shared API contract .-> Planner

    classDef service fill:#102A43,stroke:#4C9AFF,color:#F5F9FF,stroke-width:1.5px
    classDef data fill:#123B36,stroke:#35C6A5,color:#F2FFFC,stroke-width:1.5px
    classDef contract fill:#29264A,stroke:#A78BFA,color:#F7F4FF,stroke-width:1.5px
    class API,Planner service
    class AppDB,GeoDB data
    class Contracts contract
```

## Technologies

<p align="center">
  <img src="https://skillicons.dev/icons?i=go,postgres,docker,linux,bash,git,githubactions&perline=7" alt="Go, PostgreSQL, Docker, Linux, Bash, Git and GitHub Actions" />
</p>

| Area | Tools and concepts |
|---|---|
| **Backend** | Go, HTTP/JSON APIs, gRPC, Protocol Buffers |
| **Data** | PostgreSQL, pgx, SQL, PostGIS |
| **Engineering workflow** | Linux, Docker Compose, Git, GitHub Actions |
| **Quality** | Unit and integration testing, Testcontainers, GoMock, golangci-lint |

## Current learning

I'm going deeper into **PostgreSQL and geospatial systems**: how PostGIS represents and queries spatial data, how routing engines such as OSRM work with road networks, and how to reason about query plans and performance.

Longer term, I'm working toward the skills needed to design and operate **reliable, high-load backend systems** — with a focus on correctness, performance, and clear trade-offs rather than collecting technologies.

---

<p align="center">
  <a href="https://github.com/AlexeyBobkovDev/tripmate">Explore TripMate</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/AlexeyBobkovDev?tab=repositories">Browse my repositories</a>
</p>
