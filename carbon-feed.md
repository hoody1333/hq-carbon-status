# HQ ARCHITECTURE STATUS & CHRONOLOGICAL WORKLOG (CARBON MACHINE FEED)

- **GENERATED_UTC:** 2026-12-23 12:06:43 UTC
- **GENERATED_WARSAW:** 2026-12-23 13:06:43 Europe/Warsaw
- **LIVE_VERSION:** v1.20261223.112135
- **EXT_VERSION:** 3.0.59
- **EXT_HASH:** 62510bf3b971c7c8cccf92a32de7e08ec9711effc0cada397b73d29f7bc670c6
- **LAST_DEPLOYED_PROMPT:** #234
- **LAST_DOCS_PROMPT:** #235 (dokumentacja, bez nowego wydania)
- **NEXT_FREE_PROMPT:** #236
- **TOTAL_WORKLOG_ENTRIES:** 283
- **PUBLIC_RAW_MIRROR:** https://raw.githubusercontent.com/hoody1333/hq-carbon-status/main/carbon-feed.md
- **ROADMAP_RAW_MIRROR:** https://raw.githubusercontent.com/hoody1333/hq-carbon-status/main/roadmap.md
- **ROADMAP_SOURCE:** docs/hq-master-roadmap.json → scripts/generate-roadmap.mjs (Zasada Zamknięcia + Negatywny Weryfikator, Kolejka #217–#221, Faza I HQ-00..HQ-13, Faza II BUILD-001..004, Faza III BUILD-RE-001 + RE-002..RE-008)
- **SECURITY_NOTE:** noindex / ukryty URL != kontrola dostępu

## STATUS KART I DOWODY (SSOT: docs/hq-master-roadmap.json)

| ID | Status | Data dowodu | Wersja dowodu | Metoda weryfikacji | Tytuł |
|---|---|---|---|---|---|
| HQ-00 | WDROŻONE | 2026-12-22 | v1.20261222.012406 | Przegląd dokumentu docs/HQ-00-inwentaryzacja.md (commit bc66798, bez zmian w kodzie); odbiór Carbona 2026-12-22: 100% PASS | Inwentaryzacja i dokumentacja wykonania |
| HQ-01 | WDROŻONE | 2026-12-22 | v1.20261222.101708 | npm run verify:dr 47/47 PASS; żywy PHP 8.4.29 potwierdzony przy #224 (status WDROŻONE w tym wydaniu) | Wspierany PHP i próba odtworzenia HQ |
| HQ-02 | WDROŻONE | 2026-12-22 | v1.20261222.043055 | npm run verify:runs 46/46 PASS (#223); status WDROŻONE odnotowany w #224 | Wspólny identyfikator przebiegu (run_id) i zdarzenia wg schematu OpenTelemetry GenAI w SQLite |
| HQ-03 | WDROŻONE | 2026-12-22 | v1.20261222.101708 | npm run verify:receipts 9/9 PASS i verify:browser 3120 kliknięć, 0 błędów (#224); status WDROŻONE odnotowany w #225 | Karta wykonania i uczciwy paragon |
| HQ-04 | WDROŻONE | 2026-12-22 | v1.20261222.121520 | npm run verify:stop-budget 7/7 PASS (#225); status WDROŻONE odnotowany w #226 | Budżet, ponowienia i prawdziwy STOP |
| HQ-05 | WDROŻONE | 2026-12-22 | v1.20261222.130037 | npm run verify:batch 8/8 PASS i SUITE 12 w Chromium (#226); status WDROŻONE odnotowany w #227 | Batch: stawki, wyniki częściowe i wznawianie |
| HQ-06 | WDROŻONE | 2026-12-22 | v1.20261222.162724 | npm run verify:web i SUITE 13 w Chromium (#227); status WDROŻONE odnotowany w #228 | Odporność integracji webowych i bezpieczny tryb ręczny (+ Dopisek Worker Kill & Zgodność Wersji) |
| HQ-07 | WDROŻONE | 2026-12-22 | v1.20261222.182626 | npm run verify:hubs i SUITE 14 w Chromium (#228); status WDROŻONE odnotowany w #230 | Huby: pochodzenie kontekstu („Model dostał”) i pakiet przekazania wątku |
| HQ-12 | WDROŻONE | 2026-12-23 | v1.20261222.225400 | npm run verify:freshness 45/45 PASS; odbiór Carbona 2026-12-23: 100% PASS | „Sprawdź, co się zmieniło od tej decyzji” — Aktualność decyzji w Hubie |
| HQ-08 | WDROŻONE | 2026-12-23 | v1.20261223.011655 | npm run verify:eval 36/36 PASS; odbiór Carbona 2026-12-23: 100% PASS | Rada i Ślepa Arena: zestaw 30 ocen jakości |
| HQ-09 | WDROŻONE | 2026-12-23 | v1.20261223.023101 | npm run verify:shadow 40/40 i night-audit 300/300; odbiór Carbona 2026-12-23: 100% PASS | Auto-Dobór w cieniu i uproszczone wejście |
| HQ-10 | DO ODBIORU PRZEZ CARBONA | 2026-12-23 | v1.20261223.112135 | npm run verify:feed (POS#1, NEG#1–NEG#4) i test zakładki planu w Chromium; bez nowego wydania | Carbon Feed: prywatny plan i publiczny stan |
| HQ-11 | W KOLEJCE | — | — | — | Czarna Skrzynka HQ (HQ-11 + HQ-11A + CircuitCourt / TigerBeetle / OpenRouter SSE Error): odtwarzanie, automatyczne skracanie awarii i kandydat promptu |
| HQ-13 | W KOLEJCE | — | — | — | „Pokaż mi działające HQ bez klucza” — Demo Offline z dowodem wydania |
| BUILD-001 | PROPOZYCJA | — | — | — | Etap 01 — Kokpit & Skrzynka |
| BUILD-002 | PROPOZYCJA | — | — | — | Etap 02 — Carbon Pack |
| BUILD-003 | PROPOZYCJA | — | — | — | Etap 03 — Nagrywarka Lotu, Wykrywacz Sprzeczności i Żywa Dokumentacja |
| BUILD-004 | PROPOZYCJA | — | — | — | Etap 04 — Doładowanie Jakości AI |
| BUILD-RE-001 | PROPOZYCJA | — | — | — | MVP Zakładki RE + pierwszy przepis `identify-file` (Google Magika) |
| RE-002 | PROPOZYCJA | — | — | — | Odtwórz schemat danych (`qsv` · `sqlite-utils`) |
| RE-003 | PROPOZYCJA | — | — | — | Porównaj kontrakty API (`oasdiff` · `Buf`) |
| RE-004 | PROPOZYCJA | — | — | — | Rozrysuj własne HQ (`PHP-Parser` · `Deptrac` · `dependency-cruiser` · `Mermaid`) |
| RE-005 | PROPOZYCJA | — | — | — | Zajrzyj do środka formatu (`Siegfried` · `Kaitai Struct Formats .ksy`) |
| RE-006 | PROPOZYCJA | — | — | — | Inwentaryzacja wydania (`Syft` · `ScanCode Toolkit`) |
| RE-007 | PROPOZYCJA | — | — | — | „Zapisz jako przepis” (Pamięć Rozwiązanych Przypadków) |
| RE-008 | PROPOZYCJA | — | — | — | AI do doboru przepisu (`Structured Outputs`) |
| #217 | WDROŻONE | 2026-12-22 | v1.20261222.001059 | SUITE 217 w Chromium i 5 kontroli #217 w night-audit | Pełna 5-biegowa skrzynia LOW · MED · HIGH · XHIGH · MAX + darmowe XHi ($0) w AI Studio Helium + Strażnik Opłacalności „IQ vs $” + Kalkulator NBP PHP ⇄ PLN ⇄ USD ⇄ EUR |
| #218 | WDROŻONE | 2026-12-22 | v1.20261222.012406 | SUITE Auto-Radar w Chromium i 8 kontroli #218 w night-audit | Automatyczny Radar Premier Modeli 24h na 4 frontach (Claude Opus 5.6 + Sonnet 5.6, OpenRouter + Batch, XField Auto-Sync, Genspark Live Scanner, Perplexity Live Scanner) + ⭐ Moje Flagowce Luka + wtyczka 3.0.56 |
| #219 | WDROŻONE | 2026-12-22 | v1.20261222.012406 | Ta sama praca co HQ-00: przegląd dokumentu i odbiór Carbona 2026-12-22: 100% PASS | #219 (HQ-00) — Inwentaryzacja i dokumentacja wykonania (docs/HQ-00-inwentaryzacja.md) |
| #221 | WDROŻONE | 2026-12-22 | v1.20261222.024306 | Harness PHP w night-audit: 4 dowody pozytywne i 3 negatywne (#221) | #221 (HOTFIX-F1 + ODBIÓR HQ-00) — naprawa P0 F1: jawny wybór modelu ≠ cichy płatny failover (HTTP 409 na :free, OpenRouter płatnym i XField) |

## CURRENT CORE STACK SUMMARY

1. **UI Design 2026 (3-Section Layout):** Color-coded sections — #1 Engines & Telemetry (pulsing LEDs: green >20%, amber 0.1–20%, red 0%; 4 expanded cards: Antigravity, Grok Bot, Cursor, AI Studio Helium $0 API), #2 Memory HUB (defaults to General chat + Manage Hubs), #3 Google $0 Pack + HQ Verification + merged Auto-Dopytywacz.
2. **AI Studio Helium ($0 API):** Native `gemini-4-helium` with 3 reasoning tiers (`Low / Med / Hi`) rendered in a single-line nowrap green engine pill on PC; web search toggle strictly disabled on free tier to avoid 429.
3. **OpenRouter Free Selector ($0.00 · 1000 req/day):** 15 curated `:free` models grouped into `FREE-A / FREE-B / FREE-C`, sorted by intelligence (`🏆▼`) with IQ badge, context window, and paid `Failover` / `:online` plugins strictly locked off on $0 engines.
4. **Perplexity Pro ($0.00) Full Selector:** 9 unlocked models (Najlepszy, Gemini 4 Neon, Claude Sonnet 5.5, GPT-6.2 Sol, Grok 4.7, Gemini Helium, GLM 5.3, Kimi K3, Nemotron 3.5 Super VL) + `Szukaj / Computer` mode switch, Max models hard-locked, clean DOM citation formatting.
5. **9 Style Personas (UI + Backend):** Custom `🎭 Styl` dropdown with 9 personas including Concierge Podróży, Śledczy & Audytor, Konsylium Medyczne, Native Copywriter PL⇄EN — natively injected on the backend for API calls and client-side for Web engines.
6. **Chrome Extension Auto-Update (v3.0.59):** `HQ_AUTO_RELOAD_ACK`-verified reload cycle (450 ms ACK timeout, 900 ms guarded reload via `sessionStorage`) + full rescue modal with 1-click `chrome://extensions` copy, `Win+R` sync command, and ZIP download; zero changes to manifest permissions.
7. **Isolated Mobile View (HQ Pocket):** Dedicated `440px` mobile layout (Samsung S24 Ultra optimized) with single `WYŚLIJ` action and clean responsive wrapping.
8. **Google Drive 5 TB Hub Backups:** Automated full Hub archive backups and `00_MASTER_BIBLIA` knowledge base inside the HQ build Hub.
9. **SHA-512 Integrity & Exports:** Real-time SHA-512 seal refresh after WebChat and API writes plus clean `.md` / `.docx` export headers.
10. **Auto-Wykresy & Visualizations:** Interactive charts (Recharts/ECharts/Mermaid/Markmap) rendered automatically from structured assistant responses.
11. **XField Dual Accounts (CF Worker):** Account #1 and Account #2 with IP isolation via Cloudflare Worker and 1-click switcher + automatic HTTP 402 failover.
12. **Carbon Feed Machine Mirror:** Automated `carbon-feed.md` generated on every build, exposed on `/dziennik-prac/` with 1-click Handoff copy and mirrored to public GitHub raw URL (zero secrets/hosts/code).

## RECENT PROMPTS (DETAILED — LAST 25)

### #235 | 2026-12-23 12:57 | v1.20261223.112135 | commit: `0d839be`
PROMPT #235 (HQ-10): plan i dziennik mają jedno źródło. Na publiczną stronę i do publicznego repozytorium trafiają tylko pola z białej listy, po skanerze kluczy, haseł, adresów i ścieżek. Wdrożone karty mają datę, wersję i metodę sprawdzenia. npm run docs:sync odświeża dokumentację bez nowego numeru wydania HQ. Ze starych wpisów usunięte ścieżki i login serwera. Aplikacja bez zmian.

### #234 | 2026-12-23 11:21 | v1.20261223.112135 | commit: `d8d2f3f`
PROMPT #234: każdy silnik ma jedno logo, nazwę i kolor w #1 SILNIKI, na pasku nad czatem i w wybieraku (bez losowych emoji). Wybierak przełącza Web ⇄ API jednym kliknięciem (AI Studio, OpenRouter :free, OpenRouter płatny, Extreme Pro). Zniknęła pinezka i zdublowany zielony pasek. W widoku Pełnym zamiast paska „Cień” jest przycisk „Sugerowany silnik”. „Przejmij wątek” ma stalowy kolor. Okna z oczkiem, Ile PLN i inne zamykają się kliknięciem w tło i klawiszem Escape. HQ-09 przyjęte. Wtyczka Chrome 3.0.59 bez zmian.

### #233 | 2026-12-23 02:31 | v1.20261223.023101 | commit: `244cc70`
PROMPT #233 (HQ-09): nowy przełącznik „Widok: Pełny | Prosty” (domyślnie Pełny). W Prostym cztery kroki: zadanie, Hub, sugerowana trasa i ➤ WYŚLIJ. Auto-Dobór działa w cieniu: liczy się w przeglądarce bez żadnych wywołań AI, pokazuje, co wykluczył i dlaczego, a „Zastosuj trasę” tylko ustawia silnik i bieg. „Najlepszy do…” pojawia się wyłącznie przy danych HQ-08 (to odpowiedzi wzorcowe, nie pomiar żywych modeli). Pod oczkiem widać zgodność sugestii z Twoim wyborem. Treść promptów nie jest zapisywana. Wtyczka Chrome 3.0.59 bez zmian.

### #232 | 2026-12-23 01:16 | v1.20261223.011655 | commit: `c24cf6c`
PROMPT #232 (HQ-08): w Ślepej Arenie jest panel „HQ-08 Pilotaż”: 30 syntetycznych zadań (20 rozwojowych i 10 odłożonych), ślepy głos A / B / C / Remis / Wszystkie słabe, trzy osobne warstwy ocen i lista zadań, w których pełna Rada pogorszyła wynik. Pierwszy przebieg to zapisane wzorcowe odpowiedzi ($0.0000): sprawdza miernik, nie jakość żywych modeli. Żywe płatne uruchomienie jest zablokowane. Wtyczka Chrome 3.0.59 bez zmian.

### #231 | 2026-12-22 22:54 | v1.20261222.225400 | commit: `3147e44`
PROMPT #231 (HQ-12): pod zatwierdzoną decyzją Huba jest przycisk „Sprawdź aktualność”: porównuje tylko zapisany fragment źródła i odpowiada „Fragment się zmienił” (stary i nowy tekst z datami), „Bez zmian w sprawdzanym fragmencie” albo „Nie udało się potwierdzić”. Można wkleić nową wersję bez wychodzenia w sieć, a zmianę jednym klikiem zapisać jako propozycję; stara decyzja nie jest nadpisywana. Hub „tylko lokalnie” niczego nie pobiera. Wtyczka Chrome 3.0.59 bez zmian.

### #230 | 2026-12-22 21:58 | v1.20261222.215845 | commit: `54c9409`
PROMPT #230 (UI-3D-RECT): przyciski w sekcjach #1–#3, pasku akcji, kompozytorze i szufladach modeli to teraz prostokątne klawisze 3D (6px) z mocnym kontrastem, czytelne kostki OFF i ● ON, jeden moduł z okiem 👁️, blokady z przerywaną ramką i kłódką; „Przejmij wątek”, „Ile PLN” i „Szukaj najtaniej MAX” są już tylko w pasku nad czatem (bez dubli). HQ-07 oznaczone jako WDROŻONE. Wtyczka Chrome 3.0.59 bez zmian.

### #229 | 2026-12-22 19:47 | v1.20261222.194720 | commit: `c8a30af`
PROMPT #229 (HOTFIX): wtyczka Chrome 3.0.59 klika wyłącznie prawdziwe przełączniki (koniec otwierania „Mojej aktywności” Google; najwyżej jedna karta robocza na dostawcę w przebiegu), jeden ■ STOP (Esc) zatrzymuje czat, Dopytywacza, Huby, Radę i kolejki wtyczki oraz zamyka karty robocze HQ, pigułki Google działają od pierwszego kliknięcia bez otwierania kart, licznik „X dziś” w aktywnej pigułce jest biały i czytelny, lista modeli Gensparka i Perplexity jest oczyszczona i pogrupowana. Uprawnienia wtyczki bez zmian.

### #228 | 2026-12-22 18:26 | v1.20261222.182626 | commit: `344c784`
PROMPT #228 (HQ-07): Huby — „Model dostał” przed i po wysyłce (pochodzenie, wykluczanie fragmentów i załączników, ten sam tekst w API i Web), rozdział źródło / synteza / zatwierdzona decyzja, propozycje zmian przy sprzecznościach (bez cichej podmiany), pakiet przekazania w „Przejmij wątek”, pełna blokada prywatnego Huba, wyszukiwanie hybrydowe #148 + SQLite FTS5, naprawa przycisku „Wstrzyknij kontekst”; HQ-06 = WDROŻONE, HQ-07 = DO ODBIORU PRZEZ CARBONA; wtyczka Chrome 3.0.58 bez zmian.

### #227 | 2026-12-22 16:27 | v1.20261222.162724 | commit: `b2546e9`
PROMPT #227 (HQ-06): odporność integracji Web i bezpieczny tryb ręczny — kontrakt hq-web/v2 (10 stanów; jedynie done to sukces), detektor DOM i 6 próbek dla Genspark/Gemini/Perplexity, koniec fałszywego „gotowe” (logowanie, zmieniony układ, pusty wynik, sam plan), szkic zachowany i przycisk „Otwórz oryginał ręcznie”, zero automatycznego ponawiania i cichego płatnego fallbacku, przetrwanie restartu service workera MV3 bez ponownej wysyłki, macierz zgodności 2×2, przeterminowany limit jako „nieaktualny”; HQ-05 = WDROŻONE, HQ-06 = DO ODBIORU PRZEZ CARBONA; wtyczka Chrome 3.0.58 (uprawnienia bez zmian).

### #226 | 2026-12-22 13:00 | v1.20261222.130037 | commit: `0b99fe3`
PROMPT #226 (HQ-05): Uczciwe stawki wariantów :batch (zero podwójnego 0.5x, zero fałszywego -50%, jawne no_data przy braku cennika), ścisłe wiązanie po custom_id (output_file + error_file + results), status częściowy partial zamiast fałszywego zielonego completed, naprawa F8 (atomowy claim BEGIN IMMEDIATE + batch_item_imports(batch_id, custom_id) dla webhooka i pollera — single, multi, council), uczciwe anulowanie (odmowa cancel_confirmed na finalizing/completed), dwustopniowe Ponów tylko nieudane (POST /api/batch/jobs/{id}/retry-failed, 0 wywołań /v1/chat/completions), prywatność Huba (local_only/no_batch -> HTTP 403), nota retencji JSONL i flagi cofnięcia HQ_BATCH_SUBMIT_ENABLED / HQ_BATCH_RETRY_FAILED_ENABLED; HQ-04 = WDROŻONE, HQ-05 = DO ODBIORU PRZEZ CARBONA; wtyczka Chrome 3.0.57 bez zmian.

### #225 | 2026-12-22 12:15 | v1.20261222.121520 | commit: `e2c10cb`
PROMPT #225 (HQ-04): Centralna kwalifikacja trasy (server/api/route-guard.php) z atomową rezerwacją budżetu w SQLite (hq_budget_holds: reserve → settle → release, BEGIN IMMEDIATE, TTL 15 min, idempotentność client_request_key), bramką prywatności Huba (HTTP 403) i utrwaloną polityką $0 (zakaz :online / płatnego failoveru po 429/502/503/timeout); naprawy F6 (dynamiczny timeout per bieg: 180/300/480/600s + stan indeterminate bez ślepego retry + uzgodnienie GET /api/v1/generation), F4 (jeden nadrzędny AbortController przebiegu Rady + 409 Run stopped dla judge/Auto-Mail) oraz F3 (wtyczka Chrome 3.0.57 z HQ_WEB_STOP / HQ_WEB_STOP_ACK / HQ_COUNCIL_STOP bez zmian uprawnień); HQ-03 = WDROŻONE, HQ-04 = DO ODBIORU PRZEZ CARBONA; verify:stop-budget 7/7 PASS, verify:receipts 9/9 PASS, verify:runs 46/46 PASS, verify:dr 47/47 PASS.

### #224 | 2026-12-22 10:17 | v1.20261222.101708 | commit: `4302af4`
PROMPT #224 (HQ-03): Karta Wykonania i Uczciwy Paragon pod odpowiedzią (src/execution-card.tsx + flaga HQ_EXECUTION_CARD_ENABLED, PL + EN, WCAG >= 4.5:1, PC + S24 Ultra, 0× POST /api/chat), 4 twarde kategorie kosztu (billed_api / estimated / no_api_fee / no_data; $0.00 ≠ Brak danych) + niezmienny pricing_snapshot_json z zamrożonym cennikiem i kursem NBP; naprawy F5 (usunięty fallback $0.20/$0.60, realne stawki models-cache/XField), F7 (spójny kontrakt Batch xhigh = 24576 i wzór szacunku), F9 (deduplikacja portfela i usage_logs); potwierdzony żywy runtime HTTP PHP 8.4.29 (alt-php84) → HQ-01 i HQ-02 = WDROŻONE, HQ-03 = DO ODBIORU PRZEZ CARBONA; verify:receipts 9/9 PASS, verify:runs 46/46 PASS, verify:dr 47/47 PASS, verify:browser 3120 kliknięć 0 błędów.

### #223 | 2026-12-22 04:30 | v1.20261222.043055 | commit: `3864d25`
PROMPT #223 (HQ-02): wspólny identyfikator przebiegu run_id i zdarzenia wg OpenTelemetry GenAI w SQLite. Migracja jest addytywna: tabele hq_runs i hq_run_events oraz kolumna usage_logs.run_id. Maszyna stanów (queued → running → partial → completed / error / stopped_locally / cancel_confirmed / indeterminate) nie wskrzesza stanów terminalnych. Osobny billing_status rośnie tylko w górę (unbilled → no_data → no_api_fee → estimated → billed_api). Zdarzenia są idempotentne (klucz UNIQUE). Prywatność: zero treści promptu, odpowiedzi i rozumowania. Wyłącznik HQ_TELEMETRY_RUNS_ENABLED. Ścieżki spięte jednym run_id: A (czat SSE, XField, AI Studio Helium, Rada 3 głosy + Sędzia z generation_id), B (Web przez wtyczkę z requestId; STOP → stopped_locally / no_api_fee), C (Batch z batch_id#custom_id; webhook i poller idempotentne). Nowe GET /api/runs (starsze rozmowy → 200 legacy:true) i POST /api/runs/stop. Higiena: F14 usunięte curl_close() ×41 (gotowość na PHP 8.5), F13 deploy zachowuje blok cPanel handler w .htaccess (scripts/htaccess-preserve.mjs), F11 pieczęć SHA-512 odświeżana po odpowiedzi Helium. Test npm run verify:runs: 46/46 PASS (3 dowody pozytywne + 4 negatywne, izolowana sieć, $0.0000), wpięty do night-audit. HQ-01 → SPRAWDZONE NA TESTOWYM (zostało tylko przełączenie MultiPHP w cPanel), HQ-02 → DO ODBIORU PRZEZ CARBONA. Wtyczka Chrome bez zmian (3.0.56).

### #221 | 2026-12-22 02:43 | v1.20261222.024306 | commit: `f32d10b`
PROMPT #221 (HOTFIX-F1 + ODBIÓR HQ-00): naprawa krytycznego błędu P0 F1 z inwentaryzacji HQ-00 — serwer (server/api/chat.php) rozdziela jawny wybór modelu przez Luka (➤ WYŚLIJ, jawnie obsadzony agent/sędzia Rady, płatny slot Master-Biblii) od cichego płatnego failoveru: (1) modele $0.00 (OpenRouter :free, openrouter/free, AI Studio · Helium $0, Web) nigdy nie dostają HTTP 409 przez allowPaidFailover:false; (2) jawnie wybrany płatny model (Claude Opus/Sonnet 5.6, Gemini 4 Neon, DeepSeek 1214 na XField) wykonuje się dokładnie ten wybrany, z zachowaniem Limitu max USD; (3) allowPaidFailover:false nadal twardo blokuje (HTTP 409 „Żelazna blokada $0.00”) każdą ucieczkę na inny płatny model, zdjęcie sufiksu :free po stronie backendu i przemycenie płatnego modelu w trybie zeroSpendLock / strictFreeOnly. Klient (src/chat.tsx, src/api.ts, src/hub-bible-run.ts) wysyła jawnie requestedModel + zeroSpendLock + explicitPaidIntent. Nowy offline harness PHP w night-audit.mjs na prawdziwych funkcjach strażnika: 4 dowody pozytywne + 3 dowody negatywne (13 przypadków) + kontrola, że ten sam harness wykrywa F1 na kodzie sprzed poprawki; 0 wywołań sieci, $0.0000. Karta HQ-00 (#219) odebrana przez Carbona 2026-12-22 (100% PASS) → WDROŻONE w Master-Planie. Wtyczka Chrome bez zmian (3.0.56).

### #218 | 2026-12-22 01:24 | v1.20261222.012406 | commit: `5754fdb`
PROMPT #218: 100% automatyczny 📡 Auto-Radar premier modeli (Auto-Discovery co 12 h) na 4 frontach + ⭐ Moje Flagowce Luka + wtyczka Chrome 3.0.56 — (1) OpenRouter: Claude Opus 5.6 ($4/$20, 1M) i Claude Sonnet 5.6 ($2/$10, 1M) w Flagowcach, Modelach średnich, Wszystkich modelach, Radzie, Trybach Bojowych, Auto-Dopytywaczu i HQ Pocket; rodziny (Opus, Sonnet, Fable, GPT Astra/Sol, Gemini Carbon/Neon, Grok) same przechodzą na wyższe generacje z żywego katalogu (5.7 / 6.0 / 7.0…) bez zmian w kodzie i nigdy w dół; jawny reasoning.effort (low/medium/high/xhigh/max) dla Claude Sonnet/Opus 5.6+ w czacie i Batch -50% (PHP), Batch dokłada nowsze generacje z models-cache; skaner OR co 12 h + ↻ Skanuj premiery teraz, zielona plakietka 🆕 NOWOŚĆ (EN 🆕 NEW) przez 72 h; ⭐ Moje Flagowce na górze każdej dolnej szuflady (Gemini 4 Carbon, Neon, Helium, najnowszy Claude Opus, Sonnet, GPT Astra, Sol, Grok, DeepSeek V4.1 Flash 1214 · XField EKO) + gwiazdki ⭐ w Wszystkich modelach, Batch -50%, Extreme Pro i szufladach (localStorage, 0 × /api/chat); (2) XField: auto-check co 12 h (hq_xfield_live_models_v1) — nowe modele tekstowe w 🔥 Extreme Pro z 🆕 LIVE i licznikiem Extreme Pro (N); (3) Genspark i (4) Perplexity Pro: wtyczka 3.0.56 (permissions bez zmian) raz na 12 h oraz po kliknięciu 🔍 Zeskanuj nowe modele Web otwiera menu modeli na ~200 ms, czyta listę i zamyka, a także pasywnie czyta menu, gdy Luk sam je otworzy — HQ_WEB_MODELS_DISCOVERED zapisuje hq_genspark_live_models_v1 / hq_perplexity_live_models_v1 (timestamp, scalone z fallbackiem), nowe modele z 🆕 w selektorach Genspark i Perplexity Pro; przy ➤ WYŚLIJ wtyczka dostaje targetModelLabel i wybiera dokładnie ten model (elastyczny matcher bez New/Max, rodzinny fallback na najwyższą dostępną wersję z jasnym statusem, modele 🔒 Max nigdy nieklikane); Claude Sonnet 5.6 i Opus 5.6 w bazowych listach Genspark i Perplexity; (5) pigułka 📡 Auto-Radar modeli: OR ✓ · XField ✓ · Genspark ✓ · Perplexity ✓ (EN 📡 Model Auto-Radar) z godziną ostatniego skanu i jednym ↻ Sprawdź premiery teraz w Wszystkich modelach oraz mini 📡 z dymkiem na karcie Perplexity Pro w #1 SILNIKI; nowa suita Chromium suiteAutoModelRadar + 8 checków #218 w night-audit.mjs; przy okazji naprawione dwa uszkodzone escape'y regexów w content-council.js (zdalne reguły ext-rules znów działają).

### #217 | 2026-12-22 00:10 | v1.20261222.001059 | commit: `a315211`
PROMPT #217 (3 w 1): (1) Pełna 5-biegowa skrzynia mocy LOW · MED · HIGH · XHIGH · MAX w całym HQ (EffortName 'low' | 'medium' | 'high' | 'xhigh' | 'max' w TS i PHP) — Gemini 4 Neon / Helium / Hydrogen kończą się na XHIGH (bez fałszywego MAX), Gemini 4 Carbon na HIGH, GPT-6.2/6.3 i Claude Opus/Sonnet 5.5 / Fable 5.2 mają osobne XHIGH i MAX; auto-clamp MAX → XHIGH (Neon) → HIGH (Carbon) w kompozytorze, Batch -50%, Trybach Bojowych, Radzie i HQ Pocket; zielona karta AI Studio · Helium ($0 API) ma 4 biegi Low | Med | Hi | XHi w jednej linii (nowrap) — backend AI Studio wysyła thinkingLevel XHIGH z bezpiecznym powrotem do HIGH przy HTTP 400 i maxOutputTokens 65536 (HIGH 32768), OpenRouter / Batch / XField przekazują reasoning.effort xhigh bez spłaszczania, a Google max jest normalizowany do xhigh/high; (2) Strażnik Opłacalności Biegów (src/effort-advisor.ts): mnożniki myślenia 1.15 / 1.5 / 2.4 / 3.8 / 6.8 (silniki $0.00 = $0.0000), ściśle rosnąca krzywa kosztu, odznaki 🎯 Złoty szczyt IQ (EN: IQ Sweet Spot), ⚠️ ~2× drożej niż XHIGH + 1-klik Przełącz na XHIGH (oszczędź ~45%) bez wysyłania oraz 💚 $0.00 MAX Google na Helium XHi; (3) Przelicznik podróżny NBP 🇵🇭 PHP ⇄ 🇵🇱 PLN ⇄ 🇺🇸 USD ⇄ 🇪🇺 EUR w Ile PLN (PC + HQ Pocket S24 Ultra): wpis w dowolne pole przelicza pozostałe na żywo, pigułki 100–10 000 PHP i $5–$100, 📋 Kopiuj przeliczenie, 💬 Wstaw do czatu (bez wysyłania), stopka Tabela A NBP + ↻ Odśwież NBP + znacznik Offline cache (localStorage na samolot/wyspy); notka w Web Gemini Pro o ręcznym XHIGH za $0 w AI Studio · Helium (XHi) i po API/Batch w Gemini 4 Neon; poprawiony kontrast trybu Ciemnego (modal Ile PLN, karta Helium, pigułki Batch); nowa suita Chromium suiteX217 i 5 checków #217 w night-audit.mjs.

### #216 | 2026-12-21 21:42 | v1.20261221.214222 | commit: `86ea753`
PROMPT #216: Pulchne, jednolite kapsuły 3D w #3 NARZĘDZIA bez natywnego checkboxa („ptaszka”) — Google Deep Research, Google NotebookLM, Gemini Canvas, Fact-Check (Anty-Halucynacje), Tryb Analityczny HQ i Auto-Wykresy mają ukryty wizualnie <input type=checkbox> (sr-only: opacity 0, 1px, pointer-events none — klawiatura, czytniki ekranu i selektory E2E działają dalej, ring :focus-visible na całej kapsule), stan pokazuje wyłącznie kolor kapsuły + chip ON/OFF; wszystkie .hq-split-pill w górnych paskach (#1/#2/#3) mają tę samą pulchną wysokość jak Google AI Pro / Porównaj karty / Link (main i 👁️ min-height 36px, padding 6px 13px, 13.5px — kapsuła 26px → 38px, delta 0px), bez naruszenia #207 (zero wewnętrznych pudełek), #214 (solidne szuflady .hq-model-drawer) i #215 (.hero-underlay-active); przy okazji naprawiono nieczytelne ciemne okna podglądu 👁️ (jasne karty z jasnym tekstem w trybie Ciemnym — reguły dark dostały !important); nowa suita Chromium suiteTogglePills216 (1536×864 jasny/ciemny PL, 1440×900 EN, 1920×1080 ciemny EN: 0 widocznych checkboxów, wysokość >= 32px, delta <= 4px, OFF ⇄ ON + 👁️, 0 × /api/chat) i check #216 w night-audit.mjs.

### #215 | 2026-12-21 20:08 | v1.20261221.200826 | commit: `87ed772`
PROMPT #215: Chirurgiczna fuzja #213 + #214 — film HeroStage (🎬 MP4 na <canvas> i 🔤 ASCII) ponownie prześwituje spod szklanego dolnego kompozytora (szkło 1:1 z 6e81826: rgba 0.36 + blur 2.5px na .chat-cockpit, pole 0.54 / focus 0.90, zielone paski 0.54) TYLKO gdy .chat-stage.hero-underlay-active (Czat HQ + pusta rozmowa + HeroStage widoczny, PC) — bez position: sticky (ujemny margin sceny + scena wyższa o ten sam zapas, kompozytor stoi w miejscu, naturalny scroll i textarea >= 780px zachowane); Ukryj (🎬 Pokaż HQ) lub rozmowa => klasa OFF, kontener 48px i w 100% solidny kompozytor; wszystkie przyciski, pigułki SplitPill, <select> i ➤ WYŚLIJ opacity 1 z natywnymi kolorami; pływające szuflady .hq-model-drawer z #214 z solidnym tłem (alpha 1) i z-index 9500; bramka Chromium łącząca asercje #213 (overlap > 40px, alpha < 0.75, po Ukryj <= 72px i alpha >= 0.95, Pokaż HQ przywraca) i #214 (suiteAllModelButtons 3 rozdzielczości × 2 stany, szuflada alpha >= 0.96).

### #214 | 2026-12-21 18:47 | v1.20261221.184749 | commit: `703e825`
PROMPT #214: Krytyczna naprawa wszystkich przycisków modeli — 5 szuflad dolnego paska (🆓 DARMOWE :free, ⚡ Modele średnie, 🧪 Tylko ręcznie, 🔓 Odblokowane, 🔥 Extreme Pro) przebudowanych jako pływający portal nad .chat-form (position: fixed, max 42vh/380px, wewnętrzny scroll), działający 100% przy aktywnym silniku Web (Genspark/Gemini/Perplexity), pustym czacie i długiej rozmowie bez spychania ➤ WYŚLIJ ani dolnego paska poza ekran; natychmiastowe znikanie czarnego dymka tooltipa na pointerdown/click; cofnięcie #213 (position: sticky i rozmycia kompozytora -> ostry solidny kompozytor + opacity: 1 na ➤ WYŚLIJ + kontrast #0f172a na aktywnej złotej pigułce .dense-row.btn-gold.is-on); ukryty HeroStage = kompaktowe 48px; nowa suita Chromium suiteAllModelButtons (3 rozdzielczości 1440×900 / 1536×864 / 1920×1080 × 2 stany, 3010 kliknięć, 0 błędów, 0 baboli, 0 przecieków PL w 🇬🇧 EN) i 178/178 (100%) night-audit.mjs.

### #213 | 2026-12-21 13:20 | v1.20261221.132044 | commit: `6e81826`
PROMPT #213: Pełne animowane tło HeroStage (🎬 MP4 i 🔤 ASCII) rozciągnięte pod całą kolumnę pustego czatu aż pod dolny kompozytor (position: sticky; top: 0; height: 100% w .chat-stage przy zachowaniu 1:1 pełnej szerokości kompozytora >= 780px i naturalnego scrolla z #212); subtelne półprzezroczyste szkło (rgba 0.36 / blur 2.5px) na dolnym panelu kompozytora, polu tekstowym (rgba 0.54, focus 0.90) i zielonych paskach statusu, przy zachowaniu w 100% nieprzezroczystych i ostrych przycisków/pigułek/selectów (opacity: 1, pełny kontrast bez naruszania SplitPill #207) + twarde asercje Chromium (#213 overlap, alpha < 0.75, opacity === 1) i night-audit.mjs.

### #212 | 2026-12-21 12:39 | v1.20261221.123951 | commit: `6e3bc5a`
PROMPT #212: Natychmiastowy rollback layoutu strony, górnego menu (.unified-top-bars) i dolnego kompozytora (.chat-form / textarea / ➤ WYŚLIJ) 1:1 do #210 (cdd60f2) — usunięcie height: 100dvh i overflow: hidden z html/body/.app-column/.chat-stage (przywrócony naturalny scroll pionowy przy otwartych sekcjach #1/#2/#3 oraz pełna szerokość kompozytora >= 780px); czysty HeroStage z responsywną wysokością clamp(280px, 42vh, 460px) (min-height: 280px — duże, czytelne logo HQ z podpisem w trybie contain hq_hero_fit_v3 + 3% padY dla MP4 i ASCII) oraz nieuciętą kapsułą .hq-hero-bar (right: 16px, max-width: calc(100% - 32px)); zaktualizowane asercje Chromium (kompozytor >= 780px, .hero-stage >= 260px, .hq-hero-bar w oknie) i night-audit.mjs.

### #211 | 2026-12-21 11:59 | v1.20261221.115932 | commit: `9d7babf`
PROMPT #211: Twardy 100dvh lock kolumny czatu PC (zero globalnego scrolla na 1920x1080, 1536x864 Windows 125% i 1440x900 nawet z rozwiniętym #3 NARZĘDZIA; usunięcie sztywnego calc(100vh - 430px) na rzecz czystego flex: 1 1 0% oraz min-width: 0 / max-width: 100% w całym łańcuchu kontenerów); nowy klucz localStorage hq_hero_fit_v3 z domyślnym contain (czyszczenie starych kluczy hq_hero_fit/v1/v2) i bezpiecznym 3% marginesem pionowym padY w obu trybach (MP4 oraz Szare ASCII — całe logo HQ i dolny podpis w 100% widoczne bez przycinania); skompaktowana, nieucięta kapsuła .hq-hero-bar (🎬 MP4 | 🔤 ASCII · HD/Śr/Lek · Cały kadr/Wypełnij · Ukryj) w prawym górnym rogu + twarda bramka Chromium dla 3 rozdzielczości desktopowych (PL + EN 0 przecieków).

### #210 | 2026-12-21 11:15 | v1.20261221.111534 | commit: `cdd60f2`
PROMPT #210: Canvas-only HeroStage (src/hero-stage.tsx + src/styles.css) — całkowite ukrycie źródłowego <video> (display: none, width/height 0, pointer-events: none, disablePictureInPicture, disableRemotePlayback, controls=false, tabIndex=-1) blokujące wtyczki Hover Zoom+ / Imagus / PiP przed wykrywaniem wideo pod kursorem; renderowanie obu trybów (🎬 Oryginał MP4 przez ctx.drawImage w pełnej ostrości DPR na czystej bieli #ffffff oraz 🔤 Szare ASCII z ResizeObserver) na widocznym <canvas>; domyślny estetyczny tryb Dopasuj (Całe HQ) [contain] z 1-klikowym przełącznikiem [ Dopasuj (Całe HQ) | Wypełnij ] (EN: [ Fit (Full HQ) | Fill ]); pointer-events: none na .hero-stage i <canvas> (jedynie pływająca kapsuła kontrolek .hq-hero-bar ma pointer-events: auto); dopasowanie wysokości pustego czatu (min-height: 0; flex: 1 1 0; max-height: calc(100vh - 430px); overflow: hidden) i kompaktowanie .unified-top-bars na niskich ekranach <= 960px, dzięki czemu dolny przycisk ➤ WYŚLIJ na 1440x900 i 1920x1080 jest w 100% widoczny w viewporcie bez scrollowania + twarde asercje Chromium w scripts/e2e-real-browser.mjs i scripts/night-audit.mjs.

### #209 | 2026-12-21 06:30 | v1.20261221.063040 | commit: `f2cdacc`
PROMPT #209: 100% Full-Bleed rozciągnięcie sceny wideo HeroStage (Oryginał MP4 16:9 + Szare ASCII) od krawędzi do krawędzi całej środkowej białej przestrzeni pustego czatu (#ffffff, padding: 0, width/height 100%, brak małego pudełka i marginesów), 1-klikowy przełącznik [ Pełne 100% (cover) | Cały kadr (contain) ] w pływającej kapsule w prawym górnym rogu (domyślnie cover), responsywny canvas Szare ASCII z ResizeObserver (DPR-aware, 3 gęstości Gęsty/Średni/Lekki z pełnym tłumaczeniem EN i auto-pause), ochrona przed ściskaniem .chat-log na 1440x900 i przewijaniem pustego czatu w dół oraz twarda asercja getBoundingClientRect() (>= 92% szerokości kolumny czatu) w scripts/e2e-real-browser.mjs + kontrola w scripts/night-audit.mjs.

### #208 | 2026-12-21 05:25 | v1.20261221.052515 | commit: `e80f64e`
PROMPT #208: 100% kompletne tłumaczenie Native Pro EN (🇬🇧 EN) w całym HQ — reaktywny globalny język (useLang/useTx + odwracalny translator runtime EN z pełnym słownikiem dokładnych fraz i szablonów oraz pełnym powrotem do 🇵🇱 PL), wszystkie 43 karty podglądu oczka (src/feature-demos-en.ts z żółtymi zakreśleniami .hq-hl), wszystkie 9 person Styl (PERSONA_INFO_EN + angielski prompt wstrzykiwany w trybie EN), wszystkie 11 zakładek bocznych, dymki title/data-hq-tip/placeholder, modale (Ile PLN, Statystyki rozmowy, Zegar Limitów, Dołącz do HUB-a, Wtyczka Chrome), Wszystkie modele, Batch -50%, Finanse, HeroStage i S24 Ultra (dane prywatne użytkownika oznaczone data-user-content=1) + bezlitosna bramka Chromium suiteEnglish weryfikująca 0 polskich znaków diakrytycznych i 0 polskich słów UI w całym trybie EN.

## FULL CHRONOLOGICAL INDEX (ALL PROMPTS)

- #235 | 2026-12-23 | PROMPT #235 (HQ-10): plan i dziennik mają jedno źródło.
- #234 | 2026-12-23 | PROMPT #234: każdy silnik ma jedno logo, nazwę i kolor w #1 SILNIKI, na pasku nad czatem i w wybieraku (bez losowych emoji).
- #233 | 2026-12-23 | PROMPT #233 (HQ-09): nowy przełącznik „Widok: Pełny | Prosty” (domyślnie Pełny).
- #232 | 2026-12-23 | PROMPT #232 (HQ-08): w Ślepej Arenie jest panel „HQ-08 Pilotaż”: 30 syntetycznych zadań (20 rozwojowych i 10 odłożonych), ślepy głos A / B / C / Remis /...
- #231 | 2026-12-22 | PROMPT #231 (HQ-12): pod zatwierdzoną decyzją Huba jest przycisk „Sprawdź aktualność”: porównuje tylko zapisany fragment źródła i odpowiada „Fragment si...
- #230 | 2026-12-22 | PROMPT #230 (UI-3D-RECT): przyciski w sekcjach #1–#3, pasku akcji, kompozytorze i szufladach modeli to teraz prostokątne klawisze 3D (6px) z mocnym kont...
- #229 | 2026-12-22 | PROMPT #229 (HOTFIX): wtyczka Chrome 3.0.59 klika wyłącznie prawdziwe przełączniki (koniec otwierania „Mojej aktywności” Google; najwyżej jedna karta ro...
- #228 | 2026-12-22 | PROMPT #228 (HQ-07): Huby — „Model dostał” przed i po wysyłce (pochodzenie, wykluczanie fragmentów i załączników, ten sam tekst w API i Web), rozdział ź...
- #227 | 2026-12-22 | PROMPT #227 (HQ-06): odporność integracji Web i bezpieczny tryb ręczny — kontrakt hq-web/v2 (10 stanów; jedynie done to sukces), detektor DOM i 6 próbek...
- #226 | 2026-12-22 | PROMPT #226 (HQ-05): Uczciwe stawki wariantów :batch (zero podwójnego 0.5x, zero fałszywego -50%, jawne no_data przy braku cennika), ścisłe wiązanie po...
- #225 | 2026-12-22 | PROMPT #225 (HQ-04): Centralna kwalifikacja trasy (server/api/route-guard.php) z atomową rezerwacją budżetu w SQLite (hq_budget_holds: reserve → settle...
- #224 | 2026-12-22 | PROMPT #224 (HQ-03): Karta Wykonania i Uczciwy Paragon pod odpowiedzią (src/execution-card.tsx + flaga HQ_EXECUTION_CARD_ENABLED, PL + EN, WCAG >= 4.5:1...
- #223 | 2026-12-22 | PROMPT #223 (HQ-02): wspólny identyfikator przebiegu run_id i zdarzenia wg OpenTelemetry GenAI w SQLite.
- #221 | 2026-12-22 | PROMPT #221 (HOTFIX-F1 + ODBIÓR HQ-00): naprawa krytycznego błędu P0 F1 z inwentaryzacji HQ-00 — serwer (server/api/chat.php) rozdziela jawny wybór mode...
- #218 | 2026-12-22 | PROMPT #218: 100% automatyczny 📡 Auto-Radar premier modeli (Auto-Discovery co 12 h) na 4 frontach + ⭐ Moje Flagowce Luka + wtyczka Chrome 3.0.56 — (1)...
- #217 | 2026-12-22 | PROMPT #217 (3 w 1): (1) Pełna 5-biegowa skrzynia mocy LOW · MED · HIGH · XHIGH · MAX w całym HQ (EffortName 'low' | 'medium' | 'high' | 'xhigh' | 'max'...
- #216 | 2026-12-21 | PROMPT #216: Pulchne, jednolite kapsuły 3D w #3 NARZĘDZIA bez natywnego checkboxa („ptaszka”) — Google Deep Research, Google NotebookLM, Gemini Canvas,...
- #215 | 2026-12-21 | PROMPT #215: Chirurgiczna fuzja #213 + #214 — film HeroStage (🎬 MP4 na <canvas> i 🔤 ASCII) ponownie prześwituje spod szklanego dolnego kompozytora (sz...
- #214 | 2026-12-21 | PROMPT #214: Krytyczna naprawa wszystkich przycisków modeli — 5 szuflad dolnego paska (🆓 DARMOWE :free, ⚡ Modele średnie, 🧪 Tylko ręcznie, 🔓 Odblokow...
- #213 | 2026-12-21 | PROMPT #213: Pełne animowane tło HeroStage (🎬 MP4 i 🔤 ASCII) rozciągnięte pod całą kolumnę pustego czatu aż pod dolny kompozytor (position: sticky; to...
- #212 | 2026-12-21 | PROMPT #212: Natychmiastowy rollback layoutu strony, górnego menu (.unified-top-bars) i dolnego kompozytora (.chat-form / textarea / ➤ WYŚLIJ) 1:1 do #2...
- #211 | 2026-12-21 | PROMPT #211: Twardy 100dvh lock kolumny czatu PC (zero globalnego scrolla na 1920x1080, 1536x864 Windows 125% i 1440x900 nawet z rozwiniętym #3 NARZĘDZI...
- #210 | 2026-12-21 | PROMPT #210: Canvas-only HeroStage (src/hero-stage.tsx + src/styles.css) — całkowite ukrycie źródłowego <video> (display: none, width/height 0, pointer-...
- #209 | 2026-12-21 | PROMPT #209: 100% Full-Bleed rozciągnięcie sceny wideo HeroStage (Oryginał MP4 16:9 + Szare ASCII) od krawędzi do krawędzi całej środkowej białej przest...
- #208 | 2026-12-21 | PROMPT #208: 100% kompletne tłumaczenie Native Pro EN (🇬🇧 EN) w całym HQ — reaktywny globalny język (useLang/useTx + odwracalny translator runtime EN...
- #204 | 2026-12-21 | PROMPT #204–#207: (1) #204 Scena powitalna Hero Stage (src/hero-stage.tsx) z kopią 1:1 obu filmów Higgsfield MP4 w hero-media/ (16:9 020050 wyłącznie dl...
- #203 | 2026-12-21 | PROMPT #203: Pełna synchronizacja 9 modeli tekstowych XField z oficjalną tabelą https://xfield.cloud.brutal.ai/console/models (TEXT · PRICE PER MILLION...
- #202 | 2026-12-21 | PROMPT #202: 100% automatyczna aktualizacja modeli i cen Live w Kolejce Batch -50% (Async Lab) z bezkluczowego API OpenRouter (https://openrouter.ai/api...
- #201 | 2026-12-20 | PROMPT #201: Prawdziwy silnik przeglądarkowy E2E — scripts/e2e-real-browser.mjs (headless Chromium WYŁĄCZNIE w kontenerze Linux, zero dotykania Chrome/E...
- #200 | 2026-12-20 | PROMPT #200: Przebudowa kapsuł z oczkiem (.hq-split-pill) na jedną bezszwową kapsułę chromowanego szkła (koniec podwójnych zaokrągleń, zielono-fioletowe...
- #199 | 2026-12-20 | PROMPT #199 (AWARYJNY HOTFIX): Naprawa krytycznego błędu React Error #310 powodującego biały ekran HQ po kliknięciu dowolnego oczka 👁️: (1) przeniesion...
- #198 | 2026-12-20 | PROMPT #198: Naprawa 3 wkurwiaczy z testu Luka + wtyczka Chrome v3.0.55 (ZERO zmian permissions): (1) Auto-Dopytywacz (src/interrogator.tsx + src/chat.t...
- #197 | 2026-12-20 | PROMPT #197: 3 kluczowe ulepszenia z analizy HQ-#000019 + wtyczka Chrome v3.0.54 (ZERO zmian permissions): (1) podniesienie limitu oczekiwania dla aktyw...
- #196 | 2026-12-20 | PROMPT #196: Naprawa błędu Chrome Backdrop Root + prawdziwy gęsty mleczny Bokeh blur(58px) saturate(250%) contrast(96%) z miękkimi kolorowymi plamami (r...
- #195 | 2026-12-20 | PROMPT #195: Pływające, przesuwane myszką okna PVC (60 FPS Drag & Drop) dla podglądów oczka 👁️ (src/feature-demos.tsx), przelicznika 💱 Ile PLN NBP (sr...
- #194 | 2026-12-20 | PROMPT #194: Krytyczna naprawa skrobaczki Gemini Web / Google Deep Research (raport HQ-#000021, wtyczka Chrome v3.0.53 — ZERO zmian w permissions/host_p...
- #193 | 2026-12-20 | PROMPT #193: Optyka „mlecznej wizytówki PVC przyłożonej do okna” (Frosted Milky PVC Blur) w oknach podglądu oczka 👁️ (src/feature-demos.tsx), przeliczn...
- #192 | 2026-12-20 | PROMPT #192: Naprawa kolejności deployu wtyczki („najpierw dysk [folder lokalny], dopiero potem serwer hq.lukjohn.com!”) + autonomiczny self-updater w c...
- #191 | 2026-12-20 | PROMPT #191: Żelazne Prawo jednolitego sterowania HQ — (1) wyłącznie rubinowo-czerwone ➤ WYŚLIJ (.hq-red-send-btn) odpala zapytanie: [ Szukaj najtaniej...
- #190 | 2026-12-20 | PROMPT #190: Naprawa 4 błędów wykrytych w raporcie HQ-#000020 + wtyczka Chrome v3.0.51 (bez zmian permissions/host_permissions): (1) Ekstraktor Genspark...
- #189 | 2026-12-20 | PROMPT #189: Naprawa błędu „Nie udało się wysłać pytania do Gemini.” w [ Szukaj najtaniej MAX | 👁️ ] + wtyczka Chrome v3.0.50 (bez zmian permissions/ho...
- #188 | 2026-12-20 | PROMPT #188: Dodano przycisk [ Szukaj najtaniej MAX | 👁️ ] (szmaragdowo-złote chromowane szkło 3D z ostrą ikoną SVG IconTargetRadar) bezpośrednio obok...
- #187 | 2026-12-20 | PROMPT #187: Pilna naprawa białego ekranu śmierci na /finanse (Finanse i Tokeny) — usunięcie naruszenia kolejności hooków React Error #310 w ExtremeWall...
- #186 | 2026-12-20 | PROMPT #186: Naprawa wystającego popovera Dołącz do HUB-a (width min(400px, calc(100vw - 24px)), box-sizing:border-box, max-width:100% na select i przyc...
- #185 | 2026-12-20 | PROMPT #185: Dodano przycisk [ Ile PLN | 👁️ ] (chromowane szkło 3D z ostrą ikoną SVG IconPlnExchange) pod każdą odpowiedzią w Czacie HQ (src/chat.tsx —...
- #184 | 2026-12-20 | PROMPT #184: Naprawa kontrastu przycisku [ ✕ Zamknij ] we wszystkich modalach HQ (tryb jasny: jasna kapsuła #ffffff→#fff1f2 z kontrastowym napisem #9f12...
- #183 | 2026-12-20 | PROMPT #183: Przebudowa modali podglądu oczka 👁️ (i Auto-Wykresy HQ) na jasne, papierowe tło w trybie jasnym (#ffffff / #f8fafc z kruczoczarnym tekstem...
- #182 | 2026-12-20 | PROMPT #182: Całkowita przebudowa wszystkich 31 podglądów oczka 👁️ w src/feature-demos.tsx na jeden żelazny, stały 4-strefowy szablon (stały nagłówek z...
- #181 | 2026-12-20 | PROMPT #181: Wielki Nocny Audyt 360° całego HQ (czysty Node, 0 przeglądarek, 0 płatnych wywołań API) — nowy harness scripts/night-audit.mjs (8 obszarów,...
- #180 | 2026-12-20 | PROMPT #180: Naprawa kolizji przycisku [ ✨ Ulepsz prompt (3x) | 👁️ ] z przełącznikiem Prosty / Pełny (usunięcie starego position: absolute z button.cha...
- #179 | 2026-12-20 | PROMPT #179: Design system klasy "$10,000 UI Studio" — wypukłe szkło 3D Pro dla wszystkich przycisków, pigułek dzielonych .hq-split-pill oraz lewego pas...
- #178 | 2026-12-20 | PROMPT #178: Zintegrowane przyciski dzielone z oczkiem [ Funkcja | 👁️ ] (.hq-split-pill + SplitEyeButton z ostrą ikoną SVG IconEye, zero napisu Demo i...
- #177 | 2026-12-20 | PROMPT #177: Przebudowa mobilnego HQ pod Samsung Galaxy S24 Ultra (360px–384px) i tryb PWA Standalone — realny podgląd 384px na PC (zamiast 440px), twar...
- #176 | 2026-12-20 | PROMPT #176: Jednolity dzienny tracker wywołań wszystkich silników HQ (hq_daily_engine_calls_v1 w src/coding-limits.tsx z live zdarzeniem hq-daily-calls...
- #175 | 2026-12-20 | PROMPT #175: Chirurgiczny scraper cursor.com/dashboard/billing (nowy content script chrome-extension/cursor-billing.js + twardy wzorzec priorytetu #1 dl...
- #174 | 2026-12-20 | PROMPT #174: Naprawa kontrastu białego tekstu na jasnym tle w modalu wtyczki Chrome (.hq-ext-primary-btn z background: linear-gradient(180deg, #059669 0...
- #173 | 2026-12-20 | PROMPT #173: Maszynowy Carbon Feed na /dziennik-prac/ (zakładka 🤖 Carbon Feed — Wersja Maszynowa (.MD) + 1-klikowy Handoff dla nowego okna Carbona bez...
- #172 | 2026-12-20 | PROMPT #172: Naprawa UX żółtej plakietki wtyczki Chrome (3.0.48, bez zmian w permissions/host_permissions) — weryfikacja HQ_AUTO_RELOAD_ACK + przywrócen...
- #171 | 2026-12-20 | PROMPT #171: Bezdotykowy auto-reload wtyczki Chrome 3.0.47 (bez zmian w permissions/host_permissions) + synchronizacja na Windows [folder lokalny].
- #170 | 2026-12-19 | PROMPT #170: Pełny wybierak 9 odblokowanych modeli Perplexity Pro ($0.00: Najlepszy, Gemini 4 Neon, Claude Sonnet 5.5, GPT-6.2 Sol, Grok 4.7, Gemini Hel...
- #169 | 2026-12-19 | PROMPT #169: Drugie konto XField (Extreme Pro / Uncensored #2) z izolacją IP przez Cloudflare Worker oraz wybierak darmowych modeli OpenRouter (:free $0...
- #168 | 2026-12-19 | PROMPT #168: Pełna matryca prawdy i kompatybilności wszystkich ustawień HQ (zero mylących zielonych przycisków).
- #167 | 2026-12-19 | PROMPT #167: Spłaszczenie zielonego paska silnika nad czatem (AI Studio / Darmowy silnik Web / OpenRouter / Extreme Pro) do jednej smukłej linii nowrap...
- #166 | 2026-12-19 | PROMPT #166: Ścisła funkcja getModelThinkingTiers(provider, modelId) dla biegów Low/Med/Hi/Max (zwraca [] dla modeli bez konfigurowalnego reasoningu — m...
- #165 | 2026-12-19 | PROMPT #165: 100% izolacja Widoku Telefon od desktopowego UnifiedTopBars (#1/#2/#3 nie renderują się w trybie mobilnym i są zablokowane w CSS), usunięty...
- #164 | 2026-12-19 | PROMPT #164: Pełna nieucięta nazwa modelu w dolnym selektorze (min-width 320px, bez ellipsis); ✨ Ulepsz prompt (3x) obok 🚀 WYŚLIJ z odstępem 10px bez n...
- #163 | 2026-12-19 | PROMPT #163: Prawdziwy przełącznik ✨ Prosty | 🎛️ Pełny na każdym silniku — Prosty to jedna zwarta linia pod textarea (📎 Plik, @ Kontekst, 🎤 Głos | ✨...
- #162 | 2026-12-19 | PROMPT #162: Czysty podział UI Góra vs Dół (usunięte zdublowane dolne przyciski Rada Mędrców, Wyślij na mail, Zapisz na dysk/.md+.docx oraz Batch -50%;...
- #161 | 2026-12-19 | PROMPT #161: Google AI Studio ($0 API) przełączone na prawdziwy najmądrzejszy darmowy model gemini-4-helium z uczciwym selectem 5 zweryfikowanych modeli...
- #160 | 2026-12-19 | PROMPT #160: Żelazna 3-stopniowa logika diod LED limitów (🟢 zielona pulsująca hq-led-pulse >20% zostało, 🟠 bursztynowa #f59e0b pulsująca hq-led-pulse-...
- #159 | 2026-12-19 | PROMPT #159: Nowoczesny design 2026 z wyraźnymi sekcjami #1 (Silniki & Telemetria, symetryczna pigułka Perplexity Pro: Free · Computer: $0.00, pulsujące...
- #158 | 2026-12-19 | PROMPT #158: 100% stały, nieruchomy układ góry niezależnie od silnika (jedna wspólna belka Memory HUB z prawdziwym rozmiarem 00_MASTER_BIBLIA w tys.
- #157 | 2026-12-19 | PROMPT #157: Auto-update wtyczki Chrome Zero-Kliku (v3.0.45, bez zmian permissions/host_permissions) — Warstwa 1: zdalne reguły selektorów, modeli i tim...
- #156 | 2026-12-19 | PROMPT #156: 100% symetria kafelków silników (identyczna wysokość/padding, pełna szerokość górnych przycisków width: 100%, 50/50 dla Genspark Chat i Sup...
- #155 | 2026-12-19 | PROMPT #155: Anty-pułapka widoku Telefon — w HQ Pocket stały złoty przycisk 💻 Wróć do widoku PC obok logo HQ i ☰ oraz jako pierwsza pozycja w menu ☰, p...
- #154 | 2026-12-19 | PROMPT #154: Funkcjonalna reorganizacja kokpitu HQ — usunięte 3 zdublowane skróty z górnego paska (Szybki Czat, Ergo 1.1T, Kimi K3.1), dwupiętrowe kafel...
- #153 | 2026-12-19 | PROMPT #153: Dynamiczny Model Discovery we wtyczce 3.0.43 (Gemini Hel/Helium/Neon PL/EN + Poziom myślenia Rozszerzony, twarda blokada kłódki Carbon, cac...
- #152 | 2026-12-19 | PROMPT #152: lustrzane wideo ASCII palm i rowerzysty (public/hero-h-opt.mp4 + ascii-diffusion-bg.js) po obu bokach tabeli /dziennik-prac/ z lewym filmem...
- #148 | 2026-12-18 | PROMPT #148: inteligenty retriever pamięci Huba — koniec ślepego ucinania 22k; dobór sekcji z 00_MASTER_BIBLIA i całego Huba po rdzeniach słów pytania (...
- #147 | 2026-12-18 | PROMPT #147: wtyczka 3.0.38 — pytanie z pamięcia Huba zawsze na górze i na końcu promptu, załącznik kontekst-huba.md powyżej 8000 zn., blokada przedwcze...
- #146 | 2026-12-18 | PROMPT #146: szybki hotfix HTTP 405 przy wysyłce .zip na Google Apps Script (Google Drive 5 TB).
- #143 | 2026-12-18 | PROMPT #143 (dokręcenie): publiczny health-check GET /v1/models bramek XField i OpenRouter bez Bearer (HTTP 200), POST chat/completions nadal wymaga klu...
- #143 | 2026-12-18 | PROMPT #143: szybki snajper — koniec samowolnego Autopilota w Sekcji A (wklejanie bez wyrywania myszki), 1-klik czat z pamięcią Huba, GitHub bez ponowne...
- #142 | 2026-12-18 | PROMPT #142: szybki snajper — prywatne repozytoria GitHub w Hubach: PAT read-only w [prywatny katalog danych], lista repo i import 1-klikiem, głęboki zr...
- #142 | 2026-12-18 | PROMPT #142: szybki snajper — prywatne repozytoria GitHub w Hubach: PAT read-only w [prywatny katalog danych], lista repo i import 1-klikiem, głęboki zr...
- #141 | 2026-12-18 | PROMPT #141: wtyczka 3.0.36 — jiggle-scroll 5x, strukturalny Markdown, assets i Auto-OCR, GitHub w Sekcji A; autopilot 10 s, selektor silnika i bramka O...
- #140 | 2026-12-17 | PROMPT #140: szybka delta Master-Biblii, bramka Cursor-XField, backup Google Drive 5 TB, ikona HQ 3.0.35.
- B196 | 2026-12-17 | Wtyczka 3.0.34: karta robocza w tle, darmowy failover .00, telemetria tokenow i kompozytor.
- #138 | 2026-12-17 | PROMPT #138: pelny prompt do Biblii, autopilot Sekcji A i kolory 3D przyciskow Huba.
- #137 | 2026-12-17 | PROMPT #137: Hydrogen wylaczony z automatow Huba, jeden lej linkow, sekcje A-E, karta robocza po kliknieciu, menu 3D.
- #136 | 2026-12-17 | PROMPT #136: Pulsujący baner PROSZĘ CZEKAĆ na dograniu, Auto-Imporcie, w Biblii i w Czacie.
- #135 | 2026-12-17 | PROMPT #135: Przełącznik 🛡️ Bez-Google zastąpił pozytywny G Google AI Pro [ON/OFF].
- #134 | 2026-12-17 | PROMPT #134: Ctrl+F5 na hq.lukjohn.com nie otwiera kart Genspark ani Gemini.
- #133 | 2026-12-17 | PROMPT #133: Nowa kompilacja nie przeładowuje karty sama.
- #132 | 2026-12-17 | PROMPT #132: W motywie jasnym pigułka Bez-Google OFF ma ciemny tekst i czytelną plakietkę OFF, a w ciemnym ciemne tło z jasnym tekstem.
- #131 | 2026-12-17 | PROMPT #131: Ctrl+F5 i F5 na hq.lukjohn.com nie wysyłają żadnego żądania, które otwiera kartę.
- #130 | 2026-12-17 | PROMPT #130: Kapsuła wtyczki Chrome nad złotą stopką, dokładny znacznik synchronizacji Huba i dogranie nowych danych do Master-Biblii za 0 dolarów, koni...
- #129 | 2026-12-17 | PROMPT #129: Gemini 4 Argon znika z paskow i cicho przechodzi na Gemini 4 Carbon.
- #128 | 2026-12-17 | PROMPT #128: Na każdym ekranie, obok Deep Research, jest przycisk G Gemini Deep Research z logo 3D.
- #127 | 2026-12-17 | PROMPT #127: NotebookLM Pro jest silnikiem #0 Master-Biblii.
- #126 | 2026-12-17 | PROMPT #126: Finanse i Tokeny bez poziomego przewijania.
- #125 | 2026-12-17 | PROMPT #125: Kokpit Master-Biblii ma równy CSS Grid — strzałki góra/dół stoją w jednej kolumnie 76 px.
- #124 | 2026-12-17 | PROMPT #124: Pancerna księga audytu w Finansach i Tokenach.
- #123 | 2026-12-17 | PROMPT #123: Żelazna blokada 0.00 USD przy wyłączonym Płatnym Zapasie — budowanie Master-Biblii nie woła OpenRoutera ani XFielda, nawet gdy główny czat...
- #122 | 2026-12-17 | PROMPT #122: Karta Zbuduj / Zaktualizuj Master-Biblie Huba w Hubach Tematycznych.
- #121 | 2026-12-16 | PROMPT #121: Pancerny auto-scroll Jo-Jo pod sufitem we wtyczce Chrome 3.0.23 (w manifeście wyłącznie version, zero zmian permissions/host_permissions, z...
- #120 | 2026-12-16 | PROMPT #120: Masowy auto-import wielu linków Genspark i Gemini w Hubie (wtyczka Chrome 3.0.22 — w manifeście wyłącznie version, bez zmian permissions/ho...
- #119 | 2026-12-16 | PROMPT #119: Dwukierunkowa synchronizacja wyboru Huba między górnym paskiem Archiwum a widokiem 🗂️ Huby Tematyczne (zmiana górnego selectu na dowolny H...
- #118 | 2026-12-16 | PROMPT #118: Bliźniaczy przełącznik 💾 Zapisz na dysk ON/OFF (zsynchronizowany 1:1 z górnym 💾 Auto-Zapis) bezpośrednio obok „📧 Wyślij na mail ON/OFF”...
- #117 | 2026-12-16 | PROMPT #117: Globalny pasek archiwizacji nad oknem pracy (Czat HQ: Genspark Web / Hydrogen / Extreme Pro / OpenRouter, Rada Mędrców, 4 Tryby Bojowe, Bat...
- #116 | 2026-12-16 | PROMPT #116: HQ Pocket włącza się na każdym telefonie — także Android/iPhone w trybie „wersja na komputer” (~980 px, czytelne skalowanie) i przy zainsta...
- #113 | 2026-12-16 | PROMPT #113: obowiązkowe okno „🔒 Potwierdź wysłanie zlecenia Batch -50%” przed KAŻDĄ wysyłką do kolejki Batch — wspólna bramka w submitBatchJob (jedyna...
- #112 | 2026-12-16 | PROMPT #112: w ⏳ Kolejce Batch -50% (Tryb A — Pojedynczy Gigant i Tryb B — Rada Mędrców Batch) nad wyborem modelu są te same 4 przyciski sortowania co w...
- #111 | 2026-12-16 | PROMPT #111: w ⏳ Kolejce Batch -50% lista modeli jest pogrupowana — na górze „⏳ Batch -50% (natywny)”, niżej ewentualnie „❔ Batch: nie sprawdzono” i „⛔...
- #110 | 2026-12-16 | PROMPT #110: ⚡ Extreme Pro (lewe menu i czerwona pigułka na górnym pasku), 🌐 Wszystkie modele (lewe menu), 🌌 Katalog i złota pigułka OpenRouter nie ot...
- #109 | 2026-12-16 | PROMPT #109: jeden wspólny kokpit w szablonie Rady Mędrców dla 5 trybów (🏛 Rada Mędrców, ⚖️ Sala Sądowa, 🥊 Turniej Ewolucyjny, 🕶️ Ślepa Arena ELO, 🌪...
- #108 | 2026-12-16 | PROMPT #108: żelazny standard czytelności przełączników — 7 przełączników kompozytora (Auto-Wykresy, Deep Research, Fact-Check, Auto-Dopytywacz, Sieć, S...
- B166 | 2026-12-16 | Audyt #104–#107: wszystkie funkcje sprawdzone w dev.
- #107 | 2026-12-16 | PROMPT #107: 🧰 Arsenał 3.
- #106 | 2026-12-16 | PROMPT #106: 🎨 Arsenał 2 — Wizualne Studio.
- #105 | 2026-12-16 | PROMPT #105: ⚔️ Tryby Bojowe — 4 wielorundowe tryby specjalne: ⚖️ Sala Sądowa (Obrońca vs Prokurator + Sędzia, złota karta wyroku), 🥊 Turniej Ewolucyjn...
- #104 | 2026-12-16 | PROMPT #104: logo HQ w nagłówku mobilnym HQ Pocket (klik = 🏠 Czysty Start), auto-aktualizacja PWA (sw.js v8, SKIP_WAITING, poller /version.json, złoto-...
- #103 | 2026-12-16 | PROMPT #103: zablokowane biegi Low/Med/Hi/Max przy silnikach Web, wyjaśnienie ⚡ Hydrogen
- #103 | 2026-12-16 | PROMPT #103: w pojedynczym Czacie HQ biegi Low / Med / Hi / Max są zablokowane (disabled, opacity 0.38, cursor not-allowed, bez pomarańczowego podświetl...
- #102 | 2026-12-16 | PROMPT #102: automatyczny zapis zużycia Grok Bota (POST /api/coding-limits/ingest) i świeżość danych w ⏱ Limity
- #102 | 2026-12-16 | PROMPT #102: automatyczna synchronizacja tygodniowego zużycia Grok Bota w ⏱ Limity.
- #101 | 2026-12-15 | PROMPT #101: przywrócone logo użytkownika w nagłówku, naprawiony select silnika Auto-Dopytywacza, żywa lista modeli Genspark AI Chat, wtyczka 3.0.20
- #101 | 2026-12-15 | PROMPT #101: przywrócone oryginalne logo użytkownika w lewym górnym rogu (obraz /api/brand/logo → custom-logo, zapasowo /brand/hq-logo.webp „HQ by LukJo...
- #100 | 2026-12-15 | PROMPT #100: logo HQ = Czysty Start (pusta nowa rozmowa), HQ Pocket: saldo Extreme Pro w szufladzie, Argon i Grok 4.7 w kafelkach
- #100 | 2026-12-15 | PROMPT #100: logo „HQ by LukJohn.com” w lewym górnym rogu (PC i HQ Pocket) jest przyciskiem „Czysty Start” (cursor: pointer, role=button, obsługa Enter/...
- #099 | 2026-12-15 | PROMPT #99: nowe złote ikony HQ i favicon, tryb HQ Pocket na telefonie, Grok Bot 38% w Limitach
- #098 | 2026-12-15 | PROMPT #98: przyklejony pasek akcji ankiety Dopytywacza z przyciskiem Zapytaj ponownie, przycisk Wyślij z ankietą w nagłówku, jednorzędowe karty modeli
- #097 | 2026-12-15 | PROMPT #97: usunięte karty Centrum Dowodzenia HQ; 7 pigułek szybkich trybów w górnym pasie nagłówka
- #096 | 2026-12-15 | PROMPT #96: start zawsze w Czat HQ, domyślny darmowy Genspark Carbon z pinezką 📌, 4 karty trybów, przebudowa paska kompozytora
- #095 | 2026-12-15 | PROMPT #95 korekta: brak duplikatu po Esc/STOP
- #095 | 2026-12-15 | PROMPT #95: duplikat po STOP, auto-scroll ankiety, Google AI Studio
- #094 | 2026-12-15 | PROMPT #94 korekta: drugi deploy zatwierdzony przez użytkownika — poprawny version.json, zachowanie zatrzymanej odpowiedzi, stawki XField na paragonie
- #094 | 2026-12-15 | PROMPT #94: STOP (Esc) i bezpiecznik portfela, auto-scroll po ankiecie, koszt XField, wtyczka 3.0.19
- #093 | 2026-12-15 | PROMPT #93: naprawa timeoutu wieloliniowego ponownego strzału web, Gemini u/0, duży WYŚLIJ, submodel w ankiecie, otwieranie karty wtyczki, wtyczka 3.0.19.
- #092 | 2026-12-15 | PROMPT #92: czysty harvester (myślenie/Markdown/koniec strumienia), naprawa zawieszania Auto-Dopytywacza, 5 silników w obu selectach, dymki hover, wtycz...
- #091 | 2026-12-15 | PROMPT #91: Genspark AI Chat w Auto-Dopytywaczu, mini-selektor modelu Genspark AI Chat, wtyczka 3.0.17 z blokadą ULTRA.
- #090 | 2026-12-15 | PROMPT #90: darmowe silniki web w natywnym Czat HQ przez wtyczkę 3.0.16, zapis SQLite, modele web w Auto-Dopytywaczu, poprawki #89.
- #090 | 2026-12-15 | PROMPT #90: darmowe silniki web w natywnym Czat HQ przez wtyczkę 3.0.16, zapis SQLite, modele web w Auto-Dopytywaczu, poprawki #89.
- B140 | 2026-12-15 | Auto-Dopytywacz: wyraźny przełącznik WŁ/WYŁ; przycisk „🎯 Dopytaj ($0.00)” pod odpowiedziami z paskiem analizy, ponowieniem i przełącznikiem widoczności...
- B139 | 2026-12-15 | Dymek Limity w 4 wierszach bez zawijania, migracja realnych wartości limitów, auto-cykle resetów, panel z ostatnią aktualizacją i szybką edycją Grok Bota.
- B138 | 2026-12-15 | Limity: dymek i panel pokazują zużyte % z 100% oraz termin resetu w czasie PL z odliczaniem.
- B137 | 2026-12-15 | Przycisk „Kopiuj komendę (Win+R)” w pasku aktualizacji wtyczki: nowa etykieta, dymek i toast; kopiowany tekst bez zmian.
- B136 | 2026-12-15 | Poprawka #87: jedna kompaktowa pigułka Limity z 4 kropkami zamiast długich pigułek zasłaniających pasek, zamykanie popovera Esc/klik poza, jasna zieleń...
- #087 | 2026-12-15 | PROMPT #87: pigułki i panel Limity Kodowania Live (Antigravity, Grok Bot, Cursor, Hydrogen), odczyt zrzutów Ctrl+V, poprawiona komenda aktualizacji, wty...
- #086 | 2026-12-15 | PROMPT #86: Code Studio (workspace, edytor, Diff, Live Preview w piaskownicy, Agent Kodujący), klucz Google AI Studio i Gemini 4 Hydrogen, klikalny pase...
- #085 | 2026-12-15 | PROMPT #85: Auto-Dopytywacz Kontekstu + Doradca Modeli (0.00 USD): przełącznik i silnik w pasku zadań, przycisk pod odpowiedziami i Werdyktem Rady, pane...
- #084 | 2026-12-15 | PROMPT #84: ostrzeżenie Memory HUB przy koszu rozmowy, trwałe sortowanie modeli (hq_model_sort_pref), kurs USD/PLN z NBP (cache 12 h), podpisane linki P...
- B131 | 2026-12-15 | Pasek kompozytora: przycisk Szczegóły nie nachodzi już na listę Temat pamięci; kontrolki obok siebie z odstępem, selecty kurczą się z wielokropkiem (cza...
- B130 | 2026-12-15 | Ostatnie rozmowy przeniesione pod Finanse i Tokeny w lewym panelu; kosz 🗑 przy każdej rozmowie z potwierdzeniem Usunąć? Tak/Nie; pigułki flagowców w ko...
- B129 | 2026-12-15 | Dymek odznaki myślenia jako mini wykres słupkowy Low/Med/Hi/Max (data-hq-tip-html); pełne widełki kosztu w wierszach mid-tier; wspólny wzór kosztu z prz...
- #079 | 2026-12-15 | PROMPT #79: odznaka poziomu myślenia (Low–Max / Low–High / Standard) i widełki kosztu typowej odpowiedzi w jednym wierszu każdego modelu w oknach wyboru...
- #078 | 2026-12-15 | PROMPT #78: 4 przyciski sortowania (🏆▼ 🏆▲ $▼ $▲) w nagłówku każdego okna wyboru modeli: Extreme Pro, Odblokowane A/B, Katalog OpenRouter, Modele średn...
- #077 | 2026-12-15 | PROMPT #77: dymki podpowiedzi data-hq-tip dla trybów Rady, Składu Rady, poziomów myślenia, dodawania/usuwania agenta, Sędziego i pozostałych przycisków...
- #076 | 2026-12-15 | PROMPT #76: Brain przeniesiony na sam koniec raportu e-mail, PDF A4 i DOCX (po Werdykcie i raportach Agentów), log Brain osobno dla każdego modelu Rady;...
- #075 | 2026-12-14 | PROMPT #75: numer rejestrowy HQ-#000XXX i pieczęć SHA-512 + HMAC z weryfikacją, klient SMTP z kartą Poczta wychodząca i fallbackiem mail(), raport e-mai...
- #074 | 2026-12-14 | PROMPT #74: kontrast OpenRouter/Extreme Pro/Batch -50% na górnym pasku, e-mail po zakończeniu Batcha (email_sent_at, ustawienia adresów), dymki data-hq-...
- #073 | 2026-12-14 | PROMPT #73: kolejka Batch -50% (OpenRouter Batch API, tryb pojedynczy i Rada Mędrców z automatycznym Sędzią, webhook + poller, tabela batch_jobs), pance...
- #072 | 2026-12-14 | PROMPT #72: większe okno pisania (124px), duży overlay wyboru modeli (74vh), naprawiony panel Rady Mędrców ze zwijanym składem, akcje wiadomości na boku...
- B120 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B119 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B118 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B117 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B116 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B115 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B114 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B113 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B112 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B111 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B110 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B109 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B108 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B107 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B106 | 2026-12-14 | Plywajacy kompozytor Czatu HQ: okno rozmowy bierze wiekszosc ekranu, HUD i biegi sa w jednej linii, a cztery kategorie modeli otwieraja sie do gory.
- B105 | 2026-12-14 | Append-only zapis ekranu w Czacie, Radzie i ramkach 3.0.11.
- B104 | 2026-12-14 | Append-only zapis ekranu w Czacie, Radzie i ramkach 3.0.11.
- B103 | 2026-12-14 | Trwaly log myslenia modelu w SQLite i przycisk Log odpowiedzi, takze gdy strumien urwie sie bez content.
- B102 | 2026-12-14 | Naprawa strumienia XField wg specyfikacji Brutal AI, siedem modeli Extreme Pro, żywa wycena Rady i pastylka Hi.
- B101 | 2026-12-14 | Testy Playwright dopasowane do logo 50/76 px, ramki Gemini i pola 56 px na S24.
- B100 | 2026-12-14 | Pole czatu na S24 zostaje przy 56 px, a test wysokosci jest do tego dopasowany.
- B099 | 2026-12-14 | Pole watku na S24 ma 64 px, zeby zostalo nad dolna nawigacja i spelnico test wysokosci.
- B098 | 2026-12-14 | Pole czatu na S24 ma 56 px, a reguła Cookie Gemini dotyczy tylko ramki.
- B097 | 2026-12-14 | Sciagnij odstep czatu na S24, zeby warstwa Unlocked nie wchodzila pod dolna nawigacje przy logo 50 px.
- B096 | 2026-12-14 | Wtyczka 3.0.10: wieksze logo HQ, czat Extreme Pro bez pustych odpowiedzi, Gemini Pro w ramce oraz zywy taksometr.
- B095 | 2026-12-14 | Nowe logo HQ siedzi w lewym gornym narozniku na PC i S24, bez drugiego napisu obok znaku.
- B094 | 2026-12-13 | Wtyczka 3.0.9: jedna próba Gemini 4 Carbon przez pole Szukaj w wirtualizowanej liście Gensparka, bez zamykania menu otwartego przez użytkownika.
- B093 | 2026-12-13 | Wtyczka 3.0.8: jeden przycisk Optymalizuj, Gemini 4 Carbon w Genspark Chat, natywne okno Gemini Pro bez ramki oraz prawdziwy odczyt polskiego u/0/usage...
- B092 | 2026-12-13 | Test mostu ciasteczek sprawdza, ze wtyczka 3.0.7 nie klonuje sesji Google i nie wstrzykuje naglowka Cookie do ramki Gemini.
- B091 | 2026-12-13 | Wtyczka 3.0.7 nie klonuje ciasteczek Google i nie podmienia naglowkow zadania.
- B090 | 2026-12-13 | Sprawdź portfele Extreme Pro po teście premiery, bez przeładowania czatu.
- B089 | 2026-12-13 | Zawęź test portfeli Extreme Pro do zakładki Finanse.
- B088 | 2026-12-13 | Doprecyzuj klik w plakietkę sald Extreme Pro w teście E2E.
- B087 | 2026-12-13 | Salda Extreme Pro w USD na pasku, w Finansach i w Kluczach, z portfelem tokenów i odczytem na żywo.
- B086 | 2026-12-13 | Pastylka OpenRouter tylko otwiera Czat HQ.
- B085 | 2026-12-13 | Flagi SVG Polski i Wielkiej Brytanii zamiast emotek Unicode.
- B084 | 2026-12-13 | Pusty czat bez bialej dziury, pigulki badania, temat pamieci, karty Extreme Pro, picker Rady i opcje czatu na S24.
- B083 | 2026-12-13 | Test E2E Extreme Pro sprawdza pasek obok OpenRouter, jedna linie w menu i geometrie S24.
- B082 | 2026-12-13 | Przycisk Extreme Pro stoi na pasku tuz za OpenRouter, a w lewym menu jest jedna linia.
- B081 | 2026-12-13 | Test E2E wraca do sortowania od najmocniejszego po sprawdzeniu katalogu External.
- B080 | 2026-12-13 | Katalog External Open-Weight Pro jest osobna grupa w Radzie, kokpit ma 95% do 1860px, a testy E2E sprawdzaja szerokosc, klucze, sortowanie i Stress-Test.
- B079 | 2026-12-13 | Szeroki kokpit 95%/1860px, dostawcy XField/NEAR/Chutes/Featherless/Venice/Custom, katalog External Open-Weight Pro, failover HA i Stress-Test.
- B078 | 2026-12-13 | Sortowanie katalogu zostaje wspolne z Rada w sesji i wraca do najmadrzejszego po odswiezeniu.
- B077 | 2026-12-13 | Popup plikow zadania otwiera sie w dol, zeby nie zaslaniac Memory HUB.
- B076 | 2026-12-13 | Szeroki kokpit, Memory HUB, Drive Vault, Deep Research, @mention, graf wiedzy.
- B075 | 2026-12-13 | Nie spalaj paska premiery na ukrytym czacie, gdy pulpit startuje w Gensparku.
- B074 | 2026-12-13 | Memory Container, Rada Karpathy, jezyk PL/EN, Live Artifacts i bezpieczne demo portfolio.
- B073 | 2026-12-13 | Wtyczka 3.0.6 zdejmuje sztywny naglowek Cookie na Gemini, Accounts i www.google.com, klonuje zywe ciasteczka CHIPS i wysyla postMessage tylko do bezposr...
- B072 | 2026-12-13 | Wtyczka 3.0.5 zasysa 100% rozmow do Drugiego Mozgu, buduje Ksiege Genezy i trzyma potrójna kopie.
- B071 | 2026-12-13 | Test sortowania Rady klika najpierw pasek od najmadrzejszego, bo wczesniejszy krok zostawia sortowanie po cenie.
- B070 | 2026-12-13 | Rada Medrcow dostaje Genspark Super Agent i ULTRA, sedziego webowego, pelne Odblokowane A/B, sortowanie po madrosci i cenie oraz bieg Hi przy kazdym slo...
- B069 | 2026-12-13 | Test scoreboardu czyta OUT zamiast wyj.
- B068 | 2026-12-13 | Wtyczka 3.0.3 nie nadpisuje Cookie na accounts.google.com ani www.google.com i klonuje sesje Gemini do CHIPS, wiec ramka nie wpada w petle przekierowan.
- B067 | 2026-12-13 | Test protokolu szkicu czeka na ramke srcdoc.
- B066 | 2026-12-13 | Przycisk Optymalizuj na pasku obok salda OpenRouter i na taksometrze okna.
- B065 | 2026-12-13 | Wtyczka 3.0.1 ogranicza naglowek Cookie Google do 6500 znakow i ciasteczek sesji SID/PSID, zdejmuje COOP na accounts.google.com i przeładowuje ramke Gem...
- B064 | 2026-12-12 | Asercja E2E czyta wtyczke 3.0 na stronie HQ.
- B063 | 2026-12-12 | Taksometr okna 22 px nad ramka Genspark, Gemini i Perplexity odbiera HQ_IFRAME_TOKEN_METER.
- B062 | 2026-12-12 | Przytnij poziomy scroll kolumny na S24, żeby pole prompta w wątku zostawało w oknie.
- B061 | 2026-12-12 | Dopnij scoreboard w źródle czatu i asercję rozwidlenia wątku.
- B060 | 2026-12-12 | Sportowa plansza tokenów i kasy oraz Drugi Mózg z personami, rozwidlaniem wątków i mostem Google Drive.
- B059 | 2026-12-12 | Kokpit S24 Ultra mieści się w szerokości ekranu: flagowce w dwóch kolumnach, a chevrony pasków zostają w oknie.
- B058 | 2026-12-12 | Na S24 Ultra usługi, limity i Rada Mędrców stoją w trzech cienkich rzędach, a saldo OR jest złotą pastylką po prawej.
- B057 | 2026-12-12 | Mikrofon w polu prompta jest przyklejony do rogu i nie zabiera wysokości wątkowi na S24.
- B056 | 2026-12-12 | Pasek premiery unosi się nad czatem i nie zgniata wątku na S24.
- B055 | 2026-12-12 | Taksometr tokenów leży w polu prompta i nie zasłania przycisków na wąskim wątku.
- B054 | 2026-12-12 | Radar flagowców sam bierze najnowszą wersję z OpenRoutera.
- B053 | 2026-12-12 | Rada Mędrców łączy subskrypcje web za $0.00 z modelami API i Sędzią.
- B052 | 2026-12-12 | Nad Odblokowanymi jest pasek różnicy Grupy A i Grupy B.
- B051 | 2026-12-12 | W wąskim wątku na 384 px opis kafelka Odblokowanych nie zasłania już pierwszego wiersza.
- B050 | 2026-12-12 | Kafelki Odblokowanych na wąskim wątku S24 są ciaśniejsze, żeby pierwszy wiersz nie chował się pod promptem.
- B049 | 2026-12-12 | Free API znowu ma cztery biegi myślenia, a okno wszystkich modeli nie zostaje otwarte po wejściu w wątek.
- B048 | 2026-12-12 | Pasek Gensparka i Gemini odlicza odnowienie w godzinach, a najechanie pokazuje szklany dymek z pełną datą.
- B047 | 2026-12-12 | Test sortowania zeruje filtr Grupy B, więc Grupa A też zmienia kolejność przy Moc i Cena.
- B046 | 2026-12-12 | Gemini 4 Argon stoi w rzędzie flagowców między Carbonem a Neonem i ma trzy biegi bez Max.
- B045 | 2026-12-11 | Filtr czatu odrzuca modele TTS, ASR, obraz i toolcall takze wtedy, gdy token stoi przed spacja w nazwie.
- B044 | 2026-12-11 | Odblokowane dzieli sie na Grupe A i Grupe B z polskimi opisami i bez Claude, GPT, Gemini oraz Auto Routera.
- B043 | 2026-12-11 | Pastylka poziomu nad oknem ma ten sam kolor co przycisk Myślenia, a linijka Wej i Wyj nie wchodzi pod pasek.
- B042 | 2026-12-11 | Test źródła szuka nazw Argon i Hydrogen w katalogu flagowców, tam gdzie są zapisane.
- B041 | 2026-12-11 | Kliknięcie Gemini 4 Neon przełącza model, bo Neon ma własne ID i nie jest cofany do Carbonu.
- B040 | 2026-12-11 | Po zwinięciu modeli pod promptem zostaje przycisk Rozwiń modele i poziomy myślenia, a pastylka przy cenie zwija i rozwija ten sam panel.
- B039 | 2026-12-11 | Przycisk Wyślij siedzi w prawym dolnym rogu pola wiadomości, a nie obok niego.
- B038 | 2026-12-11 | Na telefonie pięć równych kafelków: GS Chat, Genspark, Gemini, Perplexity i żywe saldo USD.
- B037 | 2026-12-11 | Test okna aplikacji powtarza pomiar, gdy service worker przeładuje stronę w trakcie odczytu.
- B036 | 2026-12-11 | Najpopularniejszy Qwen to najnowszy model z katalogu, a nie darmowa siódemka, bo liczba parametrów nie jest wersją.
- B035 | 2026-12-11 | Myślenie w Czacie HQ idzie od jasnego błękitu do głębokiego granatu, a wybrany poziom ma złotą obwódkę.
- B034 | 2026-12-11 | Wtyczka 2.8.0 dokłada most ciasteczek Google i Gensparka do ramki HQ i czeka, aż reguły sesji wejdą przed pierwszym żądaniem.
- B033 | 2026-12-11 | Wtyczka 2.8.0 przenosi sesję Google i Gensparka do ramki HQ tym samym mostem CHIPS i reguł sesji co Perplexity.
- B032 | 2026-12-11 | Aktywna usługa na pasku świeci złotem, a pole prompta zostaje w oknie: pusty czat ma wycentrowany kokpit, a rozmowa przewija się nad stałym polem.
- B031 | 2026-12-11 | Czat na telefonie dostaje cienki nagłówek i jeden rząd usług, a tarcze limitów zostają w Finansach.
- B030 | 2026-12-11 | Usunięto chrome.runtime.reload, bo przy SessionRules zwala cały proces Chrome.
- B029 | 2026-12-11 | Genspark pokazuje tygodniowy reset i odnowienie kredytów 8.
- B028 | 2026-12-11 | Reguły Perplexity rozdzielają Cookie od maski Referer i Origin, także dla dokumentu ramki.
- B027 | 2026-12-11 | Wskaźniki paliwa liczą pozostały bak: 100% to pełne koło, Gemini odejmuje zużycie od 100, kredyty Gensparka mają bak 11 000.
- B026 | 2026-12-11 | Perplexity w ramce HQ dostaje ciasteczka CHIPS i token hostOnly w nagłówku Cookie, także dla /api/auth/session.
- B025 | 2026-12-11 | Przycisk Gemini Pro otwiera czat https://gemini.google.com/app w panelu i na telefonie.
- B024 | 2026-12-11 | Sonda Gemini czyta https://gemini.google.com/usage i rozdziela cykl 0% (15:13) od tygodnia 9%.
- B023 | 2026-12-11 | Most Cookie w regułach sesji loguje Perplexity Pro w ramce HQ bez ruszania ciasteczek host-only.
- B022 | 2026-12-11 | Plakietka Gemini czyta polski panel limitów: cykl, godzina resetu i tydzień, i zapisuje je w SQLite także dla telefonu.
- B021 | 2026-12-11 | Telefon otwiera usługi linkiem, bez szarej ramki, a dolna nawigacja i siatka modeli zostają na S24 Ultra.
- B020 | 2026-12-11 | Telefon nie otwiera szarej ramki: usługi idą w nową kartę, a Czat HQ zostaje klikalny.
- B019 | 2026-12-11 | Górny pasek nie ma napisów linii, Higgsfielda ani zegara 5h.
- B018 | 2026-12-11 | Górny pasek nie ma napisów Linia 1/2/3 ani przycisku Higgsfield.
- B017 | 2026-12-11 | Plakietka obok Gensparka czyta darmowy limit i kredyty z genspark.ai/credit-usage.
- B016 | 2026-12-11 | Wtyczka sama porównuje ext_hash katalogu chrome-extension z serwerem i przeładowuje się, gdy pliki na dysku się zmienią.
- B015 | 2026-12-11 | Sesja HQ trwa 365 dni i wydłuża się przy każdym wejściu.
- B014 | 2026-12-11 | Linia 1 ma dwa zielone przyciski: Genspark Chat (agents?type=ai_chat) i Genspark (www.genspark.ai).
- B013 | 2026-12-11 | Genspark, Gemini Pro, Perplexity Pro i Higgsfield są iframe w prawym panelu.
- B012 | 2026-12-11 | Genspark, Gemini Pro, Perplexity Pro i Higgsfield renderują się jako iframe w prawym panelu.
- B011 | 2026-12-11 | Skrót pulpitu odpala podpisany Chrome --app na głównym profilu, bez electron.exe.
- B010 | 2026-12-11 | Service worker nie przeładowuje już karty w trakcie własnej aktywacji, więc strona nie zawiesza się na starcie.
- B009 | 2026-12-11 | Usługi Genspark, Gemini Pro, Perplexity Pro i Higgsfield otwierają się w prawym panelu HQ, bez nowego okna.
- B008 | 2026-12-11 | Kliknięcie usługi nie otwiera już dwóch kart.
- B007 | 2026-12-11 | Kliknięcie usługi nie otwiera już dwóch kart.
- B006 | 2026-12-10 | Usunięto zakładkę Okno Web w HQ.
- B005 | 2026-12-10 | Górne przyciski zostają w HQ: Gemini włącza Moje Gemini Free API na Czacie, a Genspark, Perplexity, Higgsfield i Grok otwierają się w Oknie Web.
- B004 | 2026-12-10 | Oficjalny branding HQ by LukJohn.com z logotypem LukJohn.com w pasku, tytule, logowaniu, manifeście i stopce.
- B003 | 2026-12-10 | Przebudowa kokpitu: jasny motyw domyślnie i ciemny grafit, przełącznik na górnym pasku.
- B002 | 2026-12-10 | Wysłano Luk HQ na serwer SSH [ścieżka na serwerze].
- B001 | 2026-12-10 | Postawiono Luk HQ na hq.lukjohn.com bez Vercela i bez Supabase.
