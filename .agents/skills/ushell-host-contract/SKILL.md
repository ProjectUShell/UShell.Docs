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
