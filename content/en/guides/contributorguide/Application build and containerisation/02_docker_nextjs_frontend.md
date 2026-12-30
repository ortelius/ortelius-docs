---
title: "Containerising the Next.js Frontend"
linkTitle: "Containerising the Next.js Frontend"
weight: 4
description: >
  Steps required to build and run the frontend in Docker
---

Build with the checked-in [frontend Dockerfile](https://github.com/ortelius/frontend/blob/main/Dockerfile), which uses Node 24 and Next.js standalone output. From the frontend checkout:

```bash
docker build -t ortelius-frontend .
docker run --rm -p 127.0.0.1:8080:8080 \
  -e RUNTIME_REST_ENDPOINT=http://localhost:3000/api/v1 \
  -e RUNTIME_GRAPHQL_ENDPOINT=http://localhost:3000/api/v1/graphql \
  ortelius-frontend
```

Open http://localhost:8080. The runtime endpoint values are returned by the frontend configuration route and need to be reachable by the browser. Run the backend separately and ensure session cookies and allowed origins are configured for your setup. For development use `npm run dev` on port 4000 or the existing `Dockerfile.dev`.
