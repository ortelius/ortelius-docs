---
title: "Onboard Repositories"
linkTitle: "Onboard Repositories"
weight: 20
type: guides
description: >
  What happens technically when a repository is onboarded.
---

Use the Welcome workflow described in [Select Repositories to Watch](/guides/start-here/select-repositories-to-watch/).

The authenticated `POST /api/v1/github/onboard` request accepts `repos` (full repository names) and optional `repoMappings` keyed by full repository name. The backend imports GitHub release tags, retains repository visibility, and stores selected mappings for subsequent scans. If an appropriate GitOps runtime mapping is provided, the import can record the latest release against that endpoint. It does not generate deployment records from successful workflow runs.

`PUT /api/v1/github/mapping` updates imported repository mapping data; `POST /api/v1/github/remove` removes a user's scanner selection. The release scanner runs separately for SBOM and Scorecard acquisition.

See [API Reference](/guides/contributorguide/architecture-apis/rest-api-reference/).
