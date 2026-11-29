# Contributing

These rules apply to every repository of the Danaco Official organization that has no `CONTRIBUTING.md` of its own.

## Branches and changes

| Branch | Content | Builds and product tests |
|---|---|---|
| `main` | the current release of the product, service or website, plus quick fixes | — |
| `release-X.Y.Z` | the next release: the topic pull requests merged for it | none on push and on pull requests into it |
| work branches (`feat/…`, `fix/…`, `docs/…` and other names) | one topic | none on push |

1. Development and daily work happen on work branches. A change reaches `release-X.Y.Z` by a topic pull request: one pull request covers one kind of change, and changes of very different kinds are not mixed in one pull request. Its description states the goal, the approach and how the change was verified.
2. The author tests locally what the change touches. Pushing to GitHub and pull requests into a release branch do not run builds or product tests.
3. Builds and product tests run when `release-X.Y.Z` is merged into `main` by a pull request, which publishes the release, and on manual dispatch of the workflow. Light checks (secrets, paths, script syntax) may run on any pull request and finish in seconds.
4. A quick fix goes from a `fix/…` branch straight to `main` by a pull request, in exceptional situations only, without the full build.
5. `main` and `release-*` are protected: changes arrive only by pull request. Local git hooks check only secrets and the history; builds and tests in hooks run only on request (`DANACO_HOOK_FULL=1`).

## Commits

- Messages follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/): `<type>(<scope>): <description>`, types `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Every commit carries the [Developer Certificate of Origin 1.1](https://developercertificate.org/) sign-off: `git commit -s` adds the line `Signed-off-by: Full Name <e-mail>`. The organization requires it also for changes made in the browser.
- Commits on protected branches are cryptographically signed (OpenPGP or SSH).

## Versions

Releases are numbered according to [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) and signed.

## Security

Vulnerabilities are reported according to [SECURITY.md](SECURITY.md), never in a public issue.
