---
title: "Understand How Ortelius Gets Data"
linkTitle: "Understand How Ortelius Gets Data"
weight: 60
type: guides
description: >
  The three kinds of data Ortelius needs, and where each one comes from.
---

Ortelius combines independent sources of evidence.

1. **Release metadata:** GitHub App import, configured public/private repository tracking, or release API ingestion records published versions.
2. **SBOMs:** a configured release scanner discovers or generates SBOMs, or an integration submits them with releases. Package URLs and versions support vulnerability matching.
3. **Vulnerability intelligence:** the OSV ingestion job refreshes advisories independently of builds. Newly disclosed advisories can be linked to existing SBOMs.
4. **Deployment mappings:** an explicit version-to-endpoint mapping, a GitOps repository mapping, or a deployment integration creates sync records. CI success is not proof of runtime deployment.

Data is correlated in the backend. Ortelius does not contact the mapped endpoints to verify their state. Publication data alone is enough for post-release reporting; post-deployment reporting additionally requires valid sync evidence.

See [Attach or Discover SBOMs](../attach-or-discover-sboms/), [Sync Vulnerability Data](../sync-vulnerability-data/), and [Track Deployments](../track-deployments/).
