---
title: "Connect GitHub"
linkTitle: "Connect GitHub"
weight: 70
type: guides
description: >
  Authorize the Ortelius GitHub App so it can see your repositories.
aliases:
  - /guides/userguide/connect-your-github-repositories/
---

To import private repositories, connect the Ortelius GitHub App rather than creating a personal access token.

1. Sign in and open **Discover Software → Add Organization** to reach Welcome.
2. In **Add Private Repositories**, select **Connect to Your Private Repo**.
3. On GitHub, install or authorize the app for the appropriate account or organization. Grant access only to the repositories you want monitored.
4. Return to Ortelius. Confirm the **Connected** status and select repositories to import.

You can also connect from **Profile → GitHub Integration → Connect GitHub Account**. Use Welcome to select repositories and save mappings. To change GitHub repository access, use **Manage Access** or [GitHub installed applications](https://github.com/settings/installations).

Repository authorization is not the same as signing in with GitHub. It does not attach SBOMs, turn successful CI runs into deployments, or immediately produce vulnerability results. Continue to [Select Repositories to Watch](../select-repositories-to-watch/).
