---
title: "Select Repositories to Watch"
linkTitle: "Select Repositories to Watch"
weight: 80
type: guides
description: >
  Onboard the repositories you want Ortelius to track.
aliases:
  - /guides/userguide/repository-onboarding/
---

## Private repositories

On Welcome, after connecting the GitHub App:

1. Select repositories from the authorized list.
2. For GitOps repositories, optionally enter the runtime endpoint where the software is deployed. Leave this empty for a repository without a deployment mapping.
3. Click **Save Selected Repositories**. Review any errors.
4. Click **Finish & View Organizations** to return to My Software.

You can return to Welcome to change a mapping on an imported repository. Saved mapping changes apply to subsequently scanned releases. The backend imports GitHub release tags and persists the selected mappings for the scanner. A successful workflow run alone is not a runtime deployment.

## Public repositories

In Discover Software, use **Start Monitoring** on an existing organization. To register software not yet tracked, use **Add Organization** and the public repository search on Welcome. Search by project or owner/repository name, select GitHub or GitLab, and use **Add to My Software**. Repositories are grouped by their upstream owner.

The scanner must run to discover or attach SBOMs and refresh release data. See [Verify Your Data](../verify-your-data/).
