# Connecting a Provider

Getting an upstream provider serving traffic through the gateway is a short setup chain in the Control Plane: register a **provider**, attach a **credential**, write a **routing rule**, and issue a **virtual key** for callers. The full reference is the [routing and connectivity guide](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/ai-gateway-routing.md).

## 1. Register the provider

Under **Providers & Models**, register an upstream AI provider and the models it exposes. Creation is a five-step wizard: pick a template or custom, fill the provider fields (name, base URL, adapter type), attach a credential, add models, and review. The adapter type identifies the provider's wire spec — which in-tree codec talks to it. A provider with no enabled credential cannot serve traffic.

## 2. Attach a credential

Under **Credentials**, store the provider's API key. The key is encrypted and bound to one provider. The create form collects a name, the provider, the API key (entered as a password), a selection weight, an optional expiry, and the enabled flag. The stored secret is never displayed back; rotation is done by entering a new key on the credential's info tab.

## 3. Write a routing rule

Under **Routing Rules**, decide which provider and model serves a request, based on match conditions and a selection strategy. A rule carries a name, a strategy, a priority, per-strategy targets, an optional fallback chain and retry policy, and match conditions such as the requested models, projects, or virtual keys. When more than one rule matches, the lower priority runs first.

## 4. Issue a virtual key

Under **Virtual Keys**, issue a scoped, client-facing key that authenticates callers on `/v1`. The create form collects a name, an optional project, a source-app label, an allowed-models list (empty means all models), a rate limit, and an expiry. The secret is shown once, immediately after creation — copy it then. Gateway virtual keys are prefixed `nvk_`.

With those four in place, point your SDK at the gateway with the virtual key and send a request, as in [Getting Started](Getting-Started).

## See also

- [Routing and connectivity guide](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/ai-gateway-routing.md) — the complete reference for these pages.
- [API and Client Integration](API-and-Client-Integration) — calling the gateway once a provider is connected.
- [Core Concepts](Core-Concepts) — providers, credentials, routing rules, and virtual keys.
