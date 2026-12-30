---
title: "GitHub Actions and Deployment Evidence"
linkTitle: "GitHub Actions and Deployment Evidence"
weight: 30
type: guides
description: >
  Distinguish CI success from a recorded runtime deployment.
---

A successful GitHub Actions workflow is evidence that CI executed, not that the resulting artifact reached a runtime endpoint. The current backend GitHub onboarding does not create synthetic `github-actions/<owner>/<repo>` endpoints.

For deployment visibility, record the specific release and actual target after deployment succeeds, through a [manual endpoint mapping](/guides/using-ortelius/map-endpoints/), an explicit GitOps mapping, or the [sync API](/guides/contributorguide/architecture-apis/rest-api-reference/). A configured external scanner may discover artifacts and produce additional evidence; check its configuration. Do not equate artifact publication with deployment.
