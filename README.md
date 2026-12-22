# API Gateway

> **AI-driven development.** Developed with AI under human direction. See [Contributing](CONTRIBUTING.md).

This repository contains the API Gateway public contract and declarations only, without implementation or release.

An optional application composition that exposes the public operations you select from other artefacts over HTTP, through one secure and predictable boundary.

## Is it what you need?

| You want | API Gateway |
|---|---|
| Browsers, machine clients or approved integrations to call selected operations | Yes |
| Consistent admission, validation, limits, safe errors and an OpenAPI description | Yes |
| Required approval procedures that direct API calls cannot bypass | Yes, with each source enforcing them too |
| Calls between artefacts in the same application | No: use the source's typed interface |
| A separate gateway service, reverse proxy, identity provider, permission engine or quota billing | No |

## Planned capabilities

- Explicit, versioned route selection with atomic activation, drain and rollback.
- Public, authenticated, accountless, workload and callback access modes.
- Bounded request and response handling with replica or installation-wide rate limits.
- Audience-filtered OpenAPI description and an optional read-only diagnostics screen.

## Installation and integration

Nothing can be installed yet. The [contract](CONTRACT.md#install) defines the intended package, its single composition operation and what a host supplies, so consumers can build against test doubles now.

## Dependencies

Error Normalisation is required. Authentication, Identity and Authorisation are required for any protected route. Other providers (Workflow, Site Hosting, Clock, Configuration, Audit, Logging, Observability, Theme Manager and UI) apply only to the modes that need them. Operational external exposure requires approved ingress.

## Documentation

| Document | Covers |
|---|---|
| [CONTRACT.md](CONTRACT.md) | The complete public contract |
| [AGENTS.md](AGENTS.md) | Instructions for machine-assisted work |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |
| [RESOURCES.md](RESOURCES.md) | Governing and external references |
| [CHANGELOG.md](CHANGELOG.md) | Major changes |

Licensed under the [MIT licence](LICENSE).
