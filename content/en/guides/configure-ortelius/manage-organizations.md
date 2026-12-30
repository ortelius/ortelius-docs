---
title: "Manage Organizations"
linkTitle: "Manage Organizations"
weight: 10
type: guides
description: >
  Org settings, credentials, and tracked repositories.
---

Each org stores its own display name, description, and repo-tracking configuration:

```json
{
  "name": "acme",
  "display_name": "ACME Corporation",
  "description": "Main enterprise customer",
  "is_public": false,
  "metadata": { "tier": "enterprise" },
  "tracked_repos": [ /* ... */ ],
  "hidden_repos": []
}
```

## Credentials

An organization Administrator can store a GitHub or GitLab personal access token directly on the org via `POST /api/v1/orgs/:org/credentials`, as an alternative or supplement to the GitHub App installation. Tokens are encrypted at rest and never returned by the API once stored — only connection-status booleans are exposed via `GET /api/v1/orgs/:org/status`.

## Tracked repositories

Administrators and Contributors can add a repo at the org level (rather than relying on individual users' GitHub App access) via `POST /api/v1/orgs/:org/tracked-repos`. This covers both GitHub and GitLab, public or private (with credentials configured).

See [Orgs](/guides/contributorguide/architecture-apis/core-concepts/orgs/) for the underlying data model and role hierarchy, and the [Organizations API](/guides/contributorguide/architecture-apis/rest-api-reference/) for the full endpoint reference.

## In the UI

Open **Profile**, expand the relevant organization, and review the connection and repository scanning configuration. Use the GitHub App connection for GitHub when possible. The legacy org credential API and PAT configuration are separate from app authorization. Manage shared membership via **User Roles**.
