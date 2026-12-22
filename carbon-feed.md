# HQ ARCHITECTURE STATUS & CHRONOLOGICAL WORKLOG (CARBON MACHINE FEED)

- **GENERATED_UTC:** 2026-12-22 10:39:43 UTC
- **GENERATED_WARSAW:** 2026-12-22 11:39:43 Europe/Warsaw
- **LIVE_VERSION:** v1.20261222.101708
- **EXT_VERSION:** 3.0.56
- **EXT_HASH:** 67166b7da531e8c471d9d9e166385308b54fd6b2ebc1d7a8ddb2b15fc23f9a44
- **LAST_DEPLOYED_PROMPT:** #224
- **NEXT_FREE_PROMPT:** #225
- **TOTAL_WORKLOG_ENTRIES:** 272
- **PUBLIC_RAW_MIRROR:** https://raw.githubusercontent.com/hoody1333/hq-carbon-status/main/carbon-feed.md
- **ROADMAP_RAW_MIRROR:** https://raw.githubusercontent.com/hoody1333/hq-carbon-status/main/roadmap.md
- **ROADMAP_SOURCE:** docs/hq-master-roadmap.json → scripts/generate-roadmap.mjs (Zasada Zamknięcia + Negatywny Weryfikator, Kolejka #217–#221, Faza I HQ-00..HQ-13, Faza II BUILD-001..004, Faza III BUILD-RE-001 + RE-002..RE-008)

## CURRENT CORE STACK SUMMARY

1. **UI Design 2026 (3-Section Layout):** Color-coded sections — #1 Engines & Telemetry (pulsing LEDs: green >20%, amber 0.1–20%, red 0%; 4 expanded cards: Antigravity, Grok Bot, Cursor, AI Studio Helium $0 API), #2 Memory HUB (defaults to General chat + Manage Hubs), #3 Google $0 Pack + HQ Verification + merged Auto-Dopytywacz.
2. **AI Studio Helium ($0 API):** Native `gemini-4-helium` with 3 reasoning tiers (`Low / Med / Hi`) rendered in a single-line nowrap green engine pill on PC; web search toggle strictly disabled on free tier to avoid 429.
3. **OpenRouter Free Selector ($0.00 · 1000 req/day):** 15 curated `:free` models grouped into `FREE-A / FREE-B / FREE-C`, sorted by intelligence (`🏆▼`) with IQ badge, context window, and paid `Failover` / `:online` plugins strictly locked off on $0 engines.
4. **Perplexity Pro ($0.00) Full Selector:** 9 unlocked models (Najlepszy, Gemini 4 Neon, Claude Sonnet 5.5, GPT-6.2 Sol, Grok 4.7, Gemini Helium, GLM 5.3, Kimi K3, Nemotron 3.5 Super VL) + `Szukaj / Computer` mode switch, Max models hard-locked, clean DOM citation formatting.
5. **9 Style Personas (UI + Backend):** Custom `🎭 Styl` dropdown with 9 personas including Concierge Podróży, Śledczy & Audytor, Konsylium Medyczne, Native Copywriter PL⇄EN — natively injected on the backend for API calls and client-side for Web engines.
6. **Chrome Extension Auto-Update (v3.0.56):** `HQ_AUTO_RELOAD_ACK`-verified reload cycle (450 ms ACK timeout, 900 ms guarded reload via `sessionStorage`) + full rescue modal with 1-click `chrome://extensions` copy, `Win+R` sync command, and ZIP download; zero changes to manifest permissions.
7. **Isolated Mobile View (HQ Pocket):** Dedicated `440px` mobile layout (Samsung S24 Ultra optimized) with single `WYŚLIJ` action and clean responsive wrapping.
8. **Google Drive 5 TB Hub Backups:** Automated full Hub archive backups and `00_MASTER_BIBLIA` knowledge base inside the HQ build Hub.
9. **SHA-512 Integrity & Exports:** Real-time SHA-512 seal refresh after WebChat and API writes plus clean `.md` / `.docx` export headers.
10. **Auto-Wykresy & Visualizations:** Interactive charts (Recharts/ECharts/Mermaid/Markmap) rendered automatically from structured assistant responses.
11. **XField Dual Accounts (CF Worker):** Account #1 and Account #2 with IP isolation via Cloudflare Worker and 1-click switcher + automatic HTTP 402 failover.
12. **Carbon Feed Machine Mirror:** Automated `carbon-feed.md` generated on every build, exposed on `/dziennik-prac/` with 1-click Handoff copy and mirrored to public GitHub raw URL (zero secrets/hosts/code).

## RECENT PROMPTS (DETAILED — LAST 25)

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

### #204 | 2026-12-21 04:10 | v1.20261221.041037 | commit: `34851b4`
PROMPT #204–#207: (1) #204 Scena powitalna Hero Stage (src/hero-stage.tsx) z kopią 1:1 obu filmów Higgsfield MP4 w hero-media/ (16:9 020050 wyłącznie dla PC > 520px, 9:16 015836 opt-in na S24 Ultra <= 520px) + przełącznik Oryginał MP4 ⇄ Szare ASCII 24 FPS (8 odcieni szarości, Drobne HD / Średnie / Grube, auto-pauza przy document.hidden, Ukryj/Pokaż); (2) #205 Pancerna gwarancja --.00 OpenRouter :free — wykluczenie Lyria 3/4, whisper, tts, embed, moderation z FREE-C, żelazny wymóg sufiksu :free + 0 na wszystkich polach pricing (store.php, flagships.ts, atlas.tsx), serwerowa blokada provider.max_price = 0 i allow_fallbacks = false w server/api/chat.php (również na retry przy 429) oraz poszerzenie kolumny ceny w Flagowcach (.atlas-col-price min-width: 155px; padding-right: 14px); (3) #206 Pełny żywy katalog wszystkich modeli :batch prosto z OpenRouter API w Kolejce Batch -50% z 4 grupami (Flagowce / Złoty Środek & Helium w tym Google: Gemini Helium --.75/.75 / Ultra-Tanie EKO w tym DeepSeek V4.1 Flash 1214, Qwen4 35B A3B, Amazon Ergo / Wszystkie Live), ukryciem przestarzałych generacji (GPT-5.6 / Opus 4.8) z przełącznikiem archiwalnych, szklanymi przyciskami mocy LOW · MED · HIGH · MAX z supported_efforts zamiast <select> Bieg oraz zdejmowaniem :batch i obsługą xhigh w server/api/batch.php; (4) #207 Usunięcie wewnętrznych stylów i klas z .hq-split-main/.hq-split-eye we wszystkich kapsułach .hq-split-pill (w tym Auto-Wykresy ON), nuclear reset CSS (0px promień, 0 tła), szklany chip ON (rgba(255,255,255,0.22)) i twarda asercja getComputedStyle w headless Chromium.

### #203 | 2026-12-21 03:17 | v1.20261221.031758 | commit: `978500c`
PROMPT #203: Pełna synchronizacja 9 modeli tekstowych XField z oficjalną tabelą https://xfield.cloud.brutal.ai/console/models (TEXT · PRICE PER MILLION TOKENS) z dokładnymi stawkami Input / Cached input / Output i przeliczeniem na zł wg NBP: Qwen 4 35B A3B ($0.25 / $0.03 / $1.40), DeepSeek V4.1 Flash 1214 ($0.30 / $0.05 / $1.10), GLM 5.3 Flash ($0.32 / $0.25 / $1.30), DeepSeek V4.1 Flash 1017 ($0.45 / $0.13 / $1.70), Qwen 3.8 27B ($1.20 / $0.30 / $3.50), Ergo 1.0 ($1.30 / $0.40 / $3.90), GLM 5.3 ($2.60 / $2.60 / $5.20), Kimi K3.1 Pro ($5.00 / $0.50 / $20.00) oraz moderowany Ergo 1.0 Cyber ($1.20 / $0.04 / $3.50) + informacyjna sekcja 6 modeli Images and Video (Locked — Request access). Ochrona salda $4.27: domyślny model Extreme Pro (i sędzia w Trybach Bojowych) to EKO deepseek-v4.1-flash-1214-uncensored zamiast Kimi, plakietka ⚠️ DROGI ($5 / $20 za 1M) przy Kimi i 💚 EKO (~15x taniej — setki rozmów z $4.27!) przy Qwen 4 35B, DeepSeek 1214 i GLM 5.3 Flash (także w HQ Pocket na S24 Ultra: kafel EKO DeepSeek 1214 jako pierwszy i ⚠️ DROGI przy Kimi). Dwutorowa auto-aktualizacja: Tor #1 — nowy backend GET /api/xfield-models (XField /v1/models kluczem z konfiguracji serwera, klucz nie trafia do przeglądarki) + przycisk Odśwież cennik XField Live zapisujący hq_xfield_live_models_v1 z godziną HH:MM i dopisujący nowe modele tekstowe jako [LIVE]; Tor #2 — reguła xfieldConsoleModels w ext-rules.json (rulesVersion 2026.12.21.1), parser tabeli console/models (przycisk Pobierz tabelę cen z xfield.cloud.brutal.ai/console/models) i nasłuch HQ_XFIELD_MODELS_SYNC. Kalkulator kosztu liczy Cached input, a „Reasoning tokens are output tokens” po stawce Output; stawki serwerowego licznika portfela zaktualizowane. Bramka npm run verify:browser: 2685 realnych kliknięć, 0 błędów (PC 1440×900 + S24 Ultra 384×854); Chromium wyłapał i naprawiono słaby kontrast plakietki EXTREME w Wszystkie modele → Extreme Pro (3.56:1 → 5.2:1). Wtyczka Chrome bez zmian (3.0.55).

### #202 | 2026-12-21 02:47 | v1.20261221.024755 | commit: `09be853`
PROMPT #202: 100% automatyczna aktualizacja modeli i cen Live w Kolejce Batch -50% (Async Lab) z bezkluczowego API OpenRouter (https://openrouter.ai/api/v1/models, cache 2h w localStorage hq_batch_openrouter_live_v1 + pasek statusu z przyciskiem „Odśwież modele i ceny Live”), Auto-Discovery nowych flagowców (>= 128k kontekstu) z etykietą [LIVE] i sortowaniem IQ ▼/▲ oraz Cena ▼/▲, żywy przelicznik oszczędności w zł wg kursu NBP (src/nbp-pln.tsx) podświetlony w pigułce kosztu, rubinowo-czerwony przycisk 3D ➤ WYŚLIJ do Kolejki Batch -50% (.hq-red-send-btn) oraz wymiana starych emotek (⏳, 💾, 🏆, ⚖️) na ostre ikony SVG z src/hq-icons.tsx. Rozszerzony test w prawdziwym headless Chromium (npm run verify:browser) i night-audit.mjs — 100% PASS.

### #201 | 2026-12-20 23:53 | v1.20261220.235323 | commit: `1f0ba4c`
PROMPT #201: Prawdziwy silnik przeglądarkowy E2E — scripts/e2e-real-browser.mjs (headless Chromium WYŁĄCZNIE w kontenerze Linux, zero dotykania Chrome/Edge na Windowsie) uruchamia produkcyjny dist/ przez vite preview z realistycznymi mockami /api/* i NBP, fizycznie klika 11 kapsuł paska bocznego, wszystkie oczka 👁️ (drag nagłówka +120/+60, 43 karty Następny →, czcionka Aa Inter→Lexend→Atkinson, ✕ Zamknij i Escape), popovery (🎭 Styl 9 person, Dołącz do HUB-a, Statystyki rozmowy, Log ostatniej odpowiedzi, Szczegóły, Zegar Limitów, modal wtyczki, 💱 Ile PLN z $149 i 3 500 PHP + kalkulator, 🎯 Szukaj najtaniej MAX bez samowolnej wysyłki, katalog z 4 sortowaniami) i skanuje żywy DOM (kontrast WCAG, overflow, nachodzenie przycisków, spójność .hq-split-pill) na PC 1440x900 i S24 Ultra 384x854. Wynik: 2672 realnych kliknięć, 0 błędów konsoli, 0 białych ekranów, 0 baboli wizualnych. Naprawione usterki złapane przez Chromium: (1) Biały ekran całego HQ (RootErrorBoundary) przy niepełnej odpowiedzi /api/coding-limits — „Cannot read properties of undefined (reading 'fiveReset')” (src/coding-limits.tsx: normalizeLimits); (2) Finanse i Tokeny wywracały się do ViewErrorBoundary — „reading 'engines'” przy odpowiedzi /api/telemetry/viz bez sekcji saved (src/viz-studio.tsx: normalizeViz); (3) Obraz AI wywracał się — „reading 'map'” gdy /api/images lub /api/models nie zwróciły tablicy (src/images.tsx); (4) Menu 🎭 Styl otwierało się w górę wewnątrz .chat-stage (overflow: hidden) — 9 person przyciętych i zasłoniętych przez górne paski; teraz portal position: fixed z automatycznym kierunkiem (src/style-dropdown.tsx); (5) Modal wtyczki Chrome nie zamykał się klawiszem Escape, a jego tło blokowało kliknięcia (src/ext-update.tsx); (6) S24 Ultra: pasek [lista ▾ | ← | →] w oknie oczka miał 390 px przy oknie 356 px — treść 43 kart uciekała w bok o 35 px; (7) Katalog Wszystkie modele na 1440x900 dostawał ~80 px wysokości — zakładki grup, sortowanie i 144 wiersze były nieklikalne (zasłaniał je pasek „Nowa premiera”); pełnoekranowy katalog chowa teraz paski #2/#3 i sam się przewija; (8) Kafelek Cursor: przycisk karty leżał pod okrągłym ↻ (nachodzenie 22x22 px); (9) Historia i Linki: pola dat Od/Do nachodziły na siebie o 25 px; (10) „🆓 Wybierak DARMOWYCH” wpadał w 26-px komórkę siatki kompozytora i nachodził na „🟢 Przełącz na darmowy Genspark Chat”; (11) Regresja po #200: aktywne zakładki kokpitu (Rada Mędrców / Sala Sądowa) — biały tekst na perłowym tle 1,05:1 na S24 Ultra → Królewski Szafir; (12) Kontrast WCAG poniżej progu: #1 SILNIKI 3,81, Genspark Chat/Super Agent 3,35, aktywna kapsuła Rada Mędrców 3,22, stopka wersji 2,44, „0 dziś” na czerwonym kafelku 1,03, opisy grup Uncensored 4,31, SEKCJA A 2,80, licznik oszczędności Finansów 2,99, „NOWY” w Stylu 3,30, Szukaj najtaniej MAX ON 2,97, Zegar Limitów zielone wiersze 3,04 i licznik dzienny 4,41, „0 / 1000 dziś” w Wybieraku 3,16, plakietki FREE-A 3,77 / FREE-B 3,19 i „Wybierz ($0)” 3,07. Nowa twarda bramka: npm run verify:browser (i npm run predeploy-gate) przed każdym deployem.

### #200 | 2026-12-20 22:42 | v1.20261220.224240 | commit: `f82df7e`
PROMPT #200: Przebudowa kapsuł z oczkiem (.hq-split-pill) na jedną bezszwową kapsułę chromowanego szkła (koniec podwójnych zaokrągleń, zielono-fioletowego zgrzytu i sklejonego Auto-WykresyON): (1) zewnętrzny kontener .hq-split-pill przejmuje 100% tła, ramki, cienia i górnego łuku ::before, a wewnętrzne .hq-split-main i .hq-split-eye mają twardy reset (background: transparent, border: none, border-radius: 0, brak ::before) oraz prostą pionową kreskę 1px, (2) usunięto neonowy fiolet (#8b5cf6/#7c3aed) z sekcji Weryfikacja & Analiza HQ (chłodna stal #f8fafc / #cbd5e1 / #1e3a8a) oraz przycisków .hq-split-glass — wprowadzono spójną paletę: Perłowo-Srebrne szkło w stanie OFF, Królewski Szafir (#2563eb -> #1e40af) dla narzędzi analitycznych/Google oraz Głęboki Szmaragd (#10b981 -> #047857) dla przełączników wykonawczych/darmowych (Sieć, Auto-Wykresy, Auto-Dopytywacz, Szukaj najtaniej MAX) z monochromatycznym szklanym chipem ON rgba(255,255,255,0.22) i białą ikoną oka #ffffff, (3) wymuszono czyste odstępy (gap: 7px + margin-left: 4px) przy plakietkach ON/OFF oraz klasy is-on/is-off na rodzicach .hq-split-pill (src/chat.tsx, src/deal-hunter.tsx, src/webchat.tsx), (4) dopisano 4 kontrole anty-Frankensteinowe do scripts/night-audit.mjs przy 100% zachowaniu bramek #199. Wtyczka Chrome 3.0.55 i pliki PHP nietknięte.

### #199 | 2026-12-20 22:34 | v1.20261220.223401 | commit: `06f72dd`
PROMPT #199 (AWARYJNY HOTFIX): Naprawa krytycznego błędu React Error #310 powodującego biały ekran HQ po kliknięciu dowolnego oczka 👁️: (1) przeniesiono hook useDraggableModal w komponencie FeatureDemosHost (src/feature-demos.tsx, wcześniej linia 1760 po early return w linii 1582) na samą górę komponentu przed wszystkimi instrukcjami warunkowymi — skaner AST po całym src/*.ts(x) (113 plików) zwraca 0 naruszeń kolejności hooków, (2) dodano src/error-boundary.tsx z globalnym RootErrorBoundary w src/main.tsx (karta odzyskiwania zamiast białego ekranu) oraz ModalErrorBoundary izolującym osobno FeatureDemosHost, NbpPlnModalHost, VizStudio i Arsenal3Host, (3) dodano w scripts/night-audit.mjs (via scripts/audit-react-lifecycle.mjs) 2 twarde bramki anty-regresyjne: skaner AST kolejności hooków oraz prawdziwy 2-fazowy test cyklu życia React 19 (createRoot + flushSync) dla przejść closed -> open -> wszystkie 43 oczka -> closed + NbpPlnModalHost + AutoChartDemoModal (100% PASS). Wtyczka Chrome 3.0.55 i pliki PHP nietknięte.

### #198 | 2026-12-20 22:12 | v1.20261220.221218 | commit: `50700c7`
PROMPT #198: Naprawa 3 wkurwiaczy z testu Luka + wtyczka Chrome v3.0.55 (ZERO zmian permissions): (1) Auto-Dopytywacz (src/interrogator.tsx + src/chat.tsx) dołącza pod maską ostatnie 2–4 wiadomości bieżącego wątku ([KONTEKST POPRZEDNIEJ ROZMOWY W TYM WĄTKU] + [PIERWOTNE PYTANIE UŻYTKOWNIKA] + [ODPOWIEDZI UŻYTKOWNIKA Z ANKIETY AUTO-DOPYTYWACZA]) przy ponownym strzale (zarówno dla silników Web $0, jak i API), z twardą instrukcją wykorzystania wszystkich kwot i tabel z wątku (koniec komunikatów 'w tym wątku nie ma wcześniejszej wiadomości'), przy czystym dymku widocznym w czacie, (2) domyślny rekomendowany silnik #1 w ankiecie Auto-Dopytywacza to darmowy Genspark AI Chat · Gemini 4 Carbon ($0.00 — żywy Google Hotels & SERP) zamiast płatnego Kimi K3.1 Pro Uncensored (XField) — płatne modele API wybierane wyłącznie ręcznie z listy, (3) automatyczne sprzątanie tymczasowych kart roboczych w chrome-extension/background.js (v3.0.55): zbiór openedByHqTempTabIds (z persystencją w chrome.storage.session i czyszczeniem w chrome.tabs.onRemoved) + closeHqTempTab zamykający wyłącznie karty otwarte przez HQ (NIGDY kart otwartych ręcznie przez użytkownika!). Audyt scripts/night-audit.mjs 100% PASS; pliki PHP nietknięte.

### #197 | 2026-12-20 20:00 | v1.20261220.200019 | commit: `732a21a`
PROMPT #197: 3 kluczowe ulepszenia z analizy HQ-#000019 + wtyczka Chrome v3.0.54 (ZERO zmian permissions): (1) podniesienie limitu oczekiwania dla aktywnie pracujących silników (Genspark Super Agent / Carbon, Gemini Deep Research, Perplexity Pro, Szukaj najtaniej MAX) ze 185 s do 420 s (420 000 ms = 7 minut) w src/webchat.tsx, chrome-extension/background.js, chrome-extension/content-council.js i public/ext-rules.json (rulesVersion 2026.12.20.4), (2) twardy nakaz w buildDealHunterMaxPrompt (src/deal-hunter.tsx) odpytywania Google Hotels / Google Flights SERP (google.com/travel/hotels i google.com/travel/flights w PLN) oraz hurtowni meta-search (Agoda z przekierowania Google Hotels, Vio.com, Super.com, Trip.com via Google, Stayforlong, Axel, Booking.com, strona direct) + analiza płatności kartą wielowalutową (Curve Pay / Revolut, PLN vs PHP/USD, ostrzeżenie o prowizjach weekendowych) + 1-klikowy przełącznik silnika $0 w pasku uzbrojenia (domyślnie Genspark AI Chat · Carbon $0, Google Deep Research $0, Perplexity Pro $0, bieżący silnik — ZERO auto-wysyłki, wysyła wyłącznie czerwone ➤ WYŚLIJ), (3) 1-klikowe przyciski weryfikacji na żywo Google Hotels (PLN) i Google Flights (PLN) (0 tokenów, nowa karta) na pasku Łowcy Cen MAX i pod odpowiedziami dot. hoteli/lotów. Audyt scripts/night-audit.mjs 100% PASS.

### #196 | 2026-12-20 19:45 | v1.20261220.194512 | commit: `3233868`
PROMPT #196: Naprawa błędu Chrome Backdrop Root + prawdziwy gęsty mleczny Bokeh blur(58px) saturate(250%) contrast(96%) z miękkimi kolorowymi plamami (radial-gradient: szmaragd, błękit, róż, bursztyn) dla okien 👁️ (src/feature-demos.tsx), 💱 Ile PLN NBP (src/nbp-pln.tsx), 📊 Auto-Wykresy HQ i 🎭 Styl (src/style-dropdown.tsx): (1) zewnętrzne kontenery (.ac-modal-backdrop, .hq-eye-backdrop, .hq-floating-wrap, .hq-demo-backdrop, .nbp-modal-backdrop) z twardym backdrop-filter: none !important; filter: none !important; opacity: 1 !important — zero zagnieżdżonego Backdrop Roota blokującego rozmycie karty w Blink/Chrome, (2) na kartach wewnętrznych wyłączono wtórny backdrop-filter i ustawiono matową półprzezroczystość rgba(..., 0.62) przy kruczoczarnym tekście #0f172a i zakreślaczu .hq-hl #fef08a (w trybie ciemnym blur(58px) saturate(220%) na rgba(15,23,42,0.80)), (3) transform: translate3d z #195 siedzi na tym samym elemencie DOM co blur(58px). Dopisano anty-regresję Chrome Backdrop Root + 58px Bokeh w scripts/night-audit.mjs (100% PASS); wtyczka Chrome 3.0.53 i pliki PHP nietknięte.

### #195 | 2026-12-20 19:37 | v1.20261220.193719 | commit: `7ab7560`
PROMPT #195: Pływające, przesuwane myszką okna PVC (60 FPS Drag & Drop) dla podglądów oczka 👁️ (src/feature-demos.tsx), przelicznika 💱 Ile PLN NBP (src/nbp-pln.tsx) oraz 📊 Auto-Wykresy HQ (src/auto-charts.tsx): (1) nowy lekki hook src/use-draggable-modal.ts oparty na Pointer Events z uchwytem 6 kropek IconGrip, kursorem grab/grabbing, bezpiecznikiem krawędzi viewportu (min. 60px górnego paska i 120px szerokości), wyłączeniem przeciągania na wąskich ekranach S24 Ultra (<=520px), dwuklikiem na nagłówku i przyciskiem ⌖ Wyśrodkuj, (2) tryb pływający bez blokowania czatu pod spodem — pointer-events: none i background: transparent na zewnętrznym kontenerze (.hq-floating-wrap / .hq-eye-backdrop / .nbp-modal-backdrop / .ac-modal-backdrop) oraz pointer-events: auto na samej karcie okna, dzięki czemu można swobodnie przewijać i czytać tabele/wykresy w czacie bez zamykania okna, (3) mocniejsze matowe rozmycie PVC bezpośrednio na karcie okna: backdrop-filter: blur(28px) saturate(180%) z mlecznym kryciem rgba(255, 255, 255, 0.82) i kartami wewnętrznymi 0.65 (w trybie ciemnym analogiczne dymione PVC). Dopisano kontrole w scripts/night-audit.mjs (100% PASS); wtyczka Chrome 3.0.53 oraz pliki PHP nietknięte.

### #194 | 2026-12-20 19:23 | v1.20261220.192303 | commit: `fad430c`
PROMPT #194: Krytyczna naprawa skrobaczki Gemini Web / Google Deep Research (raport HQ-#000021, wtyczka Chrome v3.0.53 — ZERO zmian w permissions/host_permissions) + naprawa UI OFFOFF i HIGH: (1) CAŁKOWITY zakaz fallbacku document.body.innerText, main.innerText i szerokiego [class*='response'] w chrome-extension/content-council.js, chrome-extension/gemini-deep.js, chrome-extension/scrape-thread.js oraz public/ext-rules.json (rulesVersion 2026.12.20.3, forbidBodyFallback: true) — ekstraktor nigdy nie zwraca lewego paska nawigacji (bard-sidenav, side-navigation, nav, aside, Nowy czat/Biblioteka), pytania użytkownika (user-query, Treść Twojej wiadomości, 🎯 MISJA BADAWCZA: ŁOWCA CEN) ani stopki Gemini, (2) ścisłe czytanie wyłącznie nowego model-response (idx >= countBefore oraz po ostatnim user-query), odseparowanie model-thoughts jako telemetrii, a przy pustym model-response zwracanie '' + isGenerating:true, (3) pełny odczyt prawego panelu raportu Google Deep Research Canvas (deep-research-immersive-panel, immersive-editor, report-viewer) oraz auto-klik Rozpocznij badanie/Start research bez przedwczesnego kończenia na karcie planu badania, (4) usunięcie zdublowanego napisu OFFOFF na pigułce Szukaj najtaniej MAX w src/deal-hunter.tsx (hq-onoff-host + puste span.hq-onoff) oraz zamiana „Rozszerzony” na „HIGH” w Silniku dopytywania w src/webchat.tsx. Dodano test symulacyjny DOM gemini.google.com w scripts/night-audit.mjs (100% PASS), pliki PHP nietknięte.

## FULL CHRONOLOGICAL INDEX (ALL PROMPTS)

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
- #192 | 2026-12-20 | PROMPT #192: Naprawa kolejności deployu wtyczki („najpierw dysk [local-windows-path], dopiero potem serwer hq.lukjohn.com!”) + autonomiczny self-updater...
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
- #171 | 2026-12-20 | PROMPT #171: Bezdotykowy auto-reload wtyczki Chrome 3.0.47 (bez zmian w permissions/host_permissions) + synchronizacja na Windows [local-windows-path] W...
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
- #142 | 2026-12-18 | PROMPT #142: szybki snajper — prywatne repozytoria GitHub w Hubach: PAT read-only w [redacted-data-dir], lista repo i import 1-klikiem, głęboki zrzut re...
- #142 | 2026-12-18 | PROMPT #142: szybki snajper — prywatne repozytoria GitHub w Hubach: PAT read-only w [redacted-data-dir], lista repo i import 1-klikiem, głęboki zrzut re...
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
- B002 | 2026-12-10 | Wysłano Luk HQ na serwer SSH [redacted-server-path] Archiwum idzie przez scp, bo potok PowerShell psuje plik tar.
- B001 | 2026-12-10 | Postawiono Luk HQ na hq.lukjohn.com bez Vercela i bez Supabase.
