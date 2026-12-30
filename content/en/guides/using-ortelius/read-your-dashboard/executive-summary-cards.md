---
title: "Executive Summary Cards"
linkTitle: "Executive Summary Cards"
weight: 10
type: guides
description: >
  The five headline metrics at the top of the dashboard.
---

CVE Metrics provides release and, where applicable, deployed-endpoint lifecycle measurements over the rolling reporting window.

| Card | Interpretation |
|---|---|
| Total New CVEs | New detections during the 180-day window. |
| Post-Deploy CVEs | Open findings with disclosure date later than the recorded deployment. |
| Open at Release | Net new minus fixed release findings in the rolling window, as described by the UI. |
| MTTR (Pre + Post Deploy) | Mean days to fix endpoint findings, from first introduction, for fixes in the window. |
| MTTR (Release) | Mean days from first introduction to fix in release history, regardless of deployment. |
| MTTR (Post-Deploy) | Mean days to fix post-deployment findings. |
| % Open > SLA | Share of open findings beyond the applicable target. |

The visible cards depend on whether deployment metrics are enabled. An unavailable or incomplete data source is not a clean bill of health. See [SLA Reporting Targets](/guides/configure-ortelius/configure-sla-policy/).
