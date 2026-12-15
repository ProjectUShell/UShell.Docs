---
name: ushell-host-contract
description: Technology-independent UJMW-based communication contract between a web application and its host. Load for hosted SPAs, WebView, host identity, endpoint resolving and optional host capabilities.
---

# Web Application Host Contract

## Scope and authority

This skill is the normative home of the evolving host communication contract, independent of U-Shell runtime, React, .NET and WordPress. The existing [ushell-host-api](../ushell-host-api/SKILL.md) covers shell-specific module and embedding features and may become a superset; do not equate its direct JavaScript API with this contract.

## Established architectural decisions

- Use [UJMW](https://github.com/SmartStandards/UnifiedJsonMessageWrapper/blob/master/.agents/skills/ujmw/SKILL.md) request/response wrappers and operation semantics for host communication, including in-memory transport. HTTP is not mandatory; native WebView adapters and in-memory ASP.NET are valid; WordPress uses a network transport. Do not invent an incompatible wrapper or assume direct JS-to-JS calls suffice.
- Host discovery, initialization, capability discovery, lifecycle, identity and host-provided authentication context (including appropriately scoped access tokens) belong here. Avoid leaking tokens into logs, storage or unrelated origins.
- A hosted application asks its host first for the service endpoint when dynamic resolving is used. [Endpoint Discovery](https://github.com/SmartStandards/EndpointDiscovery/blob/master/.agents/skills/most-important-details-for-endpoint-discovery/SKILL.md) owns address resolution and catalog semantics; use the existing UJMW qualifying name, derived from the complete .NET namespace and interface name without the interface prefix I, with optional version as specified upstream.
- User settings are an optional capability: per-user JSON key/value pairs, dot-separated namespaces, deliberate cross-app sharing; use a local provider when no authenticated host is available. Never silently switch to local storage on a hosted operation failure.
- Other capabilities may be added through extension points; no product-specific dependency is required.

## Open contract work

The exact bootstrap, operation names, wire mapping, capability negotiation, authentication/token renewal, settings schema and transport adapters remain TODOs. Direct backend calls after resolution are a reasonable default; proxying may be optional. Do not treat these proposals as implemented interfaces. Consult the relevant domain skill and ask the user before introducing unnecessary complexity; record deliberate simplifications in the consuming project's decisions.

## Related standards

Normative: [UJMW](https://github.com/SmartStandards/UnifiedJsonMessageWrapper/blob/master/.agents/skills/ujmw/SKILL.md), [Endpoint Discovery](https://github.com/SmartStandards/EndpointDiscovery/blob/master/.agents/skills/most-important-details-for-endpoint-discovery/SKILL.md). Complementary: [U-Shell Host API](../ushell-host-api/SKILL.md), [hosting](../ushell-hosting/SKILL.md).


<!-- ALPHA: first contract draft; not a released or implemented interface. -->
## ALPHA — First interoperable contract draft (0.1.0)

> **Agent extension rule:** If a feature, operation, DTO field or capability is missing, explicitly ask the user whether the shared host contract may be extended. Do not silently invent a private competing host interface, or change this contract without approval. If the user chooses a smaller solution, document that decision in the consuming project. Approved generic changes belong here first; update affected adapters and skills afterwards.

This section concretizes the open contract work above as a proposal. It is intentionally small, not an exhaustive U-Shell API. Names and signatures are provisional until reviewed and implemented. No U-Shell runtime dependency.

### Design guardrails — smallest useful common denominator

- **Inspiration, not dependency.** Existing patterns in U-Shell, Universal BFF and PortfolioDescription may inspire naming and semantics. Never require their concrete models, portfolio structures, module concepts, runtime types or implementation technologies in this generic contract. Shell-specific functionality belongs in the shell-specific API or a separately owned extension.
- **Bread-and-butter concerns only.** Define the smallest useful common denominator for each independently scoped concern (identity, authentication, endpoint resolution, settings, lifecycle). Do not turn the host contract into an all-in-one application framework, business API or Universal BFF replacement.
- **Optional by default.** Keep the mandatory core minimal. Applications must be able to detect an absent host and unavailable optional capabilities and use an appropriate standalone alternative where feasible (e.g. local settings, configured endpoint, anonymous identity or application-owned login). If no safe fallback exists, disable the affected feature or report the limitation. Absence is not the same as denial, incompatibility or an operational failure: never bypass authorization or silently switch data stores after a hosted failure.
- **Prefer atomic operations and parameters.** Prefer focused methods with a small number of explicit scalar parameters and simple, narrowly scoped DTOs where needed. Avoid large configuration/request bags, composite orchestration methods, speculative options and unrelated concerns bundled into a single call. Do not sacrifice coherent atomic updates or security merely to minimize parameter count.
- **Extend only on demonstrated need.** Before adding a capability, method or field, check whether existing operations suffice, whether the concern is generic across hosts, and whether it belongs in another domain's contract. Ask the user explicitly for permission to extend this ALPHA contract; document intentional simplifications. Do not copy a richer U-Shell or Universal BFF interface wholesale.
- These guardrails govern subsequent revisions of the ALPHA draft below. Optional features may evolve independently; consumers should depend only on the capabilities they actually use.

### 1. Discovery and transport bootstrap

The host makes a transport adapter available before SPA initialization. Proposed browser binding: `globalThis.appHost` with the following minimal structural TypeScript interface (not an npm dependency):

```typescript
interface AppHostTransport {
  bootstrapVersion: string; // initially "0.1.0"
  invoke(
    operation: string,
    request: Record<string, unknown>
  ): Promise<Record<string, unknown>>;
}
```

The bootstrap version describes this adapter, not the service contract version. The adapter is bound to the host contract and current app/session by the hosting environment; operation selection is transport metadata, not an extra UJMW body property. The host must explicitly allowlist operations. The request and response are actual UJMW wrappers. For HTTP, invoke maps to POST <host-service-base-url>/<operation>, using the configured UJMW authentication and sidechannels. For in-memory ASP.NET, WebView or direct in-process dispatch, preserve equivalent wrapper, serialization, authorization and fault semantics. Native bridge correlation IDs belong to transport metadata, not the UJMW wrapper. No mandatory JSON-RPC or params envelope.

The adapter must be available before app startup, or the embedding environment must await its readiness before starting the SPA. No polling magic globals indefinitely. No adapter means standalone mode; an adapter that fails or advertises an incompatible version is an integration error, not standalone mode.

### 2. Logical service interface

The following language-neutral contract is expressed using C#-like synchronous signatures for UJMW compatibility. JavaScript callers are asynchronous. Nullable types use null explicitly. The proposed namespace is `UShell.HostCommunication`, interface `IApplicationHost`; its actual qualifying name/version must be generated or verified against upstream UJMW conventions before registration. Do not use a separate handwritten service-name convention.

```csharp
interface IApplicationHost {
    HostContext GetContext();
    void NotifyReady();

    // Optional capability: identity
    UserIdentity? GetCurrentUser();

    // Optional capability: authentication
    AuthenticationContext GetAuthenticationContext(string endpointType);
    AccessToken? GetAccessToken(string endpointType, bool forceRenewal);
    void RequestLogin();
    void RequestLogout();

    // Optional capability: endpoints
    EndpointResolution ResolveEndpoint(string endpointType, string infrastructureZone);

    // Optional capability: settings
    SettingEntry GetSetting(string key);
    SettingEntry[] GetSettings(string prefix);
    void SetSetting(string key, string valueJson);
    void RemoveSetting(string key);
}
```

Only GetContext is mandatory in the first draft; NotifyReady is optional (lifecycle capability). Other operations are available only when advertised and permitted. All methods are scoped to the actual hosted application and authenticated session; caller-supplied app/user IDs must never establish authorization.

### 3. DTOs and capability discovery

Field names below are proposed exact JSON property names. All timestamps are UTC ISO 8601 strings; IDs are opaque strings.

| DTO | Fields |
| --- | --- |
| HostContext | contractVersion: string; hostType: string; hostVersion: string; appId: string; appVersion: string or null; baseUrl: string or null; homeUrl: string or null; locale: string or null; isAuthenticated: boolean; capabilities: string[] |
| UserIdentity | id: string; username: string; displayName: string |
| AuthenticationContext | scheme: string; tokenAvailable: boolean; audience: string or null |
| AccessToken | token: string; tokenType: string; expiresAtUtc: string or null |
| EndpointResolution | status: string; endpoints: ResolvedEndpoint[] |
| ResolvedEndpoint | address: string; endpointType: string; transport: string; metadataJson: string or null |
| SettingEntry | key: string; exists: boolean; valueJson: string or null |

Initial capability IDs: lifecycle, identity, authentication, endpoints, settings. Unknown capability IDs are ignored unless required by the app. Missing optional capabilities must be handled explicitly. No licensing-specific capability or DTO is prescribed by this core contract; extensions are independently owned.

### 4. Endpoint resolution

Pass the existing EndpointDiscovery endpoint-type expression (including protocol prefix and optional version) unchanged; infrastructureZone defaults to "/" at the caller. EndpointDiscovery owns catalog semantics and qualified names. The current upstream draft has examples that still include an interface I prefix; resolve this discrepancy against authoritative UJMW naming code before freezing the contract. Do not invent another normalization.

Status values: resolved (nonempty ordered endpoints), notFound (empty), delegate (empty; host permits configured fallback), denied (empty; no fallback). A technical failure is a UJMW fault. A host may resolve locally, consult catalogs, or return delegate. A caller must not bypass denied, and should only use its configured fallback on delegate or in standalone mode. Returned addresses must be usable from the application or its declared transport adapter, not inaccessible internal addresses. Initial transport hints: ujmw-http, ujmw-in-memory, ujmw-queue, http. Queue-specific routing metadata and operation semantics remain owned by the queue contract; no synchronous result assumption. Do not forward authentication to arbitrary resolved origins. Resolve again after identity/context changes; avoid unbounded caching.

### 5. Authentication and lifecycle

For anonymous hosts GetCurrentUser returns null. Cookie/session hosts need not expose bearer tokens; the adapter carries host session credentials and CSRF protection. GetAccessToken only returns a token when the host explicitly permits the requesting app and target endpoint/audience; never expose refresh tokens or private credentials. ForceRenewal is a request to the host, not permission to bypass policy. Apply [AuthTokenHandling](https://github.com/SmartStandards/AuthTokenHandling/blob/master/.agents/skills/auth-token-handling/SKILL.md) for token semantics and [U-Shell data/auth scope](../ushell-data-auth-scope/SKILL.md) for shell-specific integration. Recheck context after login/logout; these operations may initiate host navigation, not guarantee immediate authentication. Token push/events, session change notifications and optional host proxying remain open extension points. Do not log token payloads, persist tokens in settings, or trust identity assertions from the SPA.

### 6. Settings

Keys are case-sensitive dot-separated namespaces: app-specific keys use the app ID as first segment; global.* means current-user-wide, shared.* means explicitly shared. The host enforces permitted namespaces; same-origin code is not an isolation boundary. GetSettings uses a literal prefix (empty means all allowed keys); missing entries return exists=false, valueJson=null. A stored JSON null is exists=true, valueJson="null". JSON values are encoded as strings in these DTOs to stay portable across typed UJMW implementations. SetSetting validates JSON, key syntax, size and permissions; RemoveSetting is idempotent. No secrets or business records in this store. Concurrent writes to a key are last-writer-wins in ALPHA. No authenticated host/settings capability: local provider when appropriate, with the same key semantics; no silent fallback on hosted errors or denied access. Anonymous local data is not automatically merged into a user account.

### 7. UJMW wire examples

Operation GetContext request:
```json
{}
```
Response:
```json
{"return":{"contractVersion":"0.1.0","hostType":"wordpress","hostVersion":"0.1.0","appId":"demo","appVersion":null,"baseUrl":"/apps/demo/","homeUrl":"/","locale":"de-DE","isAuthenticated":true,"capabilities":["identity","settings","endpoints"]},"fault":null}
```

Operation SetSetting request:
```json
{"key":"global.theme","valueJson":"\"dark\""}
```
Response (void):
```json
{"fault":null}
```

Operation GetSetting request:
```json
{"key":"global.theme"}
```
Response:
```json
{"return":{"key":"global.theme","exists":true,"valueJson":"\"dark\""},"fault":null}
```

Always inspect fault before using return. HTTP non-2xx is a transport/authentication failure, not a normal return wrapper. Never silently downgrade authorization. Sidechannels use upstream UJMW rules.

### 8. Acceptance criteria for future implementations

- Identical wrapper fixtures and operation semantics on HTTP and in-memory adapters.
- Standalone startup without host; no silent fallback on host failure.
- Anonymous identity, scoped token access, expired session and denied access.
- Host-first endpoint resolution, delegate versus denied, and queue transport selection.
- Settings missing versus stored null, user isolation, namespace permissions, malformed JSON.
- Capability/version mismatch and unknown operation handling.
- No secrets in logs or public bootstraps; server-side authorization and CSRF checks.
- Existing U-Shell module API remains compatible; additional module features need not be part of this core.

No adapter, test suite or released protocol is claimed to exist yet.

### ALPHA adoption and compatibility discipline

A draft contract is not evidence of implemented behavior. Verify the actual host adapter and supported capabilities before using them. Missing infrastructure or optional capabilities should not block independent application development where a safe standalone fallback is possible; record integration TODOs rather than inventing competing APIs. Denial, incompatibility and operational failure remain distinct from absence.

ALPHA does not permit arbitrary changes: ask the user explicitly before extending the contract. Prefer additive changes; identify affected known hosts and clients, assess compatibility, and document any breaking change and its migration/versioning implications. Follow only references relevant to the actual concern, respecting existing mandatory skill rules. Do not implement every optional capability merely because it exists; choose the smallest useful integration.
