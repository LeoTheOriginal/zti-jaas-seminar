# Seminarium ZTI: JAAS w praktyce — pakiet zgłoszeniowy

Materiały na seminarium z przedmiotu **Zaawansowane Techniki Internetowe**
(AGH WFiIS, Informatyka Stosowana II st., semestr I).

- **Temat:** JAAS — Java Authentication and Authorization Service
- **Autor:** Dawid Piotrowski
- **Prowadzący:** dr inż. Antoni Dydejczyk (grupa seminaryjna 1)
- **Termin prezentacji:** 18 maja 2026
- **Termin oddania archiwum (UPeL):** 2 lipca 2026, 24:00

---

## Co jest w archiwum (mini przewodnik)

Niniejszy ZIP, zgodnie z opisem zadania na UPeL
(*„Proszę przesłać w jednym archiwum zip prezentację, instrukcję wdrożenia
prezentowanego przykładu i pliki przykładowe. Wskazany plik README zawierający
mini przewodnik o przesłanych dokumentach i linkach"*), zawiera:

```
zti-jaas-seminar/
├── README.md                       ← (ten plik — punkt startowy)
│
├── presentation/                   ← Prezentacja seminaryjna (Beamer)
│   ├── main.tex                       19 slajdów, ~30 min
│   ├── bibliography.bib
│   ├── beamerthemeAGH.sty
│   ├── beamercolorthemeAGH.sty
│   ├── figures/
│   ├── Makefile
│   └── main.pdf                    ← gotowy PDF prezentacji
│
├── guide/                          ← Instrukcja wdrożenia przykładu (LaTeX)
│   ├── main.tex                       sprawozdanie krok-po-kroku
│   ├── bibliography.bib
│   ├── common/
│   │   ├── sprawozdanie-agh.cls
│   │   └── logo-agh.jpg
│   ├── figures/
│   ├── Makefile
│   └── main.pdf                    ← gotowy PDF instrukcji
│
└── zti-jaas-demo/                  ← Pliki przykładowe (kod źródłowy)
    ├── pom.xml                        Spring Boot 3.4.1, Maven
    ├── mvnw, mvnw.cmd, .mvn/          Maven Wrapper
    ├── Dockerfile
    ├── docker-compose.yml
    ├── README.md                      → szczegóły uruchomienia + API
    └── src/                           kod aplikacji „AGH-Vault"
```

> **Uwaga:** repozytoria są publicznie dostępne na GitHubie:
> - prezentacja + instrukcja: <https://github.com/LeoTheOriginal/zti-jaas-seminar>
> - kod aplikacji demo: <https://github.com/LeoTheOriginal/zti-jaas-demo>
>
> Kopia kodu w archiwum to migawka stanu z dnia oddania — w razie aktualizacji
> aktualną wersję można pobrać z GitHuba.

## Zakres merytoryczny

**Prezentacja** (`presentation/main.pdf`, ~30 min, 19 slajdów):

1. Wprowadzenie i pozycjonowanie JAAS w AAA
2. Analogia hotelowa → mapowanie na pojęcia JAAS
3. Model: `Subject`, `Principal`, `Credential`, `Permission`
4. Two-phase commit i implementacja `LoginModule`
5. Stackowanie modułów + flagi `REQUIRED` / `REQUISITE` / `SUFFICIENT` / `OPTIONAL`
6. MFA przez konfigurację
7. Demo: `zti-jaas-demo` (AGH-Vault) — trzy moduły w stacku
8. Architektura uwierzytelniania i podsumowanie

**Instrukcja wdrożenia** (`guide/main.pdf`) prowadzi krok po kroku przez:

- przygotowanie środowiska (JDK 17, Maven Wrapper lub Docker),
- uruchomienie aplikacji (wariant Maven i wariant Docker Compose),
- konfigurację JAAS w kodzie (3 moduły, flagi),
- 4 scenariusze weryfikacyjne (`curl` + UI),
- pracę z modułem AGH-Vault (sekrety AES, panel admina, audit log),
- self-enrollment drugiego czynnika (TOTP),
- najczęstsze problemy i kierunki rozszerzeń.

**Kod przykładowy** (`zti-jaas-demo/`) — minimalna aplikacja Spring Boot 3
realizująca **AGH-Vault**: mini menedżer sekretów chroniony stosem trzech
modułów JAAS:

| Moduł | Flaga | Rola |
|---|---|---|
| `BcryptDbLoginModule` | `REQUIRED` | I czynnik — BCrypt z H2 |
| `TotpLoginModule` | `REQUISITE` | II czynnik — TOTP RFC 6238 |
| `AuditLoginModule` | `OPTIONAL` | obserwowalność — `login_audit` |

Pełny opis API, struktury i scenariuszy znajduje się w
`zti-jaas-demo/README.md`.

## Jak skompilować dokumenty

### Wariant A — lokalnie (TeX Live / MiKTeX)

Wymagane: `pdflatex` + `bibtex` + GNU Make. Polskie pakiety: `babel`,
`lmodern`, `inputenc`, `fontenc`.

```bash
# prezentacja
cd presentation && make

# instrukcja
cd guide && make

# czyszczenie artefaktów
make clean
```

Każdy `Makefile` wykonuje sekwencję `pdflatex → bibtex → pdflatex →
pdflatex` (potrzebną do rozwiązania referencji bibliograficznych i spisu
treści). Wynik: `main.pdf` w katalogu danego dokumentu.

### Wariant B — Overleaf

1. Overleaf → **New Project → Upload Project** → załaduj zawartość
   `presentation/` (osobny projekt) i `guide/` (osobny projekt).
2. **Settings → Main document:** `main.tex`.
3. **Compiler:** pdfLaTeX. **TeX Live version:** 2023+.

> Każdy z dwóch dokumentów ma własny `main.tex` i `bibliography.bib` —
> nie mieszać ich w jednym projekcie.

## Jak uruchomić aplikację demo

### Wariant A — Maven Wrapper (najszybszy)

```bash
cd zti-jaas-demo
./mvnw spring-boot:run               # Linux / macOS / WSL
.\mvnw.cmd spring-boot:run           # Windows PowerShell / cmd
```

### Wariant B — Docker Compose

```bash
cd zti-jaas-demo
docker compose up --build
```

W obu przypadkach UI jest pod `http://localhost:8080`, konsola H2 pod
`/h2` (JDBC: `jdbc:h2:mem:jaasdemo`, user: `sa`, hasło puste).

**Konta seedowane:**

| Login | Hasło | TOTP |
|---|---|---|
| `user` | `user` | brak (single factor) |
| `admin` | `admin` | wymagane, sekret `JBSWY3DPEHPK3PXP` |

Pełny przewodnik scenariuszami i rozwiązywanie problemów: zob.
`guide/main.pdf` (sekcje 4–7) i `zti-jaas-demo/README.md`.

## Szablony i licencje

- **Prezentacja:** motyw Beamer AGH z
  [polaksta/AGH-Beamer-Theme](https://github.com/polaksta/AGH-Beamer-Theme)
  (skopiowany do `presentation/` dla samowystarczalności, licencja CC-BY).
- **Instrukcja:** klasa `sprawozdanie-agh.cls` używana na AGH dla sprawozdań
  laboratoryjnych (zaadaptowana na potrzeby instrukcji wdrożeniowej).
- **Kod aplikacji** — Apache 2.0; biblioteka `dev.samstevens.totp` (RFC 6238)
  na licencji MIT.

Materiał dydaktyczny na użytek seminarium AGH.

## Kontakt

Dawid Piotrowski — `dpiotrowski@student.agh.edu.pl`
