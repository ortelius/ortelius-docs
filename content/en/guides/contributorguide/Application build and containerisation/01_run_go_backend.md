---
title: "Running the Go Backend Locally"
linkTitle: "Running the Go Backend Locally"
weight: 3
description: >
  Steps required to run the ortelius Go service on your local machine
---

Use the Go version specified in [backend/go.mod](https://github.com/ortelius/backend/blob/main/go.mod) (1.26.10 at the reviewed commit), Git and Docker or an existing ArangoDB instance.

```bash
git clone https://github.com/ortelius/backend.git
cd backend
go mod download
docker run --rm --name ortelius-local-db -e ARANGO_ROOT_PASSWORD=local-dev-password -p 127.0.0.1:8529:8529 arangodb:3.12
```

In a separate terminal, from backend:

```bash
export ARANGO_HOST=localhost
export ARANGO_PORT=8529
export ARANGO_USER=root
export ARANGO_PASS=local-dev-password
export MS_PORT=3000
export JWT_SECRET="$(openssl rand -hex 32)"
go run .
```

Use a local-only database. Adjust settings as needed for your environment. Configure RBAC, admin bootstrap, email and integrations using the [Architecture Guide](/guides/contributorguide/architecture-apis/core-concepts/architecture-guide/). Real user onboarding, GitHub connection and vulnerability ingestion need their own configuration.

Run `go test ./...` to test backend code; integration tests may require a configured database or other services. See [frontend setup](../01_run_nextjs_frontend/) for the browser application.
