# Contributing

These rules apply to every repository of the Danaco Official organization that has no `CONTRIBUTING.md` of its own.

## Changes

1. A change reaches the protected branches `main` and `release-*` only by a pull request from a short-lived work branch. Work branches (`fix/…`, `feat/…`, `docs/…` and other names) are unprotected.
2. The pull request passes the continuous integration checks of the repository and code review.
3. One pull request covers one matter; its description states the goal, the approach and how the change was verified.

## Commits

- Messages follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/): `<type>(<scope>): <description>`, types `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Every commit carries the [Developer Certificate of Origin 1.1](https://developercertificate.org/) sign-off: `git commit -s` adds the line `Signed-off-by: Full Name <e-mail>`. The organization requires it also for changes made in the browser.
- Commits on protected branches are cryptographically signed (OpenPGP or SSH).

## Versions

Releases are numbered according to [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) and signed.

## Security

Vulnerabilities are reported according to [SECURITY.md](SECURITY.md), never in a public issue.
