<!-- Copyright (c) 2026 Danaco Official | Danaco Holding Group Sp. z o.o. All rights reserved. -->
<!-- Use is subject to license terms: see the LICENSE file or https://www.danaco-group.pl -->
<!-- https://github.com/DanacoOfficial | support@danaco-group.pl -->
<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.png">
  <img src="banner.png" alt="Danaco Official: software, digital platforms and AI technologies" width="100%">
</picture>

**The engineering organization of Danaco Group**

[www.danaco-group.pl](https://www.danaco-group.pl) · support@danaco-group.pl · Cieszyn, Poland · Tallinn, Estonia

</div>

---

## Mandate

Danaco Official designs, builds and operates the software of Danaco Group: programming-language and shell
technology, an AI agent runtime with its developer tooling, multi-application platforms and legal information
systems. The organization owns the complete lifecycle of each product, from architecture and interface contracts
to verification, release engineering and production operations on servers located in the European Union.

The governing principle of every product originates in legal technology: **the human decides, the system
supports**. Automated agents perform the work; decisions, approvals and accountability remain with people.

| Level | Company | Registered office |
|---|---|---|
| Investment holding | Danaco Investment EstCo OÜ | Tallinn, Estonia |
| Operating holding and owner of the software | Danaco Holding Group Sp. z o.o. | Cieszyn, Poland |

## Source code and licensing

The source code of Danaco products is proprietary and kept in private repositories. The public repositories of
the products listed below are product pages: description in English and Polish, documentation, architecture
overview, brand materials, security policy and discussions. Danaco Nurt is the exception: it is open source under
the Apache License 2.0 and accepts contributions.

Subscriptions, commercial licences, source code licences and purchase of a project: support@danaco-group.pl.

## Engineering at a glance

Figures as of December 2026, taken from the default branches of the organization repositories.

| Indicator | Value |
|---|---|
| Repositories | private source repositories, mostly multi-language monorepositories; public product pages and Danaco Nurt |
| Commits on default branches | more than 23,000 |
| Commits in the last 90 days | more than 10,000, with more than 700 pull requests |
| Principal languages | TypeScript, Python, Rust, Go, JavaScript, Kotlin, C++, SQL, Shell |
| Release model | immutable releases, staging and production promotion, one-step rollback |

Up-to-date figures and the complete repository catalog are published daily on the
[profile of the founder](https://github.com/DanacoGroup).

## Product portfolio

### Developer platform and AI agent runtime

| Repository | Scope |
|---|---|
| [danaco-code-cli](https://github.com/DanacoOfficial/danaco-code-cli) | Danaco Code: terminal application and SDK of the Danaco agent runtime for Linux and Windows. |
| [danaco-code-mcp](https://github.com/DanacoOfficial/danaco-code-mcp) | Single MCP server with grouped native tools, project verification engine and repository provisioning. |
| [danaco-api-gateway](https://github.com/DanacoOfficial/danaco-api-gateway) | Service gateway: Danaco account sign-in, model provider keys and routing to backend services. |
| [danaco-nurt](https://github.com/DanacoOfficial/danaco-nurt) | Danaco Nurt: typed command language and shell in Rust in which every change is journaled and can be undone; `nurt-lib` with a C interface and bindings for Go, Python, Node.js, Java and .NET. Documentation: [nurt.danaco-group.pl](https://nurt.danaco-group.pl/). |
| [danaco-console](https://github.com/DanacoOfficial/danaco-console) | Desktop application for parallel work with several AI models: Go core, TypeScript interface, Tauri 2 shell. |
| [danaco-programs](https://github.com/DanacoOfficial/danaco-programs) | Catalog of the programs available to agents on Danaco servers: registry, skills and commands. |

### Application platforms

| Repository | Scope |
|---|---|
| [danaco-nexus-1.0](https://github.com/DanacoOfficial/danaco-nexus-1.0) | Danaco Nexus 1.0: Nexus One browser, Nexus Mail, Nexus Home identity service, cloud storage and the shared platform. |
| [danaco-nexus-2.0](https://github.com/DanacoOfficial/danaco-nexus-2.0) | Danaco Nexus 2.0: applications, platform services, interface contracts and end-to-end test suites. |
| [danaco-nexus-pulse](https://github.com/DanacoOfficial/danaco-nexus-pulse) | Real-time voice assistant with voice-reactive animation, voice and text conversations and internet access. |
| [danaco-mail](https://github.com/DanacoOfficial/danaco-mail) | Mail application: core, group features and web client. |
| [danaco-lynx](https://github.com/DanacoOfficial/danaco-lynx) | Browser application with its AI service. |
| [danaco-aio](https://github.com/DanacoOfficial/danaco-aio) | Multi-tenant operating platform for communication, work and tools: NestJS, React, Electron. |
| [danaco-too](https://github.com/DanacoOfficial/danaco-too) | Personal assistant for Android, Windows and the browser with a shared core. |

### Legal technology

| Repository | Scope |
|---|---|
| [danaco-lex](https://github.com/DanacoOfficial/danaco-lex) | Versioned corpus of Polish legal acts, case law and commentaries with retrieval-augmented search. |
| [danaco-lex-instytucje](https://github.com/DanacoOfficial/danaco-lex-instytucje) | Database of Polish public institutions: sources, assembly, search and production service. |
| [danaco-core](https://github.com/DanacoOfficial/danaco-core) | Legal reasoning engine with source attribution, MCP bridges, document generation and the LEX database engine. |
| [danaco-e-kancelaria](https://github.com/DanacoOfficial/danaco-e-kancelaria) | [e-Kancelaria](https://e-kancelaria.app): application for law firms built on the Danaco Core engine. |

### Infrastructure, quality and operations

| Repository | Scope |
|---|---|
| [danaco-diagnostic](https://github.com/DanacoOfficial/danaco-diagnostic) | Server diagnostics: resources, services, backups, scheduled tasks and alerts. |
| [danaco-standards-monitor](https://github.com/DanacoOfficial/danaco-standards-monitor) | Compliance monitor for the standards of Danaco agents and servers. |
| [danaco-pilot](https://github.com/DanacoOfficial/danaco-pilot) | Core of the e-Administrator with its skills. |
| [danaco-repository-template](https://github.com/DanacoOfficial/danaco-repository-template) | Template from which every Danaco repository is created: documents, workflows, hooks and working rules. |

## Engineering standard

| Area | Standard |
|---|---|
| Repository layout | One repository per product; monorepository layout by project profile: `apps/`, `services/`, `packages/`, `contracts/`, `databases/`, `deploy/`, `tests/`, `docs/` |
| Change flow | Trunk-based development on `main`; short-lived branches; pull requests merged only through the merge queue; direct and forced pushes to `main` are blocked by rulesets |
| Commits | [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) with [DCO 1.1](https://developercertificate.org/) sign-off |
| Versions | [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html), `v<version>` tags and a changelog entry for every release |
| Verification | All checks run on Danaco infrastructure, not on GitHub: formatting, static analysis and secret scanning before every commit; unit tests before every push; the Danaco verification engine with complete test, contract, dependency and build checks before every merge and release |
| Releases | Each release is an immutable build of one pushed commit; staging receives it first, production receives the same build by promotion; rollback switches a pointer |
| Security | Dependabot alerts and security updates in every repository; secret scanning with push protection and private vulnerability reporting in public repositories; verified domain `danaco-group.pl` |
| Infrastructure | Servers and data in the European Union; configuration of the servers maintained as code |

## Collaboration

- **Questions and ideas:** the Discussions of the product page.
- **Defects and change proposals:** an issue in the product page of the product, using the template.
- **Vulnerabilities:** privately only, through **Security → Report a vulnerability** in the repository or at
  support@danaco-group.pl. Rules and response times: [SECURITY.md](https://github.com/DanacoOfficial/.github/blob/main/SECURITY.md).
- **Contributions:** code contributions are accepted in [Danaco Nurt](https://github.com/DanacoOfficial/danaco-nurt)
  under [CONTRIBUTING.md](https://github.com/DanacoOfficial/.github/blob/main/CONTRIBUTING.md) and the
  [code of conduct](https://github.com/DanacoOfficial/.github/blob/main/CODE_OF_CONDUCT.md).
- **Sales and licences:** support@danaco-group.pl.
- **Business and investor relations:** [www.danaco-group.pl](https://www.danaco-group.pl).

---

<sub>© 2026 Danaco Holding Group Sp. z o.o. All rights reserved, unless the license of a repository states otherwise.</sub>
