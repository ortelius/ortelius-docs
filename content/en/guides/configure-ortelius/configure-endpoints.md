---
title: "Configure Endpoints"
linkTitle: "Configure Endpoints"
weight: 40
type: guides
description: >
  Set the type and environment for a deployment endpoint.
---

The normal UI workflow is [Map Software to Endpoints](/guides/using-ortelius/map-endpoints/). Use endpoint identifiers consistently, for example `prod-cluster/payments`. Ortelius stores deployment evidence rather than contacting endpoints.

Integrations may submit additional endpoint metadata through the sync API. Endpoint type and environment are metadata, not endpoint health checks. See [Endpoints](/guides/contributorguide/architecture-apis/core-concepts/endpoints/) and the [API Reference](/guides/contributorguide/architecture-apis/rest-api-reference/).
