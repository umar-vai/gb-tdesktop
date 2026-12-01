# GB architecture and provenance

Audit baseline: 2026-12-01 UTC. GB feature branch baseline [5d9fc7b](https://github.com/umar-vai/gb-tdesktop/commit/5d9fc7b1bc34e2e586f07d86d7231135f74ad2b8). Compare [dev...gb](https://github.com/umar-vai/gb-tdesktop/compare/dev...gb). At audit time the branches diverged: six GB-authored commits ahead, 60 upstream commits behind. Merge base: 1fdd0ea143accc8b5d917e95144cfc5f73e06395. Upstream history and upstream contributors are not GB-specific contributions.

## Original work in this fork

| Commit | Change |
| --- | --- |
| [14a9286](https://github.com/umar-vai/gb-tdesktop/commit/14a92863bcd73fde22ce952b1a65ddd2550ae9f4) | Sidebar sections and Home downloader |
| [6296362](https://github.com/umar-vai/gb-tdesktop/commit/62963624e5fdcc761820b8c5482697e41171d80b) | Transfers page, same-network sending |
| [584cfba](https://github.com/umar-vai/gb-tdesktop/commit/584cfba456a16fcbe2e80e67762bf9913c63717e) | Downloader progress |
| [c13c113](https://github.com/umar-vai/gb-tdesktop/commit/c13c113284ee851cee5204aa6c1b63411ffe8b0a) | Download window, browser integration and Transfers |
| [481eb17](https://github.com/umar-vai/gb-tdesktop/commit/481eb179378a722fadec8a4e5f7d8b195605db33) | Feed client, updater and sections |
| [5d9fc7b](https://github.com/umar-vai/gb-tdesktop/commit/5d9fc7b1bc34e2e586f07d86d7231135f74ad2b8) | Feed layout, reactions and Drive |

The GitHub commit records identify @umar-vai as author; development uses AI assistance. Commit history is evidence of source changes, not independent runtime QA or adoption.

## Component boundaries

- Upstream Telegram Desktop supplies Qt/C++ infrastructure, account handling, messaging, MTProto and existing UI primitives.
- GB-specific sources live mainly in Telegram/SourceFiles/gb; integration touches dialogs, window controllers, CMake and resources.
- Downloader has local task, settings, capture and browser integration code. The Manifest V3 extension in Telegram/Resources/gb/browser_extension declares broad host and cookie permissions. Only use it for authorized downloads; privacy review is a release gate.
- Transfers UI communicates with an external p2pd engine. The daemon source and deployment were not present in the audited root tree.
- Feed API client references a separate Cloudflare Worker service, an authentication bot and R2 image storage; GB_API_URL is a local test override. The backend source is not in this desktop tree. Feed tokens are per-account sensitive data.
- Drive integration uses Telegram channel/file operations; verify permissions and avoid claims of independent or end-to-end encrypted storage.
- Updater has its own manifest verification design and beta version metadata; external signing and publish tooling must be audited independently.

## Verification

Review the exact source commit, build on clean machines, test with synthetic accounts/files and record failures as well as passes. Do not infer release status from upstream version tags. The audited branch declares GB 0.2.0; no GB release was found through the GitHub Releases API at audit time. Service source availability, current deployments, extension security, signing and complete reproducibility remain unverified.
