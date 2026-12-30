# bnidp

![Containers with apps in six languages travel through the gates build, sign, staging and approve to production](https://raw.githubusercontent.com/bnidp/.github/main/profile/images/banner.svg)

A small internal developer platform on a local Kubernetes cluster. A product team opens a ticket and gets a
repository, a pipeline and three environments; the platform builds, scans, signs, deploys, watches and backs up its
apps. Everything here is public and built to be read.

## How an app gets to production

1. **Ask.** A [ticket in Jira](https://github.com/bnidp/platform/blob/main/docs/jira.md) creates the team, its access
   and a repository from a template, and comments on it change them. The platform team approves with a comment. Without
   Jira, forms on GitHub do the same.
2. **Try.** The label `preview` on a pull request deploys it under an address of its own.
3. **Release.** Merging the release pull request builds the image, scans it and signs it. Staging follows by itself.
4. **Promote.** Production needs the approval of the owning team. Traffic moves in steps of 20, 50 and 100 %, and goes
   back by itself when errors rise.
5. **Watch.** Each team sees the metrics, logs, vulnerabilities and cost of its own apps, in Argo CD and Grafana.
   Every alert has a section in the [runbook](https://github.com/bnidp/platform/blob/main/docs/runbook.md).

## How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bnidp/docs/main/diagrams/overview-dark.svg">
  <img alt="Two paths. A Jira ticket changes the platform repository, and Flux deploys its signed content as platform services. A product team merges to its app repository, a release makes a scanned and signed image, Kargo opens a pull request in gitops, where the team approves production, and Argo CD deploys the app to staging and production." src="https://raw.githubusercontent.com/bnidp/docs/main/diagrams/overview-light.svg">
</picture>

The [documentation](https://github.com/bnidp/docs) shows how to get a team, release an app and run the platform.

## Ready for production?

Platform and templates are measured against LearnKube's
[Kubernetes production readiness checklist](https://learnkube.com/production-best-practices) of 40 items.
[Where each item stands](https://github.com/bnidp/platform/blob/main/docs/production-readiness.md): what does it, what
proves it, and what is still missing.

## Repositories

| Repository | What it is |
|---|---|
| [`platform`](https://github.com/bnidp/platform) | The cluster, its components and policies, the Helm chart of all apps, and the catalog of teams |
| [`docs`](https://github.com/bnidp/docs) | How the platform works and how to use it, in short pages with diagrams |
| [`gitops`](https://github.com/bnidp/gitops) | Which version of every app runs where: one small file per app and environment, written by Kargo |
| [`.github`](https://github.com/bnidp/.github) | Shared build and release workflows, Renovate settings and this page |
| [`dotnet-app-template`](https://github.com/bnidp/dotnet-app-template), [`go-app-template`](https://github.com/bnidp/go-app-template), [`java-app-template`](https://github.com/bnidp/java-app-template), [`node-app-template`](https://github.com/bnidp/node-app-template), [`python-app-template`](https://github.com/bnidp/python-app-template), [`rust-app-template`](https://github.com/bnidp/rust-app-template) | Where new apps start: a service, its `deploy/` values, tests, a hardened image and CI. [What each one costs](https://github.com/bnidp/platform/blob/main/docs/template-benchmark.md) |
| [`demo-apps`](https://github.com/bnidp/demo-apps) | Six small apps of two teams, one per language: calls between apps and teams, a database, secrets, autoscaling, a worker |

## What it is made of

| For | Used |
|---|---|
| Cluster and network | kind, Cilium, Envoy Gateway, cert-manager |
| Deployment | Flux for the platform; Argo CD, Argo Rollouts and Kargo for the apps |
| Self-service | Jira or GitHub issue forms, Crossplane |
| Sign-in and secrets | Kanidm, OpenBao, External Secrets |
| Supply chain | cosign, Grype, Trivy, Kyverno, Renovate |
| Data | CloudNativePG with backups |
| Monitoring and cost | VictoriaMetrics, VictoriaLogs, Alertmanager, Grafana, OpenCost |

## Rules it keeps

- **Pull only.** CI holds no cluster credentials. The cluster fetches what is signed and approved in git.
- **Signed or refused.** Staging and production start only images that our release workflow signed.
- **Pinned.** Actions by commit, images by digest, charts by version. Renovate proposes every update.
- **Closed by default.** An app reaches only what it declares, and a team sees only its own apps.

[Contracts](https://github.com/bnidp/platform/blob/main/docs/contracts.md) explain the decisions. See
[CONTRIBUTING](https://github.com/bnidp/.github/blob/main/CONTRIBUTING.md) to contribute and
[SECURITY](https://github.com/bnidp/.github/blob/main/SECURITY.md) to report a vulnerability.
