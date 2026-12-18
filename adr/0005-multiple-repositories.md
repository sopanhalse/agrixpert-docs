# ADR 0005: Multiple repositories

Status: accepted, 16 November 2026. Supersedes the single-repository layout in ADR 0001.

## Decision

| Repository | Contents |
|---|---|
| agrixpert-api | Spring Boot backend, Flyway migrations, ER diagram, OpenAPI contract |
| agrixpert-mobile | Expo app, English/Hindi strings |
| agrixpert-admin | Next.js admin portal |
| agrixpert-infra | AWS CDK, deploy workflows for infrastructure and API rollout |
| agrixpert-docs | Product spec and decision records |

## How the repositories connect

- **API contract:** agrixpert-api tags `api-vX.Y.Z`; the release carries `openapi.yaml`. Mobile and
  admin pin a tag in `API_VERSION`, commit the downloaded file under `openapi/`, and generate
  `src/api/schema.d.ts` from it. CI checks the generated client matches the committed contract.
- **Compatibility:** `/api/v1` changes are additive only; a breaking change needs `/api/v2`.
- **Deploys:** agrixpert-api pushes an image to ECR and triggers agrixpert-infra's `deploy-api`
  workflow, which records the tag in SSM and updates the Api stack. agrixpert-admin reads its bucket,
  CloudFront distribution and API URL from SSM.
- **AWS access:** one GitHub OIDC role per repository, trusting only that repository's jobs in the
  matching GitHub environment, with only the permissions it needs.
- **Translations:** live in agrixpert-mobile. A new API error code needs a matching
  `errors.<CODE>` string there.

## Consequences

- An endpoint change takes several PRs: API (and release), then mobile/admin bump `API_VERSION`.
- The "update the spec in the same change" rule becomes "open a linked PR in agrixpert-docs".
- No shared packages to publish; the API client (one small file) is copied in mobile and admin.
