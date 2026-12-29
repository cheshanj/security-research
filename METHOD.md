# How I document security research

[Back to the findings](README.md)

## From a report to a public case study

1. **Establish permission.** Check the project’s reporting route, scope, exclusions and testing rules. Use an authorized environment and controlled data. Access to source code alone gives no permission to test a hosted service.
2. **State the security expectation.** Describe who owns the resource, what the application should allow and which result would change the conclusion.
3. **Separate observations from inferences.** Keep the version, configuration and expected behavior alongside the observed result. Record a normal case and a negative control where possible. Limit claims to the demonstrated impact.
4. **Report privately.** Use the maintainer’s designated channel, follow disclosure and attribution rules, and describe material assistance when required. Keep private correspondence, credentials and third-party data out of the portfolio.
5. **Check the public record.** Link to the advisory, vendor credit, fix and release where available. Update the affected case when a vendor changes its guidance.

## What the evidence supports

| Record | What it establishes |
| --- | --- |
| Vendor acknowledgement or advisory credit | Who the publisher credited and in what role |
| CVE record | The public identifier, description and publication date |
| Merged pull request | A change entered a particular source branch |
| Release record or vendor fixed-version table | The version the publisher identifies as containing the fix |

The cases summarize public disclosures. The regression checks describe how I would evaluate the documented security expectation. They do not claim independent retesting of patched releases. No dates from private exchanges are included.

## Attribution

Researcher and reporter: **Cheshan Panawaththe Widanelage** ([cheshanj](https://github.com/cheshanj)). AI assisted with organizing these summaries and checking public references. The original publishers are the authority for affected versions, credits and remediation guidance.
