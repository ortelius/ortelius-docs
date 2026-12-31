---
title: "OSV.dev"
linkTitle: "OSV.dev"
weight: 70
type: guides
description: >
  How the osvdev-job component keeps CVE data continuously synced from OSV.dev.
aliases:
  - /guides/userguide/osvdev-job/
---

The OSV Loader (`osvdev-job`) is a Kubernetes CronJob that continuously synchronizes vulnerability intelligence from [osv.dev](https://osv.dev) into the Ortelius evidence store. It is the foundation of Ortelius' post-deployment security model — without it, no CVE matching occurs against your deployed components.

## What It Does

On each run the loader takes the distinct package URLs referenced by SBOMs, asks the OSV.dev API (`/v1/querybatch`) for their advisories, and fetches the full record (`/v1/vulns/{id}`) of each one that is new or changed. For every such record it:

1. Normalizes the record, including CVSS scores
2. Upserts it into ArangoDB
3. Builds `cve2purl` edges linking the advisory to the packages it affects. `SEMVER` and `ECOSYSTEM` ranges are matched; `GIT` ranges are not, because commit SHAs cannot be compared as versions
4. Rebuilds the `release2cve` edges of releases whose SBOM packages fall within the affected ranges
5. Updates lifecycle records for endpoints and refreshes release figures

See [Vulnerability Data from OSV.dev](../../using-ortelius/osv-dev/) for what this means for users.

## Supported Ecosystems

Any package URL that the OSV.dev API can resolve is covered, including npm, PyPI, Maven, Go, NuGet, RubyGems, crates.io, Composer, Alpine/Wolfi and Debian/Ubuntu packages. Package URLs that OSV rejects are logged and skipped.

## Schedule

The CronJob runs every 15 minutes by default (`*/15 * * * *`) with `concurrencyPolicy: Forbid` to prevent overlapping runs. A run stops fetching after `OSV_RUN_BUDGET` (default 9 minutes), and the next run continues.

## State Persistence

A record is fetched only when its modification date differs from the stored copy, so there is no separate high-water mark.

## Lazy Edges

With `LAZY_CVE_EDGES=true`, which the bundled Helm chart sets, the loader writes edges only for packages an SBOM already references. Enable it on the backend as well, so that packages referenced later get their edges.

## Configuration

The job connects to ArangoDB using the same `ARANGO_HOST` / `ARANGO_PORT` / `ARANGO_USER` / `ARANGO_PASS` environment variables as the main Ortelius backend (see the [backend architecture guide](https://github.com/ortelius/backend/blob/main/docs/architecture.md#environment-variables-reference)). The bundled Helm chart also sets a `MITRE_MAPPING_URL` environment variable, but it is not currently read anywhere in this job's code — treat it as unused/reserved rather than a functioning setting.

> Integration note: this component is maintained in a separate repository. Deployment settings and scan cadence depend on the installed version; consult its README and chart before configuring it.
