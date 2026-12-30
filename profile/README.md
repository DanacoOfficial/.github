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

| Level | Company | Registered office |
|---|---|---|
| Investment holding | Danaco Investment EstCo OÜ | Tallinn, Estonia |
| Operating holding and owner of the software | Danaco Holding Group Sp. z o.o. | Cieszyn, Poland |

## Source code and licensing

The source code of Danaco products is proprietary and kept in the private repositories of the organization Danaco
Code. The public repositories of the products listed below are product pages: description in English and Polish,
documentation, architecture overview, brand materials, security policy and discussions.

The repository of Danaco Nurt also publishes the releases, the full documentation, the examples, the integrations and
the libraries for other languages. The program is free of charge for private and commercial use under the Danaco Nurt
License 1.0; its source code is closed. The libraries, integrations and examples are under the Apache License 2.0.

Subscriptions, commercial licences, source code licences and purchase of a project: support@danaco-group.pl.

## Engineering at a glance

Figures as of December 2026, taken from the default branches of the source repositories in both organizations.

| Indicator | Value |
|---|---|
| Source repositories | 25, of which 21 combine four or more languages; every product has a public page |
| Commits on default branches | more than 25,000 |
| Commits in the last 90 days | more than 14,000, with more than 2,000 pull requests |
| Principal languages | Python, Rust, TypeScript, HTML, JavaScript, Go, Shell, CSS, C++, Kotlin |
| Release model | immutable releases, staging and production promotion, one-step rollback |

Up-to-date figures and the product catalog are published daily on the
[profile of the founder](https://github.com/DanacoGroup).

## Product portfolio

### Developer platform and AI agent runtime

| Repository | Scope |
|---|---|
| [danaco-code-cli](https://github.com/DanacoOfficial/danaco-code-cli) | Danaco Code: terminal application and SDK of the Danaco agent runtime for Linux and Windows. |
| [danaco-code-mcp](https://github.com/DanacoOfficial/danaco-code-mcp) | Single MCP server with grouped native tools, project verification engine and repository provisioning. |
| [danaco-nurt](https://github.com/DanacoOfficial/danaco-nurt) | Danaco Nurt: typed command language and shell in Rust in which every change is journaled and can be undone; `nurt-lib` with a C interface and bindings for Go, Python, Node.js, Java and .NET. Documentation: [nurt.danaco-group.pl](https://nurt.danaco-group.pl/). |
| [danaco-console](https://github.com/DanacoOfficial/danaco-console) | Desktop application for parallel work with several AI models: Go core, TypeScript interface, Tauri 2 shell. |

### Application platforms

| Repository | Scope |
|---|---|
| [danaco-nexus-1.0](https://github.com/DanacoOfficial/danaco-nexus-1.0) | Danaco Nexus 1.0: Nexus One browser, Nexus Mail, Nexus Home identity service, cloud storage and the shared platform. |
| [danaco-nexus-2.0](https://github.com/DanacoOfficial/danaco-nexus-2.0) | Danaco Nexus 2.0: applications, platform services, interface contracts and end-to-end test suites. |
| [danaco-nexus-ziko](https://github.com/DanacoOfficial/danaco-nexus-ziko) | Real-time voice assistant with voice-reactive animation, voice and text conversations and internet access. |
| [danaco-mail](https://github.com/DanacoOfficial/danaco-mail) | Mail application: core, group features and web client. |
| [danaco-lynx](https://github.com/DanacoOfficial/danaco-lynx) | Browser application with its AI service. |
| [danaco-aio](https://github.com/DanacoOfficial/danaco-aio) | Multi-tenant operating platform for communication, work and tools: NestJS, React, Electron. |
| [danaco-too](https://github.com/DanacoOfficial/danaco-too) | Personal assistant for Android, Windows and the browser with a shared core. |
| [danaco-hotels](https://github.com/DanacoOfficial/danaco-hotels) | Hotel platform for Imperis Hotels: brand website, direct booking, property management, channel manager, CRM and a guest app for Android. |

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
| [danaco-pilot](https://github.com/DanacoOfficial/danaco-pilot) | Core of the e-Administrator with its skills. |
| [danaco-repository-template](https://github.com/DanacoOfficial/danaco-repository-template) | Template from which every Danaco repository is created: documents, workflows, hooks and working rules. |

## Engineering standard

| Area | Standard |
|---|---|
| Repository layout | One repository per product; monorepository layout by project profile: `apps/`, `services/`, `packages/`, `contracts/`, `databases/`, `deploy/`, `tests/`, `docs/` |
| Change flow | Short-lived branches; `main` is the last release and changes only through a pull request with no required approvals; one pull request is one commit (squash); `main` cannot be deleted and release tags `v*` cannot be changed or deleted |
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
- **Contributions:** corrections of the documentation, the libraries, the integrations and the examples of
  [Danaco Nurt](https://github.com/DanacoOfficial/danaco-nurt) are proposed in an issue, under its
  [CONTRIBUTING.md](https://github.com/DanacoOfficial/danaco-nurt/blob/main/CONTRIBUTING.md) and the
  [code of conduct](https://github.com/DanacoOfficial/.github/blob/main/CODE_OF_CONDUCT.md).
- **Sales and licences:** support@danaco-group.pl.
- **Business and investor relations:** [www.danaco-group.pl](https://www.danaco-group.pl).

---

<sub>© 2026 Danaco Holding Group Sp. z o.o. All rights reserved, unless the license of a repository states otherwise.</sub>
