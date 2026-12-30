---
title: "Manage Users and Roles"
linkTitle: "Manage Users and Roles"
weight: 20
type: guides
description: >
  Ongoing user administration beyond the initial invite.
---

Use **User Roles** to view membership of My Software organizations and My Products. Administrators can add people, select roles and remove access; Contributors and Viewers cannot administer other users.

| UI role | Stored API role | Access |
|---|---|---|
| Administrator | `owner` (legacy `admin` also has administrator rights in the UI) | Manage the organization or product, its membership and software inventory. |
| Contributor | `editor` | Maintain software inventories and product tech stacks, including permitted deployment mappings. Cannot manage users. |
| Viewer | `viewer` | Read the associated inventory, reports and vulnerability information; no edits to shared resources. |

Roles are scoped to each organization or product. An account may hold different roles in different resources. Public catalog access does not require a role. Personal monitoring preferences are separate from editing shared resources. Product creators retain their Administrator role. Private release visibility still depends on authorized access.

See [Invite Your Team](/guides/using-ortelius/invite-your-team/) for new accounts and product sharing. For self-hosted Git-backed organization RBAC, see [Orgs](/guides/contributorguide/architecture-apis/core-concepts/orgs/). The system-level administration API is separate from resource membership; see [API Reference](/guides/contributorguide/architecture-apis/rest-api-reference/).
