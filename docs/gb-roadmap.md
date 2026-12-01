# GB roadmap and release gates

This is a proposed maintenance roadmap, not a claim of completed features or committed delivery dates.

## Before distributing a beta

- Establish a clean build for Windows; explicitly mark other platforms experimental until tested.
- Review the upstream security fixes missing from gb and integrate relevant fixes with regression tests.
- Document transfer daemon and Feed backend source locations, licensing, deployment and compatibility; avoid claims of complete self-hosting until verified.
- Test account isolation, token handling, download pause/resume, file integrity, transfer consent, feed error paths and update integrity with synthetic data.
- Reduce extension permissions and document user consent, data handling and deletion.
- Verify distinct GB branding and own Telegram API credentials; follow Telegram API terms and GPL distribution obligations.
- Publish only tested versioned binaries with source references, dependency notices, hashes, signing status and known limitations.

## Community maintenance

- Enable an appropriate issue tracker and private vulnerability reporting after reviewing repository settings.
- Invite genuine user feedback and reviewed contributions; prioritize reproducible problems and accessibility.
- Keep changelogs limited to actual GB changes and link relevant commits.
- Track verified downstream uses, independent contributions and release adoption only when evidence exists.
- Measure OpenSSF criticality using its unmodified default configuration; see [measurement instructions](criticality.md). Improve real reliability and usefulness, not numerical activity.

## Evidence required for a release

Record branch/commit, build environment, test commands and outcomes, known limitations, artifact hashes, license and notice availability, and reviewer/maintainer approval. If any required gate fails, label the build experimental or withhold distribution.
