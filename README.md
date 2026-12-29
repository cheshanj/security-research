<img src="assets/banner.svg" alt="Security research by Cheshan Panawaththe Widanelage" width="100%">

I work in IT systems and automation. My background in software QA shapes the questions I ask when I review a security fix. Does a session still belong to the right person? Does a parser stop when it reaches a safety limit? Does a second route enforce the same access decision?

**4 published findings** · **2 CVE records** · [Research methodology](METHOD.md) · [GitHub](https://github.com/cheshanj) · [LinkedIn](https://linkedin.com/in/cheshan-jayathilaka)

## Case studies

Each case links the public report to the vendor response and a regression check I would add. The checks are recommendations. The linked records establish the disclosure and credit.

| Case study | Security impact | Public record |
| --- | --- | --- |
| [JetBrains YouTrack](cases/youtrack.md) | A deleted account’s session could act as its replacement. | [CVE-2026-146679](https://www.cve.org/CVERecord?id=CVE-2026-146679) |
| [pypdf](cases/pypdf.md) | A parser could continue past its resource limit. | [CVE-2026-145085](https://www.cve.org/CVERecord?id=CVE-2026-145085) |
| [GNS3 server](cases/gns3.md) | A forwarding route could bypass project permissions. | [GHSA-9xcg-55jp-q5w4](https://github.com/GNS3/gns3-server/security/advisories/GHSA-9xcg-55jp-q5w4) |
| [OpenShadingLanguage](cases/openshadinglanguage.md) | A compiled shader could cause a write outside allocated memory. | [GHSA-xv29-77cj-m37v](https://github.com/AcademySoftwareFoundation/OpenShadingLanguage/security/advisories/GHSA-xv29-77cj-m37v) |

## Recognition

Microsoft lists **Cheshan Panawaththe Widanelage** in [MSRC Special Mentions](https://msrc.microsoft.com/special-mention). This is a separate acknowledgement. The four findings above each have their own public reporter credit.

JetBrains credits my full name. The three GitHub advisories credit my account, **cheshanj**.

## Reading the evidence

The timelines use public dates in UTC. A merged change, a published advisory and a downloadable release can occur on different days. Each case identifies which event the date refers to. The summaries credit the maintainers for their fixes.

[Disclosure principles and evidence standards](METHOD.md) · Public records checked 29 December 2026
