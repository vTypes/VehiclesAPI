# Vehicles API: Spring Boot Microservices

[![CI](https://github.com/vTypes/VehiclesAPI/actions/workflows/ci.yml/badge.svg)](https://github.com/vTypes/VehiclesAPI/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-11-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.1-6DB33F?logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Eureka-6DB33F?logo=spring&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

A backend for a car dealership website, built as a small set of cooperating services.
The **Vehicles API** exposes full CRUD over vehicle inventory and enriches each vehicle
with a live **price** (from a Eureka‑registered pricing microservice) and a street **address**
(from a mock geolocation service) every time it is read.

> Project 3 of the **Cognizant Java Full Stack Developer Nanodegree** (Udacity).
> See [Credentials](#credentials).

---

## Table of contents

- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Features](#features)
- [Getting started](#getting-started)
- [API reference](#api-reference)
- [Testing](#testing)
- [Project structure](#project-structure)
- [What I built](#what-i-built)
- [Credentials](#credentials)
- [License](#license)

## Architecture

```mermaid
flowchart LR
    client([Client / Swagger UI])

    subgraph platform [Vehicles platform]
        direction LR
        vehicles["vehicles-api<br/>:8080<br/>REST + HATEOAS, H2"]
        pricing["pricing-service<br/>:8082<br/>Spring Data REST, H2"]
        maps["boogle-maps<br/>:9191<br/>mock geocoding"]
        eureka["eureka-server<br/>:8761<br/>service registry"]
    end

    client -->|/cars| vehicles
    vehicles -->|WebClient GET /services/price| pricing
    vehicles -->|WebClient GET /maps| maps
    pricing -. registers with .-> eureka
```

| Service | Port | Responsibility |
|---|---|---|
| `vehicles-api` | 8080 | Vehicle CRUD, persistence (JPA/H2), response enrichment, Swagger docs |
| `pricing-service` | 8082 | Returns a price per vehicle ID; also exposes stored prices via Spring Data REST; registered with Eureka |
| `boogle-maps` | 9191 | Mock reverse‑geocoder: returns an address for a latitude/longitude |
| `eureka-server` | 8761 | Netflix Eureka service registry and dashboard |

Price and address are marked `@Transient` on the `Car` entity, so they are never stored with
the vehicle. They are fetched from the downstream services on each read. If a downstream
service is unavailable, the API degrades gracefully (for example, the price becomes
`"(consult price)"`) instead of failing the request.

## Tech stack

- **Language:** Java 11 (source level 1.8)
- **Frameworks:** Spring Boot 2.1, Spring Web MVC, Spring WebFlux `WebClient`, Spring HATEOAS, Spring Data JPA, Spring Data REST
- **Cloud:** Spring Cloud Greenwich, Netflix Eureka
- **Persistence:** H2 in‑memory database
- **API docs:** Springfox Swagger 2 / Swagger UI
- **Mapping and validation:** ModelMapper, Bean Validation (`@Valid`)
- **Testing:** JUnit 4, Spring Boot Test, MockMvc, Mockito
- **Build and CI:** Maven (wrapper per service), GitHub Actions

## Features

- RESTful CRUD for vehicles (`GET`, `POST`, `PUT`, `DELETE`) with HATEOAS links
- Service-to-service calls with Spring's reactive `WebClient`
- Pricing service converted from a plain REST API into a Eureka‑registered microservice
- Centralised validation error handling with `@ControllerAdvice`
- Interactive API documentation with Swagger UI
- MockMvc controller tests for every endpoint

## Getting started

### Prerequisites

- **JDK 11.** Spring Boot 2.1 and the Eureka/XStream libraries it uses do not start on JDK 17 or newer.
- Maven 3.6+ (or use the included `./mvnw` wrapper in each service)

### Build and test everything

```bash
git clone https://github.com/vTypes/VehiclesAPI.git
cd VehiclesAPI
mvn clean verify          # builds and tests all four services
```

### Run the platform

Start each service in its own terminal, in this order:

```bash
java -jar eureka-server/target/server-0.0.1-SNAPSHOT.jar
java -jar pricing-service/target/pricing-service-0.0.1-SNAPSHOT.jar
java -jar boogle-maps/target/boogle-maps-0.0.1-SNAPSHOT.jar
java -jar vehicles-api/target/vehicles-api-0.0.1-SNAPSHOT.jar
```

Then open:

- Swagger UI: <http://localhost:8080/swagger-ui.html>
- Eureka dashboard: <http://localhost:8761>
- Pricing H2 console: <http://localhost:8082/h2>

## API reference

Base URL: `http://localhost:8080`

| Method | Path | Description |
|---|---|---|
| `GET` | `/cars` | List all vehicles |
| `GET` | `/cars/{id}` | Get one vehicle, enriched with price and address |
| `POST` | `/cars` | Create a vehicle |
| `PUT` | `/cars/{id}` | Update a vehicle's details, location and condition |
| `DELETE` | `/cars/{id}` | Delete a vehicle |

### Create a vehicle

```bash
curl -X POST http://localhost:8080/cars \
  -H 'Content-Type: application/json' \
  -d '{
    "condition": "USED",
    "details": {
      "body": "sedan",
      "model": "Impala",
      "manufacturer": { "code": 101, "name": "Chevrolet" },
      "numberOfDoors": 4,
      "fuelType": "Gasoline",
      "engine": "3.6L V6",
      "mileage": 32280,
      "modelYear": 2018,
      "productionYear": 2018,
      "externalColor": "white"
    },
    "location": { "lat": 40.730610, "lon": -73.935242 }
  }'
```

### Read it back

```bash
curl http://localhost:8080/cars/1
```

```json
{
  "id": 1,
  "condition": "USED",
  "details": { "body": "sedan", "model": "Impala", "manufacturer": { "code": 101, "name": "Chevrolet" }, "...": "..." },
  "location": {
    "lat": 40.73061,
    "lon": -73.935242,
    "address": "2200 South Mckenzie St",
    "city": "Foley",
    "state": "AL",
    "zip": "36535"
  },
  "price": "USD 21846.01",
  "_links": {
    "self": { "href": "http://localhost:8080/cars/1" },
    "cars": { "href": "http://localhost:8080/cars" }
  }
}
```

Prices and addresses come from mock services, so your values will differ.

### Downstream services

| Service | Request | Example response |
|---|---|---|
| Pricing | `GET :8082/services/price?vehicleId=1` | `{"currency":"USD","price":21846.01,"vehicleId":1}` |
| Pricing (Spring Data REST) | `GET :8082/prices/{vehicleId}` | Price rows stored in H2, seeded from `data.sql` |
| Maps | `GET :9191/maps?lat=40.73&lon=-73.99` | `{"address":"677 Timpany Blvd","city":"Gardner","state":"MA","zip":"1440"}` |

## Testing

```bash
mvn clean verify
```

| Service | Tests |
|---|---|
| `vehicles-api` | MockMvc tests for create, list, find, update and delete (`CarControllerTest`) |
| `pricing-service` | Full-context integration test over a random port |
| `boogle-maps`, `eureka-server` | Application context loads |

Every push and pull request runs the same command on JDK 11 in [GitHub Actions](.github/workflows/ci.yml).

## Project structure

```
VehiclesAPI/
├── pom.xml                 # aggregator: one command builds every service
├── eureka-server/          # Spring Cloud Netflix Eureka registry
├── pricing-service/        # Price microservice (JPA + Spring Data REST, Eureka client)
├── boogle-maps/            # Mock reverse-geocoding service
└── vehicles-api/
    └── src/main/java/com/udacity/vehicles/
        ├── api/            # CarController, HATEOAS assembler, error handling
        ├── client/         # WebClient clients for maps and pricing
        ├── config/         # Swagger configuration
        ├── domain/         # Car, Details, Location, Manufacturer entities and repositories
        └── service/        # CarService business logic
```

## What I built

Udacity provided the service scaffolding, including the `WebClient` maps and pricing clients. My work:

- Implemented `CarService` (find, create/update, delete) with `CarNotFoundException` handling, and
  wired the maps and pricing clients in so every read returns a live price and address
- Completed the `CarController` endpoints that return HATEOAS resources
- Wrote the MockMvc tests for list, find, update and delete in `CarControllerTest`
- Turned the pricing service into a Eureka-registered microservice, added a JPA / Spring Data REST
  price repository seeded from `data.sql`, set up the Eureka server, and wrote an integration test
- Added Swagger API documentation

## Credentials

Built as part of the **Cognizant Java Full Stack Developer Nanodegree** from Udacity,
completed October 2024.
[Verify the certificate](https://www.udacity.com/certificate/e/cf77540a-69f0-11ef-aded-970daf20341a).

Related projects from the same program:

- [HotelResApp](https://github.com/vTypes/HotelResApp): core Java, OOP and collections
- [WebCrawler](https://github.com/vTypes/WebCrawler): concurrency, ForkJoinPool, reflection and dynamic proxies

## License

[MIT](LICENSE). The original project scaffolding is © 2019 Udacity under the same license.
