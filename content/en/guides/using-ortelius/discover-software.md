---
title: "Discover Software"
linkTitle: "Discover Software"
weight: 1
type: guides
description: >
  Open-source projects added by Ortelius users, and the vulnerabilities disclosed since their releases.
---

## What it is for

Discover Software is a shared catalog of **open-source projects that other Ortelius users have added**. When someone registers a public repository, it is scanned and listed here for everyone, so the catalog grows as the community uses it.

Find the open-source software you use and view its **post-published release vulnerabilities**: those disclosed after a release was published. They show what has become known since you might have adopted that release, even though the software itself has not changed.

You can browse the catalog without an account. It is the home page when you are signed out. When you are signed in, it can also list your own private organizations, which are not part of the public catalog.

## Check the open-source software you use

1. Find the project's organization with the **Name** filter.
2. Read **Post-Published Release Vulnerabilities** on its card.
3. Select **View Organization Details** to see each project, or select the card to open its releases.
4. Select **Start Monitoring** to keep it in [My Software](../my-software/).

If a project you use is missing, [add it](#add-software-that-is-not-listed). Other users can then find it too.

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

## Filter the list

Use the **Name** filter to narrow the list. When you are signed in, the **View** filter also separates **My Private Orgs**, **My Software** and **Public**. Adding an organization to My Software requires signing in.

## Add software that is not listed

Sign in, select **Add Organization**, and register the repository on the page that opens. You can track a public GitHub or GitLab repository by name, or connect the GitHub App and import repositories, including private ones. See [Onboard Repositories](../../integrations/github-integration/onboard-repositories/).

A new entry has no data until the [scanner](../scanning-process/) has processed it.
