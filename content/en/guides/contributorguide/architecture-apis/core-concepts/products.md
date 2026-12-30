---
title: "Products"
linkTitle: "Products"
weight: 24
type: guides
description: >
  Collections, release selection, membership and scope.
---

A product is stored in the `product` collection with a key, owning user ID, name, description, release selections and members. Each selection has a name and version; `@latest` resolves to the newest accessible release. Products span organizations but do not bypass access controls for private releases.

Product members hold resource-scoped owner/editor/viewer roles. Component-level endpoint mappings create deployment evidence separately from the product's selection list. Product reports use component names to scope queries; do not treat every aggregate as a pinned version snapshot.

See [Build Products](/guides/using-ortelius/my-products/) and [GraphQL Reference](/guides/contributorguide/architecture-apis/rest-api-reference/) for usage.
