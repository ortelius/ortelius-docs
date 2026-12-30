---
title: "Track Deployments"
linkTitle: "Track Deployments"
weight: 110
type: guides
description: >
  How Ortelius learns where your software is actually running.
---

Ortelius records a mapping between a software release version and a runtime endpoint; it does not connect to, discover or scan that endpoint.

- **Manually:** open a product in My Products, select available components, and use **Add/Change Endpoint**. Enter endpoint identifiers as `<endpoint name>/<namespace>`, for example `production/payments`. Separate multiple identifiers with commas.
- **GitOps onboarding:** optionally map a repository holding deployment manifests to a runtime endpoint on Welcome. The scanner can use this saved mapping as it imports releases.
- **External integrations:** submit version-to-endpoint sync evidence via the sync API or a configured deployment collector such as the [GKE integration](/guides/integrations/deployment-tracking-gke/).

A successful CI run, a GitHub release, and an available fix do not by themselves establish a deployed version. Keep mappings current when versions change or deployments are retired.

See [Map Software to Endpoints](/guides/using-ortelius/map-endpoints/) for Add versus Replace and history.
