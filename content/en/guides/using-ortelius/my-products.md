---
title: "My Products"
linkTitle: "My Products"
weight: 3
type: guides
description: >
  Product tech stacks: what they are for, how to build one and how to share it.
---

## What it is for

A product is a collection of software components that together make up something you build or run: its **tech stack**. Use a product to see vulnerabilities for that whole stack in one place.

| | [My Software](../my-software/) | My Products |
| --- | --- | --- |
| Groups by | Organization (repository owner) | Your own choice |
| Contains | Everything Ortelius tracks for the organization | Only the components you select, from any organization |
| Versions | All tracked releases | One version, or `@latest`, per component |
| Sharing | A personal monitoring list | Shared with users you invite, with roles |

## Create a product

1. Open **My Products**, or select **Add/View Products** in My Software.
2. Select **Add Product**, enter a name and an optional description, and select **Create Product**.
3. Under **Add components**, search by organization, name or version.
4. Choose a version and select **Add**.

Choose a specific version to pin it, or `@latest` to follow the newest recorded release. A product holds one version of each component; use **Change** to pick another. Removing a component from a product does not delete the software.

## Read the figures

Each product card adds up the vulnerability figures of its components and counts each endpoint once. Open the product to see its tech stack table and the details of each component.

From the product page you can open **Published Releases and Deployments**, post-deployment CVE exposure and **CVE Metrics**. Reports can group by component name across versions, so do not treat a report as an exact SBOM of the product.

## Find missing components

**Suggest components** reads the SBOMs of the components already in the product.

- **Ready to Add:** components Ortelius already tracks. Choose a version and select **Add to product**.
- **Expand Your Tech Stack Coverage:** source repositories Ortelius does not track yet. **Add to tech stack and start monitoring** registers the repository for [scanning](../scanning-process/). It shows **Awaiting first scan** until its data arrives.

Suggestions include only packages whose source repository can be identified, so review the stack yourself.

## Record deployments

Select components in the table, then **Add/Change Endpoint**. Following `@latest` does not deploy anything and does not show that a new version reached an endpoint. See [Map Software to Endpoints](../map-endpoints/).

## Share a product

Open **User Roles** and invite a user who already has an Ortelius account.

| Role | Can do |
| --- | --- |
| Administrator | Manage the product, invite users and change roles, delete the product |
| Contributor | Build and maintain the tech stack. Cannot manage users. |
| Viewer | View the product and its vulnerabilities. Cannot make changes. |

**Delete Product**, on the card menu, removes the tech stack and sharing for everyone and cannot be undone.
