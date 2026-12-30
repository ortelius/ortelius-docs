---
title: "Map Software to Endpoints"
linkTitle: "Map Software to Endpoints"
weight: 3
type: guides
description: >
  Record deployed versions and maintain deployment history.
---

A runtime endpoint is a recorded identifier for where software is deployed, not a network address Ortelius scans. Endpoint mappings enable blast-radius reporting and deployment history.

1. Open a product in **My Products** whose stack contains the deployed components.
2. Check one or more available components and select **Add/Change Endpoint**.
3. In **Map Repositories to Runtime Endpoints**, enter an endpoint as `<endpoint name>/<namespace>`, for example `prod-cluster/payments`. Prefer explicit namespaces; bare names are also accepted by the backend and may resolve to an existing endpoint or the default namespace. Use commas for multiple endpoints, such as `prod-cluster/payments, staging-cluster/payments`. For multiple components, enter a shared endpoint or override it per component.
4. Select **Add** to keep current mappings and add the entered ones, or **Replace** to replace the editable mappings for the selected components.
5. Save. The software version shown/resolved in the table is recorded as deployed.

Current endpoint entries have a **Delete** action when the mapping can be removed by your organization or was entered by you. Replace leaves non-removable mappings intact. Removing or replacing a mapping preserves deployment history rather than erasing prior evidence.

When a new version is deployed, record the version that actually reached the endpoint. Do not map a release merely because it has been published. Review last sync dates and reconcile stale records with your deployment system. Ortelius does not remotely validate this data.
