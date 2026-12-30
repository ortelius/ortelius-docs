---
title: "Orgs"
linkTitle: "Orgs"
weight: 20
type: guides
description: >
  Multi-tenancy, org isolation, and the role hierarchy.
---

An **Org** is the top-level tenant boundary in Ortelius. Every release, endpoint, and sync record carries an `org` field, and access is scoped accordingly.

## Org Isolation

Queries filter by the requesting user's `orgs[]` array. Public releases are available through public queries; private data access depends on authenticated membership and the resolver’s access checks.

Org names are normalized to **lowercase** throughout the system. `display_name` preserves original casing for display purposes.

## Resource-scoped roles

Organization membership records a role per organization (`org_roles` on the user), with legacy fallback to the account-level role. UI labels are Administrator (`owner`, legacy `admin`), Contributor (`editor`) and Viewer (`viewer`). Administrators manage members; Contributors edit inventories; Viewers read. Product membership is an independent role assignment. Do not infer privileges in a particular organization solely from the account-level role.

See [Manage Users and Roles](/guides/configure-ortelius/manage-users-and-roles/).

## GitOps RBAC (Peribolos-style)

For self-hosted deployments, RBAC can be defined in a YAML file (`rbac.yaml`) stored in a Git repository. The format separates identity (users block) from permissions (orgs block):

```yaml
orgs:
  - name: acme-corp
    display_name: ACME Corporation
    members:
      - username: alice
        role: owner
      - username: bob
        role: editor

users:
  - username: alice
    email: alice@acme.com
    auth_provider: local
  - username: bob
    email: bob@acme.com
    auth_provider: local
```

RBAC is applied at three points:

1. **Startup** — clones `RBAC_REPO` (or reads `RBAC_CONFIG_PATH`) and applies
2. **Webhook** — `POST /api/v1/rbac/webhook` triggers a fresh clone + apply
3. **Direct API** — `POST /api/v1/rbac/apply/content` (YAML body) or `POST /api/v1/rbac/apply/upload` (file upload)

Users not present in the YAML are set to `is_active: false, status: removed` on the next sync — they are not deleted.

> **Deployment prerequisite:** Signup requires `RBAC_REPO` and `RBAC_REPO_TOKEN` to be configured. If neither is set, the system falls back to `RBAC_CONFIG_PATH` (a local file path). If no RBAC source is configured, the signup endpoint returns a 500. Bootstrap the first admin user via `ADMIN_USERNAME` / `ADMIN_PASSWORD` environment variables instead — see [Self-Hosted Installation](/guides/start-here/choose-your-path/self-hosted/).

This GitOps RBAC model is specific to self-hosted deployments; the hosted SaaS manages orgs and roles entirely through the UI and API described in [Configure Ortelius](/guides/configure-ortelius/).
