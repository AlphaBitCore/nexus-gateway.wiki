# Using the Agent

The Desktop Agent runs on a user's device, intercepts that device's AI traffic at the source, and applies the compliance pipeline locally. It has its own small dashboard for the device's own user — distinct from the fleet-wide Control Plane console. Each page below has a dedicated guide.

## Getting started on a device

- [Onboarding](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/agent-ui/onboarding.md) — the first-launch experience shown until the device is enrolled.
- [Overview](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/agent-ui/overview.md) — the default landing dashboard: whether the agent is working right now, whether the plumbing is healthy, what it did today, and what it just saw.

## What the agent did and saw

- [Traffic](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/agent-ui/traffic.md) — a timeline of the outbound connections this agent intercepted, at the level of "what app, where, and was it allowed?", with engineering detail in a click-to-open drawer.
- [Activity](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/agent-ui/activity.md) — a timeline of the agent daemon's own lifecycle: started, stopped, paused, resumed, signed in, signed out.
- [Stats](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/agent-ui/stats.md) — a summary dashboard built from metrics the agent rolls up locally: KPI cards, a trend chart, and top-N breakdowns.

## Policy and control

- [Policies](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/agent-ui/policies.md) — a read-only view of the compliance configuration the platform has pushed to this agent and that the agent enforces locally.
- [Settings](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/agent-ui/settings.md) — the device's account information, preferences, the protection toggle, and sign-out.

## Health

- [Diagnostics](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/users/features/agent-ui/diagnostics.md) — the self-service recovery and health page: recovery actions, a health table, and the tail of the agent log.

## See also

- [Using the Control Plane](Using-the-Control-Plane) — the fleet-wide admin console.
- [Architecture Overview](Architecture-Overview) — where the Agent sits among the three intercept paths.
- [Installation and Deployment](Installation-and-Deployment) — rolling the Agent out to a fleet.
