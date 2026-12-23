# Contributing

These rules apply to every repository of the Danaco Official organization that has no `CONTRIBUTING.md` of its own.

## Branches and changes

| Branch | Content | Builds and product tests |
|---|---|---|
| `main` | the last release of the product, service or website; changed only by a release or a hotfix, always through a pull request | — |
| `release-X.Y.Z` | the next release (one open branch): the topic pull requests merged for it | none on push and on pull requests into it |
| work branches (`feat/…`, `fix/…`, `docs/…` and other names) | one topic; deleted after the merge | none on push |

1. Development and daily work happen on work branches. A change reaches `release-X.Y.Z` by a topic pull request: one pull request covers one kind of change, and changes of very different kinds are not mixed in one pull request. Its description states the goal, the approach and how the change was verified.
2. The author tests locally what the change touches. Pushing to GitHub and pull requests into a release branch do not run builds or product tests.
3. The release is verified before it is merged into `main`; a red check before a release is a warning, and Danaco Official decides about the publication. Light checks (secrets, paths, script syntax) may run on any pull request and finish in seconds.
4. A hotfix goes from a `hotfix/…` branch to `main` by a pull request, with no limit of scope and without the full build; afterwards `main` is merged into the open release branch.
5. The default branch changes only by a pull request that needs no approval and no review by code owners; signed commits are required, and `main` cannot be deleted. One pull request is one commit (squash); a release into `main` and `main` into the release branch use an ordinary merge. There is no merge queue. Local git hooks check secrets and the history; a push to `main` from a clone only prints a reminder.

## Commits

- Messages follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/): `<type>(<scope>): <description>`, types `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Every commit carries the [Developer Certificate of Origin 1.1](https://developercertificate.org/) sign-off: `git commit -s` adds the line `Signed-off-by: Full Name <e-mail>`. The organization requires it also for changes made in the browser.
- Commits on the default branch are cryptographically signed (OpenPGP or SSH); the title of a commit may have any length and names an area from the repository's own list.

## Versions

Releases are numbered according to [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) and signed.

## Security

Vulnerabilities are reported according to [SECURITY.md](SECURITY.md), never in a public issue.
