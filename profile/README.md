<!-- Copyright (c) 2026 Danaco Official | Danaco Holding Group Sp. z o.o. All rights reserved. -->
<!-- Use is subject to license terms: see the LICENSE file or https://www.danaco-group.pl -->
<!-- https://github.com/DanacoOfficial | support@danaco-group.pl -->
<div align="center">

# Danaco Official

**Technologia Danaco Group** — oprogramowanie, platformy i narzędzia AI tworzone przez Danaco Holding Group sp. z o.o.

[www.danaco-group.pl](https://www.danaco-group.pl) · support@danaco-group.pl · Cieszyn, Polska

</div>

---

## Kim jesteśmy

Danaco Official to organizacja technologiczna **Danaco Group**, polsko-estońskiej grupy kapitałowej działającej w pięciu obszarach: hotelarstwie premium, technologii i legal-tech, nieruchomościach, mediach oraz organizacjach branżowych. Technologię grupy rozwija marka **Danaco Core**.

| Poziom | Spółka | Siedziba |
|---|---|---|
| Apex inwestycyjny | Danaco Investment EstCo OÜ | Tallinn, Estonia |
| Holding operacyjny i właściciel oprogramowania | Danaco Holding Group sp. z o.o. | Cieszyn, Polska |

Zasada, która porządkuje nasze produkty, pochodzi z legal-tech: **człowiek decyduje, system wspiera**. Agenci AI wykonują pracę, a decyzje, zatwierdzenia i odpowiedzialność pozostają po stronie człowieka.

## Produkty

| Produkt | Przeznaczenie |
|---|---|
| **Danaco Code** | Środowisko pracy z agentami AI: aplikacja terminalowa (CLI), pakiet narzędzi MCP, narzędzia natywne i lokalne maszyny wirtualne oraz brama usług z logowaniem kontem Danaco. |
| **Danaco Nexus** | Platforma aplikacji Danaco: przeglądarka Nexus One, Nexus Mail, Nexus Home i usługi wspólne. |
| **Danaco Console** | Aplikacja desktopowa do równoległej pracy z kilkoma modelami AI: rdzeń w Go, interfejs w TypeScripcie, powłoka Tauri 2. |
| **Danaco e-Kancelaria** | Legal-tech dla kancelarii ([e-kancelaria.app](https://e-kancelaria.app)) z silnikiem rozumowania prawniczego Danaco Core, który wskazuje źródło każdego wniosku. |
| **Danaco Too** | Osobisty asystent: Android, Windows, rozszerzenie przeglądarki i wspólny rdzeń. |
| **[Nurt](https://github.com/DanacoOfficial/danaco-nurt)** | Otwarty język poleceń dla plików, procesów i gita, z dziennikiem zmian i cofaniem każdej operacji. Linux, Windows i macOS. |

## Otwarte oprogramowanie

| Repozytorium | Opis | Technologia |
|---|---|---|
| [danaco-nurt](https://github.com/DanacoOfficial/danaco-nurt) | Nurt: jeden język dla plików, procesów i gita; każda zmiana trafia do dziennika i daje się cofnąć. Biblioteka `nurt-lib` z interfejsem C oraz wiązania dla Go, Pythona, Node.js, Javy i .NET. | Rust |

Pozostałe repozytoria organizacji są prywatne.

## Jak pracujemy

| Obszar | Standard |
|---|---|
| Rewizje | [Conventional Commits 1.0.0](https://www.conventionalcommits.org/pl/v1.0.0/), podpis zgodności [DCO 1.1](https://developercertificate.org/), rewizje podpisane kryptograficznie |
| Wersje | [Semantic Versioning 2.0.0](https://semver.org/lang/pl/); każde wydanie z sumami SHA-256 i podpisem OpenPGP |
| Gałęzie | trunk-based development: krótkie gałęzie, scalanie do `main` wyłącznie przez pull request po zielonym CI |
| Jakość | testy na każdej wspieranej platformie, analiza statyczna, kontrola zależności i licencji |
| Bezpieczeństwo | Dependabot we wszystkich repozytoriach; CodeQL i skanowanie sekretów z blokadą wysyłki w repozytoriach publicznych; prywatne zgłaszanie podatności |
| Infrastruktura | serwery i dane w Unii Europejskiej, u dostawców z uznanymi certyfikatami |

## Współpraca

- **Błędy i propozycje zmian:** zgłoszenie (Issues) w repozytorium projektu, według szablonu.
- **Podatności:** wyłącznie prywatnie, przez zakładkę **Security → Report a vulnerability** w repozytorium albo na support@danaco-group.pl. Zasady i terminy: [SECURITY.md](https://github.com/DanacoOfficial/.github/blob/main/SECURITY.md).
- **Wkład w kod:** [CONTRIBUTING.md](https://github.com/DanacoOfficial/.github/blob/main/CONTRIBUTING.md) i [kodeks postępowania](https://github.com/DanacoOfficial/.github/blob/main/CODE_OF_CONDUCT.md).
- **Współpraca biznesowa i inwestorska:** [www.danaco-group.pl](https://www.danaco-group.pl).

---

<details>
<summary><b>English</b></summary>

**Danaco Official** is the technology organization of **Danaco Group**, a Polish-Estonian capital group active in premium hospitality, technology and legal-tech, real estate, media and industry organizations. The software is owned by Danaco Holding Group sp. z o.o. (Cieszyn, Poland); the investment apex is Danaco Investment EstCo OÜ (Tallinn, Estonia).

Our guiding rule comes from legal-tech: *the human decides, the system supports*. Products: **Danaco Code** (AI agent CLI, MCP tools, native tools and API gateway), **Danaco Nexus** (application platform), **Danaco Console** (desktop workspace for several AI models), **Danaco e-Kancelaria** (legal-tech with source-traceable legal reasoning), **Danaco Too** (personal assistant) and **[Nurt](https://github.com/DanacoOfficial/danaco-nurt)**, our open-source command language for files, processes and git with a journal and undo for every operation.

We use Conventional Commits, DCO sign-off, signed commits and releases, Semantic Versioning and trunk-based development. Report vulnerabilities privately via **Security → Report a vulnerability** or at support@danaco-group.pl.

</details>

<sub>© 2026 Danaco Holding Group sp. z o.o. Wszelkie prawa zastrzeżone, o ile licencja repozytorium nie stanowi inaczej.</sub>
