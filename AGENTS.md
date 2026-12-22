# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### What this is

`@nuxt-layers/api-gateway` is the API Gateway application composition: it exposes selected source-owned public operations over HTTP through one secure host boundary. It is a technical composition, not a capability that owns business data, and not a separate service. [CONTRACT.md](CONTRACT.md) is the complete public surface; its status table says what exists. The *Conceptual design* and governing rows in [RESOURCES.md](RESOURCES.md) set the scope.

### Boundaries

- Source owners keep operation meaning, schemas, resource access, validation, idempotency, transactions, evidence checking and reconciliation. Never reproduce them here.
- No database, queue, broker, worker, scheduler, durable state, policy engine, permission engine, approval case, generic proxy, arbitrary upstream URL, or additional HTTP API beyond CONTRACT.md.
- Never import another artefact's private code. The only package dependency is Error Normalisation; everything else is a host-supplied port.
- Where a provider has no published contract, keep the gateway-owned port and record the gap. Do not invent the provider's interface.
- A new service, a central quota authority, or any change of ownership or classification needs owner approval in the architecture repository first.

### Implementation

- Source directories are `shared/` (browser-safe contracts and pure rules), `server/` (core and adapter) and `app/` (diagnostics component); no `src/`. The core imports no Nuxt, Nitro or Vue; a test must prove it.
- Resources: `help/`, `i18n/`, `docs/`. Developer documentation and the test specification belong in `docs/`.
- `capability.json`, `infrastructure-requirements.json`, `toolchain.json` and package exports must agree with CONTRACT.md. Change the contract in the same change as any public behaviour.
- Deny by default. Every failed, missing or ambiguous authority refuses. Never retry a source mutation.
- Test doubles are explicit, isolated and refused in operational configuration.
- Keep complete host wiring within 50 lines and prove it in `examples/minimal-host`.

### Verification

Write the test specification from the governing requirements and CONTRACT.md before production code, then implement contract, security and failure tests first where practicable. Acceptance conditions are in CONTRACT.md under *Acceptance* and in the conceptual design. Report fixture evidence separately from real-provider evidence. Run tests or builds only when authorised.

### Writing

Clear British English. External links only in RESOURCES.md, at a verified revision.
