# Developer Services — Repository Charter

## Mission
Developer tools, APIs, integrations and software delivery infrastructure for Metadusk products and external developers.

## Portfolio
Developer portal and documentation, API management and API gateway, SDK platform, Metadusk Connect and webhook management, developer sandbox, application deployment tools and CI/CD, build and testing infrastructure, integration marketplace, API analytics, developer secrets and environment management. Named products: Metadusk API and Metadusk Connect.

## Boundaries
Developer Services owns developer-facing tools, API lifecycle, SDKs, webhooks and integration infrastructure. MCS owns underlying compute, storage and hosting. Network Services owns DNS, CDN, edge and connectivity. MIVC owns identity; MAS owns authentication. Product teams own product-specific requirements and integration acceptance.

## Planned layout
- `docs/`: developer guides, API standards and architecture.
- `portal/`: developer portal, only when authorized for implementation.
- `packages/`: SDKs and reusable integration packages.
- `services/`: API gateway, webhook and sandbox services when approved.
- `examples/`: safe, non-production integration examples.
- `tests/`: SDK, API contract, integration, compatibility and security suites.
- `.github/`: governance and CI.

## Quality prerequisites
Before implementation, define API lifecycle/versioning, authentication and authorization integration, rate limits, tenant isolation, secret handling, webhook signing/retries, SDK support matrix, sandbox isolation, documentation requirements, observability, deprecation policy and incident ownership.

## Testing
Future tests should include OpenAPI/schema validation, SDK unit and compatibility tests, contract tests, webhook signature/replay/retry tests, sandbox isolation, authorization checks, dependency/secret scanning, documentation link checks and backward-compatibility gates.

## Status
Portfolio approval does not establish an implemented developer portal, gateway, SDK, marketplace or commercially available product.
