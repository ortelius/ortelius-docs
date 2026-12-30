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

On each run the loader fetches the full list of ecosystems published by osv.dev, then for each ecosystem downloads and processes the vulnerability feed. For every new or updated entry it:

1. Normalizes the vulnerability record — package names, version ranges, CVE/GHSA alias mappings, and CVSS scores
2. Upserts the record into ArangoDB, skipping entries whose modification timestamp has not changed since the last run
3. Builds `cve2purl` hub edges linking each CVE to the package PURLs it affects, with parsed version range metadata for fast query-time matching — only `SEMVER`-type ranges get this treatment; `GIT`-type ranges (commit-SHA based, common for C/C++ advisories) are used for PURL resolution but skipped for edge creation, since commit SHAs can't be compared as semantic versions
4. Rebuilds `release2cve` materialized edges — connecting any existing release records whose SBOM packages fall within the affected version ranges
5. Updates lifecycle tracking records for all active endpoints, recording whether each CVE was disclosed before or after the software was deployed

## How It Fits Into Ortelius

Ortelius correlates the packages listed in your release SBOMs against the vulnerability intelligence ingested by this job. When a new CVE is disclosed against a package you have deployed, Ortelius detects it within the next sync cycle and surfaces it on your dashboard with MTTR tracking, SLA status, and blast-radius analysis across all affected endpoints.

CVE data is refreshed from OSV.dev every 15 minutes by default. The loader uses a high-water-mark per ecosystem so only genuinely new or updated vulnerability records are processed on each run, keeping execution fast even as the OSV dataset grows.

## Supported Ecosystems

All ecosystems published in the OSV ecosystem index are processed automatically, including npm, PyPI, Maven, Go, NuGet, RubyGems, cargo (crates.io), Composer, apk (Alpine/Wolfi), and deb (Debian/Ubuntu). No configuration is required to add a new ecosystem — if OSV publishes it, the loader will pick it up.

## Schedule

The CronJob runs every 15 minutes by default (`*/15 * * * *`) with `concurrencyPolicy: Forbid` to prevent overlapping runs. Actual cadence is deployment-specific. Choose a suitable interval with the platform administrator based on ingestion capacity and detection requirements.

## State Persistence

The loader tracks the last processed modification timestamp per ecosystem in ArangoDB. This prevents redundant reprocessing and ensures that lifecycle and edge updates are triggered only for genuinely new vulnerability disclosures.

High-water-mark records are stored in the shared `metadata` collection (one document per ecosystem, keyed by ecosystem name, e.g. `npm`, `pypi`) — the same collection the main Ortelius backend exposes generically via `GET/PUT /api/v1/metadata/:key`. Avoid writing to a key that matches an OSV ecosystem name through that API, as it will overwrite this job's high-water mark and force a full reprocess of that ecosystem's feed on the next run.

## Data Integrity Repair

After every ingestion run, the job performs a targeted repair pass (`RunRepair`, in `repair.go`) for dangling graph edges — `cve2purl` or `release2cve` edges left pointing at a `purl` or `cve` document that no longer exists (e.g. after manual cleanup or a partial failure elsewhere). It only touches the specific subset of edges currently broken, reusing the same `processEdges`/`newVuln` logic as normal ingestion, so it's safe and cheap to run on every execution — once something is fixed, the detection scan simply stops finding it.

This is configurable via environment variables:

| Variable                          | Default | Description                                                                 |
|------------------------------------|---------|-------------------------------------------------------------------------------|
| `ARANGO_REPAIR_ENABLED`            | `true`  | Set to `false` to skip the repair pass entirely for a run                    |
| `ARANGO_REPAIR_QUERY_MEMORY_LIMIT_MB` | `512`   | Caps memory used by each detection scan; set to `0` to remove the cap        |

## Configuration

The job connects to ArangoDB using the same `ARANGO_HOST` / `ARANGO_PORT` / `ARANGO_USER` / `ARANGO_PASS` environment variables as the main Ortelius backend (see the [backend architecture guide](https://github.com/ortelius/backend/blob/main/docs/architecture.md#environment-variables-reference)). The bundled Helm chart also sets a `MITRE_MAPPING_URL` environment variable, but it is not currently read anywhere in this job's code — treat it as unused/reserved rather than a functioning setting.

> Integration note: this component is maintained in a separate repository. Deployment settings and scan cadence depend on the installed version; consult its README and chart before configuring it.
