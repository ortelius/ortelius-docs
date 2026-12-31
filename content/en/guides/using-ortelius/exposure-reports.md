---
title: "Read Exposure Reports"
linkTitle: "Read Exposure Reports"
weight: 7
type: guides
description: >
  Interpret post-publication, post-deployment and open vulnerability reporting.
---

## Understand the three kinds of exposure

| Measure | Meaning |
|---|---|
| Post-published release vulnerabilities | Known vulnerabilities disclosed after the release was published that match its SBOM. |
| Post-deployment vulnerabilities | Newly disclosed vulnerabilities affecting versions after their recorded deployment. Requires sync evidence. |
| Open vulnerabilities | Known matching vulnerabilities, including those disclosed before publication or deployment. |

These counts can overlap; do not add them together. Missing evidence is different from zero known matches. A match is not proof an exploit is reachable or that a compromise has occurred.

## New Open Source CVE Exposure

Open **Open Source CVE Exposure** from Organization Details, or follow the project-level exposure link. Use scope and time filters to investigate exposure of published software in the public catalog, My Software or a product. The two headline counts since latest publication and latest deployment use data through today, independent of the historical reporting period. Deployment metrics are hidden in Discover Software; no tracked deployments are shown as unavailable.

Historical analysis includes projects monitored, releases analyzed, releases impacted, median time to first CVE, high and critical CVEs, disclosure frequency and dependency exposure (when evidence permits). The report uses two populations: disclosures within the reporting period against previously published releases, and releases published during the period for time-to-first-CVE analysis. Alias IDs are deduplicated. Missing publication dates or SBOMs exclude releases from analysis; missing direct/transitive or fix-date evidence can yield N/A. See the report methodology for definitions and limitations.

## Published Releases and Deployments

Open from a monitored organization or product. Group by release or, with deployment data, by endpoint. Review version and vulnerability details, not just the latest published version. Published-only software is not necessarily deployed.

## Post-Deployment CVE Exposure

This report is available for organization or product scopes with deployment mappings. It excludes published versions not recorded as deployed.

- **Unique Critical & High Deployed:** deduplicated high and critical vulnerabilities on deployed components, including findings disclosed before deployment.
- **Endpoints with Critical or High:** endpoints with at least one such finding.
- **Change vs Previous Release:** net difference in high and critical findings between deployed versions and their preceding releases, not proof of newly exploited vulnerabilities.
- **Stale Endpoints:** endpoints without a valid sync date or with a sync older than seven days; check recorded evidence before relying on the data.
- Inspect findings grouped by endpoint and compare releases to prioritize remediation.

## CVE Metrics

Use **CVE Metrics** to review remediation timing, severity, backlog and SLA measurements. See [Read CVE Metrics](../read-your-dashboard/).

Verify a fix by comparing the updated release's SBOM and actual mapped deployment with the vulnerable version. An available upstream fix is not proof it has been deployed.
