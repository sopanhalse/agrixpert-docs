# agrixpert-docs

Product and technical documentation for AgriXpert, which connects farmers with verified
agricultural experts (English and Hindi, hosted on AWS Mumbai).

- [spec.md](spec.md): MVP product and technical specification (source of truth)
- [adr/](adr/): architecture decision records

## Repositories

| Repository | What |
|---|---|
| agrixpert-api | Java 21 + Spring Boot backend; ER diagram and OpenAPI contract in `docs/` |
| agrixpert-mobile | React Native + Expo app for farmers and experts |
| agrixpert-admin | Next.js admin portal |
| agrixpert-infra | AWS CDK infrastructure and deployment guide (`DEPLOYMENT.md`) |
| agrixpert-docs | This repository |

## Changing the spec

Open a PR here for any change in behaviour, and link it from the code PR in the other repository.
Record significant technical decisions as a new ADR (`adr/NNNN-title.md`).
