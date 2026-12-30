---
title: "Verify Your Data"
linkTitle: "Verify Your Data"
weight: 90
type: guides
description: >
  Confirm your onboarded repositories are showing up correctly.
aliases:
  - /guides/userguide/data-validation/
---

1. Open **My Software** and confirm the expected organization is monitored.
2. Open its card and locate the projects and versions in the component table or **Published Releases and Deployments**.
3. Open a release to confirm that a usable SBOM and package identities are present.
4. If deployed, confirm the expected version and endpoint appear under the deployment view. Compare the recorded time with your actual deployment evidence.
5. Review the release vulnerability details and exposure summaries.

No deployment mappings is normal for published software that is not deployed. No vulnerability matches may mean an empty or missing SBOM, unsupported identities, delayed ingestion, or genuinely no known matching CVEs. Do not treat missing evidence as proof of safety.

Next: [Attach or Discover SBOMs](../attach-or-discover-sboms/).
