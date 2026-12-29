# Contributing

These rules apply to every repository of the organization that has no `CONTRIBUTING.md` of its own.

- Tools come from `mise.toml` (`mise install`); do not install toolchains globally. Hooks come from
  `lefthook.yml` (`lefthook install`). Run `mise run lint` and `mise run test` where they exist.
- Open a pull request against `main`; direct pushes are blocked. Keep it to one concern. Use
  Conventional Commits (`feat:`, `fix:`, `ci:` ...): versions and changelogs are derived from them.
  Commit messages say why, not what.
- Pin every GitHub Action by full commit SHA with a version comment; Renovate keeps the pins fresh.
  Pass values to `run:` steps through `env:`, never with `${{ }}`.
- Never commit a secret, a personal e-mail address or a private hostname: the repositories are
  public.
- For a vulnerability, follow [SECURITY.md](SECURITY.md) instead of opening an issue.
