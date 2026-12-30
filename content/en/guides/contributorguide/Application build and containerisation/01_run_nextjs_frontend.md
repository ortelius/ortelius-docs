---
title: "Running the Next.js Frontend Locally"
linkTitle: "Running the Next.js Frontend Locally"
weight: 3
description: >
  Steps required to run the frontend Next.js application on your local machine
---

Use Node.js 24 (the version used by the production Dockerfile), npm and Git. Clone the [frontend repository](https://github.com/ortelius/frontend).

```bash
git clone https://github.com/ortelius/frontend.git
cd frontend
npm ci
npm run dev
```

Open http://localhost:4000. Start the backend separately on port 3000. The frontend's `/config` route reads runtime environment variables; its local defaults work for these ports. To override, set these before starting:

```bash
export RUNTIME_GRAPHQL_ENDPOINT=http://localhost:3000/api/v1/graphql
export RUNTIME_REST_ENDPOINT=http://localhost:3000/api/v1
```

The URLs must be reachable from the browser. Use a consistent hostname and configure backend cross-origin/session settings for local development. For production run `npm run build` then `npm start` (port 8080). The repository does not define an npm test script; validate the relevant UI flows manually and follow the repository's current Next.js development guidance in AGENTS.md.
