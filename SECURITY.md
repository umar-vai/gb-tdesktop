# Security policy

GB Community is experimental. No production security assurance or guaranteed patch window is implied. Current security review targets the gb branch; no supported signed public release has been verified in this repository.

## Reporting

For suspected GB-specific vulnerabilities, use GitHub's private vulnerability reporting on [Security](https://github.com/umar-vai/gb-tdesktop/security) if enabled. If unavailable, contact [@umar-vai](https://github.com/umar-vai) through a private channel listed on the maintainer's profile and request a secure reporting channel. Do not disclose exploitable details in public issues or PRs. For Telegram protocol or upstream-only defects, use Telegram's official reporting process.

Include affected commit or version, platform, a minimal synthetic reproduction, potential impact, and any suggested mitigation. Redact all secrets and personal information. Coordinate disclosure with the maintainer. Do not access other people's accounts or data, or test production infrastructure without authorization.

## Areas requiring review

- Browser extension has broad host and cookie permissions; review and minimize permissions and ensure only user-authorized data is transferred.
- Feed tokens and transfer invitations are sensitive; avoid logging or sharing them. Verify storage protection, expiration, and revocation.
- Review local daemon authentication, network boundaries, and firewall changes.
- Verify updater signing, trusted keys, hashes, rollback and release provenance before distribution.
- Preserve user consent, Telegram API terms and upstream security updates.

Only report verified outcomes; do not interpret this policy as a security audit or a claim that these controls are already complete.
