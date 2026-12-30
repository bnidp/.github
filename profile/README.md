# bnidp

A small internal developer platform on a local Kubernetes cluster. A product team fills in a form and gets a
repository, a pipeline and three environments; the platform builds, scans, signs, deploys and backs up its apps.
Everything here is public and built to be read.

## How an app gets to production

1. **Ask.** An [onboarding issue](https://github.com/bnidp/platform/issues/new/choose) creates the team, its access
   and a repository from a template. Nobody runs a command.
2. **Try.** The label `preview` on a pull request deploys it under an address of its own.
3. **Release.** Merging the release pull request builds the image, scans it and signs it. Staging follows by itself.
4. **Promote.** Production needs the approval of the owning team. Traffic moves in steps of 20, 50 and 100 %, and goes
   back by itself when errors rise.

## Ready for production?

Platform and templates are measured against LearnKube's
[Kubernetes production readiness checklist](https://learnkube.com/production-best-practices) of 40 items.
[Where each item stands](https://github.com/bnidp/platform/blob/main/docs/production-readiness.md): what does it, what
proves it, and what is still missing.

## Repositories

| Repository | What it is |
|---|---|
| [`platform`](https://github.com/bnidp/platform) | The cluster, its components and policies, the Helm chart of all apps, and the catalog of teams |
| [`gitops`](https://github.com/bnidp/gitops) | Which version of every app runs where: one small file per app and environment, written by Kargo |
| [`.github`](https://github.com/bnidp/.github) | Shared build and release workflows, Renovate settings and this page |
| [`dotnet-app-template`](https://github.com/bnidp/dotnet-app-template), [`go-app-template`](https://github.com/bnidp/go-app-template), [`java-app-template`](https://github.com/bnidp/java-app-template), [`node-app-template`](https://github.com/bnidp/node-app-template), [`python-app-template`](https://github.com/bnidp/python-app-template), [`rust-app-template`](https://github.com/bnidp/rust-app-template) | Where new apps start: a service, its `deploy/` values, tests, a hardened image and CI. [What each one costs](https://github.com/bnidp/platform/blob/main/docs/template-benchmark.md) |
| [`demo-apps`](https://github.com/bnidp/demo-apps) | Six small apps of two teams, one per language: calls between apps and teams, a database, secrets, autoscaling, a worker |

## What it is made of

| For | Used |
|---|---|
| Cluster and network | kind, Cilium, Envoy Gateway, cert-manager |
| Deployment | Flux for the platform; Argo CD, Argo Rollouts and Kargo for the apps |
| Self-service | GitHub issue forms, Crossplane |
| Sign-in and secrets | Kanidm, OpenBao, External Secrets |
| Supply chain | cosign, Grype, Kyverno, Renovate |
| Data and metrics | CloudNativePG with backups, VictoriaMetrics |

## Rules it keeps

- **Pull only.** CI holds no cluster credentials. The cluster fetches what is signed and approved in git.
- **Signed or refused.** Staging and production start only images that our release workflow signed.
- **Pinned.** Actions by commit, images by digest, charts by version. Renovate proposes every update.
- **Closed by default.** An app reaches only what it declares, and a team sees only its own apps.

[Contracts](https://github.com/bnidp/platform/blob/main/docs/contracts.md) explain the decisions. See
[CONTRIBUTING](https://github.com/bnidp/.github/blob/main/CONTRIBUTING.md) to contribute and
[SECURITY](https://github.com/bnidp/.github/blob/main/SECURITY.md) to report a vulnerability.
