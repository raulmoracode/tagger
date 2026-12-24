# Security Policy

## Scope

Tagger is a public hardware design repository containing KiCad 10 project files,
fabrication outputs, an interactive BOM, images and documentation. There is no firmware,
software service or deployed infrastructure.

Security reports for this repository are relevant for issues such as:

- accidentally committed secrets, tokens or personal data;
- malicious or unsafe instructions/links in documentation or scripts;
- supply-chain risks in repository tooling or generated artifacts.

Hardware design-quality issues — for example, schematic or layout ERC/DRC violations,
component choices or antenna tuning — are normal engineering defects. Report them through
the public issue tracker using the project's issue workflow instead of this policy.

The NFC tag's contents are intentionally readable and writable over NFC by design: it is
a business-card link, not a secret store. Do not put credentials or private data in the
tag's NDEF memory, and treat cloning/readability of the badge payload as expected
behavior rather than a vulnerability.

## Supported versions

This repository has no tagged releases. The current `master` branch — the `tagger v1`
design baseline (commit `6e45f6d`, 2026-08-11) plus the OpenCode configuration commit — is
the only supported version. Older snapshots, forks and backup archives are not supported.

## Reporting a vulnerability

**Do not open a public issue, pull request, discussion or comment that describes an
unfixed vulnerability or includes exploit details, secrets or personal data.**

GitHub Private Vulnerability Reporting is currently **disabled** on
`raulmoracode/tagger` (`{"enabled": false}` at the time of writing).

To report privately:

1. Contact the maintainer [@raulmoracode](https://github.com/raulmoracode) through GitHub
   — for example, open a minimal public issue that contains no vulnerability details and
   ask for a private channel — or use a private contact method listed at
   [raulmoracode.com](https://raulmoracode.com).
2. Share the details once a private channel is arranged.

Please include:

- the affected file(s), commit and board revision/snapshot;
- a reproduction or concrete example (redact secrets and personal data);
- observed versus expected behavior;
- potential impact and any suggested remediation.

## Disclosure and response

This is a personal hardware project; there is no guaranteed response time or SLA. Please
allow the maintainer to assess and coordinate a fix before publishing details. Do not
include exploit details, credentials or personal data in public issues or pull requests.

TODO(owner): enable GitHub Private Vulnerability Reporting for this repository and
replace the manual contact step above with the private advisory link.
