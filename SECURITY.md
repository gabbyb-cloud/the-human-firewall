# Security

## Supported version

V1.0 is the intended supported public release.

## Confidential reporting

GitHub Private Vulnerability Reporting is the approved reporting channel. Once enabled and verified on the official public repository, open its Security and quality tab, select Advisories and choose Report a vulnerability. If the option is unavailable, do not submit sensitive evidence publicly; wait until a confidential channel is confirmed.

Include the affected version, summary, reproduction steps using fictional data, and potential impact. Do not include credentials, personal information or confidential third-party data. Do not access other people's accounts, systems or information. This policy does not authorize testing hosting infrastructure or unrelated systems.

The maintainer will assess reports privately, prioritize by impact, verify any remediation and coordinate disclosure. Public advisories require maintainer approval. No response-time guarantee or bug bounty is offered.

## Controls and scope

The standalone game uses a hash-based Content Security Policy with default-src and connect-src set to none, no external dependencies, and a no-referrer policy. Score copying is user-initiated. The game uses fixed fictional scenarios and browser-memory state.

These controls reduce risk but do not guarantee security. Hosting configuration and browser behavior must be verified after deployment. No response-time guarantee or bug bounty is offered.
