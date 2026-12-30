---
title: "REST Route Inventory"
linkTitle: "REST Route Inventory"
weight: 41
type: guides
description: >
  All registered REST routes in the reviewed backend.
---

The following route inventory is derived from backend `restapi/router.go` at the reviewed commit. Authentication and resource authorization vary by route; use the [REST API Reference](../rest-api-reference/) and handler implementation for payloads and permissions. Do not infer that optional authentication means a caller is permitted to perform a mutation.

| Method | Path |
|---|---|
| POST | `/api/v1/graphql` |
| POST | `/api/v1/signup` |
| POST | `/api/v1/auth/login` |
| POST | `/api/v1/auth/logout` |
| GET | `/api/v1/auth/me` |
| GET | `/api/v1/auth/status` |
| POST | `/api/v1/auth/forgot-password` |
| POST | `/api/v1/auth/reset-password` |
| POST | `/api/v1/auth/change-password` |
| POST | `/api/v1/auth/onboarding-complete` |
| POST | `/api/v1/auth/refresh` |
| GET | `/api/v1/auth/github/login` |
| GET | `/api/v1/auth/github/callback` |
| GET | `/api/v1/auth/github-signin/login` |
| GET | `/api/v1/auth/github-signin/callback` |
| GET | `/api/v1/auth/:provider/login` |
| GET | `/api/v1/auth/:provider/callback` |
| GET | `/api/v1/github/repos` |
| POST | `/api/v1/github/onboard` |
| POST | `/api/v1/github/remove` |
| PUT | `/api/v1/github/mapping` |
| GET | `/api/v1/github/search` |
| GET | `/api/v1/github/repo` |
| GET | `/api/v1/invitation/:token` |
| POST | `/api/v1/invitation/:token/accept` |
| POST | `/api/v1/invitation/:token/resend` |
| GET | `/api/v1/users/` |
| POST | `/api/v1/users/` |
| GET | `/api/v1/users/:username` |
| PUT | `/api/v1/users/:username` |
| DELETE | `/api/v1/users/:username` |
| POST | `/api/v1/rbac/apply/content` |
| POST | `/api/v1/rbac/apply/upload` |
| POST | `/api/v1/rbac/apply` |
| POST | `/api/v1/rbac/validate` |
| GET | `/api/v1/rbac/config` |
| GET | `/api/v1/rbac/invitations` |
| POST | `/api/v1/rbac/webhook` |
| GET | `/api/v1/orgs/:org/status` |
| POST | `/api/v1/orgs/:org/credentials` |
| DELETE | `/api/v1/orgs/:org/credentials/:provider` |
| POST | `/api/v1/orgs/:org/tracked-repos` |
| POST | `/api/v1/orgs/:org/hidden-repos` |
| GET | `/api/v1/orgs/:org/members` |
| POST | `/api/v1/orgs/:org/members` |
| PATCH | `/api/v1/orgs/:org/members/:username` |
| DELETE | `/api/v1/orgs/:org/members/:username` |
| GET | `/api/v1/tracked-repos/` |
| POST | `/api/v1/tracked-repos/` |
| DELETE | `/api/v1/tracked-repos/:key` |
| POST | `/api/v1/releases` |
| POST | `/api/v1/sync` |
| GET | `/api/v1/releases/exists` |
| POST | `/api/v1/cve/link` |
| GET | `/api/v1/metadata/:key` |
| PUT | `/api/v1/metadata/:key` |
