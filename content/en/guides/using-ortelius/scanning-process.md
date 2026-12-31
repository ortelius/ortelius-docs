---
title: "The Scanning Process"
linkTitle: "Scanning Process"
weight: 4
type: guides
description: >
  How a registered repository becomes releases and SBOMs in Ortelius.
---

## Overview

Two independent scheduled jobs supply the data:

| Job | Question it answers | Default schedule |
| --- | --- | --- |
| Release scanner (`relscanner-job`) | What did you publish, and what is inside it? | Every 15 minutes |
| [OSV loader](../osv-dev/) (`osvdev-job`) | Which of those packages have known vulnerabilities? | Every 15 minutes |

```text
Registered repository
  → release scanner: find releases, obtain SBOMs
  → Ortelius: store releases and their packages
  → OSV loader: fetch advisories for those packages
  → Discover Software, My Software, My Products
```

The scanner reads source hosting and container registries. It does not connect to or scan your running systems.

Schedules are settings of each installation. A run can also leave work for the next one, so 15 minutes is a normal cadence, not a guarantee.

## Which repositories are scanned

A repository is scanned if it is:

- imported through the GitHub App (only the repositories you select, not everything the app can see),
- tracked by an organization, or
- tracked as a public repository by name.

Archived repositories are skipped. A repository registered in several ways is scanned once per run.

## How releases are found (GitHub)

| Repository | Sources |
| --- | --- |
| Not a fork | Recent successful workflow runs (pull request runs excluded) that show a container image, SBOM or release version, and GitHub Releases. Version tags are used only if there is nothing else. |
| Fork | GitHub Releases. If there are none, version tags. |

The first scan takes recent releases rather than the full history: up to 10 GitHub Releases, or 5 version tags. A workflow run without a tagged image or release version is not recorded as a release.

Container images referenced by a Helm chart in a release are recorded as releases of their own, listed as dependencies of the parent.

## GitLab

For GitLab, the scanner reads the latest successful pipeline on the default branch and takes the SBOM from its job artifacts. The release is recorded as version `0.0.0-snapshot`. If the pipeline has no SBOM artifact, an empty SBOM is stored.

## How the SBOM is obtained

The scanner uses the first source that works.

**From a workflow run:**

1. An SBOM or attestation attached to the container image
2. An SBOM artifact of the workflow run
3. Generation from the container image with Syft
4. Generation with cdxgen for C/C++ repositories

**From a GitHub Release:**

1. An SBOM attached as a release asset
2. Generation with Syft from a Java release artifact
3. Generation from the source at the release tag, with cdxgen for C/C++ and Syft otherwise

For the most reliable results, publish a CycloneDX SBOM with your release. See [SBOM Integration](../../integrations/sbom-integration/).

> **An empty result is not a clean result.** If no SBOM can be produced, a release can be stored with an empty one and then shows no vulnerabilities. Check **Tracked dependencies** before concluding that software is unaffected.

The scanner also records Git details and, where available, an [OpenSSF Scorecard](../../integrations/openssf-scorecard/).

## Limits and failures

| Behavior | Default | Setting |
| --- | --- | --- |
| Time for one repository | 8 minutes | `RELSCANNER_SCAN_TIMEOUT` |
| Scanning time in one run | 10 minutes | `RELSCANNER_SCAN_BUDGET` |
| Wait before retrying a failed repository | 24 hours | `RELSCANNER_RETRY_AFTER` |
| Largest source checkout to build an SBOM from | 75,000 files | `RELSCANNER_MAX_SBOM_FILES` |
| Repositories never scanned | none | `RELSCANNER_SKIP_REPOS` |

Repositories that have waited longest are scanned first. A repository that crashes or exceeds its time limit shows **Scan failed** on its organization card. To retry without waiting, use **Rescan** in [My Software](../my-software/).

## Nothing appears?

1. Confirm the repository is registered, not only that the organization is monitored.
2. Confirm it has a release, a version tag, or a workflow run that publishes a tagged image.
3. Wait for at least one scanner run and one OSV loader run.
4. Check the card for **Scan failed**.

For deployment and credential settings, see the [release scanner repository](https://github.com/ortelius/relscanner-job).
