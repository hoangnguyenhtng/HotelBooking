# Hotel Booking — Spring Boot Backend

Spring Boot (Java 17) backend snapshot for a hotel booking course project with JPA, security, MySQL and web APIs.

**Repository:** `hotel-booking-spring-boot`  
**Technology:** Java 17, Spring Boot 3.3.3, JPA, MySQL, security/JWT, Maven Wrapper  
**Visibility:** Public  

**Project status:** Historical backend project; related hotel-booking-fullstack contains a larger full-stack project.

## Scope and learning outcomes

- Spring Boot REST, validation, security and JPA dependencies, JWT, mail, cloud storage and WebSocket.

## Project workflow

API request → controller/service/security logic → JPA persistence → API response.

## Repository structure

- [`HotelBooking/pom.xml`](HotelBooking/pom.xml)
- [`HotelBooking/src`](HotelBooking/src)
- [`HotelBooking/mvnw`](HotelBooking/mvnw)

## Getting started

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

Use a JDK 17 development environment. Configure a test database and review the Spring settings; from `HotelBooking`, use Maven Wrapper to validate/build the project.

### Maven Wrapper (Linux/macOS)

```bash
cd HotelBooking
./mvnw validate
./mvnw test
```

Use `mvnw.cmd` on Windows. After configuring a local test database and reviewing external services, launch with `./mvnw spring-boot:run` (or Windows equivalent).

## Maintenance and limitations

Review JWT, email and cloud-storage configuration separately. Use only synthetic booking data; compare versions before consolidating repositories.

## Verification checklist

Run Maven tests in a test-only environment. Verify authorization and validation on representative requests. Review external email and storage settings before running.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
