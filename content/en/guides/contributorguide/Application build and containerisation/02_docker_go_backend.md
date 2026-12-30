---
title: "Containerising the Go Backend"
linkTitle: "Containerising the Go Backend"
weight: 4
description: >
  Steps required to build and run the ortelius in Docker
---

Build using the checked-in [backend Dockerfile](https://github.com/ortelius/backend/blob/main/Dockerfile). Start a separate ArangoDB instance first.

```bash
docker build -t ortelius-backend .
docker run --rm -p 127.0.0.1:3000:3000 --env-file backend-local.env ortelius-backend
```

Run from the backend checkout. Set `MS_PORT=3000`, `ARANGO_URL` (reachable from inside the container), `ARANGO_USER`, `ARANGO_PASS` and a unique `JWT_SECRET` in a protected local env file; do not commit it. See [Running the Go Backend Locally](../01_run_go_backend/) for prerequisites.

The existing Compose example assumes a sibling checkout named `ortelius` and references `Dockerfile.Dev` in the frontend. Adjust those paths to your actual checkout names and the actual `Dockerfile.dev` filename before using Compose, and review the networking and credential settings. For production, use the maintained Helm deployment configuration.
