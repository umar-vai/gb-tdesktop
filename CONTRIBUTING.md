# Contributing to GB Community

GB Community is an early-stage fork maintained by [@umar-vai](https://github.com/umar-vai). The development target is the **gb** branch, not the upstream-oriented dev branch.

## Propose a change

- Search existing pull requests and reports first. If Issues is enabled, use the GB tracker; until then, contact the maintainer via the contact options on the GitHub profile or open a focused PR with the problem and proposed fix.
- For upstream-only bugs, reproduce against upstream and follow the upstream project's reporting and contribution rules.
- For vulnerabilities or sensitive data, follow [SECURITY.md](SECURITY.md) instead of posting publicly.
- Fork this repository, create a branch from gb, initialize the submodules, and follow the platform build guide in [README.md](README.md).
- Keep changes focused; include reproduction steps, before/after behavior, tested platform, exact commands and actual test results. Clearly state tests not run.
- Open a PR targeting gb. Explain tradeoffs, upstream origin if applicable, and any security, privacy or license implications.

## Review requirements

Follow existing C++/Qt style and the source atlas in Telegram/SourceFiles/AGENTS.md. Preserve upstream attribution and GPL-compatible licensing; do not copy third-party code without verifying its terms. Never commit credentials, private chats, session files, cookies, transfer tokens or signing keys. Use synthetic test fixtures and authorized content.

AI-assisted contributions are welcome only when the submitter has reviewed, understood, tested and taken responsibility for the change; disclose material AI assistance in the PR. Avoid automated submissions, trivial duplicate changes, or activity solely to inflate metrics. Reviewers may request changes or decline submissions. A PR is not a promise of acceptance.

## Useful starting points

- Reproduce downloader pause/resume and duplicate filename handling using owned test files.
- Test the transfer UI with a compatible daemon on an authorized local network.
- Check feed sign-in failure and sign-out behavior with synthetic accounts.
- Audit browser extension permissions and minimize collection.
- Improve keyboard navigation, labels and build reproducibility.

See [roadmap](docs/gb-roadmap.md), [architecture](docs/gb-architecture.md) and [code of conduct](CODE_OF_CONDUCT.md).
