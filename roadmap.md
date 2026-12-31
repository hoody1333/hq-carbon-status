# HQ — MASTER-PLAN ROZWOJU (ROADMAP · CARBON MACHINE FEED)

- **ROADMAP_SCHEMA:** hq-master-roadmap/v1
- **ROADMAP_UPDATED:** 2026-12-31 07:40 (Europe/Warsaw)
- **ROADMAP_PROMPT:** #302
- **ROADMAP_SOURCE:** docs/hq-master-roadmap.json (repo hoody1333/hq-lukjohn) → scripts/generate-roadmap.mjs
- **ROADMAP_SOURCE_SHA256:** 92b7ac64f0bd766a6ec8fd8443fe5138437207550a203727c6d7b30b97456770
- **ROADMAP_RAW_MIRROR:** https://raw.githubusercontent.com/hoody1333/hq-carbon-status/main/roadmap.md
- **CARBON_FEED_RAW:** https://raw.githubusercontent.com/hoody1333/hq-carbon-status/main/carbon-feed.md
- **DASHBOARD:** https://hq.lukjohn.com/dziennik-prac/#prace-do-wykonania
- **BASELINE:** v1.20261231.051222 · HQ-05 0b99fe3/bb56d6b · #218 5754fdb/751c16e · HQ-00 bc66798 · wtyczka 3.0.74
- **TOTAL_CARDS:** 26 (Faza I 14 · Faza II 4 · Faza III 8) + Kolejka Bieżąca 4
- **STATUS_COUNTS:** PROPOZYCJA 0 · W KOLEJCE 0 · W TRAKCIE 0 · DO ODBIORU PRZEZ CARBONA 0 · SPRAWDZONE NA TESTOWYM 0 · WDROŻONE 26 · WYCOFANE 0
- **PLAN_PROGRESS:** 100% (26 kart) · Kolejka 100% · Faza I 100% · Faza II 100% · Faza III 100%
- **CARD_IDS:** HQ-00, HQ-01, HQ-02, HQ-03, HQ-04, HQ-05, HQ-06, HQ-07, HQ-08, HQ-09, HQ-10, HQ-11, HQ-12, HQ-13, BUILD-001, BUILD-002, BUILD-003, BUILD-004, BUILD-RE-001, RE-002, RE-003, RE-004, RE-005, RE-006, RE-007, RE-008

> HQ — Master-Plan rozwoju (3 fazy, 26 kart) + Zasada Negatywnego Weryfikatora

> **Bezpieczeństwo:** noindex / ukryty URL != kontrola dostępu. Ten plik zawiera wyłącznie pola z PUBLIC_CARD_ALLOWLIST po skanerze wycieków.

## DOWODY (DATA · WERSJA · METODA)

| ID | Status | Data dowodu | Wersja dowodu | Metoda weryfikacji |
|---|---|---|---|---|
| HQ-00 | WDROŻONE | 2026-12-22 | v1.20261222.012406 | Przegląd dokumentu docs/HQ-00-inwentaryzacja.md (commit bc66798, bez zmian w kodzie); odbiór Carbona 2026-12-22: 100% PASS |
| HQ-01 | WDROŻONE | 2026-12-22 | v1.20261222.101708 | npm run verify:dr 47/47 PASS; żywy PHP 8.4.29 potwierdzony przy #224 (status WDROŻONE w tym wydaniu) |
| HQ-02 | WDROŻONE | 2026-12-22 | v1.20261222.043055 | npm run verify:runs 46/46 PASS (#223); status WDROŻONE odnotowany w #224 |
| HQ-03 | WDROŻONE | 2026-12-22 | v1.20261222.101708 | npm run verify:receipts 9/9 PASS i verify:browser 3120 kliknięć, 0 błędów (#224); status WDROŻONE odnotowany w #225 |
| HQ-04 | WDROŻONE | 2026-12-22 | v1.20261222.121520 | npm run verify:stop-budget 7/7 PASS (#225); status WDROŻONE odnotowany w #226 |
| HQ-05 | WDROŻONE | 2026-12-22 | v1.20261222.130037 | npm run verify:batch 8/8 PASS i SUITE 12 w Chromium (#226); status WDROŻONE odnotowany w #227 |
| HQ-06 | WDROŻONE | 2026-12-22 | v1.20261222.162724 | npm run verify:web i SUITE 13 w Chromium (#227); status WDROŻONE odnotowany w #228 |
| HQ-07 | WDROŻONE | 2026-12-22 | v1.20261222.182626 | npm run verify:hubs i SUITE 14 w Chromium (#228); status WDROŻONE odnotowany w #230 |
| HQ-12 | WDROŻONE | 2026-12-23 | v1.20261222.225400 | npm run verify:freshness 45/45 PASS; odbiór Carbona 2026-12-23: 100% PASS |
| HQ-08 | WDROŻONE | 2026-12-23 | v1.20261223.011655 | npm run verify:eval 36/36 PASS; odbiór Carbona 2026-12-23: 100% PASS |
| HQ-09 | WDROŻONE | 2026-12-23 | v1.20261223.023101 | npm run verify:shadow 40/40 i night-audit 300/300; odbiór Carbona 2026-12-23: 100% PASS |
| HQ-10 | WDROŻONE | 2026-12-23 | v1.20261223.112135 | npm run verify:feed (POS#1, NEG#1–NEG#4) i test zakładki planu w Chromium; bez nowego wydania; odbiór Carbona 2026-12-23: 100% PASS |
| HQ-11 | WDROŻONE | 2026-12-23 | v1.20261223.132745 | npm run verify:blackbox (POS#1, NEG#1–NEG#4, sieć zablokowana), npm run verify:runs i SUITE 21 w npm run verify:browser; odbiór Carbona 2026-12-23: 100% PASS |
| HQ-13 | WDROŻONE | 2026-12-23 | v1.20261223.171706 | npm run verify:demo (POS#1, NEG#1–NEG#3, tryb offline) i SUITE 22 w npm run verify:browser; odbiór Carbona 2026-12-23: 100% PASS |
| BUILD-001 | WDROŻONE | 2026-12-23 | v1.20261223.183114 | Odbiór Carbona 2026-12-23: 100% PASS — v1.20261223.183114, wtyczka 3.0.60, verify:inbox 30/30, night-audit 335/335 (commity 9bdd6b0, 874b480) |
| BUILD-002 | WDROŻONE | 2026-12-23 | v1.20261223.205908 | npm run verify:carbon-pack 54/54 PASS + verify:browser SUITE 25 (8/8 kombinacji PC i S24, PL/EN, jasny/ciemny); odbiór Carbona 2026-12-23: 100% PASS |
| BUILD-003 | WDROŻONE | 2026-12-23 | v1.20261223.214631 | npm run verify:flight-docs 26/26 PASS + openapi:check + verify:contradictions + verify:browser SUITE 26 (8/8 kombinacji PC i S24, PL/EN, jasny/ciemny); odbiór Carbona 2026-12-23: 100% PASS |
| BUILD-004 | WDROŻONE | 2026-12-23 | v1.20261223.224555 | npm run verify:quality + verify:prompt-regression 20/20 (offline) + verify:browser SUITE 27 (PC i S24, PL/EN, jasny/ciemny); zero wywołań płatnych; odbiór Carbona 2026-12-23: 100% PASS (night-audit 357/357) |
| BUILD-RE-001 | WDROŻONE | 2026-12-24 | v1.20261224.001000 | npm run verify:re (unshare -rn, próbki ZIP-jako-PDF, poligloty, 4 stany błędów, bez sesji 401) + verify:browser SUITE 28 (PC i S24, PL/EN, jasny/ciemny) + verify:live 401 bez sesji; odbiór Carbona 2026-12-24: 100% PASS |
| RE-002 | WDROŻONE | 2026-12-24 | v1.20261224.015835 | npm run verify:re-schema (unshare -rn: 00421 zostaje tekstem i zatruty parser odrzucony, zapis do SQLite odrzucony, daty niejednoznaczne i typy mieszane, klatka ścieżek, bez sesji 401) + verify:browser SUITE 30 (PC i S24, PL/EN, jasny/ciemny) + verify:live 401 bez sesji; odbiór Carbona 2026-12-24: 100% PASS |
| RE-003 | WDROŻONE | 2026-12-24 | v1.20261224.025129 | npm run verify:re-contracts (unshare -rn: 6 zatrutych par i 8 dalszych zawsze BREAKING, mutacje reguł oblewają, twierdzenia o runtime bez testu odrzucone, tylko odczyt, bez sesji 401) + verify:browser SUITE 31 (PC i S24, PL/EN, jasny/ciemny, delta tła filmu <= 3) + verify:live 401 bez sesji; odbiór Carbona 2026-12-24: 100% PASS |
| RE-004 | WDROŻONE | 2026-12-24 | v1.20261224.011224 | npm run verify:re-arch (unshare -rn: ścieżki A/B/C wobec HQ-00, zatruta krawędź dynamiczna, wstrzyknięte naruszenia warstw, bez sesji 401) + verify:browser SUITE 29 (PC i S24, PL/EN, jasny/ciemny) + verify:live 401 bez sesji; odbiór Carbona 2026-12-24: 100% PASS |
| RE-005 | WDROŻONE | 2026-12-24 | v1.20261224.033706 | npm run verify:re-binary (unshare -rn: pliki wzorcowe z PUID i offsetami, zatrute .ksy zablokowane w PHP i Node, mutacja strażnika oblewa, nieznane bajty niejednoznaczne, tylko odczyt, bez sesji 401) + verify:browser SUITE 32 (PC i S24, PL/EN, jasny/ciemny) + verify:live 401 bez sesji; odbiór Carbona 2026-12-24: 100% PASS |
| RE-006 | WDROŻONE | 2026-12-24 | v1.20261224.103721 | npm run verify:re-sbom (unshare -rn: kompletność CycloneDX i SPDX, brak komponentu bundla = FAIL, porada prawna i brak klauzuli odrzucone w JS i PHP, tylko odczyt, zero sekretów, bez sesji 401) + verify:browser SUITE 33 (PC i S24, PL/EN, jasny/ciemny) + verify:live 401 bez sesji · status WDROŻONE na polecenie Luka (domknięcie 26/26, PROMPT #251) |
| RE-007 | WDROŻONE | 2026-12-24 | v1.20261224.113034 | npm run verify:re-recipes (unshare -rn: 6 adapterów, skan wycieków = 422 i 0 wierszy, szkic i wycofany = 409, adapter spoza listy = 400, bez sesji 401) + verify:browser SUITE 34 (PC i S24, PL/EN, jasny/ciemny) + verify:live 401 bez sesji · status WDROŻONE na polecenie Luka (domknięcie 26/26, PROMPT #251) |
| RE-008 | WDROŻONE | 2026-12-24 | v1.20261224.121418 | npm run verify:re-ai (unshare -rn: 12 opisów, wymyślone i niezatwierdzone ID = 422, 2 pytania = 422, local_only 403, płatny 409, 0 bajtów pliku) + verify:browser SUITE 35 (PC i S24, PL/EN, jasny/ciemny, zero auto-startu) + verify:live 401 bez sesji · status WDROŻONE na polecenie Luka (domknięcie 26/26, PROMPT #251) |
| #217 | WDROŻONE | 2026-12-22 | v1.20261222.001059 | SUITE 217 w Chromium i 5 kontroli #217 w night-audit |
| #218 | WDROŻONE | 2026-12-22 | v1.20261222.012406 | SUITE Auto-Radar w Chromium i 8 kontroli #218 w night-audit |
| #219 | WDROŻONE | 2026-12-22 | v1.20261222.012406 | Ta sama praca co HQ-00: przegląd dokumentu i odbiór Carbona 2026-12-22: 100% PASS |
| #221 | WDROŻONE | 2026-12-22 | v1.20261222.024306 | Harness PHP w night-audit: 4 dowody pozytywne i 3 negatywne (#221) |

## ZASADY TEGO PLIKU

- Ten plik (docs/hq-master-roadmap.json) razem z dziennik/timeline.json to JEDYNE źródło prawdy. roadmap.md, carbon-feed.md i /dziennik-prac/ są z nich generowane przez npm run docs:sync — nigdy nie edytuj ich ręcznie.
- Aktualizacja samej karty planu NIE podbija wersji wydania HQ (public/version.json) i NIE zmienia kodu wykonawczego (src/*, server/api/*, chrome-extension/*) — zasada HQ-00 / HQ-10.
- To plik roboczy: publicznie wychodzą wyłącznie pola z PUBLIC_CARD_ALLOWLIST po skanerze wycieków. Sekretów i haseł nie zapisuj tu nigdy. noindex / ukryty URL != kontrola dostępu.
- Koszt rzeczywistych wywołań dostawców AI dla prac dokumentacyjnych: $0 domyślnie; każda karta z kosztem > $0 musi go jawnie wykazać w Raporcie Zamknięcia.

## NADRZĘDNA ZASADA ZAMKNIĘCIA KAŻDEJ KARTY (Z DOPISKIEM NEGATYWNEGO WERYFIKATORA — JEVIS / TERMINAL-BENCH)

> „Karta jest gotowa do odbioru, gdy potrafimy pokazać nie tylko poprawny przebieg, ale także przypadek, w którym HQ odmawia ogłoszenia sukcesu — i wskazuje dlaczego.”

Inspiracje: JEVIS — negatywny weryfikator: weryfikator musi umieć odrzucić wiarygodnie wyglądający, ale fałszywy wynik; Terminal-Bench — zadanie zaliczone dopiero wtedy, gdy testy końcowe faktycznie rozróżniają sukces od pozoru sukcesu.

**Grokbot oddaje dla każdej karty (Raport Zamknięcia — 8 elementów):**

- (1) ID karty i wersja bazowa (wersja HQ + hash commita, od którego zaczęto pracę).
- (2) Zmienione pliki (pełna lista ścieżek w repozytorium).
- (3) Decyzja o zmianie zakresu (co dodano / pominięto względem karty i dlaczego; brak zmian = jawne „bez zmian zakresu”).
- (4) Wykonane testy z wynikiem (komenda, liczba kontroli, PASS/FAIL, czas).
- (5) Dowód pozytywny ORAZ dowód negatywny: co najmniej jeden wiarygodny wynik fałszywie poprawny dla STOP, kosztu, prywatności i publikacji, który test faktycznie odrzuca — bez tego status brzmi: `ścieżka poprawna sprawdzona; fałszywy sukces niewykluczony`.
- (6) Nieweryfikowane przypadki (czego nie dało się sprawdzić i dlaczego).
- (7) Plan cofnięcia (konkretne kroki: revert commita, przywrócenie plików, wpływ na dane).
- (8) Koszt rzeczywistych wywołań ($0 domyślnie; każdy wydatek z kwotą USD/PLN i źródłem).

**Dowód negatywny obowiązkowo w domenach:** STOP · koszt · prywatność · publikacja. Bez niego status karty brzmi: `ścieżka poprawna sprawdzona; fałszywy sukces niewykluczony`.

## STATUSY KART

| Status | Znaczenie | Wkład w postęp |
|---|---|---|
| `PROPOZYCJA` | Pomysł zapisany w planie; zakres i kolejność mogą się jeszcze zmienić; nie wolno zaczynać kodu bez decyzji Luka/Carbona. | 0% |
| `W KOLEJCE` | Zatwierdzona do realizacji, czeka na spełnienie zależności i swój numer PROMPT. | 0% |
| `W TRAKCIE` | Grokbot pracuje nad kartą (gałąź/commit w toku), bez wdrożenia na produkcję. | 35% |
| `DO ODBIORU PRZEZ CARBONA` | Grokbot oddał komplet 8 elementów Raportu Zamknięcia; Carbon weryfikuje dowód pozytywny i negatywny. | 70% |
| `SPRAWDZONE NA TESTOWYM` | Odbiór Carbona zaliczony, zmiana sprawdzona na środowisku testowym / offline (bez produkcji). | 85% |
| `WDROŻONE` | Na produkcji, z hashem commita, wersją i zielonymi bramkami (night-audit, verify:browser, verify:live). | 100% |
| `WYCOFANE` | Cofnięte zgodnie z planem cofnięcia; wycofanie zapisane jako osobne zdarzenie (nie kasuje historii). | 0% |

## TABELA ZBIORCZA

| # | ID | Faza | Status | Zależności | Tytuł |
|---|---|---|---|---|---|
| 1 | #217 | Kolejka | WDROŻONE | — | Pełna 5-biegowa skrzynia LOW · MED · HIGH · XHIGH · MAX + darmowe XHi ($0) w AI Studio Helium + Strażnik Opłacalności „IQ vs $” + Kalkulator NBP PHP ⇄ PLN ⇄ USD ⇄ EUR |
| 2 | #218 | Kolejka | WDROŻONE | #217 | Automatyczny Radar Premier Modeli 24h na 4 frontach (Claude Opus 5.6 + Sonnet 5.6, OpenRouter + Batch, XField Auto-Sync, Genspark Live Scanner, Perplexity Live Scanner) + ⭐ Moje Flagowce Luka + wtyczka 3.0.56 |
| 3 | #219 | Kolejka | WDROŻONE | #218 | #219 (HQ-00) — Inwentaryzacja i dokumentacja wykonania (docs/HQ-00-inwentaryzacja.md) |
| 4 | #221 | Kolejka | WDROŻONE | #219, HQ-00 | #221 (HOTFIX-F1 + ODBIÓR HQ-00) — naprawa P0 F1: jawny wybór modelu ≠ cichy płatny failover (HTTP 409 na :free, OpenRouter płatnym i XField) |
| 1 | HQ-00 | Faza I | WDROŻONE | — | Inwentaryzacja i dokumentacja wykonania |
| 2 | HQ-01 | Faza I | WDROŻONE | HQ-00 | Wspierany PHP i próba odtworzenia HQ |
| 3 | HQ-02 | Faza I | WDROŻONE | HQ-00 | Wspólny identyfikator przebiegu (run_id) i zdarzenia wg schematu OpenTelemetry GenAI w SQLite |
| 4 | HQ-03 | Faza I | WDROŻONE | HQ-02 | Karta wykonania i uczciwy paragon |
| 5 | HQ-04 | Faza I | WDROŻONE | HQ-02 | Budżet, ponowienia i prawdziwy STOP |
| 6 | HQ-05 | Faza I | WDROŻONE | HQ-03, HQ-04 | Batch: stawki, wyniki częściowe i wznawianie |
| 7 | HQ-06 | Faza I | WDROŻONE | HQ-02 | Odporność integracji webowych i bezpieczny tryb ręczny (+ Dopisek Worker Kill & Zgodność Wersji) |
| 8 | HQ-07 | Faza I | WDROŻONE | HQ-02 | Huby: pochodzenie kontekstu („Model dostał”) i pakiet przekazania wątku |
| 9 | HQ-12 | Faza I | WDROŻONE | HQ-07 | „Sprawdź, co się zmieniło od tej decyzji” — Aktualność decyzji w Hubie |
| 10 | HQ-08 | Faza I | WDROŻONE | HQ-03, HQ-07 | Rada i Ślepa Arena: zestaw 30 ocen jakości |
| 11 | HQ-09 | Faza I | WDROŻONE | HQ-04, HQ-08 | Auto-Dobór w cieniu i uproszczone wejście |
| 12 | HQ-10 | Faza I | WDROŻONE | HQ-00 | Carbon Feed: prywatny plan i publiczny stan |
| 13 | HQ-11 | Faza I | WDROŻONE | HQ-05, HQ-06, HQ-08 | Czarna Skrzynka HQ (HQ-11 + HQ-11A + CircuitCourt / TigerBeetle / OpenRouter SSE Error): odtwarzanie, automatyczne skracanie awarii i kandydat promptu |
| 14 | HQ-13 | Faza I | WDROŻONE | HQ-10, HQ-11 | „Pokaż mi działające HQ bez klucza” — Demo Offline z dowodem wydania |
| 15 | BUILD-001 | Faza II | WDROŻONE | HQ-02, HQ-04 | Etap 01 — Kokpit & Skrzynka |
| 16 | BUILD-002 | Faza II | WDROŻONE | BUILD-001, HQ-10 | Etap 02 — Carbon Pack |
| 17 | BUILD-003 | Faza II | WDROŻONE | BUILD-002, HQ-11 | Etap 03 — Nagrywarka Lotu, Wykrywacz Sprzeczności i Żywa Dokumentacja |
| 18 | BUILD-004 | Faza II | WDROŻONE | BUILD-003, HQ-08 | Etap 04 — Doładowanie Jakości AI |
| 19 | BUILD-RE-001 | Faza III | WDROŻONE | HQ-04, BUILD-002 | MVP Zakładki RE + pierwszy przepis `identify-file` (Google Magika) |
| 20 | RE-002 | Faza III | WDROŻONE | BUILD-RE-001 | Odtwórz schemat danych (`qsv` · `sqlite-utils`) |
| 21 | RE-003 | Faza III | WDROŻONE | BUILD-RE-001, BUILD-003 | Porównaj kontrakty API (`oasdiff` · `Buf`) |
| 22 | RE-004 | Faza III | WDROŻONE | BUILD-RE-001, HQ-00 | Rozrysuj własne HQ (`PHP-Parser` · `Deptrac` · `dependency-cruiser` · `Mermaid`) |
| 23 | RE-005 | Faza III | WDROŻONE | BUILD-RE-001 | Zajrzyj do środka formatu (`Siegfried` · `Kaitai Struct Formats .ksy`) |
| 24 | RE-006 | Faza III | WDROŻONE | BUILD-RE-001 | Inwentaryzacja wydania (`Syft` · `ScanCode Toolkit`) |
| 25 | RE-007 | Faza III | WDROŻONE | BUILD-RE-001, RE-002 | „Zapisz jako przepis” (Pamięć Rozwiązanych Przypadków) |
| 26 | RE-008 | Faza III | WDROŻONE | RE-007, BUILD-004 | AI do doboru przepisu (`Structured Outputs`) |

## KOLEJKA BIEŻĄCA (#217–#221)

Prace przed / na starcie planu: dwa wdrożone prompty, inwentaryzacja HQ-00 (odebrana przez Carbona) i hotfix F1 (#221).

Postęp: 100% · WDROŻONE 4

### #217 — Pełna 5-biegowa skrzynia LOW · MED · HIGH · XHIGH · MAX + darmowe XHi ($0) w AI Studio Helium + Strażnik Opłacalności „IQ vs $” + Kalkulator NBP PHP ⇄ PLN ⇄ USD ⇄ EUR

- **ID:** #217
- **FAZA:** Kolejka Bieżąca (#217–#221)
- **KOLEJNOŚĆ:** 1
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** brak
- **WYDANIE / DOWÓD:** wersja v1.20261222.001059 · commity a315211 / ed207d4
- **DOWÓD:** data 2026-12-22 · wersja v1.20261222.001059 · metoda: SUITE 217 w Chromium i 5 kontroli #217 w night-audit

**Cel:** Dać Lukowi pełną kontrolę głębokości rozumowania jednym spójnym selektorem biegów, darmowy najwyższy bieg w AI Studio Helium oraz uczciwą podpowiedź, czy wyższy bieg jest wart swojej ceny, plus przelicznik walut na wyjazd na Filipiny.

**Pełna realizacja:**
- Skrzynia 5 biegów LOW · MED · HIGH · XHIGH · MAX we wszystkich miejscach wyboru modelu (kompozytor PC + HQ Pocket na S24 Ultra).
- AI Studio Helium: bieg XHi za $0 (thinkingLevel XHIGH, budżet 65 536 tokenów myślenia).
- Strażnik Opłacalności (Effort Advisor) „IQ vs $”: porównuje przyrost jakości z przyrostem kosztu i podpowiada bieg; nigdy sam nie wysyła promptu.
- Kalkulator podróżny NBP PHP ⇄ PLN ⇄ USD ⇄ EUR w panelu „Ile PLN” (PC + S24), z offline cache kursów.
- Nowa suita Chromium suiteX217; bramka: 3 088 kliknięć, 0 błędów; night-audit 185/185 PASS.

**Kryteria odbioru — pozytywne:**
- Wszystkie 5 biegów widoczne i zsynchronizowane góra/dół; XHi Helium oznaczone $0; przelicznik działa offline z ostatnim kursem NBP.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Kliknięcie biegu lub pigułki Strażnika nie wysyła promptu (0 × POST /api/chat w suiteX217).

**Testy:**
- npm run verify:browser (suiteX217) — 3 088 kliknięć, 0 błędów
- node scripts/night-audit.mjs — 185/185 PASS

**Plan cofnięcia:**
- git revert a315211 ed207d4 + ponowny build i deploy dist/ poprzedniej wersji v1.20261221.214222.

**Wzorce GitHub:** —

### #218 — Automatyczny Radar Premier Modeli 24h na 4 frontach (Claude Opus 5.6 + Sonnet 5.6, OpenRouter + Batch, XField Auto-Sync, Genspark Live Scanner, Perplexity Live Scanner) + ⭐ Moje Flagowce Luka + wtyczka 3.0.56

- **ID:** #218
- **FAZA:** Kolejka Bieżąca (#217–#221)
- **KOLEJNOŚĆ:** 2
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** #217
- **WYDANIE / DOWÓD:** wersja v1.20261222.012406 · commity 5754fdb / 751c16e · wtyczka 3.0.56
- **DOWÓD:** data 2026-12-22 · wersja v1.20261222.012406 · metoda: SUITE Auto-Radar w Chromium i 8 kontroli #218 w night-audit

**Cel:** HQ samo wykrywa premiery modeli na 4 frontach i podnosi rodziny modeli na nowsze generacje bez zmian w kodzie, a Luk ma swoje flagowce zawsze na górze.

**Pełna realizacja:**
- OpenRouter: Claude Opus 5.6 ($4/$20, 1M) i Claude Sonnet 5.6 ($2/$10, 1M) we Flagowcach, Modelach średnich, Wszystkich modelach, Radzie, Trybach Bojowych, Auto-Dopytywaczu i HQ Pocket; auto-upgrade rodzin (Opus, Sonnet, Fable, GPT Astra/Sol, Gemini Carbon/Neon, Grok) na wyższe generacje z żywego katalogu (5.7 / 6.0 / 7.0…), nigdy w dół; jawny reasoning.effort (low/medium/high/xhigh/max) dla Claude Sonnet/Opus 5.6+ w czacie i Batch -50%.
- Skaner OR co 12 h + „↻ Skanuj premiery teraz”, plakietka 🆕 NOWOŚĆ przez 72 h.
- ⭐ Moje Flagowce Luka na górze każdej dolnej szuflady + gwiazdki ⭐ (localStorage, 0 × /api/chat).
- XField: auto-check co 12 h — nowe modele tekstowe w 🔥 Extreme Pro z 🆕 LIVE i licznikiem Extreme Pro (N).
- Genspark i Perplexity Pro: wtyczka 3.0.56 (permissions bez zmian) raz na 12 h i na żądanie skanuje menu modeli (HQ_WEB_MODELS_DISCOVERED), przy ➤ WYŚLIJ wybiera dokładnie targetModelLabel z rodzinnym fallbackiem; modele 🔒 Max nigdy nieklikane.
- Pigułka 📡 Auto-Radar modeli: OR ✓ · XField ✓ · Genspark ✓ · Perplexity ✓ z godziną ostatniego skanu; naprawione dwa uszkodzone escape'y regexów w content-council.js.

**Kryteria odbioru — pozytywne:**
- Mock OR Claude Opus/Sonnet 5.7 → automatycznie w ⭐ Moje Flagowce, Wszystkich modelach i szufladzie; nowy model XField → Extreme Pro.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Skan i gwiazdki nie wysyłają promptu (0 × /api/chat); wersja EN bez polskich słów; rodzina nigdy nie spada na starszą generację.

**Testy:**
- npm run verify:browser — 9 suit (w tym suiteAutoModelRadar), 3 104 kliknięcia, 0 błędów
- node scripts/night-audit.mjs — 193/193 PASS
- npm run verify:live — PASS
- zdalne php -l chat.php i batch.php — bez błędów

**Plan cofnięcia:**
- git revert 5754fdb 751c16e; deploy dist/ v1.20261222.001059; wtyczka: przywrócenie folderu 3.0.55 na dysku przed deployem (żelazna kolejność dysk → serwer).

**Wzorce GitHub:** —

### #219 — #219 (HQ-00) — Inwentaryzacja i dokumentacja wykonania (docs/HQ-00-inwentaryzacja.md)

- **ID:** #219
- **FAZA:** Kolejka Bieżąca (#217–#221)
- **KOLEJNOŚĆ:** 3
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** #218
- **KARTA PLANU:** HQ-00
- **WYDANIE / DOWÓD:** commity bc66798 · dokument docs/HQ-00-inwentaryzacja.md · odbiór Odbiór Carbona 2026-12-22: 100% PASS → WDROŻONE (PROMPT #221)
- **DOWÓD:** data 2026-12-22 · wersja v1.20261222.012406 · metoda: Ta sama praca co HQ-00: przegląd dokumentu i odbiór Carbona 2026-12-22: 100% PASS

**Cel:** Czysty odczyt stanu po #218: 3 ścieżki wykonania, mapa plików i źródeł prawdy, macierz gotowości, nieweryfikowane przypadki — zero zmian w kodzie, zero deployu, $0.0000 API.

**Pełna realizacja:**
- F1 (P0): główny czat wysyła allowPaidFailover:false przy każdym /api/chat → serwer zwraca HTTP 409 „Żelazna blokada $0.00” dla każdego modelu OpenRoutera (także :free) i XField. → NAPRAWIONE w #221 (HOTFIX-F1): jawny wybór modelu ≠ cichy płatny failover.
- F2 (P1): brak wspólnego run_id; generation_id OpenRoutera nigdzie niezapisywany.
- F3 (P1): ■ STOP silników Web (Genspark/Perplexity/Gemini) działa tylko po stronie HQ — karta robocza wtyczki pracuje dalej do DONE lub limitu 420 s.
- F4 (P1): w Radzie Mędrców Sędzia może wystartować po STOP (nowy AbortController), potem Auto-Mail/Auto-Zapis bez flagi stoppedByUser.
- F5 (P1): paragon OpenRoutera bez usage (STOP, zerwanie, timeout) liczony stawką domyślną $0.20/$0.60 za 1M — zaniżenie ok. 20–33× dla Opus 5.6.
- F6 (P2): twardy timeout cURL 180 s na strumieniu OpenRoutera i XField, także dla XHIGH/MAX.
- F7 (P2): Batch bez podwójnego rabatu w koszcie rzeczywistym, ale 3 różne wzory szacunku; saved_usd zakłada dokładnie -50%.
- F8 (P2): wyścig webhook/poller przy Batch single — brak blokady idempotencji (możliwe 2 rozmowy i 2 wpisy usage_logs).
- F9 (P2): portfele XField/Extreme tworzą 2 wiersze usage_logs na odpowiedź (ryzyko podwójnego liczenia).
- F10 (info): PHP produkcyjne 8.1.34 (CLI i nagłówek web); żaden skrypt nie sprawdza wersji runtime.

**Kryteria odbioru — pozytywne:**
- Dokument zawiera 7 punktów kontrolnych dla każdej z 3 ścieżek, mapę plików, SSOT, macierz gotowości, nieweryfikowane przypadki i plan cofnięcia.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Dowód „zero zmian produkcyjnych”: git diff bc66798^..bc66798 dotyka wyłącznie docs/HQ-00-inwentaryzacja.md; public/version.json bez zmian.

**Testy:**
- Offline harness PHP na prawdziwych funkcjach strażników (poza repo), $0.0000
- Odczyt read-only SSH: wersja PHP 8.1.34

**Plan cofnięcia:**
- git revert bc66798 (usuwa wyłącznie docs/HQ-00-inwentaryzacja.md); brak deployu → brak wpływu na produkcję.

**Wzorce GitHub:** —

### #221 — #221 (HOTFIX-F1 + ODBIÓR HQ-00) — naprawa P0 F1: jawny wybór modelu ≠ cichy płatny failover (HTTP 409 na :free, OpenRouter płatnym i XField)

- **ID:** #221
- **FAZA:** Kolejka Bieżąca (#217–#221)
- **KOLEJNOŚĆ:** 4
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** #219, HQ-00
- **KARTA PLANU:** HQ-00 → HQ-04 (F1)
- **WYDANIE / DOWÓD:** wersja v1.20261222.024306 · commity f32d10b · odbiór HQ-00 odebrane przez Carbona 2026-12-22 (100% PASS)
- **DOWÓD:** data 2026-12-22 · wersja v1.20261222.024306 · metoda: Harness PHP w night-audit: 4 dowody pozytywne i 3 negatywne (#221)

**Cel:** Natychmiast usunąć błąd P0 F1 wykryty w HQ-00: allowPaidFailover:false miał blokować wyłącznie AWARYJNE przełączenie na płatny model, a blokował każde wywołanie OpenRoutera (także :free) i XField — przy zachowaniu Żelaznego Prawa $0.00.

**Pełna realizacja:**
- Modele $0.00 (OpenRouter :free, openrouter/free, AI Studio · Helium $0, Web) nigdy nie dostają HTTP 409 przez allowPaidFailover:false; przy allowPaidFailover:false serwer nie robi żadnego płatnego fallbacku (zdjęcie :free, przejście na płatny po 429/503) — limit :free zwraca uczciwy błąd za $0.00.
- Jawnie wybrany płatny model (➤ WYŚLIJ w Czacie HQ, jawnie obsadzony agent/sędzia Rady, płatny slot Master-Biblii): serwer wykonuje dokładnie ten model (requestedModel / explicitPaidIntent) z zachowaniem Limitu max USD.
- Tryb ściśle $0.00 (zeroSpendLock / strictFreeOnly / silnik $0): każdy płatny model jako zastępstwo lub przemyt = twarde HTTP 409 „Żelazna blokada $0.00”.
- Serwer: server/api/chat.php — hq_model_is_zero_cost, hq_spend_policy, hq_paid_model_verdict, hq_guard_paid_failover; hq_arm_wallet_guard, hq_guard_paid_cap i hq_apply_ha_failover korzystają z jednego werdyktu. Klient: src/chat.tsx, src/api.ts, src/hub-bible-run.ts wysyłają requestedModel + zeroSpendLock + explicitPaidIntent. Wtyczka 3.0.56 bez zmian.

**Kryteria odbioru — pozytywne:**
- Offline harness PHP (prawdziwe funkcje z chat.php): P1 :free, P2 anthropic/claude-opus-5.6, P3 xfield/deepseek-v4.1-flash-1214-uncensored, P4 agent Rady — wszystkie przy allowPaidFailover:false bez 409.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- N1 cichy płatny failover po 429 z :free / z Web $0 / z jawnego Opus na zapas hermes → 409; N2 zdjęcie :free po stronie backendu → 409; N3 przemyt płatnego modelu w zeroSpendLock / strictFreeOnly oraz Limit max $0.00 → 409.
- Kontrola dyskryminacji: ten sam harness na kodzie sprzed poprawki (751c16e) dostaje 409 dla P1–P4 — test nie jest atrapą.

**Testy:**
- node scripts/night-audit.mjs --report (harness F1: 4 pozytywne + 3 negatywne + kontrola dyskryminacji)
- php -l lokalnie i zdalnie na server/api/chat.php
- npm run build + pełne npm run verify:browser (Chromium w Linuxie) + npm run verify:live

**Plan cofnięcia:**
- git revert f32d10b (+ commit backfill) i ponowne wgranie dist/ oraz api/chat.php z wydania v1.20261222.012406 (751c16e) — przywraca stan sprzed hotfixu, łącznie z błędem F1.

**Wzorce GitHub:** —

## FAZA I — RDZEŃ PRAWDY, NIEZAWODNOŚCI, ROZLICZEŃ I CZARNEJ SKRZYNKI (HQ-00 – HQ-13)

14 kart: jeden identyfikator przebiegu, uczciwy paragon, prawdziwy STOP, Batch bez fałszywych obietnic, odporność wtyczki, pochodzenie kontekstu Huba, oceny jakości, Carbon Feed, Czarna Skrzynka i demo offline.

Postęp: 100% · WDROŻONE 14

### HQ-00 — Inwentaryzacja i dokumentacja wykonania

- **ID:** HQ-00
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 1
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** brak
- **DOWÓD:** data 2026-12-22 · wersja v1.20261222.012406 · metoda: Przegląd dokumentu docs/HQ-00-inwentaryzacja.md (commit bc66798, bez zmian w kodzie); odbiór Carbona 2026-12-22: 100% PASS
- **LINKI:** docs/HQ-00-inwentaryzacja.md · commit bc66798 (#219) · odbiór Carbona 2026-12-22 (100% PASS) · hotfix F1: PROMPT #221

**Cel:** Zanim cokolwiek zostanie przebudowane: spisać, jak HQ NAPRAWDĘ wykonuje zlecenia na 3 ścieżkach, gdzie leżą źródła prawdy i co już istnieje — tak, by karty HQ-01–HQ-13 nie budowały niczego drugi raz i startowały od faktów, nie od założeń.

**Pełna realizacja:**
- 3 ścieżki wykonania opisane w 7 punktach kontrolnych (wejście UI i strażnicy, wywołanie zewnętrzne, zakończenie i błędy, paragon USD/PLN, zapis stanu i ID, STOP, testy FAKT vs OPIS): (A) OpenRouter na żywo (SSE), (B) Genspark Chat przez wtyczkę Chrome, (C) pojedynczy OpenRouter Batch.
- Mapa plików i źródeł prawdy (SSOT): front (src/chat.tsx, src/api.ts, src/webchat.tsx, src/council-run.ts), backend (server/api/chat.php, batch.php, bootstrap.php, brain.php, seal.php), wtyczka (chrome-extension/*), bramki (scripts/night-audit.mjs, scripts/e2e-real-browser.mjs).
- Porównanie stanu kodu z carbon-feed.md i night-audit.md (co publiczne podsumowanie obiecuje, a co kod faktycznie robi).
- Macierz gotowości HQ-01–HQ-11: JUŻ ISTNIEJE / DROBNY DOPISEK / FAKTYCZNIE BRAKUJE. Uwaga: macierz w HQ-00 używała tematów roboczych; mapowanie na właściwe karty #220 — run_id → HQ-02; STOP end-to-end → HQ-04; Paragon → HQ-03; Żelazne blokady $0 / Failover (naprawa F1) → HQ-04; Błędy, ponowienia, limity (F6) → HQ-04/HQ-05; Prywatność Huba → HQ-07; Czarna skrzynka → HQ-11; Niezawodność Batch (F7, F8) → HQ-05; Kontrakt wtyczki (F3) → HQ-06; Publikacja i dokumentacja → HQ-10; Negatywny weryfikator → Zasada Nadrzędna + HQ-11.
- Wnioski F1–F10 (szczegóły w Kolejce Bieżącej #219): F1 P0 allowPaidFailover:false → HTTP 409 dla OpenRouter/XField; F2 brak run_id/generation_id; F3 Web STOP tylko po stronie HQ; F4 Sędzia Rady po STOP; F5 fallback $0.20/$0.60; F6 timeout 180 s; F7 brak podwójnego rabatu Batch, ale 3 wzory szacunku; F8 wyścig webhook/poller Batch single; F9 podwójne wiersze usage_logs dla portfeli; F10 PHP runtime 8.1.34.
- Zero zmian produkcyjnych: jedyny zmieniony plik to docs/HQ-00-inwentaryzacja.md; bez podbicia wersji, bez deployu, $0.0000 wywołań dostawców AI.
- Odbiór: Carbon odebrał kartę HQ-00 (commit bc66798) 2026-12-22 z wynikiem 100% PASS → WDROŻONE. Pierwszy wniosek F1 (P0) naprawiony od razu w #221 (HOTFIX-F1); pozostałe F2–F10 czekają na karty HQ-01..HQ-11.

**Kryteria odbioru — pozytywne:**
- Każda z 3 ścieżek ma komplet 7 punktów kontrolnych z odwołaniami plik:linia do commita bazowego 751c16e.
- Macierz gotowości wskazuje dla każdej karty, co istnieje, co jest drobnym dopiskiem i czego faktycznie brakuje.
- Nieweryfikowane przypadki wypisane jawnie (F1 na produkcji, F4, F5, F8/F9, DOM Genspark/Perplexity, konfiguracja PHP per katalog).

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Dowód braku zmian: diff commita bc66798 zawiera wyłącznie docs/HQ-00-inwentaryzacja.md — gdyby dotknął src/*, server/api/*, chrome-extension/* lub public/version.json, odbiór jest odrzucony.
- Ustalenie F1 pokazuje, że dotychczasowe 185/185 i 193/193 PASS NIE wykryły HTTP 409 — to wzorcowy przykład „fałszywego sukcesu”, który bramki muszą odtąd łapać.

**Testy:**
- Offline harness PHP na prawdziwych funkcjach hq_guard_paid_cap / hq_paid_spend_allowed (poza repo, bez sieci).
- Read-only SSH: php -v i nagłówek odpowiedzi web → 8.1.34.
- git show --stat bc66798 → 1 plik.

**Plan cofnięcia:**
- git revert bc66798 && git push origin master — usuwa wyłącznie dokument; produkcja nietknięta, więc bez deployu.

**Wzorce GitHub:** ADR (Architecture Decision Records) — format zapisu ustaleń · Pact / kontrakty — inspiracja dla macierzy JUŻ ISTNIEJE / BRAKUJE

### HQ-01 — Wspierany PHP i próba odtworzenia HQ

- **ID:** HQ-01
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 2
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-00
- **WYDANIE / DOWÓD:** wersja v1.20261222.024306 · commity #222 (dokumentacja + próba DR, bez zmian w kodzie wykonawczym) · wtyczka 3.0.56 · dokument docs/HQ-01-php-i-odtwarzanie.md · odbiór Carbon 2026-12-22 (#223): SPRAWDZONE NA TESTOWYM; czeka na przełączenie MultiPHP przez Luka
- **DOWÓD:** data 2026-12-22 · wersja v1.20261222.101708 · metoda: npm run verify:dr 47/47 PASS; żywy PHP 8.4.29 potwierdzony przy #224 (status WDROŻONE w tym wydaniu)
- **LINKI:** docs/HQ-01-php-i-odtwarzanie.md · scripts/dr-restore-drill.mjs · npm run verify:dr · https://raw.githubusercontent.com/hoody1333/hq-carbon-status/main/night-audit.md

**Cel:** Udowodnić, że HQ da się w razie awarii odtworzyć od zera na wspieranej wersji PHP — bez zgadywania, bez dotykania produkcji i bez wysyłki jakichkolwiek zleceń lub maili.

**Pełna realizacja:**
- POTWIERDZENIE PRODUKCJI (#224, 2026-12-22 10:17): żywy runtime HTTP na hq.lukjohn.com działa już na PHP 8.4.29 (alt-php84, LiteSpeed, potwierdzone nagłówkiem X-Powered-By: PHP/8.4.29 oraz blokiem cPanel handler w .htaccess zachowywanym przez scripts/htaccess-preserve.mjs). Karta HQ-01 domknięta jako WDROŻONE; podkarta HQ-01B (Lista zaufanych urządzeń + niezależny klucz pieczęci SHA-512) pozostaje w kolejce.
- ODBIÓR CARBONA (#223, 2026-12-22): kod i próba DR są w 100% gotowe na alt-php84/85 (po #223 w kodzie nie ma już ani jednego curl_close(), a deploy zachowuje blok cPanel handler w .htaccess, F13). Zostało tylko kliknięcie Luka w cPanel MultiPHP Manager (instrukcja w docs/HQ-01-php-i-odtwarzanie.md).
- Runtime produkcji (odczyt, bez zmian): CLI i HTTP = PHP 8.1.34 (ea-php81, domyślna systemowa, LiteSpeed LSAPI), brak AddHandler w .htaccess, .user.ini tylko log błędów. Zainstalowane i wybieralne w MultiPHP: ea-php82 8.2.37, alt-php83 8.3.38, alt-php84 8.4.29, alt-php85 8.5.14, alt-php86 8.6.1 — wszystkie z pdo_sqlite/sqlite3/curl/mbstring/openssl/zip (SQLite 3.55).
- Zgodność: php -l 30/30 api/*.php na alt-php84/85/86 = 0 błędów i 0 deprecacji kompilacji; runtime pod E_ALL na PHP 8.4.29 (izolowany kontener) = 0 Deprecated/Warning/Notice/Fatal, 0 HTTP 5xx. Jedyna deprecacja 8.5: curl_close() ×41 w 14 plikach (no-op od 8.0) — opisana łatka zgodna z 8.1 i 8.4/8.5, niewdrożona.
- Próba odtworzenia: scripts/dr-restore-drill.mjs (npm run verify:dr) — syntetyczna instancja zbudowana prawdziwym API (rozmowa z pieczęcią SHA-512, Hub + Master-Biblia + notatka, załącznik, zadanie Batch in_progress w żywym WAL), kopia VACUUM INTO + manifest SHA-256, weryfikator przed startem PHP, kwarantanna kluczy i SMTP, odtworzenie na pusty cel, start PHP 8.4 w osobnej przestrzeni sieciowej z licznikami wyjść, SMTP i mail().
- Sesje 365 dni: bezstanowe cookie HMAC, przesuwane; brak listy urządzeń i cofnięcia pojedynczego urządzenia; rotacja session_secret wylogowuje wszystkich, ale psuje weryfikację pieczęci — rekomendacja podkarty HQ-01B (Zaufane urządzenia).
- Instrukcja przełączenia i natychmiastowego cofnięcia PHP w cPanel MultiPHP Manager (GUI) + ostrzeżenie F13 (deploy nadpisuje .htaccess) w docs/HQ-01-php-i-odtwarzanie.md; kontrola runtime PHP (CLI = HTTP, minimum 8.1) i próba DR wpięte do night-audit.
- Podkarta HQ-01B: Lista zaufanych urządzeń i niezależny klucz pieczęci SHA-512 (z F15). Sesje mają być odwoływalne pojedynczo, a rotacja klucza sesji nie może psuć weryfikacji pieczęci rozmów.

**Kryteria odbioru — pozytywne:**
- Odtworzona kopia: logowanie i sesja 365 dni, rozmowa z pieczęcią SHA-512 = źródło, Hub + Master-Biblia bajt w bajt + notatka, załącznik (SHA-256 bajtów), zadanie Batch widoczne jako in_progress, eksport Huba i DOCX, czat SSE na atrapie — 47/47 PASS; odtworzenie z weryfikacją mediana 5.2 ms (5 przebiegów), start PHP ≈ 80 ms.
- Raport zgodności PHP 8.1.34 → 8.4/8.5: 8.4 gotowe bez zmian w kodzie; 8.5 po usunięciu curl_close(); rekomendacja alt-php84 teraz, alt-php85 później.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- NEG#1: usunięty plik załącznika → weryfikator zgłasza brak, endpoint media zwraca HTTP 404 i 0 B (nie fałszywe 200) — PASS.
- NEG#2: ucięta / uszkodzona kopia SQLite → odmowa (integrity_check ≠ ok: database disk image is malformed), w celu nie powstaje baza, PHP nie startuje; kontrola: bez weryfikatora PHP wstaje na pustej bazie — PASS.
- NEG#3: 0 wyjść API, 0 połączeń SMTP, 0 mail(), 0 wywołań AI przy starcie, odtworzeniu i odczytach (w tym Batch); kontrola dyskryminacji: kopia bez kwarantanny próbuje odpytać openrouter.ai i licznik to łapie — PASS.
- Night-audit z fałszywą wersją PHP 7.4 oraz rozjazdem CLI 8.1 ≠ HTTP 8.4 zgłasza FAIL — PASS.

**Testy:**
- npm run verify:dr — 47/47 PASS (≈ 3.2 s, izolowana sieć, $0.0000)
- php -l alt-php84/85/86 na 30 plikach api — 0 błędów, 0 deprecacji
- PRAGMA integrity_check + SHA-256 manifestu przed startem PHP
- Liczniki wyjść / SMTP / mail() = 0 + canary
- night-audit: kontrola runtime PHP, próba DR, runbook bez wycieków, zamrożona wersja wydania

**Plan cofnięcia:**
- Karta nie zmienia produkcji (PHP 8.1.34 i wersja v1.20261222.024306 bez zmian); cofnięcie = git revert commita #222 (dokument, skrypt próby, kontrole audytu, status karty) + ponowne generate-roadmap i wgranie /dziennik-prac/. Przełączenie PHP przez Luka cofa się w MultiPHP Manager (Inherit / ea-php81) — instrukcja w dokumencie.

**Wzorce GitHub:** php/php-src — polityka wspieranych wersji · SQLite Online Backup API / VACUUM INTO · Litestream — inspiracja spójnych kopii SQLite

### HQ-02 — Wspólny identyfikator przebiegu (run_id) i zdarzenia wg schematu OpenTelemetry GenAI w SQLite

- **ID:** HQ-02
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 3
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-00
- **WYDANIE / DOWÓD:** wersja v1.20261222.043055 · commity #223 (HQ-02) · wtyczka 3.0.56 · dokument docs/HQ-02-wspolny-run-id.md
- **DOWÓD:** data 2026-12-22 · wersja v1.20261222.043055 · metoda: npm run verify:runs 46/46 PASS (#223); status WDROŻONE odnotowany w #224
- **LINKI:** docs/HQ-02-wspolny-run-id.md · scripts/verify-hq02-runs.mjs · npm run verify:runs · https://raw.githubusercontent.com/hoody1333/hq-carbon-status/main/night-audit.md

**Cel:** Każde zlecenie HQ dostaje jeden run_id, który spina wszystkie etapy, próby i identyfikatory dostawców — tak, by dało się bez zgadywania odpowiedzieć „co się stało, ile kosztowało i czy się skończyło” (naprawa F2).

**Pełna realizacja:**
- ODBIÓR CARBONA (#224, 2026-12-22): 100% PASS — karta HQ-02 oficjalnie WDROŻONA na produkcji (baza v1.20261222.043055).
- Migracja addytywna SQLite: tabele hq_runs (run_id, conversation_id, message_id, mode, config_version, planned_route_json, actual_route_json, run_status, billing_status, started_at/updated_at/finished_at, ttft_ms, duration_ms, provider_summary_json) i hq_run_events (idempotency_key UNIQUE, seq, stage, attempt, event_name, attrs_json, created_at) oraz kolumna usage_logs.run_id.
- Zdarzenia wg OpenTelemetry GenAI: gen_ai.client.operation.start / token.first / operation.progress / operation.finish / operation.error / stop.local / cancel.confirmed i gen_ai.billing.recorded; atrybuty gen_ai.system, gen_ai.request.model, gen_ai.response.id, gen_ai.usage.*.
- Maszyna stanów run_status: queued → running → partial → completed | error | stopped_locally | cancel_confirmed, plus indeterminate. Stan terminalny nigdy nie jest wskrzeszany (próba zapisuje się jako hq.resurrection_blocked). Osobny billing_status rośnie tylko w górę: unbilled → no_data → no_api_fee → estimated → billed_api.
- Ścieżka A: czat SSE, XField, AI Studio Helium i Rada (głosy scout/critic + Sędzia judge, sędzia zapasowy attempt 2) pod jednym run_id z generation_id dostawcy. Ścieżka B: Web przez wtyczkę z requestId; STOP daje stopped_locally i no_api_fee. Ścieżka C: Batch z batch_id#custom_id, webhook i poller są idempotentne.
- API: GET /api/runs (run_id / conversation_id / message_id; starsze rozmowy dają 200 {ok:true, legacy:true, runs:[], events:[]}) oraz POST /api/runs/stop. Prywatność: zero treści promptu, odpowiedzi i rozumowania w zdarzeniach. Wyłącznik HQ_TELEMETRY_RUNS_ENABLED=0.
- Higiena wydania: F14 (usunięte curl_close() ×41 w 14 plikach), F13 (scripts/htaccess-preserve.mjs zachowuje bloki cPanel w .htaccess przy deployu), F11 (pieczęć SHA-512 odświeżana po odpowiedzi AI Studio · Helium).

**Kryteria odbioru — pozytywne:**
- POS#1: jedno zlecenie Rady (3 głosy + Sędzia) daje 1 run_id i pełne drzewo etapów i prób z 4 ID generacji. Czat SSE zapisuje TTFT, czas, tokeny i koszt, a usage_logs.run_id jest powiązane. Web STOP daje stopped_locally + no_api_fee z requestId. Batch przechodzi queued → completed z batch_id#custom_id. PASS.
- POS#2: spóźnione rozliczenie podnosi wyłącznie billing_status (run_status bez zmian). PASS.
- POS#3: starsza rozmowa bez run_id się otwiera i eksportuje (DOCX + wydruk), a GET /api/runs zwraca dla niej legacy:true i HTTP 200. PASS.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- NEG#1: zatruty duplikat zdarzenia finish daje 1 wiersz i 1 koszt (kontrola dyskryminacji: inny klucz daje 2 wiersze). PASS.
- NEG#2: spóźnione usage około 3 s po STOP podnosi billing do billed_api, ale run_status zostaje stopped_locally, a próba wskrzeszenia jest zalogowana. PASS.
- NEG#3: skan tabel zdarzeń pod kątem kanarków treści promptu, odpowiedzi i myślenia nic nie znajduje (znalezienie oznaczałoby FAIL). PASS.
- NEG#4: GET /api/runs bez sesji daje 401, zły run_id daje 422. PASS.

**Testy:**
- npm run verify:runs (scripts/verify-hq02-runs.mjs): 46/46 PASS, izolowana sieć (unshare -rn), atrapa dostawców, PHP 8.4 pod E_ALL, $0.0000
- Maszyna stanów (wszystkie przejścia dozwolone i zabronione), odwrócona kolejność zdarzeń, wyłącznik telemetrii
- node scripts/htaccess-preserve.mjs --self-test (F13: 4 dowody pozytywne + 1 negatywny)
- php -l lokalnie 8.4 oraz zdalnie 8.1 i alt-php85; npm run verify:dr; npm run verify:browser (Chromium w Linuksie); night-audit --report

**Plan cofnięcia:**
- git revert commitów #223 i ponowne wgranie api/*.php oraz dist/ z wydania v1.20261222.024306. Tabele hq_runs i hq_run_events oraz kolumna usage_logs.run_id są addytywne i mogą zostać. Natychmiastowe wyłączenie bez deployu: HQ_TELEMETRY_RUNS_ENABLED=0.

**Wzorce GitHub:** open-telemetry/semantic-conventions — GenAI spans & events · OpenRouter generation API (generation_id → koszt) · Stripe idempotency keys — wzorzec idempotentności

### HQ-03 — Karta wykonania i uczciwy paragon

- **ID:** HQ-03
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 4
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-02
- **WYDANIE / DOWÓD:** wersja v1.20261222.101708
- **DOWÓD:** data 2026-12-22 · wersja v1.20261222.101708 · metoda: npm run verify:receipts 9/9 PASS i verify:browser 3120 kliknięć, 0 błędów (#224); status WDROŻONE odnotowany w #225
- **LINKI:** docs/HQ-03-karta-wykonania-i-paragon.md · scripts/verify-hq03-receipts.mjs · src/execution-card.tsx · server/api/runs.php · server/api/bootstrap.php · server/api/audit.php · server/api/batch.php

**Cel:** Pod każdą odpowiedzią jeden rozwijany widok, który mówi prawdę: jaka trasa była planowana, jaka faktycznie poszła, ile to trwało i ile kosztowało — z twardym rozróżnieniem kosztu rozliczonego, szacowanego, darmowego i nieznanego (naprawa F5, F7, F9).

**Pełna realizacja:**
- Jeden rozwijany widok pod odpowiedzią BEZ przebudowy kompozytora: plan vs faktyczna trasa, etapy, zmiana modelu (failover/downgrade effort), TTFT (czas do pierwszego tokenu) i czas całkowity.
- Twardy rozdział kategorii kosztu: `rozliczone przez API` vs `szacunek` vs `bez opłaty API / limit abonamentu` vs `brak danych`; prawdziwe `$0` ≠ `brak danych` (nigdy nie wyświetlać 0 tam, gdzie nie ma danych).
- Szacunek tylko ze stawek modelu (models-cache) zamiast domyślnego $0.20/$0.60 (F5); jeden wzór szacunku Batch (F7); deduplikacja wierszy portfela (F9).
- Utrwalenie źródła i czasu cennika oraz historycznego kursu PLN (NBP) przy każdym rachunku, aby zmiana cennika lub kursu NIE przepisywała starych rachunków.
- Dane karty pochodzą wyłącznie z run_id i zdarzeń HQ-02.

**Kryteria odbioru — pozytywne:**
- Odpowiedź OpenRoutera z usage.cost → `rozliczone przez API` z kwotą USD/PLN, źródłem cennika i datą kursu.
- Helium/Genspark → `bez opłaty API / limit abonamentu`.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Przebieg przerwany STOP bez usage NIE może pokazać `$0` ani `rozliczone` — oczekiwane `szacunek` lub `brak danych` (zatruty przypadek: Opus 5.6 bez usage).
- Zmiana cennika po fakcie: stary rachunek zostaje bit w bit identyczny (test porównujący przed/po).
- Portfel XField z dwoma wierszami usage_logs nie może podwoić sumy dziennej.

**Testy:**
- Testy jednostkowe klasyfikacji kosztu (4 kategorie × przypadki brzegowe)
- Chromium: rozwinięcie karty wykonania bez wysyłki promptu (0 × /api/chat)
- Test regresji cennika historycznego

**Plan cofnięcia:**
- Widok jest addytywny pod odpowiedzią — ukrycie flagą UI + git revert; zapisane metadane cennika zostają (nie szkodzą).

**Wzorce GitHub:** OpenRouter usage accounting (usage.cost, generation stats) · Langfuse / Helicone — wzorce widoku trace + koszt · NBP Web API — kursy historyczne Tabeli A

### HQ-04 — Budżet, ponowienia i prawdziwy STOP

- **ID:** HQ-04
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 5
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-02
- **WYDANIE / DOWÓD:** wersja v1.20261222.121520
- **DOWÓD:** data 2026-12-22 · wersja v1.20261222.121520 · metoda: npm run verify:stop-budget 7/7 PASS (#225); status WDROŻONE odnotowany w #226
- **LINKI:** docs/HQ-04-budzet-ponowienia-i-stop.md · scripts/verify-hq04-stop-budget.mjs · server/api/route-guard.php · src/council-run.ts · chrome-extension/background.js · npm run verify:stop-budget

**Cel:** Jedno centralne miejsce decyduje, czy trasa wolno wydać pieniądze, ile i kiedy się zatrzymać — a STOP naprawdę zatrzymuje i nigdy nie kłamie o anulowaniu (naprawa F1 P0, F3, F4, F6).

**Pełna realizacja:**
- Centralna kwalifikacja trasy (jedna funkcja backendu): tryb $0 / płatny / limit USD / prywatność Huba / dozwolone narzędzia; naprawa F1 P0 — rozdzielenie semantyki `allowPaidFailover:false` (zakaz płatnego zastępstwa) od „zakazu wydatków” (np. osobna flaga strictFreeOnly), aby płatne modele OpenRoutera/XField nie dostawały HTTP 409.
- Tryb bez opłaty API nigdy nie uruchamia płatnych narzędzi ani płatnego zastępstwa — nawet po 429 / 5xx.
- Atomowa lokalna rezerwacja budżetu przed próbami równoległymi (Rada, Turniej): rezerwacja → rozliczenie → zwolnienie nadwyżki, w jednej transakcji SQLite.
- Po utracie połączenia stan `niepewny` i uzgodnienie z dostawcą (generation_id / batch status) zamiast wznawiania w ciemno.
- STOP blokuje start sędziego i maila (flaga stoppedByUser w runCouncilDebate — F4), wysyła komunikat anulowania do wtyczki (F3) i NIE pokazuje „anulowano u dostawcy” bez potwierdzenia.
- Timeout zależny od biegu (XHIGH/MAX dłużej niż 180 s — F6); jawna sygnalizacja cichego downgrade'u effort w UI i zdarzeniach.
- Poszanowanie prywatności Huba w kwalifikacji trasy (prywatny Hub nie trafia do Web ani zewnętrznego API).
- Stan po #221 (HOTFIX-F1): F1 P0 NAPRAWIONE awaryjnie przed HQ-04 — server/api/chat.php (hq_spend_policy + hq_paid_model_verdict + hq_guard_paid_failover) rozdziela jawny wybór modelu (requestedModel / explicitPaidIntent) od cichego płatnego failoveru; zeroSpendLock / strictFreeOnly = twarde 409 dla płatnych; offline harness PHP w night-audit (4 dowody pozytywne + 3 negatywne). HQ-04 nadal ma zbudować JEDNĄ centralną kwalifikację trasy (budżet, ponowienia, prawdziwy STOP) — #221 to tylko hotfix strażnika.

**Kryteria odbioru — pozytywne:**
- Płatny model OpenRoutera w trybie płatnym przechodzi (brak 409); :free w trybie $0 przechodzi.
- STOP w trakcie strumienia: częściowa odpowiedź zapisana, stan `zatrzymany lokalnie`, koszt jako szacunek.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Tryb $0 + symulowane 429: próba płatnego failoveru musi być odrzucona (0 płatnych wywołań) — zatruty przypadek, który dziś mógłby „przejść”.
- STOP w Radzie: start Sędziego i Auto-Mail = 0; każde > 0 = FAIL.
- Brak potwierdzenia dostawcy po STOP → UI nie może pokazać `anulowanie potwierdzone`.
- Dwie równoległe próby przekraczające budżet: druga rezerwacja odrzucona.

**Testy:**
- Harness PHP strażników z realnym ciałem żądania z frontu (luka F1)
- Chromium: STOP w trakcie strumienia mock SSE + Rada
- Testy współbieżności rezerwacji budżetu (SQLite)
- Test timeoutu per bieg

**Plan cofnięcia:**
- Feature flag nowej kwalifikacji z powrotem do dotychczasowych strażników + git revert; rezerwacje budżetu są tabelą addytywną.

**Wzorce GitHub:** OpenRouter provider routing / allow_fallbacks · AbortController + SSE cancellation · Token bucket / budget reservation (Stripe-style holds)

### HQ-05 — Batch: stawki, wyniki częściowe i wznawianie

- **ID:** HQ-05
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 6
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-03, HQ-04
- **DOWÓD:** data 2026-12-22 · wersja v1.20261222.130037 · metoda: npm run verify:batch 8/8 PASS i SUITE 12 w Chromium (#226); status WDROŻONE odnotowany w #227

**Cel:** Batch -50% ma liczyć uczciwie, rozumieć częściowe porażki i nigdy nie dublować wyników ani po cichu nie przechodzić na droższe API (naprawa F7, F8).

**Pełna realizacja:**
- Weryfikacja stawek z #202/#206 — bez podwójnego rabatu; jeden wzór szacunku zamiast trzech (F7).
- Nazwa i logika bez fałszywej obietnicy sztywnego `-50%`: gdy cache/search/wyjątki dostawcy zmieniają rabat, UI pokazuje faktyczną stawkę.
- Wiązanie wyników wyłącznie po custom_id (nie po kolejności).
- Brak dublowania między webhookiem a pollingiem: blokada idempotencji `UPDATE … WHERE status IN (…)` także dla Batch single (F8).
- Rozróżnienie `completed` paczki od częściowych błędów pozycji (paczka zakończona ≠ wszystkie pozycje udane).
- Przycisk `Ponów tylko nieudane` za osobną, dwustopniową zgodą (koszt USD/PLN) — bez cichego przejścia na synchroniczne API.
- Polityka retencji plików wejścia/wyjścia Batch i prywatności Huba (prywatny Hub nie trafia do paczki).

**Kryteria odbioru — pozytywne:**
- Paczka z 10 pozycji (8 OK, 2 błąd) → stan `częściowy`, 8 wyników przypiętych po custom_id, koszt rzeczywisty z usage.cost.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Równoczesny webhook + poller: dokładnie 1 rozmowa i 1 wpis usage_logs (zatruty wyścig odtworzony w teście).
- Paczka `completed` z błędami pozycji nie może pokazać zielonego „wszystko gotowe”.
- `Ponów tylko nieudane` bez zgody = 0 wywołań; brak cichego fallbacku do API synchronicznego.

**Testy:**
- Testy kontraktu odpowiedzi batches (częściowy błąd, expired, cancelled)
- Test wyścigu webhook/poller na SQLite
- Chromium: dwustopniowa zgoda ponowienia

**Plan cofnięcia:**
- git revert; blokada idempotencji jest bezpieczna do pozostawienia; przycisk ponowienia za flagą.

**Wzorce GitHub:** OpenRouter / OpenAI Batch API (custom_id, error_file) · Idempotent webhook consumers (Stripe webhooks best practices)

### HQ-06 — Odporność integracji webowych i bezpieczny tryb ręczny (+ Dopisek Worker Kill & Zgodność Wersji)

- **ID:** HQ-06
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 7
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-02
- **DOWÓD:** data 2026-12-22 · wersja v1.20261222.162724 · metoda: npm run verify:web i SUITE 13 w Chromium (#227); status WDROŻONE odnotowany w #228

**Cel:** Wtyczka Chrome i silniki Web (Genspark, Perplexity, Gemini) mają jasny kontrakt stanów, przeżywają zmiany stron i restart service workera, a gdy coś pęka — HQ przechodzi w bezpieczny tryb ręczny zamiast udawać sukces.

**Pełna realizacja:**
- Kontrakt stanów adapterów wtyczki (wersjonowany, jeden plik typów komunikatów HQ_*): SEND → DELTA → DONE / ERROR / STOP.
- Lokalne próbki DOM (fixtures) dla każdego adaptera: logowanie wymagane, generowanie w toku, poprawna odpowiedź, sam plan zamiast raportu, zmieniony układ strony, pusty wynik.
- Zachowanie szkicu odpowiedzi i ręczne otwarcie oryginału (link do karty dostawcy) przy każdej porażce.
- Przeterminowany limit pokazywany jako `nieaktualny`, a nie `0%`.
- Zamykanie wyłącznie kart przeglądarki otwartych przez HQ (nigdy kart Luka).
- 4 obowiązkowe testy zgodności/odporności: (1) zgaszenie service workera MV3 w połowie zadania przed potwierdzeniem → przywrócenie z run_id lub stan `nierozstrzygnięty` BEZ ponownej wysyłki; (2) starsza wtyczka + nowy backend; (3) nowa wtyczka + starszy backend przy rollbacku; (4) HQ Pocket na telefonie bez wtyczki.
- Tabela zgodności wersji wtyczka × backend wzorowana na Pact / Interop (macierz testowana automatycznie).

**Kryteria odbioru — pozytywne:**
- Każda próbka DOM daje oczekiwany stan kontraktu; poprawna odpowiedź → DONE z treścią.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Próbka „sam plan zamiast raportu” i „pusty wynik” NIE mogą zostać oznaczone jako DONE/sukces.
- Worker kill w połowie: liczba ponownych wysyłek = 0 (zatruty przypadek: auto-retry po restarcie).
- Starsza wtyczka + nowy backend: jawny komunikat niezgodności zamiast cichej porażki.
- HQ Pocket bez wtyczki: silniki Web oznaczone jako niedostępne, nie „działające”.

**Testy:**
- Testy adapterów na lokalnych fixtures DOM (Chromium w Linuksie)
- Symulacja chrome.runtime restartu service workera
- Macierz zgodności 2×2 wersji
- Chromium 412×915 bez wtyczki

**Plan cofnięcia:**
- Wtyczka: żelazna kolejność — git push, sync folderu wtyczki na dysku Luka, dopiero potem deploy; rollback = przywrócenie poprzedniej wersji wtyczki tą samą kolejnością (test (3) gwarantuje zgodność).

**Wzorce GitHub:** pact-foundation/pact — contract testing · GoogleChrome/chrome-extensions-samples — MV3 service worker lifecycle · Playwright fixtures dla DOM

### HQ-07 — Huby: pochodzenie kontekstu („Model dostał”) i pakiet przekazania wątku

- **ID:** HQ-07
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 8
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-02
- **DOWÓD:** data 2026-12-22 · wersja v1.20261222.182626 · metoda: npm run verify:hubs i SUITE 14 w Chromium (#228); status WDROŻONE odnotowany w #230

**Cel:** Luk widzi dokładnie, co z Huba trafiło do modelu, może to odznaczyć przed wysyłką, a prywatny Hub nigdy nie wycieka do Web ani API.

**Pełna realizacja:**
- Rozwinięcie `Przejmij wątek` i `Dołącz do HUB-a` o panel „Model dostał”: źródło, wersja/data, strona/sekcja/ID przy każdym fragmencie.
- Możliwość odznaczenia fragmentu przed wysyłką + podgląd danych opuszczających HQ.
- Rozdział typów: `źródło` vs `synteza` vs `zatwierdzona decyzja`.
- Wykrywanie sprzeczności jako PROPOZYCJA zmiany (np. różne ceny/warunki w ofertach hoteli na Filipinach), nigdy automatyczna podmiana.
- Benchmark obecnego wyszukiwania vs SQLite FTS5 przed jakimkolwiek wektorem / embeddingami.
- Pełna blokada prywatnego Huba na silnikach Web i zewnętrznym API (wspólna z kwalifikacją trasy HQ-04).

**Kryteria odbioru — pozytywne:**
- Każdy fragment w „Model dostał” ma źródło i lokalizację; odznaczony fragment nie trafia do żądania.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Prywatny Hub + silnik Web/API: wysyłka zablokowana z powodem (zatruty przypadek: Hub oznaczony prywatny, ale Pamięć Huba ON).
- Odznaczony fragment obecny w ciele żądania = FAIL (test przechwytujący payload).
- Sprzeczność nie może sama nadpisać zatwierdzonej decyzji.

**Testy:**
- Przechwycenie payloadu /api/chat w Chromium (mock)
- Benchmark FTS5 vs obecne wyszukiwanie na zestawie zapytań
- Test blokady prywatnego Huba

**Plan cofnięcia:**
- Panel addytywny za flagą; blokada prywatności pozostaje (bezpieczna); git revert reszty.

**Wzorce GitHub:** SQLite FTS5 · Perplexity / Kagi — wzorzec cytowania źródeł · Anthropic contextual retrieval — pochodzenie fragmentów

### HQ-12 — „Sprawdź, co się zmieniło od tej decyzji” — Aktualność decyzji w Hubie

- **ID:** HQ-12
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 9
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-07
- **UWAGA KOLEJNOŚCI:** Wykonywana po HQ-07 (numeracja historyczna, kolejność wg zależności).
- **WYDANIE / DOWÓD:** wersja v1.20261222.225400 · commity 3147e44
- **DOWÓD:** data 2026-12-23 · wersja v1.20261222.225400 · metoda: npm run verify:freshness 45/45 PASS; odbiór Carbona 2026-12-23: 100% PASS

**Cel:** Dla zapisanej decyzji Luk jednym kliknięciem sprawdza, czy fragment źródła, na którym się opierała, nadal jest taki sam — bez automatycznej wysyłki prywatnego Huba i bez fałszywych alarmów.

**Pełna realizacja:**
- Zakres MVP: jeden Hub, jedna decyzja „Wybraliśmy X, bo spełniało warunek Y”, jeden jawnie zapisany fragment źródła (URL + selektor/zakres + treść + data).
- Ręczny przycisk `Sprawdź aktualność` (bez harmonogramu, bez automatycznej wysyłki prywatnego Huba).
- Wynik jednym z trzech: `Fragment się zmienił` / `Bez zmian w sprawdzanym fragmencie` / `Nie udało się potwierdzić` — zawsze ze starym i nowym fragmentem oraz datą.
- Porównanie wyłącznie zapisanego fragmentu (zmiana menu/stopki strony nie fałszuje zmiany decyzji).
- Stara decyzja i jej rachunek zostają nienaruszone; wynik sprawdzenia to osobny wpis.
- Odbiór Carbona 2026-12-23: 100% PASS — v1.20261222.225400, commit 3147e44, verify:freshness 45/45 PASS.

**Kryteria odbioru — pozytywne:**
- Zmieniona cena w zapisanym fragmencie → `Fragment się zmienił` ze starym/nowym tekstem i datą.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Zmiana tylko menu strony → NIE `Fragment się zmienił`.
- Źródło niedostępne (404/timeout) → `Nie udało się potwierdzić`, nigdy zielone „Bez zmian”.
- Po sprawdzeniu decyzja i rachunek bit w bit identyczne.

**Testy:**
- Lokalne fixtures HTML (przed/po, zmienione menu, 404)
- Test niezmienności rekordu decyzji

**Plan cofnięcia:**
- Funkcja addytywna (przycisk + tabela wyników); git revert bez wpływu na decyzje.

**Wzorce GitHub:** Karto — decyzje i ich źródła · dgtlmoon/changedetection.io — wykrywanie zmian fragmentu strony

### HQ-08 — Rada i Ślepa Arena: zestaw 30 ocen jakości

- **ID:** HQ-08
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 10
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-03, HQ-07
- **WYDANIE / DOWÓD:** wersja v1.20261223.011655 · commity c24cf6c
- **DOWÓD:** data 2026-12-23 · wersja v1.20261223.011655 · metoda: npm run verify:eval 36/36 PASS; odbiór Carbona 2026-12-23: 100% PASS

**Cel:** Twardo zmierzyć, kiedy Rada Mędrców i Ślepa Arena naprawdę pomagają, a kiedy pogarszają wynik — zamiast wierzyć, że więcej modeli = lepiej.

**Pełna realizacja:**
- Zestaw 30 ocen: 20 rozwojowych + 10 odłożonych (hold-out) z realnych, zanonimizowanych zadań Luka, w tym przypadki `brak dowodu` i `sprzeczne źródła`.
- Porównanie 3 konfiguracji: 1 model vs 2 role (zwiadowca + krytyk) vs pełna Rada z sędzią.
- Rozdział: testy deterministyczne (asercje), ocena Luka, ocena modelu-sędziego — raportowane osobno.
- Losowa, anonimowa kolejność odpowiedzi; dopuszczalny remis.
- Raport pokazuje także przypadki, w których Rada POGORSZYŁA wynik.
- Koszt każdego przebiegu oceny jawny (paragon HQ-03); domyślnie modele $0 tam, gdzie to możliwe.
- Odbiór Carbona 2026-12-23: 100% PASS — v1.20261223.011655, commit c24cf6c, verify:eval 36/36 PASS; raport regresji Rady 8/30 pokazany.

**Kryteria odbioru — pozytywne:**
- Raport 30 zadań × 3 konfiguracje z wynikami i kosztem; hold-out nie był używany do strojenia.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Zadanie `brak dowodu`: odpowiedź z wymyślonym źródłem musi dostać ocenę negatywną (test faktycznie ją odrzuca).
- Raport bez sekcji „Rada pogorszyła” = odbiór odrzucony.
- Ujawnienie tożsamości modelu przed oceną = FAIL.

**Testy:**
- Promptfoo eval na 20/10
- Testy deterministyczne odpowiedzi
- Ślepa ocena Luka (losowa kolejność)

**Plan cofnięcia:**
- Zestaw ocen i raport są artefaktami offline; brak zmian w produkcji — git revert.

**Wzorce GitHub:** promptfoo/promptfoo · karpathy/llm-council · lmsys Chatbot Arena — ślepe porównania

### HQ-09 — Auto-Dobór w cieniu i uproszczone wejście

- **ID:** HQ-09
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 11
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-04, HQ-08
- **WYDANIE / DOWÓD:** wersja v1.20261223.023101 · commity 244cc70
- **DOWÓD:** data 2026-12-23 · wersja v1.20261223.023101 · metoda: npm run verify:shadow 40/40 i night-audit 300/300; odbiór Carbona 2026-12-23: 100% PASS

**Cel:** Tryb `Prosty` prowadzi Luka ścieżką zadanie → Hub → sugerowana trasa → WYŚLIJ, a Auto-Dobór najpierw działa w cieniu, bez żadnych dodatkowych kosztów, zanim cokolwiek zacznie wybierać sam.

**Pełna realizacja:**
- Tryb `Prosty`: `zadanie -> Hub -> sugerowana trasa -> WYŚLIJ`; tryb `Pełny` zachowuje cały kokpit bez zmian.
- Tryb cienia: rekomendacja liczona lokalnie z 0 dodatkowych wywołań API, porównywana z faktycznym wyborem Luka.
- Widoczne wykluczenia: prywatność / narzędzia / budżet / limit + powód wyboru.
- Etykieta `Najlepszy do…` wyłącznie przy twardych danych z HQ-08 (bez danych = brak etykiety).
- Żaden przełącznik ani sugestia nie wysyła promptu — wysyła tylko czerwony ➤ WYŚLIJ.
- Odbiór Carbona 2026-12-23: 100% PASS — v1.20261223.023101, commit 244cc70, verify:shadow 40/40, night-audit 300/300.
- Szlif UX z #234 (v1.20261223.112135): w widoku Pełnym zamiast paska nad polem pisania jest przycisk „Sugerowany silnik | 👁️” z oknem wyjaśnienia; w widoku Prostym krok 3 to „Polecany silnik do tego zadania”; okna zamykają się kliknięciem w tło i Escape.

**Kryteria odbioru — pozytywne:**
- Rekomendacja w cieniu z powodem i wykluczeniami; zgodność z wyborem Luka raportowana.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Licznik wywołań API trybu cienia > 0 = FAIL.
- Etykieta `Najlepszy do…` bez danych HQ-08 = FAIL.
- Sugestia omijająca blokadę prywatności/budżetu = FAIL.

**Testy:**
- Chromium: tryb Prosty/Pełny, 0 × /api/chat przy zmianie trybu
- Testy jednostkowe reguł wykluczeń

**Plan cofnięcia:**
- Tryb Prosty za przełącznikiem; domyślnie Pełny; git revert.

**Wzorce GitHub:** lm-sys/RouteLLM — routing modeli z danymi jakości

### HQ-10 — Carbon Feed: prywatny plan i publiczny stan

- **ID:** HQ-10
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 12
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-00
- **UWAGA KOLEJNOŚCI:** Może iść niezależnie od HQ-01–HQ-09.
- **WYDANIE / DOWÓD:** wersja v1.20261223.112135 · commity 0d839be
- **DOWÓD:** data 2026-12-23 · wersja v1.20261223.112135 · metoda: npm run verify:feed (POS#1, NEG#1–NEG#4) i test zakładki planu w Chromium; bez nowego wydania; odbiór Carbona 2026-12-23: 100% PASS
- **LINKI:** docs/HQ-10-carbon-feed-plan-i-stan.md · scripts/carbon-feed-ssot.mjs · scripts/verify-hq10-feed.mjs · npm run docs:sync · npm run verify:feed
- **PODSUMOWANIE:** Jedno źródło dla tabeli i plików maszynowych, biała lista pól publicznych, skaner wycieków, trójka dowodowa i docs:sync bez nowego wydania.

**Cel:** Jedno źródło danych zasila tabelę Luka i pliki maszynowe dla Carbona, a do publicznego mirrora trafia wyłącznie świadomie wybrany, bezpieczny podzbiór.

**Pełna realizacja:**
- Jedno źródło danych dla tabeli /dziennik-prac/ i plików maszynowych (carbon-feed.md, night-audit.md, roadmap.md).
- Stany wewnętrzne `propozycja / w trakcie / sprawdzone na testowym / wdrożone / wycofane` vs świadomie wybrane publiczne podsumowania.
- Biała lista pól publicznych (allowlist) + test negatywny przeciw wyciekowi prywatnych danych (klucze, hosty, ścieżki serwera, treści rozmów).
- Aktualizacja samej karty planu NIE podbija wersji wydania HQ.
- Rollback jako osobne zdarzenie w feedzie (nie kasuje historii).
- Pierwszy krok wykonany w #220: docs/hq-master-roadmap.json → roadmap.md + 4. zakładka /dziennik-prac/ + strażnik wycieku z testem zatrutego ciągu w night-audit.
- Odbiór Carbona 2026-12-23: 100% PASS — verify:feed 17/17.

**Kryteria odbioru — pozytywne:**
- Tabela i pliki .md generowane z tego samego źródła są zgodne 1:1.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Zatruty ciąg (np. syntetyczny klucz API OpenRoutera, prywatny host, ścieżka serwera) wstrzyknięty do źródła blokuje generowanie/publikację.
- Pole spoza białej listy nie trafia do publicznego pliku.
- Aktualizacja karty, która zmienia public/version.json = FAIL.

**Testy:**
- night-audit: parytet roadmap.md ↔ zakładka 4, skan wycieków, test zatrutego ciągu
- HTTP 200 na RAW mirror

**Plan cofnięcia:**
- git revert w hq-carbon-status i hq-lukjohn; poprzednie wersje plików w historii git.

**Wzorce GitHub:** Keep a Changelog · GitHub raw mirror jako read-only API dla agentów · gitleaks / trufflehog — wzorce wykrywania sekretów

### HQ-11 — Czarna Skrzynka HQ (HQ-11 + HQ-11A + CircuitCourt / TigerBeetle / OpenRouter SSE Error): odtwarzanie, automatyczne skracanie awarii i kandydat promptu

- **ID:** HQ-11
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 13
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-05, HQ-06, HQ-08
- **WYDANIE / DOWÓD:** wersja v1.20261223.132745 · commity e149441
- **DOWÓD:** data 2026-12-23 · wersja v1.20261223.132745 · metoda: npm run verify:blackbox (POS#1, NEG#1–NEG#4, sieć zablokowana), npm run verify:runs i SUITE 21 w npm run verify:browser; odbiór Carbona 2026-12-23: 100% PASS

**Cel:** Każdą awarię da się zamienić jednym kliknięciem w zanonimizowany test offline, automatycznie skrócony do minimalnej sekwencji, która ją odtwarza — i który chroni przed powrotem błędu.

**Pełna realizacja:**
- Przycisk `Zamień w test`: tworzy zanonimizowany scenariusz offline (zdarzenia run_id z HQ-02) bez sieci i bez kosztów.
- 3 klasy startowe: przedwczesny koniec Web, niepewny koszt po STOP, częściowy sukces Batch.
- Obowiązkowy scenariusz HQ-11A z dokumentacji OpenRoutera: `HTTP 200 -> fragment treści -> SSE z finish_reason: error -> zamknięcie strumienia` — HQ musi pokazać częściowy wynik i błąd, odrzucając fałszywy zielony sukces.
- Shrinking wzorowany na CircuitCourt / fast-check: długa historia zdarzeń skracana do minimalnej sekwencji odtwarzającej błąd; test wariantu przed/po poprawce.
- Deterministyczne odtwarzanie (inspiracja TigerBeetle VOPR — symulacja z ziarnem losowości).
- Opcjonalny ręczny eksperyment promptu sędziego inspirowany Arize Phoenix + GEPA na zbiorze 20/10 z HQ-08 — zatwierdzany wyłącznie przez Luka.
- PROMPT #236: Czarna Skrzynka i poprawka HQ-11A wdrożone; opis w docs/HQ-11-czarna-skrzynka-i-odtwarzanie.md.
- Odbiór Carbona 2026-12-23: 100% PASS — v1.20261223.132745, verify:blackbox 30/30.

**Kryteria odbioru — pozytywne:**
- Scenariusz HQ-11A odtwarzany offline: UI pokazuje częściowy tekst + błąd, stan `częściowy`/`błąd`.
- Skrócona sekwencja ≤ oryginał i nadal odtwarza awarię.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- HQ-11A oznaczone jako zielony sukces = FAIL (to jest właśnie zatruty fałszywy sukces).
- Scenariusz zawierający dane prywatne lub klucze = generowanie odrzucone.
- Test po poprawce musi przejść, a przed poprawką musi nie przejść (dowód, że test rozróżnia).

**Testy:**
- Replay offline bez sieci (blokada sieci w teście)
- fast-check shrinking na historii zdarzeń
- Mock SSE z finish_reason: error

**Plan cofnięcia:**
- Funkcja diagnostyczna addytywna; git revert; zapisane scenariusze pozostają jako artefakty testowe.

**Wzorce GitHub:** dubzzz/fast-check — shrinking · tigerbeetle/tigerbeetle — VOPR deterministic simulation · OpenRouter docs — errors during streaming (SSE finish_reason: error) · Arize-ai/phoenix · gepa-ai/gepa

### HQ-13 — „Pokaż mi działające HQ bez klucza” — Demo Offline z dowodem wydania

- **ID:** HQ-13
- **FAZA:** Faza I — Rdzeń prawdy, niezawodności, rozliczeń i czarnej skrzynki (HQ-00 – HQ-13)
- **KOLEJNOŚĆ:** 14
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-10, HQ-11
- **WYDANIE / DOWÓD:** wersja v1.20261223.171706 · commity 1c5663c
- **DOWÓD:** data 2026-12-23 · wersja v1.20261223.171706 · metoda: npm run verify:demo (POS#1, NEG#1–NEG#3, tryb offline) i SUITE 22 w npm run verify:browser; odbiór Carbona 2026-12-23: 100% PASS

**Cel:** Jeden przenośny, w 100% zanonimizowany pakiet, który pokazuje działające HQ bez żadnego klucza i bez sieci — jednocześnie demo dla człowieka, test regresyjny dla Grokbota i dowód wydania w Carbon Feed.

**Pełna realizacja:**
- Pakiet: manifest JSON + zapisane zdarzenia syntetycznego Huba, początek odpowiedzi, przerwanie, uczciwy paragon i widoczna decyzja `nie wznawiam w ciemno`.
- Stała etykieta `Symulacja — brak połączeń z dostawcą`.
- Działa przy całkowicie zablokowanej sieci; zero kluczy, maili, rozliczeń i danych z produkcji.
- Ten sam pakiet: demo dla człowieka, test regresyjny Grokbota, dowód wydania w Carbon Feed (hash pakietu w feedzie).
- Format inspirowany RO-Crate (manifest z metadanymi), przeglądanie danych jak w Datasette, publikacja bez linków do produkcji (Unlinked).
- PROMPT #237: paczka Demo Offline i odtwarzacz wdrożone; opis w docs/HQ-13-demo-offline-z-dowodem.md.
- Odbiór Carbona 2026-12-23: 100% PASS — verify:demo 33/33 + aktywacja /demo-offline/ na produkcji (PROMPT #238).

**Kryteria odbioru — pozytywne:**
- Pakiet otwiera się offline i przechodzi pełną sekwencję demo z etykietą symulacji.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Każda próba połączenia sieciowego w czasie demo = FAIL (licznik = 0).
- Skan pakietu na klucze/maile/dane produkcyjne: trafienie = odrzucenie.
- Brak etykiety `Symulacja` = FAIL.

**Testy:**
- Chromium z zablokowaną siecią
- Skan wycieków pakietu
- Porównanie hasha pakietu z Carbon Feed

**Plan cofnięcia:**
- Pakiet jest osobnym artefaktem; usunięcie z feedu + git revert.

**Wzorce GitHub:** ResearchObject/ro-crate · simonw/datasette · Unlinked — publikacja bez powiązań z produkcją

## FAZA II — HQ TURBO PRO MAX: KOKPIT PORSCHE & CARBON PACK (BUILD-001 – BUILD-004)

4 etapy budowy: kokpit i skrzynka przechwytywania, pakiet zleceń dla Carbona, nagrywarka lotu z żywą dokumentacją i doładowanie jakości AI.

Postęp: 100% · WDROŻONE 4

### BUILD-001 — Etap 01 — Kokpit & Skrzynka

- **ID:** BUILD-001
- **FAZA:** Faza II — HQ Turbo Pro Max: Kokpit Porsche & Carbon Pack (BUILD-001 – BUILD-004)
- **KOLEJNOŚĆ:** 15
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-02, HQ-04
- **DOWÓD:** data 2026-12-23 · wersja v1.20261223.183114 · metoda: Odbiór Carbona 2026-12-23: 100% PASS — v1.20261223.183114, wtyczka 3.0.60, verify:inbox 30/30, night-audit 335/335 (commity 9bdd6b0, 874b480)

**Cel:** Szybki kokpit dowodzenia: wszystko, co Luk znajdzie w sieci, trafia jednym kliknięciem do Skrzynki HQ, a każda akcja HQ jest pod Ctrl/⌘+K — bez nowych płatnych wywołań i bez zmiany uprawnień wtyczki bez zgody.

**Pełna realizacja:**
- Chrome Side Panel `Złap do HQ` (MV3 chrome.sidePanel): zaznaczenie / cała strona / zrzut fragmentu / link → Skrzynka HQ z adresem źródła i datą; nic nie jest wysyłane do AI automatycznie.
- Skrzynka (Inbox) w HQ: pozycje z pochodzeniem (źródło, data, typ), przypisanie do Huba jednym ruchem, oznaczenie prywatności przed jakąkolwiek wysyłką (spójne z HQ-07).
- Paleta poleceń `Ctrl/⌘+K`: wyszukiwanie akcji, Hubów, rozmów i modeli; akcje konfiguracyjne tylko przełączają, wysyłka wyłącznie przez czerwony ➤ WYŚLIJ.
- Zmiana uprawnień wtyczki (sidePanel) tylko z podbiciem wersji i żelazną kolejnością: git push → sync folderu wtyczki na dysku Luka + weryfikacja manifest.json → dopiero deploy.
- Mobilnie (HQ Pocket): Skrzynka do odczytu i przypisania; Side Panel tylko na PC.
- PROMPT #301 (wdrożone, v1.20261231.003322, commit 40b334c): mobilny HQ Pocket w 3-wierszowym CSS Grid — 4 akordeony Full na górze przewijanej strefy, wszystkie zakładki przewijane dotykiem, Bottom Tab Bar nie zasłania ➤ WYŚLIJ.
- PROMPT #302 (wdrożone, v1.20261231.051222, wtyczka 3.0.74): 📌 Pinezka Tematu łączy odpowiedzi wielu silników i kart w jeden przypięty wątek; 🎻 Orkiestra Badawcza (Semantic Scholar/OpenAlex DOI, Wirtualny Recenzent, eksport PDF i NotebookLM) w Białej Księdze STORM.

**Kryteria odbioru — pozytywne:**
- Zaznaczony tekst z dowolnej strony ląduje w Skrzynce z URL i datą w < 2 s; Ctrl/⌘+K otwiera paletę z każdego widoku.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- `Złap do HQ` i paleta nie mogą wysłać promptu (0 × /api/chat).
- Pozycja ze Skrzynki oznaczona prywatna nie trafia do silnika Web/API.
- Wtyczka z nowymi uprawnieniami bez podbicia wersji = FAIL audytu.

**Testy:**
- Chromium: Side Panel na fixture strony, paleta Ctrl/⌘+K, 0 × /api/chat
- night-audit: manifest permissions diff
- PROMPT #301: npm run verify:scroll301 27/27 PASS (360×740 i 384×854; Easy/Med/Full); dowód negatywny na #300: 15 FAIL.
- PROMPT #302: npm run verify:orchestra302 27/27 PASS; verify:scroll301 27/27; pełny verify:browser 0 błędów po naprawie regresji #215 i #246.

**Plan cofnięcia:**
- Przywrócenie poprzedniej wersji wtyczki żelazną kolejnością; Skrzynka addytywna za flagą.

**Wzorce GitHub:** GoogleChrome/chrome-extensions-samples (sidePanel) · pacocoursey/cmdk — paleta poleceń · Raycast / Linear — wzorce Ctrl/⌘+K

### BUILD-002 — Etap 02 — Carbon Pack

- **ID:** BUILD-002
- **FAZA:** Faza II — HQ Turbo Pro Max: Kokpit Porsche & Carbon Pack (BUILD-001 – BUILD-004)
- **KOLEJNOŚĆ:** 16
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** BUILD-001, HQ-10
- **DOWÓD:** data 2026-12-23 · wersja v1.20261223.205908 · metoda: npm run verify:carbon-pack 54/54 PASS + verify:browser SUITE 25 (8/8 kombinacji PC i S24, PL/EN, jasny/ciemny); odbiór Carbona 2026-12-23: 100% PASS

**Cel:** Każde zlecenie budowy dla Grokbota/Carbona ma jeden standardowy, maszynowo czytelny pakiet — bez ręcznego przepisywania, bez dubli zgłoszeń i bez prywatnych danych.

**Pełna realizacja:**
- Pliki `BUILD-XXX.md` (dla człowieka) + `BUILD-XXX.json` (dla maszyny) z tego samego źródła: cel, zakres, zależności, kryteria odbioru pozytywne i negatywne, testy, plan cofnięcia, koszt (zgodnie z Zasadą Zamknięcia).
- `AGENTS.md` w repozytorium: stałe zasady dla agentów (zakazy, kolejność deployu, bramki, ochrona plików), czytany na starcie każdej pracy.
- Przycisk `Kopiuj dla Carbona`: jednym kliknięciem pełny pakiet BUILD + aktualny stan (carbon-feed, roadmap) do schowka, 0 obrazów.
- Opcjonalne GitHub Issue bez dubli: identyfikator BUILD-XXX jako klucz idempotencji (wyszukanie istniejącego issue przed utworzeniem; aktualizacja zamiast duplikatu); tworzenie tylko po zatwierdzeniu Luka.
- Walidacja schematu JSON pakietu i strażnik wycieku (te same reguły co roadmap.md).

**Kryteria odbioru — pozytywne:**
- Pakiet BUILD-XXX.md i .json zgodne 1:1; `Kopiuj dla Carbona` daje komplet bez ręcznych poprawek.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Drugie utworzenie issue dla tego samego BUILD-XXX nie tworzy duplikatu (test).
- Pakiet z syntetycznym kluczem/prywatnym hostem jest odrzucany.
- Pakiet bez kryteriów negatywnych nie przechodzi walidacji schematu.

**Testy:**
- Walidacja JSON Schema
- Test idempotencji issue (mock API GitHub)
- Skan wycieków

**Plan cofnięcia:**
- Pliki dokumentacyjne — git revert; brak wpływu na wykonanie HQ.

**Wzorce GitHub:** agentsmd/agents.md — standard AGENTS.md · GitHub Issues API (wyszukiwanie przed utworzeniem) · JSON Schema

### BUILD-003 — Etap 03 — Nagrywarka Lotu, Wykrywacz Sprzeczności i Żywa Dokumentacja

- **ID:** BUILD-003
- **FAZA:** Faza II — HQ Turbo Pro Max: Kokpit Porsche & Carbon Pack (BUILD-001 – BUILD-004)
- **KOLEJNOŚĆ:** 17
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** BUILD-002, HQ-11
- **DOWÓD:** data 2026-12-23 · wersja v1.20261223.214631 · metoda: npm run verify:flight-docs 26/26 PASS + openapi:check + verify:contradictions + verify:browser SUITE 26 (8/8 kombinacji PC i S24, PL/EN, jasny/ciemny); odbiór Carbona 2026-12-23: 100% PASS

**Cel:** Każdy przebieg testu ma nagranie „czarnej skrzynki” bez danych wrażliwych, sprzeczności w planie/dokumentacji są wykrywane automatycznie, a dokumentacja API i decyzji żyje razem z kodem.

**Pełna realizacja:**
- Nagrywarka Lotu: Playwright traces (zrzuty, sieć, konsola) dla suit verify:browser — z maskowaniem i usuwaniem danych wrażliwych (klucze, maile, treści prywatnych Hubów) przed zapisem; ślady tylko lokalnie w Linuksie.
- Wykrywacz Sprzeczności: porównanie roadmap.json, carbon-feed, AGENTS.md, BUILD-XXX i kodu (np. karta mówi WDROŻONE, a commit nie istnieje; dokument mówi 180 s, kod mówi inaczej) — wynik jako propozycja poprawki, nigdy automatyczna zmiana.
- Żywa Dokumentacja: specyfikacja OpenAPI dla /api/* generowana/utrzymywana w repo i renderowana przez Scalar (lokalnie, bez publikacji prywatnych endpointów).
- ADR (Architecture Decision Records) dla każdej decyzji architektonicznej z kart HQ/BUILD.

**Kryteria odbioru — pozytywne:**
- Trace dostępny dla każdej porażki suity; OpenAPI zgodne z rzeczywistymi trasami routera; ADR dla każdej nowej decyzji.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Trace zawierający syntetyczny klucz lub mail = FAIL (skan po zapisie).
- Celowo wprowadzona sprzeczność (status WDROŻONE bez commita) musi zostać wykryta.
- Endpoint w kodzie bez wpisu w OpenAPI = FAIL kontroli dryfu.

**Testy:**
- Skan wycieków traces
- Test zatrutej sprzeczności
- Kontrola dryfu OpenAPI ↔ router

**Plan cofnięcia:**
- Narzędzia deweloperskie addytywne; git revert.

**Wzorce GitHub:** microsoft/playwright (trace viewer) · scalar/scalar · OAI/OpenAPI-Specification · joelparkerhenderson/architecture-decision-record

### BUILD-004 — Etap 04 — Doładowanie Jakości AI

- **ID:** BUILD-004
- **FAZA:** Faza II — HQ Turbo Pro Max: Kokpit Porsche & Carbon Pack (BUILD-001 – BUILD-004)
- **KOLEJNOŚĆ:** 18
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** BUILD-003, HQ-08
- **DOWÓD:** data 2026-12-23 · wersja v1.20261223.224555 · metoda: npm run verify:quality + verify:prompt-regression 20/20 (offline) + verify:browser SUITE 27 (PC i S24, PL/EN, jasny/ciemny); zero wywołań płatnych; odbiór Carbona 2026-12-23: 100% PASS (night-audit 357/357)

**Cel:** Podnieść jakość odpowiedzi i zleceń AI mierzalnie: regresje promptów łapane automatycznie, odpowiedzi strukturalne walidowane w PHP, a wejście z dokumentów i sieci czyste i powtarzalne.

**Pełna realizacja:**
- Promptfoo: zestaw 20 buildów (realne zlecenia BUILD-XXX) jako regresja jakości promptów systemowych i person; wynik porównywany przed/po każdej zmianie promptu.
- Structured Outputs w PHP: odpowiedzi strukturalne (JSON Schema) walidowane twardo po stronie backendu; odrzucenie zamiast „naprawiania” błędnego JSON.
- Jam: zgłaszanie błędów z nagraniem i kontekstem (tylko świadomie, bez danych prywatnych).
- Docling / MarkItDown: konwersja PDF/DOCX/PPTX do czystego Markdown dla Hubów (lokalnie, bez chmury).
- Tavily / Firecrawl: opcjonalne, płatne/limitowane wyszukiwanie i ekstrakcja stron — tylko za jawną zgodą, z paragonem HQ-03 i blokadą prywatnego Huba.

**Kryteria odbioru — pozytywne:**
- Promptfoo 20 buildów z wynikiem bazowym; Structured Outputs przechodzą walidację; dokument PDF → Markdown z zachowaniem tabel.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Zmiana promptu pogarszająca wynik Promptfoo blokuje wdrożenie.
- Błędny JSON (brak wymaganego pola) jest odrzucany przez PHP, nie akceptowany.
- Wywołanie Tavily/Firecrawl bez zgody = 0 (licznik).

**Testy:**
- promptfoo eval (20 buildów)
- Testy PHP walidatora schematu
- Konwersja zestawu dokumentów testowych

**Plan cofnięcia:**
- Każdy element za flagą; git revert; brak zmian danych.

**Wzorce GitHub:** promptfoo/promptfoo · OpenAI / OpenRouter Structured Outputs · jamdotdev · docling-project/docling · microsoft/markitdown · tavily-ai · mendableai/firecrawl

## FAZA III — ZAKŁADKA RE (REVERSE ENGINEERING) & WŁASNY KATALOG PRZEPISÓW HQ-RE-COOKBOOK (BUILD-RE-001, RE-002 – RE-008)

8 kart: bezpieczne, read-only rozpoznawanie plików, danych, kontraktów API, kodu HQ, formatów binarnych i wydań, z pamięcią rozwiązanych przypadków i AI dobierającym przepis z zamkniętej listy.

Postęp: 100% · WDROŻONE 8

**Architektura 3 warstw:**
- Warstwa 1 — Katalog: inspiracja i mapa narzędzi z `awesome-reverse-engineer-anything` (co w ogóle da się rozgryźć i czym).
- Warstwa 2 — Przepisy: krótkie, sprawdzone receptury w stylu `tldr-pages` (jedno zadanie = jeden przepis z przykładem i oczekiwanym wynikiem) — własny katalog `hq-re-cookbook`.
- Warstwa 3 — Adaptery: zamknięte, bezpieczne adaptery read-only uruchamiające wyłącznie zatwierdzone narzędzia z białej listy, bez dowolnych komend, bez zapisu do analizowanego pliku i bez wysyłki w chmurę.

**Przepływ:** Co chcesz rozgryźć? -> Dodaj plik -> Pokaż, co da się zrobić -> Uruchom analizę -> Ustalenia · Dowody · Co dalej -> Przygotuj build dla Carbona

**Zasady RE:** 100% read-only wobec analizowanych plików · zero wysyłki plików w chmurę · brak zgadywania procentów pewności — tylko wyniki narzędzi i dowody · izolacja uprawnień także przy wejściu bezpośrednim URL · wynik zawsze z rozdziałem Ustalenia / Dowody / Co dalej

### BUILD-RE-001 — MVP Zakładki RE + pierwszy przepis `identify-file` (Google Magika)

- **ID:** BUILD-RE-001
- **FAZA:** Faza III — Zakładka RE (Reverse Engineering) & własny katalog przepisów hq-re-cookbook (BUILD-RE-001, RE-002 – RE-008)
- **KOLEJNOŚĆ:** 19
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** HQ-04, BUILD-002
- **DOWÓD:** data 2026-12-24 · wersja v1.20261224.001000 · metoda: npm run verify:re (unshare -rn, próbki ZIP-jako-PDF, poligloty, 4 stany błędów, bez sesji 401) + verify:browser SUITE 28 (PC i S24, PL/EN, jasny/ciemny) + verify:live 401 bez sesji; odbiór Carbona 2026-12-24: 100% PASS

**Cel:** Uruchomić zakładkę RE z trójwarstwową architekturą pod przyszłe hq-re-cookbook i pierwszy aktywny lokalny przepis: rozpoznanie prawdziwego typu pliku z zawartości.

**Pełna realizacja:**
- Zakładka RE z przepływem: Co chcesz rozgryźć? → Dodaj plik → Pokaż, co da się zrobić → Uruchom analizę → Ustalenia · Dowody · Co dalej → Przygotuj build dla Carbona.
- Przepis `identify-file` oparty o Google Magika: wykrywanie prawdziwego typu z zawartości i rozbieżności z mylącym rozszerzeniem (np. .pdf, który jest ZIP-em).
- Zero zgadywania procentów: pokazywany wynik i etykieta narzędzia, bez wymyślonych pewności.
- 4 odrębne stany błędów: (1) plik nieobsługiwany / za duży, (2) narzędzie niedostępne, (3) analiza nieudana, (4) wynik niejednoznaczny — każdy z innym komunikatem, żaden nie udaje sukcesu.
- 100% read-only: plik analizowany w izolowanym katalogu tymczasowym, bez modyfikacji; zero wysyłki w chmurę.
- Pełna izolacja uprawnień także przy wejściu bezpośrednim URL (zakładka/endpoint nie działa bez sesji i uprawnień).
- Generowanie edytowalnego szkicu `BUILD-XXX` dla Carbona z ustaleń (format z BUILD-002).

**Kryteria odbioru — pozytywne:**
- Plik ZIP przemianowany na .pdf → wykryta rozbieżność z dowodem (typ z zawartości vs rozszerzenie).

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Wejście bezpośrednim URL bez sesji → odmowa (HTTP 401/403), nie wynik.
- Każdy z 4 stanów błędów odtworzony testem — żaden nie zwraca zielonego wyniku.
- Hash pliku przed i po analizie identyczny (read-only); jakiekolwiek połączenie sieciowe = FAIL.

**Testy:**
- Zestaw plików testowych z mylącymi rozszerzeniami
- Testy 4 stanów błędów
- Test dostępu bez sesji
- Licznik połączeń sieciowych = 0

**Plan cofnięcia:**
- Zakładka za flagą; usunięcie adaptera; git revert.

**Wzorce GitHub:** google/magika · tldr-pages/tldr · awesome-reverse-engineer-anything (katalog narzędzi)

### RE-002 — Odtwórz schemat danych (`qsv` · `sqlite-utils`)

- **ID:** RE-002
- **FAZA:** Faza III — Zakładka RE (Reverse Engineering) & własny katalog przepisów hq-re-cookbook (BUILD-RE-001, RE-002 – RE-008)
- **KOLEJNOŚĆ:** 20
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** BUILD-RE-001
- **DOWÓD:** data 2026-12-24 · wersja v1.20261224.015835 · metoda: npm run verify:re-schema (unshare -rn: 00421 zostaje tekstem i zatruty parser odrzucony, zapis do SQLite odrzucony, daty niejednoznaczne i typy mieszane, klatka ścieżek, bez sesji 401) + verify:browser SUITE 30 (PC i S24, PL/EN, jasny/ciemny) + verify:live 401 bez sesji; odbiór Carbona 2026-12-24: 100% PASS

**Cel:** Bezpiecznie zrozumieć cudzy CSV lub bazę SQLite i przygotować szkic migracji do HQ.

**Pełna realizacja:**
- Analiza CSV / SQLite tylko do odczytu: kolumny, tabele, braki danych, statystyki.
- Ostrożne wnioskowanie typów: `00421` traktowane jako potencjalny identyfikator (wiodące zera), nie ślepo liczba; daty i kwoty oznaczane z dowodem.
- Szkic mapowania migracji do HQ (pole źródłowe → pole HQ, transformacja, ryzyko).
- Adapter read-only (baza otwierana w trybie ?mode=ro).

**Kryteria odbioru — pozytywne:**
- Raport schematu z przykładami wartości i mapowaniem.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Kolumna `00421` zinterpretowana jako liczba 421 = FAIL.
- Próba zapisu do analizowanej bazy = odrzucona (tryb ro).
- Hash pliku po analizie ≠ przed = FAIL.

**Testy:**
- Fixtures CSV z wiodącymi zerami, pustymi polami, mieszanymi typami
- SQLite w trybie ro

**Plan cofnięcia:**
- Przepis usuwalny z katalogu; git revert.

**Wzorce GitHub:** dathere/qsv · simonw/sqlite-utils

### RE-003 — Porównaj kontrakty API (`oasdiff` · `Buf`)

- **ID:** RE-003
- **FAZA:** Faza III — Zakładka RE (Reverse Engineering) & własny katalog przepisów hq-re-cookbook (BUILD-RE-001, RE-002 – RE-008)
- **KOLEJNOŚĆ:** 21
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** BUILD-RE-001, BUILD-003
- **DOWÓD:** data 2026-12-24 · wersja v1.20261224.025129 · metoda: npm run verify:re-contracts (unshare -rn: 6 zatrutych par i 8 dalszych zawsze BREAKING, mutacje reguł oblewają, twierdzenia o runtime bez testu odrzucone, tylko odczyt, bez sesji 401) + verify:browser SUITE 31 (PC i S24, PL/EN, jasny/ciemny, delta tła filmu <= 3) + verify:live 401 bez sesji; odbiór Carbona 2026-12-24: 100% PASS

**Cel:** Odpowiedzieć z dowodem, czy zmiana backendu złamie klienta — np. czy wtyczka Chrome przeżyje nową wersję API.

**Pełna realizacja:**
- Dwie specyfikacje OpenAPI → raport zmian łamiących zgodność wsteczną (oasdiff breaking).
- Buf dla kontraktów protobuf (jeśli wystąpią).
- Rozdzielenie specyfikacji od zachowania runtime: raport mówi „spec się zmieniła”, a nie „runtime się zepsuł”, chyba że potwierdza to test kontraktu (HQ-06).
- Wynik powiązany z macierzą zgodności wtyczka × backend.

**Kryteria odbioru — pozytywne:**
- Usunięte pole odpowiedzi wykryte jako breaking z lokalizacją.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Zmiana łamiąca oznaczona jako zgodna = FAIL (zatruta para spec).
- Raport nie może twierdzić o runtime bez testu kontraktu.

**Testy:**
- Pary specyfikacji z zatrutymi zmianami łamiącymi
- Porównanie z wynikami HQ-06

**Plan cofnięcia:**
- Przepis usuwalny; git revert.

**Wzorce GitHub:** oasdiff/oasdiff · bufbuild/buf

### RE-004 — Rozrysuj własne HQ (`PHP-Parser` · `Deptrac` · `dependency-cruiser` · `Mermaid`)

- **ID:** RE-004
- **FAZA:** Faza III — Zakładka RE (Reverse Engineering) & własny katalog przepisów hq-re-cookbook (BUILD-RE-001, RE-002 – RE-008)
- **KOLEJNOŚĆ:** 22
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** BUILD-RE-001, HQ-00
- **UWAGA KOLEJNOŚCI:** Może zostać przyspieszony przed RE-002 na podstawie audytu HQ-00.
- **DOWÓD:** data 2026-12-24 · wersja v1.20261224.011224 · metoda: npm run verify:re-arch (unshare -rn: ścieżki A/B/C wobec HQ-00, zatruta krawędź dynamiczna, wstrzyknięte naruszenia warstw, bez sesji 401) + verify:browser SUITE 29 (PC i S24, PL/EN, jasny/ciemny) + verify:live 401 bez sesji; odbiór Carbona 2026-12-24: 100% PASS

**Cel:** Mapa kodu HQ (PHP backend, front TS, wtyczka Chrome) i powiązań między nimi — z linkami do plików i linii.

**Pełna realizacja:**
- PHP-Parser: graf funkcji i wywołań server/api/*.php.
- Deptrac: reguły warstw PHP (np. router → logika → baza) i wykrywanie naruszeń.
- dependency-cruiser: graf zależności src/* i chrome-extension/*.
- Mermaid: diagramy generowane z grafów, z linkami plik:linia.
- Osobne oznaczenie relacji dynamicznych (np. komunikaty HQ_* wtyczki, wywołania przez nazwę akcji), których analiza statyczna nie potwierdza.

**Kryteria odbioru — pozytywne:**
- Diagram ścieżek A/B/C z HQ-00 zgodny z mapą plików HQ-00.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Relacja dynamiczna pokazana jako statycznie potwierdzona = FAIL.
- Naruszenie warstw wstrzyknięte w teście musi zostać wykryte przez Deptrac.

**Testy:**
- Porównanie z mapą HQ-00
- Zatrute naruszenie warstw

**Plan cofnięcia:**
- Narzędzie analityczne bez wpływu na produkcję; git revert.

**Wzorce GitHub:** nikic/PHP-Parser · deptrac/deptrac · sverweij/dependency-cruiser · mermaid-js/mermaid

### RE-005 — Zajrzyj do środka formatu (`Siegfried` · `Kaitai Struct Formats .ksy`)

- **ID:** RE-005
- **FAZA:** Faza III — Zakładka RE (Reverse Engineering) & własny katalog przepisów hq-re-cookbook (BUILD-RE-001, RE-002 – RE-008)
- **KOLEJNOŚĆ:** 23
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** BUILD-RE-001
- **DOWÓD:** data 2026-12-24 · wersja v1.20261224.033706 · metoda: npm run verify:re-binary (unshare -rn: pliki wzorcowe z PUID i offsetami, zatrute .ksy zablokowane w PHP i Node, mutacja strażnika oblewa, nieznane bajty niejednoznaczne, tylko odczyt, bez sesji 401) + verify:browser SUITE 32 (PC i S24, PL/EN, jasny/ciemny) + verify:live 401 bez sesji; odbiór Carbona 2026-12-24: 100% PASS

**Cel:** Rozpoznać archiwalne i binarne formaty po sygnaturach i pokazać drzewo pól binarnych.

**Pełna realizacja:**
- Siegfried: identyfikacja formatu wg sygnatur PRONOM (z identyfikatorem PUID).
- Kaitai Struct Formats (.ksy): drzewo pól binarnych dla obsługiwanych formatów.
- Weryfikacja licencji konkretnej definicji .ksy przed użyciem (licencje różnią się per plik).
- Read-only, lokalnie.

**Kryteria odbioru — pozytywne:**
- Plik o znanym formacie → PUID PRONOM + drzewo pól.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Definicja .ksy o niezweryfikowanej licencji nie jest używana (blokada).
- Format nierozpoznany → stan `niejednoznaczny`, nie zgadnięty typ.

**Testy:**
- Zestaw plików wzorcowych
- Test blokady licencji

**Plan cofnięcia:**
- Przepis usuwalny; git revert.

**Wzorce GitHub:** richardlehane/siegfried · kaitai-io/kaitai_struct_formats

### RE-006 — Inwentaryzacja wydania (`Syft` · `ScanCode Toolkit`)

- **ID:** RE-006
- **FAZA:** Faza III — Zakładka RE (Reverse Engineering) & własny katalog przepisów hq-re-cookbook (BUILD-RE-001, RE-002 – RE-008)
- **KOLEJNOŚĆ:** 24
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** BUILD-RE-001
- **DOWÓD:** data 2026-12-24 · wersja v1.20261224.103721 · metoda: npm run verify:re-sbom (unshare -rn: kompletność CycloneDX i SPDX, brak komponentu bundla = FAIL, porada prawna i brak klauzuli odrzucone w JS i PHP, tylko odczyt, zero sekretów, bez sesji 401) + verify:browser SUITE 33 (PC i S24, PL/EN, jasny/ciemny) + verify:live 401 bez sesji · status WDROŻONE na polecenie Luka (domknięcie 26/26, PROMPT #251)

**Cel:** Spis komponentów wydania HQ (SBOM) oraz wykrytych licencji i copyrightów jako materiał techniczny.

**Pełna realizacja:**
- Syft: SBOM (SPDX/CycloneDX) dla dist/, wtyczki i zależności.
- ScanCode Toolkit: wykryte licencje i informacje o prawach autorskich.
- Wynik oznaczony jako materiał techniczny, nie porada prawna.
- SBOM dołączany jako dowód wydania (spójnie z HQ-13).

**Kryteria odbioru — pozytywne:**
- SBOM wydania z listą komponentów i licencji.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Raport sformułowany jako porada prawna = odrzucony.
- Komponent obecny w dist/, a nieobecny w SBOM = FAIL kontroli.

**Testy:**
- Porównanie SBOM z package-lock.json
- Kontrola sformułowań raportu

**Plan cofnięcia:**
- Artefakt raportowy; git revert.

**Wzorce GitHub:** anchore/syft · aboutcode-org/scancode-toolkit

### RE-007 — „Zapisz jako przepis” (Pamięć Rozwiązanych Przypadków)

- **ID:** RE-007
- **FAZA:** Faza III — Zakładka RE (Reverse Engineering) & własny katalog przepisów hq-re-cookbook (BUILD-RE-001, RE-002 – RE-008)
- **KOLEJNOŚĆ:** 25
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** BUILD-RE-001, RE-002
- **DOWÓD:** data 2026-12-24 · wersja v1.20261224.113034 · metoda: npm run verify:re-recipes (unshare -rn: 6 adapterów, skan wycieków = 422 i 0 wierszy, szkic i wycofany = 409, adapter spoza listy = 400, bez sesji 401) + verify:browser SUITE 34 (PC i S24, PL/EN, jasny/ciemny) + verify:live 401 bez sesji · status WDROŻONE na polecenie Luka (domknięcie 26/26, PROMPT #251)

**Cel:** Raz rozwiązany przypadek staje się przepisem wielokrotnego użytku — bez kopiowania prywatnego pliku źródłowego.

**Pełna realizacja:**
- Zapis sprawdzonej metody rozpoznania i weryfikacji przypadku (kroki, narzędzia, oczekiwany wynik, dowody) w hq-re-cookbook.
- Bez kopiowania prywatnego pliku źródłowego — tylko metadane i syntetyczny przykład.
- Wersjonowanie przepisów i ręczne zatwierdzenie przez Luka przed dodaniem do katalogu.

**Kryteria odbioru — pozytywne:**
- Przepis zapisany z wersją i zatwierdzeniem; odtwarza wynik na syntetycznym przykładzie.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Przepis zawierający treść prywatnego pliku = odrzucony przez skan.
- Przepis bez zatwierdzenia Luka nie jest aktywny.

**Testy:**
- Skan treści przepisu
- Test stanu zatwierdzenia

**Plan cofnięcia:**
- Usunięcie wersji przepisu (historia zachowana); git revert.

**Wzorce GitHub:** tldr-pages/tldr — format przepisów

### RE-008 — AI do doboru przepisu (`Structured Outputs`)

- **ID:** RE-008
- **FAZA:** Faza III — Zakładka RE (Reverse Engineering) & własny katalog przepisów hq-re-cookbook (BUILD-RE-001, RE-002 – RE-008)
- **KOLEJNOŚĆ:** 26
- **STATUS:** WDROŻONE
- **ZALEŻNOŚCI:** RE-007, BUILD-004
- **DOWÓD:** data 2026-12-24 · wersja v1.20261224.121418 · metoda: npm run verify:re-ai (unshare -rn: 12 opisów, wymyślone i niezatwierdzone ID = 422, 2 pytania = 422, local_only 403, płatny 409, 0 bajtów pliku) + verify:browser SUITE 35 (PC i S24, PL/EN, jasny/ciemny, zero auto-startu) + verify:live 401 bez sesji · status WDROŻONE na polecenie Luka (domknięcie 26/26, PROMPT #251)

**Cel:** Opcjonalnie pozwolić AI wskazać właściwy przepis — ale tylko z zamkniętej listy i pod twardą kontrolą backendu.

**Pełna realizacja:**
- Structured Outputs: model zwraca wyłącznie ID przepisu z zamkniętej listy (enum) + co najwyżej 1 pytanie doprecyzowujące.
- Twarda walidacja backendu: ID spoza listy, więcej niż 1 pytanie lub brak schematu = odrzucenie.
- Funkcja opcjonalna (domyślnie wyłączona), z paragonem kosztu (HQ-03) i blokadą prywatności (HQ-04/HQ-07).
- Model nie uruchamia przepisu sam — uruchamia Luk.

**Kryteria odbioru — pozytywne:**
- Opis problemu → poprawne ID przepisu z listy.

**Kryteria odbioru — negatywne (Negatywny Weryfikator):**
- Odpowiedź z wymyślonym ID przepisu jest odrzucana przez backend (zatruty przypadek).
- Odpowiedź z 2 pytaniami = odrzucona.
- Automatyczne uruchomienie przepisu przez AI = FAIL.

**Testy:**
- Testy walidatora z zatrutymi odpowiedziami
- Promptfoo na zestawie opisów

**Plan cofnięcia:**
- Wyłączenie flagi; git revert.

**Wzorce GitHub:** OpenAI / OpenRouter Structured Outputs (JSON Schema enum)

---

Wygenerowano automatycznie z docs/hq-master-roadmap.json. Nie edytuj ręcznie — zmień źródło i uruchom node scripts/generate-roadmap.mjs.
