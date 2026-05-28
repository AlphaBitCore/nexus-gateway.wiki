# Operations and Runbooks

Day-two operations for a self-hosted deployment are documented in the operator guides and runbooks in the repository. This page is the index.

## Deploy and operate

- [Deployment](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/deployment.md) — bringing the stack up and its topologies.
- [Single-node on EC2](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/ec2-single-node.md) — a complete single-node deployment.
- [Single-host install (test / staging)](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/install-test-env.md) — a single-host install for a test or staging environment.
- [Backup and disaster recovery](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/backup-dr.md).
- [PKI and certificates](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/pki-and-certs.md).
- [Monitoring](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/monitoring.md).
- [Compliance operations](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/compliance.md).
- [Cache setup](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/redis-setup.md) — bringing up the cache.

## Runbooks

- [Air-gapped deployment](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/runbooks/air-gapped-deployment.md) — deploying with no outbound internet.
- [Agent recovery](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/runbooks/agent-recovery.md) — recovering a Desktop Agent on an endpoint.
- [Agent Windows release](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/runbooks/agent-windows-release.md) — the Windows Agent release procedure.
- [Compliance Proxy smoke test](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/runbooks/compliance-proxy-smoke.md) — verifying the Compliance Proxy after a deploy.
- [Operations metrics smoke test](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/runbooks/ops-metrics-smoke-test.md) — verifying metrics emission.
- [Alerts](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/runbooks/alerts.md) — the alerting runbook.
- [Production deploy with data changes](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/operators/ops/runbooks/prod-deploy-data-changes.md) — deploying a release that also changes data.

## See also

- [Installation and Deployment](Installation-and-Deployment) — the deployment models these procedures support.
- [Using the Control Plane](Using-the-Control-Plane) — the Infrastructure surface operators watch.
