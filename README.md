# Ortelius documentation

Ortelius is an open-source software security intelligence platform that correlates release metadata, SBOMs, vulnerability disclosures and recorded deployment mappings. Its public catalog is Discover Software; signed-in users monitor organizations in My Software and create cross-organization technology stacks in My Products.

This repository contains the Hugo/Docsy documentation at [docs.ortelius.io](https://docs.ortelius.io). Source repositories: [frontend](https://github.com/ortelius/frontend), [backend](https://github.com/ortelius/backend).

## Build locally

Install extended Hugo 0.151.2 (see netlify.toml), Go for Hugo modules, and Node.js 20 or newer.

```sh
npm ci
NODE_PATH="$PWD/node_modules" hugo server
```

Open http://localhost:1313. Before submitting changes, run `NODE_PATH="$PWD/node_modules" hugo` and check navigation and links. Source content is under `content/en/guides/`. Preserve existing page paths or aliases when updating documentation.

## Review baseline

The documentation refresh was based on frontend commit `80606de` and backend commit `0e417869`. Separate scanner and infrastructure repositories are external to that review; verify their current configuration before relying on installation details.
