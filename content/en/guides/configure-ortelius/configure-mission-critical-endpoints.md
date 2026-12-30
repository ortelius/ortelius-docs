---
title: "Configure Mission-Critical Endpoints"
linkTitle: "Configure Mission-Critical Endpoints"
weight: 50
type: guides
description: >
  Apply tighter SLA targets to your most important endpoints.
---

Endpoints with `endpoint_type: mission_asset` use tighter SLA targets than standard endpoints:

| Severity | Standard Endpoint | Mission-Critical Endpoint |
|-----------|--------------------|-----------------------------|
| Critical | 15 days            | 7 days                      |
| High     | 30 days            | 15 days                     |
| Medium   | 90 days            | 90 days                     |
| Low      | 180 days           | 180 days                    |

When a deployment integration records endpoint type `mission_asset`, the backend uses the tighter targets. The manual mapping form does not expose an endpoint type setting. See [Configure Endpoints](../configure-endpoints/) for the general endpoint configuration, and [SLA Reference](/guides/configure-ortelius/configure-sla-policy/) for how these targets are used across the dashboard.
