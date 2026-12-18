# ADR 0001: Technology stack

Status: accepted, 16 November 2026. Repository layout superseded by ADR 0005 (multiple repositories).

## Decision

| Part | Choice |
|---|---|
| Backend | Java 21, Spring Boot 4, Spring Modulith, Spring Security (OAuth2 resource server, RS256 JWT), Spring Data JPA, Flyway, springdoc-openapi, STOMP over WebSocket |
| Database | PostgreSQL 16 (RDS) |
| Mobile | React Native with Expo SDK 58, Expo Router, TanStack Query, Zustand, i18next, React Native Paper |
| Admin | Next.js 16 static export, Tailwind CSS, TanStack Query |
| Shared | pnpm workspaces + Turborepo; `@agrixpert/api-client` generated from `docs/openapi.yaml`; `@agrixpert/i18n` |
| Tests | JUnit 5 + Testcontainers + Spring Modulith verification; Jest/Maestro (mobile, from M1); Vitest/Playwright (admin, from M2) |

## Why

- The team prefers Java for the backend. With a Java backend, the OpenAPI file is the contract
  between backend and apps, and the TypeScript client is generated from it.
- Spring Modulith enforces the spec's "no cross-module table access" rule in a test.
- One repository keeps the spec, ER diagram, OpenAPI file, backend and client in the same commit.

## Consequences

- Two build systems (Gradle and pnpm); CI runs both.
- Socket.IO is replaced by STOMP; the mobile client uses `@stomp/stompjs`.
- Scaling chat beyond one API instance needs a STOMP broker relay (Amazon MQ for RabbitMQ).
