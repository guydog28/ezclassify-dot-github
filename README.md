# <img src="profile/icon.svg" alt="" width="32"> EzClassify community defaults

This repository holds the organization-wide community health files for the
[EzClassify](https://github.com/ezclassify) GitHub organization. GitHub applies
them to any repository in the organization that does not carry its own copy.

| File | Purpose |
| --- | --- |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute, and the commit sign-off |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Standards for project participation |
| [SECURITY.md](SECURITY.md) | How to report a vulnerability |
| [SUPPORT.md](SUPPORT.md) | Where to get help |
| [profile/README.md](profile/README.md) | The organization page shown on github.com/ezclassify |
| [.github/ISSUE_TEMPLATE/config.yml](.github/ISSUE_TEMPLATE/config.yml) | Disables blank issues and links the central tracker |
| [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md) | Pull request checklist |

Issues for every EzClassify repository are tracked in
[ezclassify/ezclassify](https://github.com/ezclassify/ezclassify), which is also
the organization's starting point. The issue forms live there.

## Shared CI lanes

Check the repository's own `ci.yml` for its required checks. In repositories
with separate `ci` and `full` jobs, a green pull request verifies routine CI.
For release qualification, dispatch the workflow with `full=true` at the
candidate revision. Verify that the `full` job succeeded on the exact commit
and run attempt used for release.

The reusable workflows `ci-policy.yml` and `ci-result.yml` apply only when a
repository calls them. The former selects toolchain coverage. The latter
checks job outcomes against the caller's allowed skips.

`actions/install-node-dependencies` calls the repository's native admission.
Committed locks run portability and quarantine checks before `npm ci`; generated
locks delegate admission to `deps:relock`. Set `relock-installs: 'true'` only when
that native command already installs the admitted closure. Separate snapshot
restorations keep their existing identity verification and do not resolve again.
Registry configuration and read credentials stay scoped to the caller.
