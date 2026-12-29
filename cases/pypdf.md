# pypdf · Preserving a parser’s resource limit

[All cases](../README.md) · Availability · [CVE-2026-145085](https://www.cve.org/CVERecord?id=CVE-2026-145085)

**The parser had an entry limit, yet a document could still consume excessive resources.** In certain PDFs that combine two ways of indexing objects, broad error handling could suppress the signal that the cross-reference stream had exceeded its limit.

A reader may reasonably recover from a damaged index. A resource limit has a different purpose. Once reached, the reader needs to stop that work, even when another parsing path is available.

## Public timeline

| Date | Event |
| --- | --- |
| 18 Nov 2026 | Maintainers merged [PR #4456](https://github.com/py-pdf/pypdf/pull/4456) and published [7.1.1](https://github.com/py-pdf/pypdf/releases/tag/7.1.1). The [security advisory](https://github.com/py-pdf/pypdf/security/advisories/GHSA-p3v2-r3fx-qpm6) credits **cheshanj** as reporter. |
| 4 Dec 2026 | The [CVE record](https://cveawg.mitre.org/api/cve/CVE-2026-145085) was published and also credits **cheshanj**. |

## Remediation and verification

The advisory identifies **7.1.1** as the first patched version. For a downstream application, I would verify the installed dependency in its running environment and check that ordinary documents still parse. The regression suite should distinguish recoverable formatting errors from a resource-limit decision and confirm that the latter survives error handling.

The documented impact concerns resource consumption. A downstream service’s isolation and resource controls affect the operational impact.
