---
title: "My Software"
linkTitle: "My Software"
weight: 2
type: guides
description: >
  Your list of monitored organizations: what it is for and how it works.
---

## What it is for

My Software is your list of the public and private software organizations you care about. Use it to follow newly disclosed vulnerabilities in software you depend on or own. It is the home page when you are signed in.

The list contains:

- organizations you selected **Start Monitoring** on,
- organizations you are a member of, and
- organizations still waiting for their first scan.

## How it works

Monitoring is a personal list. **Start Monitoring** does not scan anything by itself, and **Stop Monitoring** does not delete anything or affect other users. Ortelius scans repositories that have been [registered for scanning](../scanning-process/#which-repositories-are-scanned), and My Software shows you the results for the organizations on your list.

Vulnerability figures change without a new build. When [OSV.dev](../osv-dev/) publishes an advisory for a package in one of your SBOMs, the affected releases are updated.

## Add software

- **From the catalog:** open [Discover Software](../discover-software/) and select **Start Monitoring** on a card.
- **A repository that is not listed:** select **Add Organization** and register it.

## Work with an organization

Select a card to open its releases, or **View Organization Details** for a summary of each project. The card menu offers:

| Action | What it does |
| --- | --- |
| Start Monitoring / Stop Monitoring | Adds the organization to your list or removes it. An organization you are a member of stays listed. |
| Edit tags | Labels the organization, for example `production` or `vendor`. Only you see your tags. Use **Filter by tag** above the cards. |
| Rescan | Asks the next scanner run to look at the organization's repositories again and to retry failed ones. It does not run immediately, and GitHub releases already stored are not rebuilt. |
| Org settings | Shown to members of the organization. |

## Suggested Organizations

The Suggested Organizations report (`/suggested-organizations` on your Ortelius site) reads the SBOMs of the latest releases in My Software and names upstream organizations you use but do not monitor.

- **Ready to add:** already published in Ortelius, so data is available now.
- **Not yet in Ortelius:** adding one registers its repositories for scanning. Data appears after a scan.

The report covers only packages whose SBOM identifies a source repository, so treat it as a starting point rather than a complete list. You can download it as CSV.

## Next steps

- **Add/View Products** groups the components a product relies on. See [My Products](../my-products/).
- **User Roles** controls who can do what. See [Manage Users and Roles](../../configure-ortelius/manage-users-and-roles/).
- [Read Exposure Reports](../exposure-reports/).
