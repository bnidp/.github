# .github

Organization profile (`profile/README.md`), community health files, the shared Renovate preset and
the reusable workflows of the `bnidp` organization.

## Reusable workflows

Called with `workflow_call`, pinned by commit SHA in the caller (Renovate bumps the pin). Their
identity is part of the cosign certificate that Kyverno checks, so release logic cannot be changed
from an app repository.

| Workflow | Caller | Does |
|---|---|---|
| `rust-ci.yaml` | app pull request and `main` | `mise run lint` (rustfmt, clippy, cargo-deny), `mise run test`, a render of every `deploy/values-<env>.yaml` with `platform/charts/app` |
| `app-release.yaml` | app tag `v*` | build amd64 and arm64 with SBOM and provenance, scan, cosign sign, attest the scan, then tag |
| `app-preview.yaml` | app pull request labelled `preview`, same repository only | build, sign, tag `pr-<n>-<head sha>` |
| `lint-workflows.yaml` | every repository | actionlint and zizmor |

Only `rust-ci.yaml` knows a language. `app-release` and `app-preview` build the `Containerfile` at
the root of the calling repository, so a template for another language needs its own `<lang>-ci.yaml`
here and nothing else.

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
- `mise.toml` with the tools the workflow uses: `rust-ci` needs what `mise run lint` and
  `mise run test` need, plus `helm`; `lint-workflows` needs `actionlint` and `zizmor`.
- A `Containerfile` at the root (release, preview).

## Renovate preset

`default.json`; a repository extends it with `local>bnidp/.github`. It enables the mise, cargo,
Helm, Flux, GitHub Actions and Dockerfile managers, pins digests, applies a three day soak
(none for the org's own workflows), and automerges patch and digest updates only.

## Development

`mise install`, `lefthook install`, then `mise run lint`.
