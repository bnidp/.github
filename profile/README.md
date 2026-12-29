# bnidp

A small internal developer platform that runs on a local Kubernetes cluster: product teams push a
tag, the platform builds, scans, signs, promotes and runs the app. Everything here is public and
built to be read.

- **GitOps, pull only.** CI builds and signs an image; nothing in CI holds cluster credentials.
  Kargo discovers the signed image, renders the app's chart into `gitops` and Argo CD syncs it.
- **Signed and scanned before it exists.** A release tag appears on an image only after the scan
  passed and the cosign signature (keyless, GitHub OIDC) was verified.
- **Pinned.** Actions by commit SHA, images by digest, charts by version; Renovate moves them.

| Repository | What it is |
|---|---|
| [`platform`](https://github.com/bnidp/platform) | Clusters, components, charts, policies and the catalog of teams and apps. |
| [`gitops`](https://github.com/bnidp/gitops) | Which version of every app runs where, one small file per environment, written by Kargo. |
| [`.github`](https://github.com/bnidp/.github) | Reusable workflows, the Renovate preset, this profile and the community health files. |
| [`rust-app-template`](https://github.com/bnidp/rust-app-template) | Template of a Rust app: service, `deploy/` values, Containerfile and CI. |

See [CONTRIBUTING](https://github.com/bnidp/.github/blob/main/CONTRIBUTING.md) to contribute and
[SECURITY](https://github.com/bnidp/.github/blob/main/SECURITY.md) to report a vulnerability.
