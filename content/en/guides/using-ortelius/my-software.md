---
title: "Discover and Monitor Software"
linkTitle: "Discover and Monitor Software"
weight: 1
type: guides
description: >
  Explore the public catalog and manage your monitored organizations.
---

## Discover Software

The default experience for signed-out visitors is the public software catalog. Search and filter organizations, open their published releases, inspect SBOMs and review known vulnerabilities. Deployment-specific figures are hidden in this catalog context.

## My Software

After signing in, My Software is the central list of public and private software organizations you monitor, including organizations you own or manage. An organization groups repositories by owner; it is not necessarily a single application.

1. Select **Add Organization** to browse Discover Software.
2. Select **Start Monitoring** on an organization card to include it in My Software.
3. If the required repository is missing, use Discover Software's **Add Organization** to open the onboarding workflow and register a repository.
4. Open a monitored organization card to review its project cards and latest published versions, vulnerability summaries and mapped endpoints. Use **Rescan** on the monitored organization card menu to request a fresh scan; this queues work for the next scanner cycle, rather than running immediately.

The card action menu allows you to stop monitoring an organization. This removes it from your personal monitored list, not the global scanner or other users' lists. Private membership is managed separately.

## Suggested organizations

Open **Suggested Organizations** when available to review upstream organizations inferred from the SBOMs of software you already monitor. Suggestions summarize matched packages and their use in your software. Add relevant organizations; not every dependency can be mapped to a known repository owner.

## Next steps

Use **Add/View Products** to group the particular components a product relies on. Use **User Roles** to review access. See [Build Products](../my-products/) and [Read Exposure Reports](../exposure-reports/).
