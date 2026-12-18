# ADR 0002: Infrastructure as code with AWS CDK in TypeScript

Status: accepted, 16 November 2026

## Decision

AWS infrastructure is defined with AWS CDK in TypeScript, in `infra/`.

## Why

- CDK's Java bindings run on the TypeScript engine through jsii, so Node.js is required anyway;
  TypeScript avoids the extra layer and has the most examples.
- Node, pnpm and TypeScript are already in the repo for the mobile and admin apps.
- The infrastructure is small (five stacks) and readable by Java developers.

## Revisit if

A dedicated DevOps engineer who already works in Terraform joins; then Terraform is a reasonable switch.
