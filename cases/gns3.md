# GNS3 server · Keeping project permissions consistent

[All cases](../README.md) · Authorization · [GHSA-9xcg-55jp-q5w4](https://github.com/GNS3/gns3-server/security/advisories/GHSA-9xcg-55jp-q5w4)

**A user’s access to project resources should be consistent across the server.** The public advisory describes deprecated compute forwarding handlers that could bypass project-level role checks. The server could accept an operation outside the authenticated user’s project permissions.

## Public timeline

| Date | Event |
| --- | --- |
| 16 Dec 2026 | Maintainers merged [PR #3324](https://github.com/GNS3/gns3-server/pull/3324) into the 3.1 branch, removing the deprecated handlers. |
| 21 Dec 2026 | The [advisory](https://github.com/GNS3/gns3-server/security/advisories/GHSA-9xcg-55jp-q5w4) named **cheshanj** as reporter and listed **3.0.6** and **3.1.0a7** as affected. |

## Why the release distinction matters

Removing an obsolete interface reduces the number of places where project permissions must be enforced. The advisory listed **no patched version** at the time of review. The merge establishes a source change on 3.1. It does not establish a released fix for either listed build.

## What I would verify

A maintainer’s regression suite should establish that the retired interface is absent, permitted project operations still work and users without project access remain denied. For deployment decisions, I would require release evidence for the specific version in use.
