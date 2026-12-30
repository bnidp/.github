# .github

Organization profile (`profile/README.md`), community health files, the shared Renovate preset and
the reusable workflows of the `bnidp` organization.

## Reusable workflows

Called with `workflow_call`, pinned by commit SHA in the caller (Renovate bumps the pin). Their
identity is part of the cosign certificate that Kyverno checks, so release logic cannot be changed
from an app repository.

| Workflow | Caller | Does |
|---|---|---|
| `app-ci.yaml` | app pull request and `main` | `mise run lint`, `mise run test`, a render of every `deploy/values-<env>.yaml` with `platform/charts/app`, `mise run conformance` |
| `rust-ci.yaml` | the same, for repositories without the task `conformance` | the same without conformance |
| `app-release.yaml` | app tag `v*`, or `<app>-v*` where apps share a repository | build amd64 and arm64 with SBOM and provenance, scan, cosign sign, attest the scan, then tag |
| `app-preview.yaml` | app pull request labelled `preview`, or `preview-<app>`, same repository only | build, sign, tag `pr-<n>-<head sha>` |
| `lint-workflows.yaml` | every repository | actionlint and zizmor |

None of them knows a language: that is in the caller's `mise.toml` and `Containerfile`. A template for
another language needs nothing here except its package manager and version groups in the Renovate preset.

`app-release.yaml` is accepted by the cluster at listed commits only (`policies/image-signatures.yaml` in
`platform`). Before a repository calls it at a new commit, that commit has to be in the list, also when
the file itself did not change.

### Several apps in one repository

`app-ci` and `app-preview` take the input `path`, the folder of one app, such as `apps/orders`: its name is the
name of the app, and it has everything a repository of its own would have at its root, `mise.toml` and
`Containerfile` included. The caller runs them once per app, for the apps a change concerns.

`app-release` takes no input. The tag `orders-v1.2.0` names the app, the catalog of `platform` says in which
folder of which repository it is, and any other repository is refused.

### Release order

`app-release.yaml` pushes the image by digest without a tag, scans both platforms (a critical
vulnerability with a fix stops the job), signs the digest with cosign keyless, attests the scan,
verifies both, and only then runs `docker buildx imagetools create --tag v<semver>`. Kargo watches
tags, so it cannot see a version that was not scanned and signed. Nothing writes to `gitops`.

The signature identity is
`https://github.com/bnidp/.github/.github/workflows/app-release.yaml@<ref>` with issuer
`https://token.actions.githubusercontent.com`; `<ref>` is what the caller pins.

### What a caller needs

- `permissions` on the calling job as stated in the header of each workflow.
- `mise.toml` with the tools the workflow uses: `app-ci` needs what `mise run lint` and
  `mise run test` need, plus `helm`, `yq` and `jq`; `lint-workflows` needs `actionlint` and `zizmor`.
- A `Containerfile` at the root, or in the folder of the app (release, preview).

## Renovate preset

`default.json`; a repository extends it with `local>bnidp/.github`. It enables the mise, cargo,
Go, npm, Helm, Flux, GitHub Actions and Dockerfile managers, pins digests, applies a three day soak
(none for the org's own workflows), and automerges patch and digest updates only.

## Development

`mise install`, `lefthook install`, then `mise run lint`.
