# Proposed AWX controller pin

Resolved `2026-12-28T18:19:16Z` from `devel` on `ansible/awx`. The image tag `devel` is only
how the digest is looked up. Clusters pull `ghcr.io/ansible/awx@sha256:5c3ee72acd6e17e7cbd154343b3c404f8b8b1e4d9d97a9a49cdc58609f8124f5`.

**Review before merge.** Merging updates the defaults the next operator release
ships. This pull request does not tag an operator release.

Stable and semver upstream tags are not used.

## Pin

| | Previous | Proposed |
|---|---|---|
| Commit | `007e21f7c044` | `9d722a724161` |
| Digest | `sha256:b369509b4e3be4871b018b0e8dcf3c058d1d3f498739d005ee69cfff903fd0cb` | `sha256:5c3ee72acd6e17e7cbd154343b3c404f8b8b1e4d9d97a9a49cdc58609f8124f5` |
| Pull | `ghcr.io/ansible/awx@sha256:b369509b4e3be4871b018b0e8dcf3c058d1d3f498739d005ee69cfff903fd0cb` | `ghcr.io/ansible/awx@sha256:5c3ee72acd6e17e7cbd154343b3c404f8b8b1e4d9d97a9a49cdc58609f8124f5` |

## Upstream changes

### `awx` (`devel`)

`007e21f7c044` → `9d722a724161` — 1 commits. [compare](https://github.com/ansible/awx/compare/007e21f7c044206716b88dc561dda0871a604a71...9d722a724161179ff43af6e0809ff477d1a064b3)

- [`9d722a724161`](https://github.com/ansible/awx/commit/9d722a724161179ff43af6e0809ff477d1a064b3) 2026-12-24 Enforce use_role checks on webhook_credential and instance group credential (#16885)
