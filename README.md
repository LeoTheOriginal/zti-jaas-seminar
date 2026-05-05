# Seminarium ZTI: JAAS

- **Temat:** JAAS — Java Authentication and Authorization Service
- **Autor:** Dawid Piotrowski (`dpiotrowski@student.agh.edu.pl`)
- **Prowadzący:** dr inż. Antoni Dydejczyk · grupa seminaryjna 1
- **Termin prezentacji:** 18 maja 2026

## Zawartość archiwum

```
zti-jaas-seminar/
├── README.md                       (ten plik)
│
├── presentation/                   prezentacja Beamer (19 slajdów, ~30 min)
│   ├── main.pdf                    gotowy PDF
│   ├── main.tex, bibliography.bib
│   ├── beamerthemeAGH.sty, beamercolorthemeAGH.sty
│   └── Makefile
│
├── guide/                          instrukcja wdrożenia przykładu (LaTeX)
│   ├── main.pdf                    gotowy PDF
│   ├── main.tex, bibliography.bib
│   ├── common/ (sprawozdanie-agh.cls + logo)
│   └── Makefile
│
└── zti-jaas-demo/                  pliki przykładowe (kod aplikacji)
    ├── pom.xml, mvnw, Dockerfile, docker-compose.yml
    ├── README.md → szczegóły uruchomienia + API
    └── src/                        kod aplikacji „AGH-Vault"
```

## Linki

- Repozytorium dokumentacji: <https://github.com/LeoTheOriginal/zti-jaas-seminar>
- Repozytorium aplikacji demo: <https://github.com/LeoTheOriginal/zti-jaas-demo>

## Aplikacja demo — krótko

`zti-jaas-demo` (AGH-Vault) — mini menedżer sekretów chroniony stosem trzech modułów JAAS wpiętym w Spring Security 6:

| Moduł | Flaga | Rola |
|---|---|---|
| `BcryptDbLoginModule` | `REQUIRED` | I czynnik — BCrypt z H2 |
| `TotpLoginModule` | `REQUISITE` | II czynnik — TOTP RFC 6238 |
| `AuditLoginModule` | `OPTIONAL` | obserwowalność — `login_audit` |

## Kompilacja PDF

Wymagane: TeX Live / MiKTeX (`pdflatex` + `bibtex`) + GNU Make.

```bash
cd presentation && make    # → presentation/main.pdf
cd guide && make           # → guide/main.pdf
make clean                 # czyszczenie artefaktów
```

Alternatywnie Overleaf: New Project → Upload Project → osobno `presentation/` i `guide/`. Compiler: pdfLaTeX. Main document: `main.tex`.

## Uruchomienie demo

```bash
cd zti-jaas-demo
./mvnw spring-boot:run               # Maven Wrapper
# lub
docker compose up --build            # Docker
```

UI: <http://localhost:8080> · konsola H2: <http://localhost:8080/h2>

Konta seedowane: `user/user` (single factor) · `admin/admin` z TOTP, sekret `JBSWY3DPEHPK3PXP`.

Pełny przewodnik scenariuszami i rozwiązywanie problemów: `guide/main.pdf` (sekcje 4–7) i `zti-jaas-demo/README.md`.

## Licencje

- Motyw Beamer AGH ([polaksta/AGH-Beamer-Theme](https://github.com/polaksta/AGH-Beamer-Theme)) — CC-BY
- Klasa `sprawozdanie-agh.cls` — użycie wewnątrz AGH
- Kod aplikacji — Apache 2.0; biblioteka `dev.samstevens.totp` — MIT
