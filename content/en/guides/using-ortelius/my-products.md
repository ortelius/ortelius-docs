---
title: "Build Products"
linkTitle: "Build Products"
weight: 2
type: guides
description: >
  Create collections of public and private components, choose versions and review suggestions.
---

A product is a collection of software release selections that represents a technology stack. Unlike My Software, which groups monitored organizations, products select components across organizations, including internal and public software.

## Create and populate a product

1. Open **My Products** (or **Add/View Products** from My Software).
2. Select **Add Product**, enter a name and optional description, and select **Create Product**.
3. Under **Add components**, search by organization, name or version. Select a version and click **Add**. Use this search for components that suggestions miss.
4. Review the product Tech Stack table, grouped by organization. Expand the vulnerability summary and open component details as needed.

Choose a specific version to pin the selection, or `@latest` to follow the newest recorded release automatically. Change a selection using **Change** in the search results. A product has one selection per component name. Removing a component from a product is not deleting the upstream software.

## Suggested additions

After adding a component with an SBOM, select **Suggest components** or scroll to **Suggested Additions to Your Product Tech Stack**. Review recommendations inferred from its packages, including available releases and public repositories that are not yet tracked. For an available recommendation, choose the version and add it. For an untracked recommendation, register it for scanning; an entry may remain pending until release data is available. Missing or ambiguous package-to-repository mappings can prevent suggestions, so review completeness manually.

## Deployments and reports

Select available components and use **Add/Change Endpoint** to record where their resolved versions are deployed. Following `@latest` in the product does not automatically deploy a new version or prove it has reached an endpoint. Maintain deployment records independently.

Use **Published Releases and Deployments**, **Post-Deployment CVE Exposure**, and **CVE Metrics** to investigate the product. Reports can aggregate by component name across organizations; a product selection is not an immutable product SBOM or a guarantee that all report rows are restricted to its pinned versions.

Use **User Roles** to share the product with existing Ortelius users. See [Manage Users and Roles](/guides/configure-ortelius/manage-users-and-roles/).
