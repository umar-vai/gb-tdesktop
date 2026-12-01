# GB Community

GB Community is an independently maintained, experimental desktop client derived from [Telegram Desktop](https://github.com/telegramdesktop/tdesktop). It brings messaging, downloads, file transfers and a community workspace into one C++/Qt interface. It is not an official Telegram product, and is not affiliated with or endorsed by Telegram.

**Development status:** early beta source; the GB version declared in source is 0.2.0. This is not a claim of a published, signed or tested release. The active development branch is [gb](https://github.com/umar-vai/gb-tdesktop/tree/gb); the upstream-oriented dev branch is not the GB feature branch.

## GB-specific work

| Area | Source | Status |
| --- | --- | --- |
| Sidebar and workspace | [gb](Telegram/SourceFiles/gb) | Implemented in source |
| Downloader and download queue | [downloader](Telegram/SourceFiles/gb/downloader) | Implemented in source |
| Browser integration | [extension](Telegram/Resources/gb/browser_extension) | Experimental; permissions and privacy review required |
| File transfer interface | [transfers](Telegram/SourceFiles/gb/transfers) | Client integration; requires a compatible transfer engine |
| Community feed, reactions and Drive | [feed](Telegram/SourceFiles/gb/feed) | Client integration; requires compatible services and Telegram account |
| GB update client | [updates](Telegram/SourceFiles/gb/updates) | Manifest verification code; release infrastructure must be verified separately |

See [architecture and provenance](docs/gb-architecture.md) for source locations, dependencies, limitations and the distinction between upstream and GB work. Features in source are not a guarantee of runtime availability.

## Build from source

Clone the GB branch and its submodules:

```sh
git clone --recursive --branch gb https://github.com/umar-vai/gb-tdesktop.git tdesktop
cd tdesktop
git submodule update --init --recursive
```

Follow the relevant build guide for [Windows](docs/building-win.md), [Linux](docs/building-linux.md) or [macOS](docs/building-mac.md). These are adapted from upstream; a clean GB build on each platform remains to be verified. Use your own [Telegram API credentials](docs/api_credentials.md) and comply with the [Telegram API Terms](https://core.telegram.org/api/terms). Do not publish credentials or account data.

The feed service, transfer daemon, and release publication tooling referenced by the client are not bundled as source in this desktop repository. Verify their availability and licensing before claiming a complete self-hosted or reproducible distribution. No official Telegram download is a GB release. See [GB releases](https://github.com/umar-vai/gb-tdesktop/releases) for any future project-specific assets.

## Contributing

Maintainer: [@umar-vai](https://github.com/umar-vai). Contributions targeting the gb branch are welcome: reproducible bug fixes, accessibility, tests, documentation and privacy improvements. Read [CONTRIBUTING.md](CONTRIBUTING.md), [Code of Conduct](CODE_OF_CONDUCT.md) and [security reporting](SECURITY.md).

The [roadmap and release gates](docs/gb-roadmap.md) distinguish planned work from delivered features. The [criticality measurement guide](docs/criticality.md) records how to obtain a reproducible OpenSSF measurement without confusing inherited upstream activity with GB's own work.

## License and attribution

The desktop source retains the [GNU GPL v3 license](LICENSE), upstream [legal notices and OpenSSL exception](LEGAL), and third-party notices. Original Telegram Desktop authors retain their copyright; GB modifications are maintained separately. See the [original upstream README](UPSTREAM_README.md) for upstream acknowledgments and third-party dependencies. The inherited license and notices must accompany distributions. Other components and services require their own license review.
