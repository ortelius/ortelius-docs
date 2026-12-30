---
title: "Developer Tool Setup"
linkTitle: "Developer Tool Setup"
weight: 10
description: >
  Tools, Tips and Tricks for Developers.
---

## Developer Tools

The following tools are needed to contribute to Ortelius code or documentation.

### Editors

[Visual Studio Code](https://code.visualstudio.com/) is the recommended editor. Install the following extensions:

- **Go** — Go Team at Google (`golang.go`)
- **ESLint** — Microsoft (`dbaeumer.vscode-eslint`)
- **Prettier** — Prettier (`esbenp.prettier-vscode`)
- **Markdown Preview Enhanced** — Yiyi Wang
- **markdownlint** — David Anderson
- **Docker** — Microsoft
- **YAML** — Red Hat

### Backend Development (Go)

The backend lives at [ortelius/backend](https://github.com/ortelius/backend) and is written in Go.

- [Install Go](https://go.dev/dl/) (use the version in backend/go.mod; 1.26.10 at the reviewed commit)
- Install the [Go extension for VS Code](https://marketplace.visualstudio.com/items?itemName=golang.Go)
- Install dependencies: `go mod download`
- Run locally: `go run .`
- Run tests: `go test ./...`

### Frontend Development (Node.js / Next.js)

The frontend lives at [ortelius/frontend](https://github.com/ortelius/frontend) and is built with Node.js and Next.js.

- [Install Node.js](https://nodejs.org/) (Node 24 used by the frontend Dockerfile)
- Install dependencies: `npm ci`
- Run dev server: `npm run dev` — available at `http://localhost:4000`
- Build for production: `npm run build`

### Testing Environment

To set up a local runtime test environment you will need:

- [Docker](https://docs.docker.com/get-docker/)
- [Helm](https://helm.sh/docs/intro/install/)

**Local ArangoDB database:**

1. Pull and run ArangoDB:

   ```
   
   docker run --rm -e ARANGO_ROOT_PASSWORD=local-dev-password -p 127.0.0.1:8529:8529 arangodb:3.12
   ```

The database will be accessible at `http://localhost:8529`:


- Database: `ortelius`

### Database Tools

- [ArangoDB](https://www.arangodb.com/download/) — graph and multi-model database used by Ortelius
- [ArangoDB Web UI](http://localhost:8529) — built-in browser UI, available once the container is running
- [arangosh](https://www.arangodb.com/docs/stable/programs-arangosh.html) — ArangoDB command-line shell

### Git

To submit issues and manage pull requests:
- [Git GUI clients](https://git-scm.com/downloads/guis/)

Getting started with a Pull Request can be tricky. Check out the [PR Cheat Sheet](https://docs.ortelius.io/guides/contributorguide/pull-request-cheat-sheet/) before starting any changes, since a proper setup will make the merge much easier.

### Communication

- [Discord Channel](https://discord.gg/ZtXU74x)
