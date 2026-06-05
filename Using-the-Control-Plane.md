# Using the Control Plane

The Control Plane is the admin console where you configure every aspect of how Nexus governs AI traffic, and where you watch traffic and fleet health. Each area below has a dedicated feature guide; this page is the map.

## Overview and analytics

- [Overview section](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/overview.md) — the at-a-glance landing surface: dashboard, traffic, analytics and metrics, quota usage, and cache ROI.

## Configure AI traffic

- [Routing and connectivity](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/ai-gateway-routing.md) — providers and models, credentials, routing rules, and virtual keys.
- [Cost and cache](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/ai-gateway-cost-cache.md) — quota policies and overrides, the response cache, and emergency passthrough.

## Compliance

- [Hooks and policies](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/compliance-hooks.md) — the hooks, rule packs, and exemptions that inspect, transform, or block content.
- [Interception and inspection](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/compliance-network.md) — interception domains, the AI Guard backend, streaming compliance, and payload capture.
- [Records and reporting](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/compliance-records.md) — operation logs, data-subject requests, and the compliance report.

## Identity and access

- [IAM](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/iam.md) — organizations, projects, users, roles, policies, the policy simulator, OAuth clients (the inventory of third-party apps allowed to call the admin OAuth endpoints), and identity providers.

## Fleet and devices

- [Devices](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/devices.md) — the enrolled Agent fleet: devices, device groups, device auth, and device defaults.

## Observability and operations

- [Alerts](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/alerts.md) — the alert inbox, detection rules, and notification channels.
- [Infrastructure: nodes](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/infrastructure-nodes.md) — nodes, config sync, per-node overrides, and scheduled jobs.
- [Infrastructure: observability](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/infrastructure-observability.md) — observability configuration, data retention, SIEM forwarding, and the audit dead-letter queue.
- [Infrastructure: operations](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/infrastructure-ops.md) — the kill switch, recent errors and crash reports, Agent diagnostics, proxy rollout, and Agent setup.

## System tools

- [System](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/cp-ui/system.md) — the AI Gateway simulator, a Control Plane status and health view, and the first-run setup wizard.

## See also

- [Core Concepts](Core-Concepts) — the objects these pages configure.
- [Using the Agent](Using-the-Agent) — the Desktop Agent's own dashboard.
- [Architecture Overview](Architecture-Overview) — where the Control Plane sits.
