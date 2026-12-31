---
title: "Collections"
linkTitle: "Collections"
weight: 3
type: guides
description: >
  Group whole organizations and individual projects, and share the group.
---

## What it is for

A collection is a list of software you want to watch together and share, such as everything a foundation manages, including projects outside its own organization.

| | [My Software](../my-software/) | Collections | [My Products](../my-products/) |
| --- | --- | --- | --- |
| Contains | Organizations you monitor | Whole organizations and individual projects | Components of something you build |
| Versions | All tracked releases | Latest | One version, or `@latest`, per component |
| Sharing | Personal | Shared with users you invite | Shared with users you invite |

## Create a collection

1. In **My Software**, select **Collections**.
2. Select **Add Collection**, enter a name and an optional description, and select **Create Collection**.
3. Under **Add a whole organization**, enter its name and select **Add**. New projects in the organization join automatically.
4. Under **Add a single project**, search for projects managed elsewhere and select **Add**.

A repository that is not in Ortelius yet must be [registered for scanning](../scanning-process/#which-repositories-are-scanned) first.

## Share it

Open the collection, select **Share**, and invite a user by username. The person needs an Ortelius account. Collections shared with you appear in your Collections list.

| Role | Can do |
| --- | --- |
| Administrator | Manage the collection, invite users and change roles, delete the collection |
| Contributor | Add and remove organizations and projects, edit the name and description |
| Viewer | View the collection and its vulnerabilities |

**Sharing does not grant access to private software.** Each person sees only what they could already see. The collection states how many entries are hidden from you.
