# OpenShadingLanguage · Validating compiled shader data

[All cases](../README.md) · Memory safety · [GHSA-xv29-77cj-m37v](https://github.com/AcademySoftwareFoundation/OpenShadingLanguage/security/advisories/GHSA-xv29-77cj-m37v)

**The loader must keep the number of initial values within the storage reserved for them.** A malformed compiled shader file could contain more values than expected. Processing the excess could write beyond a heap allocation.

The advisory documents an out-of-bounds write and an availability impact. I make no claim of code execution or an incident in a deployed renderer.

## Public timeline

| Date | Event |
| --- | --- |
| 19 Nov 2026 | Maintainers merged [PR #2220](https://github.com/AcademySoftwareFoundation/OpenShadingLanguage/pull/2220), which rejects excess initial values during loading. |
| 4 Dec 2026 | The project published [release 1.15.9.0](https://github.com/AcademySoftwareFoundation/OpenShadingLanguage/releases/tag/v1.15.9.0). |
| 24 Dec 2026 | The [security advisory](https://github.com/AcademySoftwareFoundation/OpenShadingLanguage/security/advisories/GHSA-xv29-77cj-m37v) credited **cheshanj** as reporter and identified **1.15.9.0** and **1.16.1.0** as patched versions for their respective release lines. |

## What I would verify

A regression check should confirm that valid compiled shaders retain their expected values and invalid input is rejected cleanly. In a renderer that embeds OpenShadingLanguage, I would also verify which library version the renderer actually loads. Updating a standalone compiler does not establish that a bundled loader changed.
