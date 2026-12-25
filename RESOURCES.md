# Resources

The external documents API Gateway relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Reviewed at `nuxt-layers/architecture` commit `129040f32e7c09b5139d2691a8813e426874c385`.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/AGENTS.md) |
| Architecture hierarchy | Document authority | [README.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/README.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/CONTRIBUTING.md) |
| Conceptual design | Purpose, behaviour, boundaries and acceptance conditions | [compositions-record.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/compositions/api-gateway/compositions-record.md) |
| Conceptual descriptor | Declared relationships | [artefact.json](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/compositions/api-gateway/artefact.json) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/schemas/README.md) |
| Capability Standard | Contracts, manifest, repository and procedures | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/standards/capability-standard.md) |
| Composition Standard | Host assembly and contributions | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/standards/composition-standard.md) |
| Engineering Standard | Source layout and test specification | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/standards/engineering-standard.md) |
| TypeScript Package Standard | Exports and dependencies | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/standards/typescript-package-standard.md) |
| Nuxt Layer Standard | The optional Nuxt contribution | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/standards/nuxt-layer-standard.md) |
| Security Standard | Security baseline | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/standards/security-standard.md) |
| Privacy Standard | Data protection | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/standards/privacy-standard.md) |
| Identity and Access Standard | Callers, scope and authority | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/standards/identity-and-access-standard.md) |
| Presentation Standard | Diagnostics screen and resources | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/standards/presentation-standard.md) |
| Information architecture | Common information and contract semantics | [information.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/architecture/information.md) |
| Installation Architecture | Trust boundary and provisioning | [installation-architecture.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/architecture/installation-architecture.md) |
| ADR-0001 | Composition and modular monolith | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0008 | Compatibility and delivery | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless core and optional presentation | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Help and internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Composition and acyclic dependencies | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0017 | Tenant hierarchy | [ADR-0017-tenant-hierarchy-and-accountable-digital-control.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) |
| ADR-0018 | Policy and required procedures | [ADR-0018-policy-governance-and-commercial-entitlements.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| ADR-0019 | Framework independence | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0021 | Machine-assisted development | [ADR-0021-outcome-directed-machine-assisted-development.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| ADR-0022 | Cohesive ownership and information exchange | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/129040f32e7c09b5139d2691a8813e426874c385/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |

## Infrastructure

Normative. Reviewed at `nuxt-layers/infrastructure` commit `a6836cea3c0758c5b3fa8cbea5988d2f83549fa1`.

| Entry | Governs | Verified reference |
|---|---|---|
| Infrastructure catalogue | Environments, ingress and time assurance resources | [infrastructure.json](https://github.com/nuxt-layers/infrastructure/blob/a6836cea3c0758c5b3fa8cbea5988d2f83549fa1/infrastructure.json) |
| Infrastructure contract | Connection and acceptance boundary | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/a6836cea3c0758c5b3fa8cbea5988d2f83549fa1/CONTRACT.md) |

## Consumed contracts

Normative for the interaction named, at the revision reviewed. A reviewed contract is not evidence of an available or accepted provider. Workflow, Logging, Observability and Integrations had published none.

| Entry | Relied on for | Verified reference |
|---|---|---|
| Site Hosting contract | `hostname-resolution`, `site-binding`; target only | [CONTRACT.md](https://github.com/nuxt-layers/site-hosting/blob/025e737eba8055535925ca6953c23e9ab22d1392/CONTRACT.md) |
| Error Normalisation contract | Published package interface | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/0f9b3c3eb33f63113232e470ea3c896a07037191/CONTRACT.md) |
| Authentication contract | `authentication-assertion` | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/b63c122d4ea0533b4a52be6aeefc5db2ad9c2d91/CONTRACT.md) |
| Identity contract | Standing and identifiers | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/7cfb0d0bc6ebb824575827798e5507f4a511db57/CONTRACT.md) |
| Authorisation contract | `access-decision` and permission format | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/20b2c1ca05bed068e73516fc57d0fc1e21043210/CONTRACT.md) |
| IAM Integration contract | Optional suite binding | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/fa2b93329e4a3799812a07022b909af38f65d577/CONTRACT.md) |
| Clock contract | Current time and assurance boundary | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/edc70238941b3e11bbed9a6b4e33441f80c2b362/CONTRACT.md) |
| Configuration contract | Governed settings | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/501c3296bedc7a784b56e4677bb42b147a13d861/CONTRACT.md) |
| Audit contract | Candidate evidence intake | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/97334f8946d96a15a15b29e2c8cbc353c209a68a/CONTRACT.md) |
| Theme Manager contract | Effective theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/0decbacb1c8566ab4e1f9d0b784a27bf4c47115e/CONTRACT.md) |
| UI contract | Diagnostics components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/026bf19005e86bcf1496d7839c16570713aee17c/CONTRACT.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/90c71d8da43e1cd5e8f5d0aa381c2086d54eecdc215d4d3944e6955e387ded31/docs) |

## Standards and specifications

The publication named is the version relied on.

| Entry | Weight | Relied on for | Reference |
|---|---|---|---|
| RFC 9110 | Normative | HTTP semantics | [RFC 9110](https://www.rfc-editor.org/info/rfc9110/) |
| RFC 9112 | Normative | HTTP/1.1 framing | [RFC 9112](https://www.rfc-editor.org/info/rfc9112/) |
| RFC 9457 | Normative | Problem Details | [RFC 9457](https://www.rfc-editor.org/info/rfc9457/) |
| OpenAPI 3.1.1 | Normative | API description | [OpenAPI 3.1.1](https://spec.openapis.org/oas/v3.1.1.html) |
| JSON Schema 2020-12 | Normative | Request and response schemas | [JSON Schema 2020-12](https://json-schema.org/draft/2020-12/) |
| RFC 3339 | Normative | Instants | [RFC 3339](https://www.rfc-editor.org/info/rfc3339/) |
| RFC 5646 | Normative | Language tags (BCP 47) | [RFC 5646](https://www.rfc-editor.org/info/rfc5646/) |
| ECMA-402, 13th edition | Normative | Locale formatting | [ECMA-402, 13th edition](https://402.ecma-international.org/13.0/) |
| OWASP ASVS 5.0.0 | Normative | Security verification, level 2 and applicable level 3 | [OWASP ASVS 5.0.0](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/OWASP_Application_Security_Verification_Standard_5.0.0_en.pdf) |
| WCAG 2.2 | Normative | Diagnostics screen, level AA | [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) |
| OWASP API Security Top 10 (2023) | Informative | Threat modelling | [OWASP API Security Top 10 (2023)](https://owasp.org/www-project-api-security/) |
| Nuxt source | Informative | Optional Nuxt contribution | [Nuxt source](https://github.com/nuxt/nuxt/tree/03c8441d1f410b6be5bc1758cfe880e764f09cf9) |
