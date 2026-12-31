---
title: "Discover Software"
linkTitle: "Discover Software"
weight: 1
type: guides
description: >
  The shared catalog of software published in Ortelius: what it is for and how to use it.
---

## What it is for

Discover Software is the shared catalog. Use it to check what is known about software before you depend on it, and to choose what to monitor. You can browse it without an account. It is the home page when you are signed out.

## What you see

The catalog lists one card for each software **organization**. An organization groups repositories by their owner, such as a GitHub organization or user. It is not necessarily a single application.

Each card shows:

| Card item | Meaning |
| --- | --- |
| Tracked releases | Number of releases Ortelius holds for the organization |
| Post-Published Release Vulnerabilities | Vulnerabilities disclosed after the release was published |
| Open vulnerabilities | All known vulnerabilities across the published releases, by severity |
| Last Publish | Age of the most recent publication |
| Oldest unresolved new CVE | How long the oldest new vulnerability has been open |
| Tracked dependencies | Number of dependencies recorded in the SBOMs |

Deployment figures are not shown here, because the catalog describes published software, not where you run it.

A card that reads **Queued for scan** or **Awaiting first scan** has been registered but has no data yet. A **Scan failed** message lists the repositories the scanner could not process. See [The Scanning Process](../scanning-process/).

## How to use it

1. Narrow the list with the **Name** filter. When you are signed in, the **View** filter also separates **My Private Orgs**, **My Software** and **Public**.
2. Select a card to open its releases, or **View Organization Details** for a summary of each project.
3. Select **Start Monitoring** to add the organization to [My Software](../my-software/). You must be signed in.

## Add software that is not listed

Sign in, select **Add Organization**, and register the repository on the page that opens. You can track a public GitHub or GitLab repository by name, or connect the GitHub App and import repositories, including private ones. See [Onboard Repositories](../../integrations/github-integration/onboard-repositories/).

A new entry has no data until the [scanner](../scanning-process/) has processed it.
