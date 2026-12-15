# Proposed AWX controller pin

Resolved `2026-12-15T04:15:00Z` from `devel` on `ansible/awx`. The image tag `devel` is only
how the digest is looked up. Clusters pull `ghcr.io/ansible/awx@sha256:9ddbb491b150e33dafcd3fcd1ba31e7753743c0f9c85e545758cf728c53fda1e`.

**Review before merge.** Merging updates the defaults the next operator release
ships. This pull request does not tag an operator release.

Stable and semver upstream tags are not used.

## Pin

| | Previous | Proposed |
|---|---|---|
| Commit | `18e0be1ab2cf` | `789be8f12298` |
| Digest | `sha256:9a3e921eb4fac041f110d153b34ffc9e35da0a698dae2abf5fd2b687cae3b6e0` | `sha256:9ddbb491b150e33dafcd3fcd1ba31e7753743c0f9c85e545758cf728c53fda1e` |
| Pull | `ghcr.io/ansible/awx@sha256:9a3e921eb4fac041f110d153b34ffc9e35da0a698dae2abf5fd2b687cae3b6e0` | `ghcr.io/ansible/awx@sha256:9ddbb491b150e33dafcd3fcd1ba31e7753743c0f9c85e545758cf728c53fda1e` |

## Upstream changes

### `awx` (`devel`)

`18e0be1ab2cf` → `789be8f12298` — 5 commits. [compare](https://github.com/ansible/awx/compare/18e0be1ab2cf026ed06fb39c052074865a7d0e99...789be8f122982ebfe127a665bfc144cddaba72a0)

- [`bb4130f6f564`](https://github.com/ansible/awx/commit/bb4130f6f56461a9b8bf53ac78cf55c3b9129a65) 2026-12-08 Update changelog fragment workflow pins for actions#177 (#16851)
- [`d6fa7686d56b`](https://github.com/ansible/awx/commit/d6fa7686d56b3d7da094970d98b5874948dbc6a8) 2026-12-10 Update quay.io/aap-ci/tekton-catalog/pipeline/test/aap-api-tests:0.1 Docker digest to 27d0417 (#16662)
- [`3ff5f021d9fe`](https://github.com/ansible/awx/commit/3ff5f021d9fe6f96cc354f7cd6a1e1216325cb4d) 2026-12-10 [Devel] [AAP-103936] Added new fragment for new deprecations (#16820)
- [`c38c2f7e063a`](https://github.com/ansible/awx/commit/c38c2f7e063adab708a7401495719b98b71be747) 2026-12-10 [AAP-98734] Dispatch transport on the SQL Server Service Broker (#16842)
- [`789be8f12298`](https://github.com/ansible/awx/commit/789be8f122982ebfe127a665bfc144cddaba72a0) 2026-12-14 Fix the Sonar CI security findings in the workflow files (#16856)
