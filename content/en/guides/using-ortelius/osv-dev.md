---
title: "Vulnerability Data from OSV.dev"
linkTitle: "OSV.dev Vulnerability Data"
weight: 5
type: guides
description: >
  What OSV.dev is, how Ortelius matches it to your SBOMs and what it can miss.
---

## What it is

[OSV.dev](https://osv.dev) is an open database of vulnerabilities in open-source packages. It is the source of the vulnerabilities Ortelius shows. The OSV loader (`osvdev-job`) brings that data into Ortelius.

## How it works

On each run, every 15 minutes by default, the loader:

1. Lists the distinct packages referenced by the SBOMs in Ortelius.
2. Asks the OSV.dev API which advisories exist for those packages.
3. Downloads only the advisories that are new or have changed.
4. Matches affected version ranges against the versions in your releases.
5. Updates release figures and, for mapped endpoints, records whether each vulnerability was disclosed before or after deployment.

A run that reaches its time budget stops, and the next run continues.

Because matching runs against stored SBOMs, **an unchanged release can gain a new vulnerability** when an advisory is published. No rebuild or rescan is needed.

## What is sent to OSV.dev

The loader sends package URLs (ecosystem and package name, without the version) to `api.osv.dev`. This includes packages found in the SBOMs of private repositories. Source code and SBOM files are not sent. Versions are compared inside Ortelius.

## What can be missed

- **No SBOM, or an empty one:** there is nothing to match. See [The Scanning Process](../scanning-process/#how-the-sbom-is-obtained).
- **Missing or malformed package URL:** the package cannot be looked up.
- **Advisories that list only Git commits:** common for C and C++. Commit ranges cannot be compared with release versions, so these are not linked.
- **Not in OSV.dev:** a vulnerability with no OSV advisory for the package does not appear.
- **Timing:** a new advisory appears after the next successful run.

Administrators can find deployment settings in [OSV.dev integration](../../integrations/osv-dev/).
