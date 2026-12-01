# Measuring OpenSSF Criticality Score

OpenSSF Criticality Score estimates ecosystem importance on a 0–1 scale. It is not the OpenSSF Scorecard security rating. The [official tool](https://github.com/ossf/criticality_score) uses repository age, activity, contributors, organizations, issues, releases and dependent signals. Its default original_pike configuration is required for a comparable result.

## Baseline (2026-12-01 UTC)

GitHub REST audit: repository created 2026-11-26, public GPL-3.0 fork, default branch dev, GB branch gb; zero stars/forks, no GitHub releases, Issues and Discussions disabled, no merged PRs found in the previous 12 months. The GB branch had six feature commits attributable to @umar-vai beyond the merge base. Inherited Telegram Desktop commits/contributors are not GB-origin evidence. Downstream dependency and organization counts are unverified.

**Official score: not measured.** No numerical result is claimed. GitHub API data alone is insufficient to reconstruct all official signals. The OpenSSF public dataset is stale relative to this repository's creation; run the current tool locally with authorized access.

## Reproduce on a network-connected machine

Install Go and the GitHub CLI. Authenticate GitHub CLI with an authorized account. Do not paste tokens into a chat, documentation, commit, or shell history.

```sh
go install github.com/ossf/criticality_score/v2/cmd/criticality_score@latest
export GITHUB_AUTH_TOKEN="$(gh auth token)"
export GITHUB_TOKEN="$GITHUB_AUTH_TOKEN"
"$(go env GOPATH)/bin/criticality_score" -depsdev-disable -format json https://github.com/umar-vai/gb-tdesktop > gb-criticality.json
unset GITHUB_AUTH_TOKEN GITHUB_TOKEN
go version -m "$(go env GOPATH)/bin/criticality_score"
```

Use the current upstream tool documentation if flags change. Inspect the exit status and JSON for errors and missing signals; do not interpret a partial run as a valid result. Preserve the date, tool version, repository URL, configuration, raw output and any disabled data sources. The optional deps.dev lookup is disabled in this example, so disclose that limitation. Never upload authentication material.

## Interpretation

Read default_score, not a customized score. Because this is a fork and the default branch is upstream-oriented, inherited commit history can distort results. Report the official raw result alongside GB-specific work and independent adoption evidence. Do not treat the upstream project's score as GB's score.

Anthropic's [OSS terms](https://www.anthropic.com/claude-for-oss-terms) list 0.4 as one maintainer-track threshold, subject to general eligibility, substantive activity and discretionary review. A nominal threshold is not approval. Never fabricate metrics or imply downstream adoption without evidence.
