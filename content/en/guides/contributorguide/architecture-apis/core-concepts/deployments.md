---
title: "Deployments"
linkTitle: "Deployments"
weight: 80
type: guides
description: >
  What it means for a release to be "deployed" in Ortelius.
---

A deployment is represented by a [sync record](../sync-records/) connecting a particular [release](../releases/) version to an [endpoint](../endpoints/). Sync records reflect evidence supplied to Ortelius, not live network inspection.

Inputs include manual product mappings, GitOps repository mappings and external deployment integrations using the sync API. A published release or successful CI workflow alone does not create a runtime deployment. When a mapping is removed, its history is retained. See [Track Deployments](/guides/start-here/track-deployments/).
