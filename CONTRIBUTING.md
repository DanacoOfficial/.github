# Zasady współtworzenia

Dotyczą każdego repozytorium organizacji Danaco Official, o ile repozytorium nie ma własnego pliku `CONTRIBUTING.md`.

## Zmiany

1. Zmiana trafia do gałęzi `main` wyłącznie przez pull request z krótkotrwałej gałęzi.
2. PR przechodzi wszystkie kontrole CI i przegląd kodu.
3. Jeden PR dotyczy jednej sprawy; opis podaje cel, sposób realizacji i sposób sprawdzenia.

## Rewizje

- Komunikaty według [Conventional Commits 1.0.0](https://www.conventionalcommits.org/pl/v1.0.0/): `<typ>(<zakres>): <opis>`, typy `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Każda rewizja ma podpis zgodności z [Developer Certificate of Origin 1.1](https://developercertificate.org/): `git commit -s` dodaje wiersz `Signed-off-by: Imię Nazwisko <e-mail>`. Organizacja wymaga go także przy zmianach w przeglądarce.
- Rewizje w gałęziach chronionych są podpisane kryptograficznie (OpenPGP albo SSH).

## Wersje

Wydania są numerowane według [Semantic Versioning 2.0.0](https://semver.org/lang/pl/) i podpisane.

## Bezpieczeństwo

Podatności zgłasza się zgodnie z plikiem [SECURITY.md](SECURITY.md), nigdy w publicznym zgłoszeniu.
