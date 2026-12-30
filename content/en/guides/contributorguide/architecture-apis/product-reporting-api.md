---
title: "Products and Reporting API"
linkTitle: "Products and Reporting API"
weight: 42
type: guides
description: >
  GraphQL product, membership, suggestions, deployment and exposure queries.
---

Products, suggestions and exposure reports use GraphQL at `POST /api/v1/graphql`. Product operations require authentication and the necessary resource role. Public exposure queries may be used without signing in; visibility is enforced by backend resolvers.

## Queries

| Field | Arguments | Purpose |
|---|---|---|
| `myProducts` | none | Products the current account owns or shares. |
| `product` | key | Product and release selections. |
| `productMembers` | key | Usernames and resource roles. |
| `productSuggestions` | key | SBOM-derived available and untracked components. |
| `productDeployments` | key | Recorded deployment history and removability. |
| `orgComponents` | org | Organization component summaries. |
| `releaseCandidates` | search | Accessible release names and versions. |
| `suggestedOrganizations` | none | SBOM-derived upstream organization suggestions. |

```graphql
query {
  myProducts {
    key
    name
    role
    release_count
  }
}
```

```graphql
query Product($key: String!) {
  product(key: $key) {
    key
    name
    releases { name version resolved_version available pending }
  }
  productDeployments(key: $key) {
    name endpoint version since ended_at removable
  }
}
```

## Mutations

| Field | Arguments |
|---|---|
| `createProduct` | name, description (optional) |
| `updateProduct` | key, name, description |
| `deleteProduct` | key |
| `addProductRelease` / `removeProductRelease` | key, name, version |
| `addProductEndpoints` | key, endpoints: [ComponentEndpoint!]!, replace (optional) |
| `removeProductEndpoint` | key, name, endpoint |
| `setProductMember` | key, username, role (empty string removes membership) |

```graphql
mutation {
  createProduct(name: "Payments", description: "Payments technology stack") {
    key name role
  }
}
```

Use the returned key and an existing accessible release name with `addProductRelease`; version is a real release version or `@latest`. Endpoint input entries have `name` and `endpoint` strings. The resolved version is recorded, not a live endpoint scan. Member roles are owner/editor/viewer; the user must already have an active account.

## Exposure

```graphql
query {
  postReleaseExposure(period: "12m", mine: true)
  postReleaseExposureOptions(mine: true)
}
```

Both fields return an `ExposureJSON` scalar. Supported report arguments include period (30d, 90d, 6m, 12m, custom), start/end, project, org, ecosystem, severities, mine, dependency, includeAssociations and names. Names scopes the report to component names instead of My Software. A custom period uses date strings. Dashboard and report queries may be scoped by component name rather than pinned version.

See [Read Exposure Reports](/guides/using-ortelius/exposure-reports/) for methodology and limitations. Consult `graphql/modules/products/query.go`, `graphql/modules/exposure/query.go`, and the deployed GraphQL schema for exact return types.

## Monitoring and rescans

`myFavoriteOrgs` returns the current monitored organization preferences. The legacy-named `toggleFavoriteOrg(orgName: String!)` mutation updates the signed-in user’s My Software list (returns the monitored organization names). `rescanOrg(org: String!)` returns the number of repositories queued for the next scan, subject to access checks.
