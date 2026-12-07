# Proposed AWX controller pin

Resolved `2026-12-07T21:11:11Z` from `devel` on `ansible/awx`. The image tag `devel` is only
how the digest is looked up. Clusters pull `ghcr.io/ansible/awx@sha256:9a3e921eb4fac041f110d153b34ffc9e35da0a698dae2abf5fd2b687cae3b6e0`.

**Review before merge.** Merging updates the defaults the next operator release
ships. This pull request does not tag an operator release.

Stable and semver upstream tags are not used.

## Pin

| | Previous | Proposed |
|---|---|---|
| Commit | `9ebaf14fc133` | `18e0be1ab2cf` |
| Digest | `sha256:78e3db2d91ad3c2bf73771542b48b8d2282dbaccc7c203141f07343f2c9d0ac9` | `sha256:9a3e921eb4fac041f110d153b34ffc9e35da0a698dae2abf5fd2b687cae3b6e0` |
| Pull | `ghcr.io/ansible/awx@sha256:78e3db2d91ad3c2bf73771542b48b8d2282dbaccc7c203141f07343f2c9d0ac9` | `ghcr.io/ansible/awx@sha256:9a3e921eb4fac041f110d153b34ffc9e35da0a698dae2abf5fd2b687cae3b6e0` |

## Upstream changes

### `awx` (`devel`)

`9ebaf14fc133` → `18e0be1ab2cf` — 1 commits. [compare](https://github.com/ansible/awx/compare/9ebaf14fc13388034e96040c46d1ce34f9708cf6...18e0be1ab2cf026ed06fb39c052074865a7d0e99)

- [`18e0be1ab2cf`](https://github.com/ansible/awx/commit/18e0be1ab2cf026ed06fb39c052074865a7d0e99) 2026-12-07 Rename changelogs/ to api_changelog/ (#16847)
