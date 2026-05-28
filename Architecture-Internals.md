# Architecture Internals

For contributors who want the full design of the system, the developer architecture documentation is the source of truth. This page is a signpost into it; the documents themselves live in the repository and stay in lockstep with the code.

## Where to start

- [Architecture overview](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/developers/architecture/overview.md) — the system front door: service boundaries, data flow, and deployment topology.
- [Architecture documentation index](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/developers/architecture/README.md) — the trigger table mapping each editing area to the document you read before changing that code.

## Per-service design

Each service has an overview document that indexes its per-concern docs:

- [AI Gateway](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/developers/architecture/services/ai-gateway/ai-gateway-architecture.md) — `/v1` ingress, provider adapters, routing, cache, quota, cost.
- [Control Plane](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/developers/architecture/services/control-plane/control-plane-architecture.md) — admin API, IAM, SSO, analytics.
- [Compliance Proxy](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/developers/architecture/services/compliance-proxy/compliance-proxy-architecture.md) — CONNECT handling, TLS bump, the compliance pipeline.
- [Desktop Agent](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/developers/architecture/services/agent/agent-architecture.md) — endpoint interception across macOS, Linux, and Windows.
- [Nexus Hub](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/developers/architecture/services/hub/nexus-hub-architecture.md) — node registry, config sync, jobs, agent CA, SIEM bridge.

## Cross-cutting concerns

Designs that span services live under the architecture tree's `cross-cutting/` area, grouped into foundation, observability, storage, safety, shared libraries, and UI. The [documentation index](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/developers/architecture/README.md) links each one from the editing area it governs.

## See also

- [Architecture Overview](Architecture-Overview) — the reader-facing version of the same picture.
- [Contributing](Contributing) — how to propose a change.
- [Development Setup](Development-Setup) — get a working tree building and testing.
