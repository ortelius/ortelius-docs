---
title: "SLA Reporting Targets"
linkTitle: "SLA Reporting Targets"
weight: 30
type: guides
description: >
  Understand the built-in targets and limits of SLA configuration.
---

The current CVE metrics calculations use built-in severity-based remediation targets. They are Ortelius reporting defaults, not a claim that NIST mandates these exact deadlines.

| Severity | Standard | Mission-critical (`mission_asset`) |
|---|---:|---:|
| Critical | 15 days | 7 days |
| High | 30 days | 15 days |
| Medium | 90 days | 90 days |
| Low | 180 days | 180 days |

The checked-in backend currently defines these targets in the dashboard resolver; a per-organization SLA policy editor is not implemented in the reviewed UI. Release-only metrics use standard targets. Self-hosted teams needing custom targets should review the backend implementation before changing policy.

See [Review SLA Status](/guides/using-ortelius/review-sla-status/) for interpretation.
