# API Gateway — consumer contract

| Item | Status |
|---|---|
| Contract version | `1.0.0-target` — target contract |
| Implementation | None. No package, export, route or screen described here exists |
| Release | None |
| Verification | None. No conformance, security or performance claim |
| Package distribution | `@nuxt-layers/api-gateway` is the intended package, approved by design decision API-02. Nothing is published |

**In short:** an optional application composition that exposes selected public operations of other artefacts over HTTP through one secure, predictable boundary. It owns no business data and grants no permission.

| It does | It never does |
|---|---|
| Select, validate, activate and withdraw explicitly chosen public operations | Expose everything installed, scan packages or accept registrations from a request |
| Admit, validate and dispatch bounded requests, and project results safely | Act as a generic reverse proxy or forward to caller-supplied destinations |
| Require source-declared procedures before execution | Evaluate policy, run approvals, poll or keep pending work |
| Publish an audience-filtered API description and redacted diagnostics | Own permissions, identities, entitlements, business rules, a database or a queue |
| Report readiness, evidence, diagnostics and measurements to their owners | Run as a separate service or add a mandatory network hop |

| Outside API Gateway | Owner |
|---|---|
| Operation meaning, schemas, resource access, validation, idempotency, transactions, evidence checking, committed events, reconciliation | Source operation owner |
| Which operations are exposed, route placement, audiences, settings, deployment, branding | Host |
| TLS, proxy chain, network controls, load balancing, operator recovery | Infrastructure |
| Callers, standing, authentication, permissions, access decisions | Identity, Authentication, Authorisation |
| Approval cases and qualified completion | Workflow |
| Provider connections, callback verification and lifecycle | Integrations or the source owner |

Internal callers use a source artefact's typed interface directly. They do not need API Gateway.

"MUST" marks required behaviour. "Source" means the artefact that owns an exposed operation; "host" means the composing application.

## Install

```json
"@nuxt-layers/api-gateway": "github:nuxt-layers/api-gateway#master"
```

| Export | Contents | Runtime |
|---|---|---|
| `.` | `composeApiGateway`, types, `apiGatewayErrorCatalogue`, `apiGatewaySettingDeclarations`, `apiGatewayPermissions`, `apiGatewayDefaultSettings` | Server; Node 26.13 or later; no Nuxt, Nitro or Vue |
| `./contracts` | Types and pure constants only | Browser and server |
| `./server` | `createApiGatewayHandler`, `provideApiGateway` | Server |
| `./nuxt` | Optional Nuxt layer: request binding and diagnostics component | Nuxt `^4.7.0` |
| `./messages` | `apiGatewayMessages`, `createApiGatewayMessages(overrides?)` | Browser and server |
| `./i18n/en-GB.json` | Message catalogue | Data |
| `./help/en-GB/<topic>.md` | Help topics `consume`, `procedure`, `diagnostics`, `limits`, `failures`, `integration` | Data |
| `./resources.json` | Resource contribution declaration | Data |
| `./tailwind.css` | Source declaration for the diagnostics component | Build |
| `./capability` | `capability.json` | Data |

Dependency: `@nuxt-layers/error-normalisation`. Optional peers, needed only for `./nuxt`: `nuxt`, `vue`. No other package dependency; providers are supplied through ports.

Resolve no private path. Importing `.` or `./contracts` starts nothing, registers nothing and reads no environment variable.

### Compose

One operation. The complete host wiring, including adapters, MUST fit within 50 lines.

```ts
// server/plugins/api-gateway.ts
import { composeApiGateway } from '@nuxt-layers/api-gateway'
import { provideApiGateway } from '@nuxt-layers/api-gateway/server'
import { ordersContribution } from './sources' // published by each selected source
import { decide, resolveCaller, standing } from './iam' // the host's bound ports

export default defineNitroPlugin(async (nitroApp) => {
  const { gateway } = await composeApiGateway({
    installationId: 'installation-1',
    settings: { enabled: true, trustedHosts: ['app.example'], selections: [{
      source: 'orders', operationId: 'get-order', release: '1.2.0', contractVersion: '1',
      audience: 'protected',
    }] },
    sources: [ordersContribution],
    ports: { resolveCaller, decide, standing },
    authority: { actor: 'deployment', actorKind: 'workload', approvalReference: 'CHG-1' },
  })
  provideApiGateway(gateway)
  nitroApp.hooks.hook('close', () => gateway.close())
})
```

Also set `extends: ['@nuxt-layers/api-gateway/nuxt']` in `nuxt.config.ts`. Without Nuxt, pass each web `Request` to `createApiGatewayHandler(gateway)`.

## Settings

The host passes settings as a value. API Gateway reads no environment variable and holds no secret.

```ts
interface ApiGatewaySettings {
  enabled: boolean                       // default false
  selections: readonly RouteSelection[]  // default []; at most 1,000; no wildcard
  trustedHosts: readonly string[]        // exact host[:port]; default []; required to serve
  trustedProxies: readonly string[]      // IP addresses or CIDR ranges; default []
  corsOrigins: readonly string[]         // exact scheme://host[:port]; default []; never '*'
  documentationEnabled: boolean          // default false
  documentationPath: string              // default '/api/api-gateway/openapi.json'
  diagnosticsEnabled: boolean            // default false
  maxTargetBytes: number                 // default and maximum 8192
  maxHeaderBytes: number                 // default and maximum 32768
  maxHeaderCount: number                 // default and maximum 100
  maxBodyBytes: number                   // default 1048576; 0–16777216
  maxResponseBytes: number               // default 1048576; 0–16777216
  requestDeadlineMs: number              // default 30000; 100–120000
  drainDeadlineMs: number                // default 30000; 100–120000
  maxInFlight: number                    // default 256; 1–1024
  maxRouteInFlight: number               // default 64; 1–maxInFlight
  maxPrincipalInFlight: number           // default 8; 1–maxRouteInFlight
  rateWindowSeconds: number              // default 60; 1–300
  principalRequests: number              // default 120; 1–10000
  anonymousOriginRequests: number        // default 60; 1–10000
  installationRequests: number           // default 12000; 1–100000
  counterScope: 'replica' | 'installation' // default 'replica'
  maxCounterKeys: number                 // default 10000; 1–100000
}

interface RouteSelection {
  source: string                         // source namespace
  operationId: string
  release: string                        // selected source release
  contractVersion: string
  audience: 'public' | 'protected'       // who may see it in the API description
  audiencePermission?: string            // protected only; default: the route's access permission
  siteId?: string                        // required when several sites are bound
  path?: string                          // host placement; default: the declared path
  corsOrigins?: readonly string[]        // intersected with corsOrigins
  limits?: Partial<RouteLimits>          // may only narrow
  control?: boolean                      // may use reserved capacity; default false
  deprecation?: { since: string; sunset?: string; noticeReference: string }
  withdrawn?: boolean                    // default false; always wins
}

interface RouteLimits {
  requestDeadlineMs: number
  maxBodyBytes: number
  maxResponseBytes: number
  maxRouteInFlight: number
  principalRequests: number
  anonymousOriginRequests: number
}
```

**Validation.** All numbers are finite integers. Lists hold at most 1,000 entries. Tokens are 1–96 ASCII characters matching `^[A-Za-z0-9][A-Za-z0-9_.:-]*$`. Unknown keys, out-of-range values and broken relationships make the candidate invalid. An invalid candidate never replaces a still-authorised active revision.

**Precedence.** Value in force is the strictest of: platform floor (the maxima above), source declaration, installation setting, route override. Origins and audiences intersect. Withdrawal wins over every other value. Nothing is inherited through tenant or group hierarchy.

**Profiles above defaults.** `maxBodyBytes` or `maxResponseBytes` above 1 MiB takes effect only for a route whose source declares it in `limits`. Streams are disabled unless the source declares a stream profile (at most 1 GiB and 300 seconds).

**Governed settings.** To use Configuration instead of static values, the host declares `apiGatewaySettingDeclarations` (namespace `api-gateway.`, installation deployment scope) and supplies the `settings` port. In that mode an unavailable, invalid or withdrawn required value refuses activation. There is no fallback to static or default values.

## Host passes

```ts
class ApiGatewayCompositionError extends Error {
  readonly code: 'api-gateway.invalid-selection'
  readonly findings: readonly Finding[]
}
const apiGatewayDefaultSettings: Readonly<ApiGatewaySettings>
const apiGatewaySettingDeclarations: readonly {
  key: `api-gateway.${keyof ApiGatewaySettings & string}`
  version: 1
  default: unknown
  validate(value: unknown): Promise<boolean>
}[]
const apiGatewayErrorCatalogue: Catalogue    // Catalogue: from Error Normalisation
const apiGatewayMessages: Readonly<Record<string, string>>
function createApiGatewayMessages(overrides?: Readonly<Record<string, string>>):
  (key: string, params?: Readonly<Record<string, string | number>>) => string
type ApiGatewayMessages = ReturnType<typeof createApiGatewayMessages>
type OpenApiDocument = Readonly<Record<string, unknown>> & { openapi: '3.1.1' }

interface ApiGatewayOptions {
  installationId: string                       // token; immutable for the installation
  settings?: Partial<ApiGatewaySettings>       // static mode
  sources: readonly SourceContribution[]
  ports: ApiGatewayPorts
  authority: DeploymentAuthority               // for the initial activation
  documentation?: { title: string; securitySchemes: Record<string, object> }
  operatorScope?: { owningGroupId: string }    // required for diagnostics and restricted documentation
}
```

Exactly one of `settings` and `ports.settings` MUST be supplied.

### Ports

A port is required when its condition holds. Activation refuses a selection whose required port is absent. A port that throws, times out or returns an invalid value means **unavailable**: the affected operation is refused, never allowed.

| Port | Required when | Provider |
|---|---|---|
| `resolveCaller`, `decide`, `standing` | Any route is not `public` or `callback`; restricted documentation; diagnostics | Authentication, Authorisation, Identity |
| `site` | More than one site, or tenant scope comes from the host name | Site Hosting |
| `time` | A route or evidence depends on current time; `counterScope: 'installation'` | Clock and the installation's time assurance |
| `counter` | `counterScope: 'installation'` | Infrastructure-backed atomic counter |
| `procedure` | Any selected operation is `coordinated` | Workflow |
| `settings` | Governed settings mode | Configuration |
| `evidence` | The installation requires accountable custody (`evidenceRequired`) | Audit |
| `diagnostics`, `signals` | Optional | Logging, Observability |

```ts
interface ApiGatewayPorts {
  resolveCaller?: (event: GatewayEvent) => Promise<GatewayCaller | null>
  standing?: (caller: GatewayCaller, signal: AbortSignal) => Promise<'active' | 'restricted' | 'revoked' | 'unknown'>
  decide?: (caller: GatewayCaller, action: string, resource: AccessResource) => Promise<{ allowed: boolean; reason: string; requirement?: AssuranceRequirement }>
  site?: (authority: string, signal: AbortSignal) => Promise<SiteBinding>
  time?: { now(): string; qualified(): Promise<boolean> }
  counter?: (input: CounterRequest, signal: AbortSignal) => Promise<CounterResult>
  procedure?: ProcedurePort
  settings?: (signal: AbortSignal) => Promise<{ values: Partial<ApiGatewaySettings>; revision: string; qualified: boolean }>
  evidence?: (context: EvidenceContext, assertion: EvidenceAssertion) => Promise<EvidenceReceipt>
  evidenceRequired?: boolean                   // default false
  diagnostics?: (record: DiagnosticRecord) => Promise<void>
  signals?: (signal: TelemetrySignal) => Promise<void>
}

interface GatewayEvent {
  method: string
  url: string
  headers: ReadonlyMap<string, string>         // lower-case names; untrusted
  installationId: string
  siteId: string | null
  signal: AbortSignal
  hostEvent?: unknown                          // the framework's own request event
}

interface GatewayCaller {
  tenantId: string | null
  subjectId: string | null                     // null: anonymous
  assurance: { level: 'aal1' | 'aal2' | null; phishingResistant: boolean; authenticatedAt: string | null }
  kind: 'anonymous' | 'person' | 'service' | 'guest'
  expiresAt: string | null
  securityDomain?: 1 | 2 | 3
  groupId?: string
  contextKind?: 'public' | 'personal' | 'group' | 'organisation' | 'tenant' | 'installation' | 'workload'
}

interface AccessResource {
  type: string
  id: string
  owningGroupId: string
  creatorPrincipalId?: string | null
  attributes?: Readonly<Record<string, string | number | boolean | null>>
}

interface AssuranceRequirement { minimumLevel?: 'aal1' | 'aal2'; phishingResistant?: boolean; maxAuthenticationAgeSeconds?: number }

type SiteBinding =
  | { status: 'bound'; siteId: string; tenantId: string | null; revision: string }
  | { status: 'unknown' | 'withdrawn' | 'unavailable' }

interface CounterRequest { key: string; limit: number; windowSeconds: number; instant: string }
interface CounterResult { admitted: boolean; remaining: number; expiresAt: string }
```

`resolveCaller` returns a caller with `subjectId: null` when no credential is presented, `null` when a presented credential is invalid, expired or revoked, and throws when authority is unavailable. It MUST establish identity server-side and never from a request field.

`decide` MUST fail closed. Only `allowed: true` permits. `reason` is never disclosed to callers.

`counter` MUST check and increment atomically across every instance in the installation, using fixed windows aligned to the Unix epoch, and expire its own keys. Keys are opaque digests.

Callers, decisions, standing and site bindings are never cached across requests.

### Source contributions

A source publishes its contribution from its own package. A host MUST NOT write one to re-implement source behaviour.

```ts
interface SourceContribution {
  schemaVersion: 1
  source: string                               // namespace token
  release: string
  contractVersion: string
  transport: 'in-process' | 'distributed'
  errors: Catalogue                            // Error Normalisation catalogue, source-owned
  errorStatuses: Readonly<Record<string, 400 | 401 | 403 | 404 | 409 | 410 | 412 | 413 | 422 | 429 | 503>> // by input code
  operations: readonly OperationDeclaration[]
  handlers: Readonly<Record<string, SourceHandler>>        // by operationId
  resources?: Readonly<Record<string, ResourceDescriber>>  // required for protected operations
  procedures?: Readonly<Record<string, ProcedureBinding>>  // required for 'coordinated'
  callbacks?: Readonly<Record<string, CallbackAdmission>>  // required for access 'callback'
  readiness?: () => Promise<'ready' | 'degraded' | 'unavailable'>
}

interface OperationDeclaration {
  operationId: string                          // unique within the source
  method: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE'
  path: string                                 // e.g. /api/orders/v1/orders/:orderId
  apiVersion: string                           // e.g. v1; MUST be a segment of path
  summary: string
  access: AccessDeclaration
  procedure: 'none' | 'source-managed' | { mode: 'coordinated'; reference: ParameterLocation; statusPath: string }
  request: {
    path?: JsonSchema                          // object schema; one property per :parameter
    query?: JsonSchema
    headers?: JsonSchema                       // the only request headers passed to the source
    body?: { mediaTypes: readonly string[]; schema?: JsonSchema; stream?: StreamProfile }
  }
  responses: readonly {
    status: 200 | 201 | 202 | 204
    mediaType?: string
    schema?: JsonSchema
    stream?: StreamProfile
    headers?: readonly ('etag' | 'location' | 'content-disposition' | 'link' | 'retry-after' | 'accept-ranges' | 'content-range')[]
  }[]
  idempotency?: { required: boolean; scope: string; retentionSeconds: number }
  precondition?: 'if-match-required' | 'if-match-optional'
  cache?: { profile: 'public-immutable'; maxAgeSeconds: number }  // public routes only; default no-store
  limits?: Partial<RouteLimits>
  requiresOperations?: readonly string[]       // obligatory companions in this source
}

type AccessDeclaration =
  | { mode: 'public' }
  | { mode: 'human' | 'accountless' | 'workload'; permission: string; assurance?: AssuranceRequirement }
  | { mode: 'callback'; maxRawBytes: number }

interface ParameterLocation { in: 'path' | 'query' | 'header'; name: string }
interface StreamProfile { maxBytes: number; maxSeconds: number; ranges?: boolean }

type SourceHandler = (input: SourceInput, context: SourceContext) => Promise<SourceResult>
type ResourceDescriber = (input: SourceInput, caller: GatewayCaller) => Promise<AccessResource | null> // null: not found
type CallbackAdmission = (raw: Uint8Array, headers: ReadonlyMap<string, string>, signal: AbortSignal) =>
  Promise<{ admitted: true; caller: GatewayCaller } | { admitted: false }>

interface SourceInput {
  path: Readonly<Record<string, string | number | boolean>>
  query: Readonly<Record<string, string | number | boolean | readonly (string | number | boolean)[]>>
  headers: Readonly<Record<string, string>>
  body?: unknown
  stream?: ReadableStream<Uint8Array>
  rawBody?: Uint8Array                         // callback operations only; exact received bytes
}

interface SourceContext {
  installationId: string
  siteId: string | null
  caller: GatewayCaller
  correlationId: string
  remainingMs: number
  signal: AbortSignal
  idempotencyKey?: string
  ifMatch?: string
  procedureReference?: string
}

type SourceOutcome = 'completed' | 'committed' | 'partially_committed' | 'pending' | 'cancelled' | 'not_committed'

type SourceResult =
  | { kind: 'response'; status: 200 | 201 | 202 | 204; outcome: SourceOutcome; body?: unknown; stream?: ReadableStream<Uint8Array>; headers?: Readonly<Record<string, string>>; statusLocation?: string }
  | { kind: 'refusal'; inputCode: string; outcome: 'rejected' | 'not_committed' | 'failed' | 'cancelled' | 'timed_out' | 'uncertain' | 'unknown' | 'committed'; retrySafe?: boolean; retryAfterSeconds?: number; statusLocation?: string }
```

`JsonSchema` is JSON Schema 2020-12 limited as follows: only local `#/$defs/` references; no remote reference; every object in a request states `additionalProperties: false` or `unevaluatedProperties: false`; depth at most 32.

The source MUST independently validate inputs, resource authority, procedural conditions and idempotency in its handler. API Gateway's checks never replace them.

### Procedures

```ts
interface ProcedureBinding {
  prepare(input: SourceInput, context: SourceContext): Promise<
    | { status: 'not-required' }
    | { status: 'required'; intent: ProcedureIntent }
    | { status: 'denied' | 'unknown' }>
  recordAdmission(sourceRequestId: string, procedureReference: string, context: SourceContext): Promise<void>
  resolve(reference: string, context: SourceContext): Promise<{ intent: ProcedureIntent; procedureReference: string } | null>
}

interface ProcedureIntent {
  sourceRequestId: string
  action: string
  scope: { installationId: string; tenantId: string | null; groupId?: string }
  resource: { type: string; id: string; revision: string }
  inputDigest: string                          // commitment to consequential inputs
  evaluationReference: string                  // source-obtained policy evaluation
  requirementReferences: readonly string[]     // one or more
}

interface ProcedurePort {
  admit(intent: ProcedureIntent, context: SourceContext): Promise<
    | { status: 'accepted'; procedureReference: string }
    | { status: 'refused' | 'unavailable' | 'uncertain' }>
  qualify(procedureReference: string, intent: ProcedureIntent, context: SourceContext): Promise<
    'valid' | 'pending' | 'invalid' | 'unavailable'>
}
```

`source-managed` operations encapsulate their own procedure and return `pending` (202) or `procedure-required` themselves. API Gateway makes no separate Workflow call for them.

## Client and server functions

```ts
function composeApiGateway(options: ApiGatewayOptions): Promise<{ gateway: ApiGateway; activation: ActivationResult }>

interface ApiGateway {
  validateSelection(input: SelectionInput): Promise<ValidationResult>
  activateSelection(candidate: CandidateManifest, authority: DeploymentAuthority): Promise<ActivationResult>
  drainExposure(input: DrainInput): Promise<DrainResult>
  dispatchRequest(request: GatewayRequest): Promise<GatewayResponse>
  describeExposure(input: DescribeInput): Promise<DescribeResult>
  inspectExposure(input: InspectInput): Promise<InspectResult>
  readiness(): GatewayReadiness
  close(): Promise<void>                       // drain with reason 'shutdown', then release
}
```

`composeApiGateway` throws `ApiGatewayCompositionError` (`code: 'api-gateway.invalid-selection'`, `findings`) for invalid options or an invalid initial selection. With `enabled: false` it succeeds, activates nothing and every dispatch is `route-unavailable`. No other function throws for an expected refusal.

### Selection and lifecycle

Only host code holding the `ApiGateway` object can change exposure. No HTTP operation changes routes or settings.

```ts
interface SelectionInput { settings: Partial<ApiGatewaySettings>; sources: readonly SourceContribution[] }
type ValidationResult =
  | { status: 'valid'; candidate: CandidateManifest; findings: readonly Finding[] }  // warnings only
  | { status: 'invalid'; findings: readonly Finding[] }                              // at most 100

interface CandidateManifest {
  installationId: string
  revision: string                             // deterministic digest of mappings and effective limits
  routes: readonly ManifestRoute[]             // ordered by routeId, then version
}
interface ManifestRoute { routeId: string /* source:operationId */; version: string; method: string; path: string; siteId: string | null; release: string }
interface Finding { code: FindingCode; severity: 'error' | 'warning'; routeId?: string }
type FindingCode =
  | 'unknown-operation' | 'duplicate-operation' | 'duplicate-route' | 'overlapping-path' | 'ambiguous-path'
  | 'unversioned-path' | 'incompatible-release' | 'version-conflict' | 'private-interface'
  | 'unsupported-media' | 'unsupported-schema' | 'unsafe-declaration' | 'missing-port' | 'incompatible-port'
  | 'procedure-binding-missing' | 'obligatory-route-missing' | 'limit-exceeds-bound' | 'invalid-setting'

interface DeploymentAuthority { actor: string; actorKind: 'person' | 'workload'; approvalReference: string }
type ActivationResult =
  | { status: 'active'; revision: string; readiness: GatewayReadiness }
  | { status: 'refused'; reason: 'invalid' | 'unavailable' | 'evidence-unavailable' | 'disabled'; findings: readonly Finding[] }

interface DrainInput { revision: string; reason: 'replacement' | 'withdrawal' | 'security' | 'shutdown'; deadlineMs?: number; authority: DeploymentAuthority }
interface DrainResult { status: 'drained' | 'draining' | 'unresolved'; revision: string; inFlight: number; unresolved: number }
interface GatewayReadiness { state: 'ready' | 'degraded' | 'unavailable' | 'unknown' | 'disabled'; revision: string | null; observedAt: string | null }
```

**Path rules.** Templates are `/`-separated literals (`[A-Za-z0-9._~-]+`) and `:name` parameters; no wildcard or optional segment. Two templates with the same site and method overlap when they have the same number of segments and each position is an equal literal or either is a parameter. Overlaps are rejected, not ordered. A trailing slash is a different, unmatched path.

**Identity of routes.** Identical declarations deduplicate. One method, site and path maps to one operation. Compatible versions coexist only on distinct paths.

**States.**

| From | To | Trigger and rule |
|---|---|---|
| selected | validated / rejected | `validateSelection`; no side effects |
| validated | active | `activateSelection`; atomic per instance; re-validates current bindings |
| active | draining | A later activation or `drainExposure`; no new admissions |
| draining | withdrawn | In-flight work finished, or the deadline passed |

- Activating the active revision again returns `active` and records nothing new.
- Rollback is activation of an earlier candidate that still validates against current controls.
- A request keeps the mapping it was admitted under; current revocation and source authority still apply at execution.
- `reason: 'security'` blocks affected exposure immediately, aborts work not yet dispatched and proceeds even when evidence custody fails, recording an evidence gap.
- The result is `unresolved` when dispatched work has no known outcome at the deadline. Draining never cancels durable source work.
- `drainExposure` is idempotent per revision. A drained revision is not re-activated by the same instance after a `security` drain.
- Instances hold no durable registry. After restart the host composes again from its approved settings.

### Request dispatch

```ts
interface GatewayRequest {
  method: string
  target: string                               // raw path and query, not pre-decoded
  headers: readonly (readonly [string, string])[]  // every field line, in order
  body: ReadableStream<Uint8Array> | null
  connection: { peerAddress: string; secure: boolean }
  signal: AbortSignal                          // client disconnect
  hostEvent?: unknown
}
interface GatewayResponse {
  status: number
  headers: readonly (readonly [string, string])[]
  body: Uint8Array | ReadableStream<Uint8Array> | null
}
function createApiGatewayHandler(gateway: ApiGateway): (request: Request, connection: { peerAddress: string; secure: boolean }, hostEvent?: unknown) => Promise<Response | null> // null: not an exposed path
function provideApiGateway(gateway: ApiGateway): void  // binds the instance used by ./nuxt
```

The adapter answers `null` only for a path matching no active route and not equal to the enabled documentation path, so the host can serve other routes. `dispatchRequest` answers `route-unavailable` for the same request.

**Order.** The first failing step determines the response. No later step runs.

| # | Step | Failure |
|---|---|---|
| 1 | Gateway enabled with an active revision | 404 `route-unavailable`; 503 `unavailable` while not ready |
| 2 | Target, header count and size | 414 or 431 `limit-exceeded` |
| 3 | Framing, `Host`, encoding | 400 `invalid-request` |
| 4 | Secure transport, trusted host, site binding | 400 `invalid-request`; 404 `route-unavailable`; 503 `unavailable` |
| 5 | Route selection; CORS preflight | 404 `route-unavailable`; 405 `method-not-allowed` |
| 6 | Coarse admission: capacity, installation rate, anonymous origin rate | 503 `unavailable`; 429 `throttled` |
| 7 | Credential, caller or callback admission | 401 `unauthenticated`; 503 `unavailable` |
| 8 | Origin and CSRF, standing | 403 `forbidden`; 503 `unavailable` |
| 9 | Principal rate and concurrency | 429 `throttled` |
| 10 | Request and response media negotiation | 415 or 406 `media-unsupported` |
| 11 | Body size, then path, query, header and body validation, idempotency and precondition headers | 413 `limit-exceeded`; 400 `invalid-request` |
| 12 | Resource description and access decision | 404 `route-unavailable` (concealed) or 403 `forbidden`; 503 `unavailable` |
| 13 | Procedure | See *Procedural dispatch* |
| 14 | Deadline, then invoke the source once | 503 `deadline` |
| 15 | Validate and project the result | 500 or 502 `invalid-response` |

**Transport rules.**

- Reject duplicate `Host`, `Content-Length`, `Authorization` or `Content-Type`; `Content-Length` with `Transfer-Encoding`; CR, LF or NUL in any value; encoded `/`, `\`, `%` or NUL in the path; dot segments; invalid UTF-8. Decode once.
- On a non-public route, `Authorization` together with `Cookie` is `invalid-request`. A `public` route never reads credentials and passes an anonymous caller.
- Forwarding headers are used only when the peer is in `trustedProxies`; the client address is the rightmost untrusted hop. Otherwise they are ignored. They are never passed to a source.
- `secure` MUST be true for external exposure, directly or established by a trusted proxy.
- A source receives only declared headers, never `authorization`, `cookie`, `host`, forwarding or hop-by-hop headers.
- A declared `assurance` requirement, or one returned by `decide`, that the caller does not meet is 403 `forbidden`, decided at step 12.
- No method override. `GET` and `HEAD` MUST map to safe source operations. `HEAD` runs the `GET` operation and omits the body. There is no automatic redirect.

**Input rules.** `application/json` bodies are parsed strictly; duplicate member names are rejected. `Content-Encoding` may be `identity` or `gzip`; both compressed and expanded sizes are limited. Path and query values are strings unless the schema says `integer`, `number` or `boolean`, when only the exact JSON literal form (`true`, `false`, or a JSON number; integers without fraction or exponent and within safe range) is converted. A repeated query key is allowed only for `array` properties. Nothing is truncated, defaulted or silently dropped.

**Origin and CSRF.** A request with an `Origin` header MUST match the site origin or an allowed origin. A cookie-bearing request with an unsafe method MUST carry such an `Origin`. A preflight `OPTIONS` is answered for an allowed origin, method and headers only, without invoking the source; anything else is 403. Allowed responses echo the exact origin with `Vary: Origin`; credentials are allowed only for listed origins on cookie-capable routes.

**Source-owned semantics.** Search, filtering, sorting, pagination, cursors, bulk operations, `ETag`, `If-Match`, `Range` and statuses 409 and 412 pass through as the source declares them. Pagination links MUST use placed host routes. There is no aggregation, field selection or fan-out. `Idempotency-Key` is accepted only where declared (1–128 token characters); missing when required is `invalid-request`; scope, retention and conflict behaviour are the source's. API Gateway never retries a source call.

**Results.**

- Status is the source's declared status. 202 is returned only for outcome `pending` with durable source acceptance; a `statusLocation` is included only if the source authorised one.
- Success bodies are the source's declared representation, unwrapped.
- An undeclared status, media type, header or schema mismatch, or an oversized body, is suppressed as `invalid-response`: 500 in-process, 502 distributed, outcome `unknown` unless the source's safe outcome is known.
- A distributed source timeout is 504. A thrown handler is 500 `internal` with outcome `unknown`.
- A stream is bounded by its profile and applies backpressure. Failure after headers ends the connection; it is not a new response and reverses nothing.
- Timeout or disconnect is never reported as rollback. Cancellation is signalled; committed or durable work remains with the source.
- Outcome and certainty are never inferred from HTTP status alone.

**Response headers.** Every response carries `X-Correlation-Id` (gateway-generated; inbound values are not trusted), `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer`. Non-stream responses add `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'`. Cache is `private, no-store` except a declared `public-immutable` profile on a public route (`public, max-age=<n>`, keyed by revision and variant). Errors are always `no-store`.

### Procedural dispatch

For a `coordinated` operation, `idempotency.required` MUST be true.

| Situation | Behaviour | Response |
|---|---|---|
| No reference; `prepare` → `not-required` | Invoke the source directly | Source result |
| No reference; `required` | `admit`; on `accepted`, `recordAdmission` | 202 `ProcedurePending`, only after the durable receipt |
| No reference; `denied` | Stop | 403 `forbidden` |
| No reference; `unknown`, or `admit` unavailable | Stop; not executed | 503 `unavailable` |
| `admit` or `recordAdmission` uncertain | Stop; caller reconciles with the same key | 503 `unavailable`, outcome `uncertain` |
| `admit` refused | Stop | 409 `procedure-required` |
| Reference; `resolve` → null | Conceal | 404 `route-unavailable` |
| Reference; `qualify` → `valid` | Invoke the source with `procedureReference`; the source re-verifies and commits | Source result |
| Reference; `pending` or `invalid` | No execution | 409 `procedure-required` |
| Reference; `unavailable` | No execution | 503 `unavailable` |

```ts
interface ProcedurePending { outcome: 'pending'; sourceRequestId: string; procedureReference: string; statusLocation: string; correlationId: string }
```

The reference is read from the declared `ParameterLocation`. Changed input, subject or eligibility makes the source reject stale evidence. A repeated preparation with the same idempotency key MUST return the same source request. Completion is neither permission nor proof of execution. Direct typed, scheduled and HTTP calls to the source enforce the same procedure.

### Errors

Errors use `application/problem+json` (RFC 9457).

```ts
interface GatewayProblem {
  type: 'about:blank'
  title: string                                // the HTTP status phrase
  status: number
  code: string
  messageKey: string                           // same as code for gateway errors
  category: 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict' | 'throttled' | 'unavailable' | 'internal' | 'unclassified'
  retry: 'yes' | 'no' | 'conditional' | 'unknown'
  outcome: 'rejected' | 'not_committed' | 'failed' | 'cancelled' | 'timed_out' | 'uncertain' | 'unknown' | 'committed'
  correlationId: string
  field?: string                               // approved field token only
  retryAfterSeconds?: number                   // with Retry-After, only when a safe wait is known
  statusLocation?: string
}
```

Codes and message keys are identical. Catalogue source `api-gateway`, schema 1.

| Code (`api-gateway.` +) | HTTP | Category | Retry | Outcome |
|---|---|---|---|---|
| `invalid-selection` | None: deployment only | invalid | no | rejected |
| `route-unavailable` | 404 | not_found | no | rejected |
| `method-not-allowed` (with `Allow`; disclosable routes only) | 405 | invalid | no | rejected |
| `invalid-request` | 400 | invalid | no | rejected |
| `limit-exceeded` | 413, 414, 431 | invalid | no | rejected |
| `media-unsupported` | 406, 415 | invalid | no | rejected |
| `unauthenticated` (with `WWW-Authenticate`) | 401 | unauthenticated | conditional | rejected |
| `forbidden` | 403 | forbidden | conditional | rejected |
| `procedure-required` | 409 | conflict | conditional | rejected |
| `throttled` | 429 | throttled | conditional | rejected |
| `unavailable` | 503 | unavailable | conditional | rejected before dispatch; else source-qualified or uncertain |
| `deadline` | 503 | unavailable | conditional | rejected before dispatch; else timed_out or uncertain |
| `invalid-response` | 500, 502 | internal | unknown | unknown unless known |
| `internal` | 500; 504 for a distributed source timeout | internal | unknown | rejected only if proven before dispatch; else unknown |

A source refusal is projected with Error Normalisation using the source's catalogue: its code, message key, category and retry, and the status from `errorStatuses`. `retry: 'yes'` is kept only with `retrySafe` and outcome `rejected`, `failed` or `not_committed`. An unknown code or invalid mapping gives a generic `unclassified` problem with status 500. No response carries raw exceptions, schema internals, resource existence, tenant existence, topology or evidence.

### API description

```ts
interface DescribeInput { caller: GatewayCaller | null; siteId: string | null }
type DescribeResult =
  | { status: 'ok'; revision: string; document: OpenApiDocument }   // OpenAPI 3.1.1
  | { status: 'denied' | 'unavailable' }
```

With `documentationEnabled`, `GET` and `HEAD` on `documentationPath` call `describeExposure` for the request's caller. An anonymous caller receives only `public` routes. A caller allowed `api-gateway.documentation:read` also receives each `protected` route whose `audiencePermission` it is allowed. Unpermitted operations, schemas and references are omitted entirely. A protected document is `private, no-store`; a public-only one is `no-cache`. An invalid credential is 401.

The document projects operation IDs, methods, versioned paths, schemas, security (host-supplied `securitySchemes`), statuses and problems, deprecation, and the extensions `x-api-gateway-limits`, `x-api-gateway-idempotency` and `x-api-gateway-procedure`. It never names upstreams, callback routes or privileged interfaces. A projection that cannot be made safely is `unavailable`, not partial.

### Diagnostics query

`inspectExposure` is a server function. There is no diagnostics HTTP API.

```ts
type RouteState = 'ready' | 'degraded' | 'unavailable' | 'unknown' | 'draining' | 'withdrawn' | 'rejected'
type RouteReason =
  | 'dependency-unavailable' | 'source-unavailable' | 'provider-incompatible' | 'time-unqualified'
  | 'capacity' | 'validation-failed' | 'draining' | 'withdrawn' | 'security-withdrawn' | 'no-observation'

interface InspectInput {
  caller: GatewayCaller
  filter?: { routeId?: string; version?: string; state?: RouteState }  // exact match; routeId and version trimmed
  page?: number                                // default 1
  pageSize?: number                            // default 25; maximum 100
}
type InspectResult =
  | { status: 'denied' | 'unavailable' | 'invalid' }
  | {
    status: 'ok'
    revision: string | null
    observedAt: string | null
    freshness: 'current' | 'stale' | 'unknown'
    coverage: { complete: boolean; unknownSources: readonly string[] }
    counterScope: 'replica' | 'installation'
    summary: { total: number; byState: Readonly<Record<RouteState, number>> }  // whole authorised selection, ignoring filters
    filteredCount: number
    page: number
    pageSize: number
    routes: readonly RouteStatus[]             // ordered by routeId, then version
  }
interface RouteStatus {
  routeId: string; version: string; method: string
  state: RouteState; reason: RouteReason | null; observedAt: string | null
  limits: { requestDeadlineMs: number; maxBodyBytes: number; maxRouteInFlight: number; principalRequests: number; rateWindowSeconds: number }
}
```

Requires `diagnosticsEnabled` and `api-gateway.diagnostics:read`, checked on every call. `invalid` covers bad filters or paging. A page past the end returns an empty list with true counts. Unknown is never reported as zero or ready. Results contain no path, payload, secret, topology or other scope's data.

### Limits and capacity

- Coarse admission precedes identity resolution; principal admission follows it.
- When any selected route has `control: true`, `floor(maxInFlight × 0.1)` slots are reserved for control routes. Reserved capacity bypasses no security check.
- Keys are scoped by installation, site, tenant where known and admission class. The anonymous key is a digest of the trusted client address.
- At `maxCounterKeys` new keys are refused with 503; active keys are not evicted.
- `replica` counters are per instance and reported as such. `installation` mode refuses requests with 503 when the counter or qualified time is unavailable; it never falls back to replica counting.
- A new revision does not reset a live window. No unbounded queue or wait exists. These are technical limits, not commercial quotas.

**Performance target.** One warmed instance, 100 routes, 100 concurrent clients, 200 requests/s for 15 minutes, 1 KiB JSON each way, deterministic local source: added gateway time p95 ≤ 10 ms and p99 ≤ 25 ms, no growing queue or memory trend, no unexpected refusal below limits.

### Events, messages and storage

Not applicable: API Gateway publishes and consumes no business event, subscribes to no queue, runs no scheduled or background job and stores nothing durably. The manifest, counters and request context are in memory and expire with the revision, window or request.

### Diagnostics, evidence and telemetry

API Gateway produces these; their owners keep them.

```ts
interface DiagnosticRecord {
  schemaVersion: 1; source: 'api-gateway'
  code: DiagnosticCode; severity: 'info' | 'warning' | 'error'
  installationId: string; siteId?: string; revision?: string; routeId?: string; version?: string
  correlationId?: string; occurredAt: string | null
  outcome?: string; category?: string; durationMs?: number; count?: number
}
type DiagnosticCode =
  | 'api-gateway.selection-rejected' | 'api-gateway.selection-active' | 'api-gateway.selection-withdrawn'
  | 'api-gateway.request-rejected' | 'api-gateway.dependency-unavailable' | 'api-gateway.deadline'
  | 'api-gateway.response-invalid' | 'api-gateway.internal-failure' | 'api-gateway.drain-incomplete'
  | 'api-gateway.diagnostic-delivery-failed'

interface EvidenceContext {
  installationId: string; tenantId: string | null; actor: string; actorKind: 'person' | 'workload' | 'anonymous' | 'unknown'
  approvalReference?: string; previousRevision?: string; hostEvent?: unknown
}
interface EvidenceAssertion {
  sourceEventId: string
  type:
    | 'api-gateway.exposure-approved' | 'api-gateway.exposure-activated' | 'api-gateway.exposure-withdrawn'
    | 'api-gateway.security-control-changed' | 'api-gateway.significant-access-denied'
    | 'api-gateway.protected-diagnostics-accessed'
  version: 1
  targetType: 'api-gateway.manifest' | 'api-gateway.route' | 'api-gateway.diagnostics'
  targetId: string
  outcome: 'attempted' | 'denied' | 'authorised' | 'committed' | 'failed'
  occurrenceTime: string; observationTime: string      // UTC with milliseconds
  correlation?: string
}
type EvidenceReceipt = { status: 'accepted'; evidenceId: string } | { status: 'rejected' | 'uncertain' }

interface TelemetrySignal {
  name: 'requests' | 'gateway-duration' | 'source-duration' | 'active-requests' | 'rejections' | 'readiness' | 'provider-availability' | 'manifest-revision'
  value: number
  labels: Readonly<Partial<Record<'routeId' | 'version' | 'method' | 'statusClass' | 'admission' | 'outcome' | 'provider' | 'revision', string>>>
  observedAt: string | null
}
```

- Records never contain raw URLs, queries, bodies, credentials, session headers, exceptions, personal details or confidential evidence. Signal labels never carry a path, user or tenant identifier.
- Delivery to `diagnostics` and `signals` is bounded and tracked. Failure marks coverage degraded, changes no response or committed effect and is not reported recursively.
- With `evidenceRequired`, activation, withdrawal (except security), a control change and protected diagnostics access proceed only after an `accepted` receipt; the applied outcome is recorded separately. A failure to record a denial never permits the denied request.
- Sources emit their own business, authentication, authorisation and procedure evidence.

### Resource contribution

`./resources.json` declares, in the shared envelope: source namespace `api-gateway`, the package release, declaration schema version 1, `i18n/en-GB.json` (messages, public) and `help/en-GB/` (help). Help access: `consume` and `procedure` for permitted callers; `diagnostics`, `limits` and `failures` restricted to permitted operators; `integration` for developers. Restricted content never enters a client bundle.

## Permissions

```ts
const apiGatewayPermissions = [
  { name: 'api-gateway.documentation:read', description: 'View restricted API descriptions', risk: 'medium', effect: 'view' },
  { name: 'api-gateway.diagnostics:read', description: 'View redacted API exposure readiness', risk: 'high', effect: 'view' },
] as const
```

These are Authorisation's `<resource>:<action>` form of the design's `api-gateway.documentation.read` and `api-gateway.diagnostics.read`. The host registers them; they grant nothing by themselves. Each is decided on `{ type: 'api-gateway.documentation' | 'api-gateway.diagnostics', id: installationId, owningGroupId: operatorScope.owningGroupId }`, for installation operators (Domain 2) or expressly scoped Domain 3 delegates. Without `operatorScope` both are refused.

Route permissions belong to their sources. Exposure is never permission. Deployment and settings authority are separate from application permissions. Infrastructure accounts gain no application access, and administrator titles, hierarchy, host names and entitlements grant nothing. Missing or ambiguous scope, revocation or expiry fails closed. Context from one tenant or site is discarded before another is handled; cross-installation access is only through separately authenticated public federation or integration contracts.

## Screens

One optional, read-only diagnostics workspace. Off by default. No developer portal, request console or management screen.

```ts
// from Nuxt's '#components' with the ./nuxt layer
<ApiGatewayDiagnostics
  :inspect="(query) => Promise<InspectResult>"  // host-protected server transport calling inspectExposure
  :documentation-href="string | undefined"      // only when enabled and the viewer is allowed
  :messages="ApiGatewayMessages | undefined"
  :locale="string | undefined"                  // BCP 47; fallback en-GB
  :time-zone="string | undefined"
/>
// emits: 'denied'
```

`query` is `InspectInput` without `caller`; the server takes the caller from its own session. The host registers the route (default `/admin/api-gateway`, relocatable), shows an "API Gateway" navigation item only when enabled and permitted, checks both on direct access, and composes Theme Manager and UI. Without compatible Theme Manager and UI the workspace is not enabled; headless behaviour is unaffected. Setting `apiGateway: { presentation: false }` in `nuxt.config.ts` registers no component or style.

| Area | Behaviour |
|---|---|
| Header | Title, read-only description, scope, revision, observed time and freshness, refresh, help |
| Summary | Total, ready, degraded, unavailable, unknown for the whole authorised selection; counter scope and coverage; unknown never shown as zero |
| Toolbar | Route ID, version, state (default all), apply on Enter or button, clear, result count |
| Results | Route ID, version, state pill with text, reason, last observed; explicit Details control per row; 25 per page, at most 100 |
| Details | Inline panel: state and reason, observation, revision, counter scope, limits, coverage, guidance to the responsible owner |

| State | Behaviour |
|---|---|
| Loading | Labelled busy state; no invented counts |
| Refreshing / stale | Keep still-authorised data with a label; disable duplicate refresh; discard superseded responses |
| Empty | Distinguish no permitted routes from no matches; offer clear only for the latter |
| Degraded or partial | Warning with affected records and what is unknown |
| Unavailable | Safe reason and recovery; no zeros |
| Denied or scope changed | Clear results, counts and detail at once; store nothing in the browser |

A filter change returns to page 1; clear focuses the route filter; a vanished page falls back to the last valid page; an expanded row stays only while still in results and scope, otherwise focus moves to the nearest control. It works by keyboard and touch (44 × 44 px targets), announces changes, meets WCAG 2.2 AA, reflows without horizontal page scrolling from 320 px, and supports light, dark, forced colours, zoom, reduced motion and right-to-left text.

**Message keys** (parameters: counts, page and range numbers, route and version tokens, formatted instants only):

- every error code in *Errors*;
- `api-gateway.status.` + `ready`, `degraded`, `unavailable`, `unknown`, `draining`, `withdrawn`, `rejected`, `stale`;
- `api-gateway.reason.<RouteReason>` and `api-gateway.guidance.<RouteReason>`;
- `api-gateway.diagnostics.` + `title`, `description`, `revision`, `observedAt`, `freshness`, `scope`, `route`, `version`, `readiness`, `reason`, `coverage`, `limits`, `count`, `summary`, `readyCount`, `degradedCount`, `unavailableCount`, `unknownCount`, `replica`, `installation`, `filter`, `routeFilter`, `readinessFilter`, `allStatuses`, `apply`, `clearFilters`, `refresh`, `refreshing`, `previous`, `next`, `page`, `range`, `details`, `showDetails`, `hideDetails`, `documentation`, `help`, `loading`, `empty`, `noMatches`, `denied`, `failed`, `stale`, `partial`, `recovery`, `requestLimit`, `rateLimit`, `concurrencyLimit`.

## Headless surface

API consumers need only HTTP and, when enabled, the description document. They use each source's published operations and status interfaces; there is no gateway client.

A replacement diagnostics screen MUST: call only `inspectExposure` and `describeExposure` through a protected server boundary; take the caller from the server session; send `Cache-Control: no-store`, `Referrer-Policy: no-referrer` and `frame-ancestors 'none'`; put no personal identifier in titles or URLs; clear data on denial or scope change; offer no mutation; and keep the state distinctions above.

The host MUST: terminate TLS through approved ingress; declare trusted hosts and proxies truthfully; route exposed paths through the handler with no alternative path to source handlers; feed `readiness()` into its health reporting (health is not permission); call `close()` on shutdown; and remove a withdrawn route from its approved settings so a restart cannot restore it.

## You will hit this

- Nothing is exposed until `enabled` is true and each operation is selected.
- A source without a published contribution cannot be exposed. Do not hand-write one around private code.
- Overlapping templates such as `/items/:id` and `/items/latest` are rejected.
- Request object schemas must be closed, and paths must contain their API version.
- `public` means no identity check, not unrestricted tenant data: the source still applies disclosure rules.
- `installation` rate limiting needs both the atomic counter and qualified time.
- Approval does not execute anything. The caller resumes with the reference on the source's operation.
- A 503 or timeout after dispatch can mean the change happened. Reconcile through the source before repeating it.
- Rolling upgrades need compatible mappings on every instance; drain the old revision.

### Contracts consumed

All are consumed through the ports above; API Gateway imports only Error Normalisation.

| Provider and interface | Exchange; information owner | Ordering, failure and security | Reconciliation |
|---|---|---|---|
| Selected sources: published operations | Declarations, validated input and results; source | Invoke once after all checks; failure per *Results* | Outstanding: no source publishes `SourceContribution`. Agree the declaration as one shared definition |
| Error Normalisation `normalise-error` | Catalogue and code → safe projection; each source | Always; fallback generic | Consistent with published `normaliseError` |
| Authentication `authentication-assertion` | Credential → principal; Authentication | Before protected work; unknown fails closed | Map `AuthenticatedPrincipal` to `GatewayCaller`. Outstanding: tenant and site are not in the assertion; guest and service kinds are planned there |
| Identity `standing-query` | Principal → standing; Identity | Required with protected exposure | Outstanding: no published standing query for this consumer |
| Authorisation `access-decision` | Caller, permission, resource → decision; Authorisation | Only explicit allow | Consistent: maps to `authorise`; `AccessResource` matches |
| IAM Integration `caller-resolution`, `access-decision-port` | Optional equivalent of the two above | Same conditions | Outstanding: its published contract does not offer them yet |
| Clock `current-time` | UTC instant; Clock and installation | Time-dependent conditions only | Clock does not assert assurance; the host supplies it |
| Configuration `setting-declaration`, `effective-settings` | Declarations and values; Configuration | Governed mode only | Outstanding: no published workload read for deployment-scope settings |
| Audit `evidence-intake` | Assertion → receipt; Audit | Before mandatory changes | Assertion matches `submit`. Outstanding: it cannot carry previous revision or approval reference required by the design |
| Workflow `procedure-requirement-evidence`, `approval-case`, `approval-outcome` | Intent → case reference → qualification; Workflow owns cases, source owns evidence use | Admit before acknowledging; qualify before dispatch | Outstanding: unpublished |
| Site Hosting `hostname-resolution`, `site-binding` | Authority → site; Site Hosting | Multi-site only; fail closed | Published target (compatibility 1): Site Hosting's `apiGatewaySite` adapter satisfies `site` |
| Logging `diagnostic-intake`; Observability `signal-intake` | Records and signals; producer until accepted | Best effort unless required | Outstanding: unpublished |
| Theme Manager `effective-theme`; UI `component-library` | Theme classes and components | Diagnostics screen only | Uses published vocabulary and components |
| Integrations | Source-owned callback contract | No gateway runtime dependency | Outstanding: unpublished |

No provider depends on API Gateway to establish its own authority, so no initialisation cycle arises. Consumers of `route-composition` register their HTTP operations by contributing declarations; that adds no package dependency from API Gateway to them.

### Privacy and security

Apply OWASP ASVS 5.0.0 level 2 and applicable level 3, and threat-model object, property and function access, resource exhaustion, sensitive flows, request smuggling, SSRF, cache poisoning and unsafe consumption. Process the minimum; keep no consent, profile, rights or payload store; release request data on completion or drain. Retention, export and erasure of delivered records belong to their custody owners. Native data export is not applicable: API Gateway owns no data.

### Contract-conformant test doubles

A double of API Gateway, its ports or a source MUST:

- use the types and HTTP shapes above exactly, including problem bodies, headers and statuses;
- apply the dispatch order, path rules, bounds, lifecycle states and idempotency of revisions;
- reproduce refusals: unauthenticated, forbidden, concealed not found, throttled, unavailable, deadline, invalid response, pending, uncertain;
- keep tenants and sites isolated and default to deny;
- script dependency unavailability, revocation, disconnect and unknown outcomes;
- let tests control time; and
- be selected only by explicit test configuration and be refused in operational configuration. A double is never an authentication or authorisation bypass and never acceptance evidence for a real provider.

A consuming application can develop against such a double of `ApiGateway`, or against plain HTTP stubs built from the description document.

### Compatibility and versioning

Removing or renaming an export, member, code, message key, permission, setting or status; narrowing accepted input; widening exposure by default; or changing order, limits or meaning is breaking and needs a new contract version. Additions need compatibility review; consumers MUST treat an unknown diagnostic code or reason as unknown. `schemaVersion` on contributions and records changes only incompatibly; unsupported versions are refused. Exposed API versions, deprecation and sunset notices are source-owned; breaking source changes use a new path version and controlled withdrawal. Deprecated gateway members are announced in the changelog before removal.

### Acceptance

An implementation conforms only when evidence shows: deterministic selection and every finding; each dispatch step, error row and procedural row, through gateway, direct HTTP and typed paths; isolation across public, personal, group, organisation, tenant, installation and workload contexts, revocation and replay; lifecycle, drain, restart, rollback and mixed revisions; replica and installation limits; the performance target; required evidence and degraded optional sinks; the screen at 320, 390, 768, 1024, 1440 and 1920 px with accessibility and owner visual approval; composition within 50 lines; and consumption by an independent host from this document alone. Fixtures do not replace real-provider evidence.
