# Proposed AWX controller pin

Resolved `2026-12-21T17:24:19Z` from `devel` on `ansible/awx`. The image tag `devel` is only
how the digest is looked up. Clusters pull `ghcr.io/ansible/awx@sha256:b369509b4e3be4871b018b0e8dcf3c058d1d3f498739d005ee69cfff903fd0cb`.

**Review before merge.** Merging updates the defaults the next operator release
ships. This pull request does not tag an operator release.

Stable and semver upstream tags are not used.

## Pin

| | Previous | Proposed |
|---|---|---|
| Commit | `789be8f12298` | `007e21f7c044` |
| Digest | `sha256:9ddbb491b150e33dafcd3fcd1ba31e7753743c0f9c85e545758cf728c53fda1e` | `sha256:b369509b4e3be4871b018b0e8dcf3c058d1d3f498739d005ee69cfff903fd0cb` |
| Pull | `ghcr.io/ansible/awx@sha256:9ddbb491b150e33dafcd3fcd1ba31e7753743c0f9c85e545758cf728c53fda1e` | `ghcr.io/ansible/awx@sha256:b369509b4e3be4871b018b0e8dcf3c058d1d3f498739d005ee69cfff903fd0cb` |

## Upstream changes

### `awx` (`devel`)

`789be8f12298` → `007e21f7c044` — 11 commits. [compare](https://github.com/ansible/awx/compare/789be8f122982ebfe127a665bfc144cddaba72a0...007e21f7c044206716b88dc561dda0871a604a71)

- [`997638799f11`](https://github.com/ansible/awx/commit/997638799f1111670c5478f582ecc206199d98ae) 2026-12-15 AAP-20982 Remove dead ANSIBLE_BASE_ROLE_SYSTEM_ACTIVATED code (code-only split of #16419) (#16866)
- [`667db33dfa88`](https://github.com/ansible/awx/commit/667db33dfa88afd0d51c0b51e64542b427ddd479) 2026-12-15 Run AWX unit tests on DAB's conflict-faithful SQLite backend (#16865)(AAP-104360)
- [`cdba7edc5d4e`](https://github.com/ansible/awx/commit/cdba7edc5d4ebf5025cb85787b2aa2eb5fa3fbd8) 2026-12-15 fix(rbac): add can_copy to CredentialAccess for org credentials (#16626)
- [`596e983eef1d`](https://github.com/ansible/awx/commit/596e983eef1da40090d06f9066a502aa54803b7e) 2026-12-16 Stream stdout downloads from an unnamed temp file; drop the stdout purge (#16875)
- [`bb73020f27eb`](https://github.com/ansible/awx/commit/bb73020f27eb278ff38ec64170855a0b28cd5471) 2026-12-16 [AAP-98734] Stream job stdout through a portable query instead of COPY (#16861)
- [`33c428a52826`](https://github.com/ansible/awx/commit/33c428a52826fe7a9197e3aa799e6ee8454ed3db) 2026-12-17 [AAP-98734] Use KeyTransform chains for scalar SmartFilter JSON paths (#16846)
- [`3c8125db0101`](https://github.com/ansible/awx/commit/3c8125db0101f1a1c3ab25f0aa72f459a67e9f84) 2026-12-17 ci: consume ansible/actions workflows via api-contract-stable tag (#16860)
- [`7a76180e30de`](https://github.com/ansible/awx/commit/7a76180e30dea9417bc0107db96274b63f1e0a11) 2026-12-17 [AAP-98734] wsrelay on the Service Broker + mssql CI job (#16854)
- [`081613a104cd`](https://github.com/ansible/awx/commit/081613a104cd3cb6b874e149e7e2055d57876164) 2026-12-18 [AAP-98734] Enable SQL Server backend deployments (#16871)
- [`b07d43ce65ea`](https://github.com/ansible/awx/commit/b07d43ce65eaa8f63bba87a34a139be70936e0eb) 2026-12-18 AAP-106090: Follow symlinks when hashing requirements files (#16869)
- [`007e21f7c044`](https://github.com/ansible/awx/commit/007e21f7c044206716b88dc561dda0871a604a71) 2026-12-19 Check credential user/team owner fields in the create serializer, not CredentialAccess (#16877)
