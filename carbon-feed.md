# HQ ARCHITECTURE STATUS & CHRONOLOGICAL WORKLOG (CARBON MACHINE FEED)

- **GENERATED_UTC:** 2026-12-20 21:45:57 UTC
- **GENERATED_WARSAW:** 2026-12-20 22:45:57 Europe/Warsaw
- **LIVE_VERSION:** v1.20261220.224240
- **EXT_VERSION:** 3.0.55
- **EXT_HASH:** 03102d466d465058fa5b984075029c2432b07f9a901c7c821b9edb3ba6e6a6fb
- **LAST_DEPLOYED_PROMPT:** #200
- **NEXT_FREE_PROMPT:** #201
- **TOTAL_WORKLOG_ENTRIES:** 254
- **PUBLIC_RAW_MIRROR:** https://raw.githubusercontent.com/hoody1333/hq-carbon-status/main/carbon-feed.md

## CURRENT CORE STACK SUMMARY

1. **UI Design 2026 (3-Section Layout):** Color-coded sections — #1 Engines & Telemetry (pulsing LEDs: green >20%, amber 0.1–20%, red 0%; 4 expanded cards: Antigravity, Grok Bot, Cursor, AI Studio Helium $0 API), #2 Memory HUB (defaults to General chat + Manage Hubs), #3 Google $0 Pack + HQ Verification + merged Auto-Dopytywacz.
2. **AI Studio Helium ($0 API):** Native `gemini-4-helium` with 3 reasoning tiers (`Low / Med / Hi`) rendered in a single-line nowrap green engine pill on PC; web search toggle strictly disabled on free tier to avoid 429.
3. **OpenRouter Free Selector ($0.00 · 1000 req/day):** 15 curated `:free` models grouped into `FREE-A / FREE-B / FREE-C`, sorted by intelligence (`🏆▼`) with IQ badge, context window, and paid `Failover` / `:online` plugins strictly locked off on $0 engines.
4. **Perplexity Pro ($0.00) Full Selector:** 9 unlocked models (Najlepszy, Gemini 4 Neon, Claude Sonnet 5.5, GPT-6.2 Sol, Grok 4.7, Gemini Helium, GLM 5.3, Kimi K3, Nemotron 3.5 Super VL) + `Szukaj / Computer` mode switch, Max models hard-locked, clean DOM citation formatting.
5. **9 Style Personas (UI + Backend):** Custom `🎭 Styl` dropdown with 9 personas including Concierge Podróży, Śledczy & Audytor, Konsylium Medyczne, Native Copywriter PL⇄EN — natively injected on the backend for API calls and client-side for Web engines.
6. **Chrome Extension Auto-Update (v3.0.55):** `HQ_AUTO_RELOAD_ACK`-verified reload cycle (450 ms ACK timeout, 900 ms guarded reload via `sessionStorage`) + full rescue modal with 1-click `chrome://extensions` copy, `Win+R` sync command, and ZIP download; zero changes to manifest permissions.
7. **Isolated Mobile View (HQ Pocket):** Dedicated `440px` mobile layout (Samsung S24 Ultra optimized) with single `WYŚLIJ` action and clean responsive wrapping.
8. **Google Drive 5 TB Hub Backups:** Automated full Hub archive backups and `00_MASTER_BIBLIA` knowledge base inside the HQ build Hub.
9. **SHA-512 Integrity & Exports:** Real-time SHA-512 seal refresh after WebChat and API writes plus clean `.md` / `.docx` export headers.
10. **Auto-Wykresy & Visualizations:** Interactive charts (Recharts/ECharts/Mermaid/Markmap) rendered automatically from structured assistant responses.
11. **XField Dual Accounts (CF Worker):** Account #1 and Account #2 with IP isolation via Cloudflare Worker and 1-click switcher + automatic HTTP 402 failover.
12. **Carbon Feed Machine Mirror:** Automated `carbon-feed.md` generated on every build, exposed on `/dziennik-prac/` with 1-click Handoff copy and mirrored to public GitHub raw URL (zero secrets/hosts/code).

## RECENT PROMPTS (DETAILED — LAST 25)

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

### #193 | 2026-12-20 19:05 | v1.20261220.190519 | commit: `38dbd09`
PROMPT #193: Optyka „mlecznej wizytówki PVC przyłożonej do okna” (Frosted Milky PVC Blur) w oknach podglądu oczka 👁️ (src/feature-demos.tsx), przelicznika 💱 Ile PLN (NBP) (src/nbp-pln.tsx), 📊 Auto-Wykresy HQ oraz rozwijanego panelu 🎭 Styl (src/style-dropdown.tsx) + naprawa ściśniętych strzałek nawigacji [ ← ] [ → ]: (1) Warstwa tła (.ac-modal-backdrop, .hq-eye-backdrop, .nbp-modal-backdrop) zamieniona z ciemnej kurtyny na krystaliczną mgiełkę rgba(241,245,249,0.18) + blur(4px) (ciemny motyw: rgba(2,6,23,0.34)), (2) główne tafle modali (.hq-demo-modal-v183, .ac-modal, .nbp-modal-card, .style-dd-pop.style-dd-paper) otrzymały półprzezroczysty gradient mlecznego PVC (rgba 0.72 -> 0.62) + backdrop-filter: blur(22px) saturate(185%) brightness(1.03), matową krawędź ciętego PVC i ciemne dymione PVC w trybie dark, (3) wszystkie wewnętrzne karty (⚡ SKRÓT W 2s, 💡 W 1 ZDANIU, 📈 CO ZYSKUJESZ + 3 kafelki, ❌ BEZ / ✅ Z PRZYCISKIEM, karty NBP, Auto-Wykresy i podgląd Styl) przeszły na półprzezroczyste szkło rgba 48%–58% (zero pełnego #ffffff zasłaniającego efekt PVC) przy zachowaniu kruczoczarnego tekstu #0f172a z mikro-obrysem i ostrego zakreślacza .hq-hl, (4) naprawione przyciski [ ← ] [ → ] (.hq-demo-nav-arrow: min-width 38px, height 34px, flex-shrink: 0, ostre ikony SVG). Audyt Nocny 360° 100% PASS, wtyczka Chrome 3.0.52 i pliki PHP nietknięte.

### #192 | 2026-12-20 18:53 | v1.20261220.185325 | commit: `fbab3e1`
PROMPT #192: Naprawa kolejności deployu wtyczki („najpierw dysk [local-windows-path], dopiero potem serwer hq.lukjohn.com!”) + autonomiczny self-updater w chrome-extension/background.js (v3.0.52, ZERO zmian w permissions/host_permissions): (1) po starcie nowej wersji w chrome.runtime.onInstalled (update/install) background.js z bezpiecznikiem lastReloadedTabForVer i opóźnieniem 600 ms automatycznie przeładowuje otwarte karty https://hq.lukjohn.com/* (koniec Extension context invalidated), (2) okresowy (co 60 s przez alarm hq-ext-self-update) i zdarzeniowy (boot, tabs.onActivated, tabs.onUpdated) check version.json bezpośrednio z background.js z licznikiem retry reloadAttemptsFor (do 4 prób co 15 s) i chrome.runtime.reload(), (3) przebudowa src/ext-update.tsx: koniec wiecznej blokady sessionStorage po 1 próbie — zamiast niej do 3 automatycznych prób w odstępach 12 s (hq_ext_reload_tries_<ver>, modal diagnostyczny dopiero po >25 s i 3 nieudanych próbach), a przycisk ręczny „🔄 Wymuś sygnał Reload + Odśwież HQ” zeruje licznik, wysyła HQ_AUTO_RELOAD_EXTENSION i przy braku ACK w 400 ms zapisuje hq_force_reload_after_refresh='1' + natychmiast odświeża kartę. Wdrożenie wykonane w ścisłej kolejności: 1. Git Push -> 2. Sync i weryfikacja 3.0.52 na dysku C: -> 3. Deploy dist/version.json na serwer. Audyt Nocny 360° 100% PASS, pliki PHP nietknięte.

### #191 | 2026-12-20 14:25 | v1.20261220.142535 | commit: `6bacab7`
PROMPT #191: Żelazne Prawo jednolitego sterowania HQ — (1) wyłącznie rubinowo-czerwone ➤ WYŚLIJ (.hq-red-send-btn) odpala zapytanie: [ Szukaj najtaniej MAX OFF/ON | 👁️ ] w src/deal-hunter.tsx, src/chat.tsx i src/webchat.tsx (PC, pasek wątku, kompozytor, HQ Pocket S24 Ultra, pod odpowiedziami) przerobiony na w 100% zsynchronizowany, czysty przełącznik stanu OFF ⇄ ON (ZERO samowolnego wysyłania z pigułki — automatycznie uzbraja Auto-Wykresy ON + bieg MAX, pokazuje plakietkę gotowości nad polem wpisywania, a pod odpowiedzią AI wyświetla jednoznaczny czerwony przycisk [ ➤ WYŚLIJ: Szukaj najtaniej MAX ] + [ ✕ Anuluj ]). Wszystkie przyciski realnie wysyłające prompt (główny WYŚLIJ, Tryb Bojowy, Pocket, szybki zwiad równoległy Genspark Carbon / Perplexity Pro, fallback mobilny) ujednolicone klasą .hq-red-send-btn z przedrostkiem ➤ WYŚLIJ; karta #43 podglądu 👁️ (src/feature-demos.tsx) tylko uzbraja tryb ON. (2) Globalnie zsynchronizowany stan pracy silnika (setGlobalEngineRunning / useGlobalEngineRunning / stopAllRunningJobs / SyncedStopCluster): gdy dowolny silnik pracuje, jednocześnie pulsuje ten sam rubinowo-czerwony przycisk ■ STOP (Esc) · Xs wraz z zielono-bursztynową plakietką PRACUJE na górze ekranu (app.tsx), na lewym pasku bocznym przy aktywnej karcie, na pasku wątku, w WebChat i na dole w kompozytorze (kliknięcie dowolnego STOP lub Esc natychmiast przerywa zadanie i zeruje wszystkie wskaźniki). Audyt Nocny 360° 100% PASS, wtyczka Chrome 3.0.51 i pliki PHP nietknięte.

### #190 | 2026-12-20 14:10 | v1.20261220.141040 | commit: `94a8df9`
PROMPT #190: Naprawa 4 błędów wykrytych w raporcie HQ-#000020 + wtyczka Chrome v3.0.51 (bez zmian permissions/host_permissions): (1) Ekstraktor Gensparka w chrome-extension/content-council.js i public/ext-rules.json oddziela karty narzędziowe „Wyszukiwanie równoległe / Parallel search / Searching…” jako thinking + telemetrię live („Carbon przeszukuje żywe portale (X zapytań)…”), zbiera WSZYSTKIE właściwe bloki Markdown odpowiedzi asystenta pod kartami wyszukiwania przez querySelectorAll (hq190GensparkLatestTurnParts) oraz utrzymuje bezpieczne okno oczekiwania (postSearchGraceMs 12 s + detekcja spinnera), nie zamykając streamu przedwcześnie. (2) src/nbp-pln.tsx eksportuje asynchroniczne ensureLiveNbpRates(timeoutMs = 3500) + lekki prefetch przy starcie HQ, a src/chat.tsx zawsze wykonuje await ensureLiveNbpRates(3500) przed buildDealHunterMaxPrompt, eliminując fałszywą tabelę REZERWA-OFFLINE/NBP przy dostępnym api.nbp.pl. (3) src/webchat.tsx i src/chat.tsx wprowadzają twardą straż shouldAllowAutoMail blokującą automatyczną wysyłkę Auto-Mail po ręcznym kliknięciu STOP (stoppedByUser), przy błędzie lub gdy oczyszczona realna odpowiedź ma mniej niż 200 znaków (ręczny przycisk wysyłki nadal aktywny). (4) src/deal-hunter.tsx zapisuje do historii SQLite i raportów E-mail / PDF / DOCX / .md wyłącznie czyste pytanie Luka z 1-linijkowym nagłówkiem [🎯 Tryb: Szukaj najtaniej MAX — Portale, Daty ±3 dni, Kupony, ALL-IN PLN + Wykresy] (zero 70-linijkowej ściany KROK 1..5 w raportach, pełny prompt idzie wyłącznie pod maską do modelu AI). Audyt Nocny 360° 100% PASS, pliki PHP nietknięte.

### #189 | 2026-12-20 13:57 | v1.20261220.135746 | commit: `2988f17`
PROMPT #189: Naprawa błędu „Nie udało się wysłać pytania do Gemini.” w [ Szukaj najtaniej MAX | 👁️ ] + wtyczka Chrome v3.0.50 (bez zmian permissions/host_permissions): background.js automatycznie otwiera/budzi kartę https://gemini.google.com/app i weryfikuje gotowość przez HQ_GEMINI_DEEP_PING (do 12 s), gemini-deep.js czeka do 15 s na prawdziwy wewnętrzny edytor rich-textarea [contenteditable='true'] / .ql-editor (nigdy zewnętrzny wrapper <rich-textarea>), wkleja długi prompt przez ClipboardEvent/DataTransfer + execCommand fallback, używa szerokich selektorów przycisku Wyślij z fallbackiem Enter oraz uruchamia 45-sekundowy MutationObserver automatycznie klikający przycisk potwierdzenia planu badania (Rozpocznij badanie / Rozpocznij analizę / Start research / Confirm) z 6-minutowym timeoutem i strumieniowaniem statusu. Zaktualizowano public/ext-rules.json o selektory Gemini 2026. W UI (src/deal-hunter.tsx, src/chat.tsx, src/webchat.tsx, src/styles.css): usunięto fałszywy zielony pasek sukcesu (realne stany sending/researching/failover/done/error z pulsującym wskaźnikiem), dodano automatyczny failover $0.00 na Perplexity Pro / Genspark Carbon przy błędzie Gemini Web, ukryto 35-linijkową ścianę instrukcji KROK 1–3 z dymka użytkownika pod zwijanym przyciskiem [ Pokaż pełną instrukcję wysłaną do silnika ] i wyłączono dublowanie prefiksów Fact-Check / Tryb Analityczny dla misji Łowcy Cen MAX. Audyt Nocny 360° 100% PASS, pliki PHP nietknięte.

### #188 | 2026-12-20 13:03 | v1.20261220.130311 | commit: `319d34e`
PROMPT #188: Dodano przycisk [ Szukaj najtaniej MAX | 👁️ ] (szmaragdowo-złote chromowane szkło 3D z ostrą ikoną SVG IconTargetRadar) bezpośrednio obok [ Ile PLN | 👁️ ] pod każdą odpowiedzią AI w Czacie HQ (src/chat.tsx — PC, pasek wątku, S24 Ultra, pasek kompozytora) oraz w WebChat -- (src/webchat.tsx). Nowy moduł src/deal-hunter.tsx automatycznie rozpoznaje kategorię (Hotel / Lot / Prom / Produkt), włącza Auto-Wykresy ON + bieg MAX, wstrzykuje aktualne średnie kursy NBP z src/nbp-pln.tsx i 1 klikiem odpala za --.00 głęboki zwiad w Google Deep Research (MAX) po wszystkich portalach, kuponach, stawkach mobilnych, ukrytych dopłatach i przesunięciu daty ±1–3 dni, wymuszając tabelę ALL-IN w PLN, bezpośrednie linki oraz 2 gotowe bloki wykresów chart (Auto-Wykresy). Nad kompozytorem pojawia się kompaktowy pasek statusu Łowcy Cen z 2 przyciskami 1-klikowego szybkiego zwiadu równoległego (--.00: Genspark Carbon 20s oraz Perplexity Pro) oraz automatycznym trybem mobilnym na S24 Ultra. Dodano 43. kartę podglądu 👁️ (deal-hunter-max) w src/feature-demos.tsx i testy runtime w scripts/night-audit.mjs. Wtyczka Chrome 3.0.49 oraz pliki PHP nietknięte.

### #187 | 2026-12-20 12:34 | v1.20261220.123433 | commit: `f68b816`
PROMPT #187: Pilna naprawa białego ekranu śmierci na /finanse (Finanse i Tokeny) — usunięcie naruszenia kolejności hooków React Error #310 w ExtremeWalletBoard (src/wallets.tsx: przeniesienie useEffect przed early return), pełne zabezpieczenie obliczeń liczbowych/tablicowych (safeNum, Array.isArray) w src/wallets.tsx i src/finance.tsx, dodanie odpornej granicy ViewErrorBoundary (src/app.tsx) wokół głównego widoku + obsługa ścieżki /modele oraz pełna przebudowa widoku Wszystkie modele (src/atlas.tsx, src/chat.tsx, src/styles.css) na 100% szerokości okna roboczego (ukrycie dolnego paska czatu pod katalogiem), układ 1 model = 1 zgrabna linijka (siatka 7 kolumn bez surowych slugów vendor/model:free), zwijane grupy jednym klikiem, przełącznik Grupuj/Płaska lista, naprawione sortowanie IQ/Cena (src/flagships.ts) z czytelną etykietą oraz ostre ikony SVG. Rozszerzenie scripts/night-audit.mjs o prawdziwy test renderowania runtime ReactDOMServer.renderToString dla FinancePage, ExtremeWalletBoard (null/empty/malformed/valid) i ModelAtlas (0 surowych slugów). Wtyczka Chrome 3.0.49 bez zmian.

### #186 | 2026-12-20 12:17 | v1.20261220.121730 | commit: `4fa319a`
PROMPT #186: Naprawa wystającego popovera Dołącz do HUB-a (width min(400px, calc(100vw - 24px)), box-sizing:border-box, max-width:100% na select i przycisku), usunięcie zdublowanego napisu Statystyki rozmowy · Stat. (.talk-label-short.hq-btn-inline), dodanie 3 kapsuł z oczkiem [ Funkcja | 👁️ ] i ostrymi ikonami SVG na pasku rozmowy (Log ostatniej odpowiedzi, Dołącz do HUB-a, Statystyki rozmowy — łącznie 42 podglądy 👁️) oraz pełna przebudowa panelu Statystyki rozmowy na nowoczesny kokpit telemetrii SVG 2026 (ujednolicona plakietka HIGH zamiast (Rozszerzony), 3 karty KPI z przelicznikiem PLN wg NBP i iskierką oszczędności, interaktywny wykres słupkowy IN/OUT oraz Live Daily HQ Engines przy 0 zapytań, 2 zegary kołowe Donut SVG nasycenia pamięci oraz 4 kafelki limitów i portfeli z diodami LED i paskami paliwa).

### #185 | 2026-12-20 12:05 | v1.20261220.120551 | commit: `c79ec51`
PROMPT #185: Dodano przycisk [ Ile PLN | 👁️ ] (chromowane szkło 3D z ostrą ikoną SVG IconPlnExchange) pod każdą odpowiedzią w Czacie HQ (src/chat.tsx — API, Areny, Deep Research, S24 Ultra), na pasku wątku oraz w WebChat $0 (src/webchat.tsx — Genspark, Gemini Web, Perplexity Pro, NotebookLM). Nowy moduł src/nbp-pln.tsx pobiera oficjalne średnie kursy NBP Live (Tabela A + Tabela B, cache localStorage 4h + ręczne odświeżanie + tryb offline), precyzyjnie przelicza kwoty i przedziały cenowe ($, €, £, PHP, ₱, THB, CHF, AED, JPY, mikrostawki <1 PLN) z ochroną dat, wersji, godzin, procentów i kwot już w zł, otwierając jasny papierowy modal z żółtym zakreślaczem .hq-hl, przełącznikiem Tylko PLN / PLN + oryginał, szybkim kalkulatorem 1-linijkowym oraz przyciskiem Kopiuj całą treść w PLN (0 tokenów, $0.00). Dodano 39. podgląd 👁️ (ile-pln-nbp) w src/feature-demos.tsx oraz testy jednostkowe parsera NBP w scripts/night-audit.mjs (100% PASS, 0 sklejonych słów). Wtyczka Chrome 3.0.49 bez zmian.

### #184 | 2026-12-20 10:35 | v1.20261220.103513 | commit: `694803c`
PROMPT #184: Naprawa kontrastu przycisku [ ✕ Zamknij ] we wszystkich modalach HQ (tryb jasny: jasna kapsuła #ffffff→#fff1f2 z kontrastowym napisem #9f1239 i ramką #fda4af; tryb ciemny: #334155 z napisem #fecdd3 — w oknie podglądu 👁️, Auto-Wykresach i Zegarze Limitów Kodowania), wkomponowanie 11 oczek .sidebar-eye-zone (| 👁️, szer. 28px) wewnątrz wszystkich 11 kapsuł lewego paska bocznego bez poszerzania paska ani o 1px (+ 7 nowych podglądów w feature-demos.tsx — łącznie 38 ujednoliconych podglądów w jasnym szablonie 2s z żółtym zakreślaczem .hq-hl) oraz całkowita przebudowa dropdownu Styl (src/style-dropdown.tsx) na jasny papier (#ffffff), usunięcie zasłaniającego czarnego tooltipa, naprawa hovera (#eef2ff / #1e1b4b), wymiana rozmytych emotek na ostre ikony SVG (9 person + Styl + Dołącz do HUB-a + Statystyki rozmowy) i rozwinięcie prawego panelu wszystkich 9 person w 4-punktowy schemat z żółtym zakreślaczem .hq-hl. Audyt Nocny 360° 100% PASS (0 sklejonych słów). Wtyczka Chrome 3.0.49 bez zmian.

### #183 | 2026-12-20 05:16 | v1.20261220.051620 | commit: `f7fba04`
PROMPT #183: Przebudowa modali podglądu oczka 👁️ (i Auto-Wykresy HQ) na jasne, papierowe tło w trybie jasnym (#ffffff / #f8fafc z kruczoczarnym tekstem #0f172a; ciemny wariant wyłącznie przy aktywnym html[data-theme="dark"]), likwidacja pionowego scrolla na PC (poszerzenie do min(1040px, 95vw), jeden zwarty górny pasek nawigacji z przyciskiem ⚡ Włącz, selektorem 31 funkcji, strzałkami ←/→, przełącznikiem Aa i ✕ Zamknij — bez zdublowanej stopki), dodanie 1-linijkowego banera ⚡ SKRÓT W 2s oraz żółtego zakreślacza markera Stabilo (.hq-hl) we wszystkich 31 podglądach, twarde oddzielenie lekkiej czcionki czytania (font-weight: 400, letter-spacing: 0.005em, line-height: 1.55) od czcionki przycisków oraz nowy przełącznik Aa Czcionka czytania (Inter / Lexend / Atkinson Hyperlegible + rozmiar A 100% / A+ 112% / A++ 124%, zapis w localStorage, dostępny w modalu 👁️ i na pasku obok Prosty/Pełny). Rozszerzony Audyt Nocny 360° (97/97 PASS, 0 sklejonych słów). Wtyczka Chrome 3.0.49 bez zmian.

### #182 | 2026-12-20 04:53 | v1.20261220.045333 | commit: `aeec27e`
PROMPT #182: Całkowita przebudowa wszystkich 31 podglądów oczka 👁️ w src/feature-demos.tsx na jeden żelazny, stały 4-strefowy szablon (stały nagłówek z licznikiem X/31 i stałym paskiem szybkiego wyboru <select> bez skakania wysokości + Blok #1 Niebieska karta „W 1 zdaniu” z sekcją „Czym to się różni od…?” + Blok #2 Szmaragdowa karta z 3 równymi kafelkami liczbowymi: Skutek dla jakości, Wpływ na tokeny i koszt, Kiedy klikać + Blok #3 Dwie równe karty Czerwona vs Zielona „Przed vs Po” + stała stopka z 4 przyciskami) + czarno na białym wyjaśnienie różnicy Google Deep Research ($0.00 · Pakiet Google, 50–150 stron WWW, 2–4 min, 0 tokenów API) vs Deep Research HQ (Silnik Wewnętrzny HQ, 20–45 s, dowolny model + prywatne pliki Memory HUB) + usunięcie podwójnych ikon i emotek oraz dodanie brakujących oczek | 👁️ ] w #3 Pakiet Google ($0) (Google AI Pro, Google Deep Research, Google NotebookLM, Gemini Canvas) i #2 Memory HUB (Zarządzaj Hubami z naprawionym odstępem ikony gap: 6px, Zassij czat, Wstrzyknij kontekst, Pliki) + automatyczny skaner anty-sklejeniowy w scripts/night-audit.mjs (0 trafień sklejonych wyrazów w 31 podglądach, 100% PASS). Wtyczka Chrome 3.0.49 bez zmian.

### #181 | 2026-12-20 03:12 | v1.20261220.031234 | commit: `20b69fe`
PROMPT #181: Wielki Nocny Audyt 360° całego HQ (czysty Node, 0 przeglądarek, 0 płatnych wywołań API) — nowy harness scripts/night-audit.mjs (8 obszarów, 91 kontroli, wynik 100% PASS) + automatyczna samonaprawa: martwe CTA Ulepsz prompt (3x) i Ulepsz w HQ Pocket (stale closure) oraz Przejmij wątek w Czacie HQ (brak znacznika na PC i telefonie) naprawione; strażniki matrycy #168 dla CTA Sieć/Failover na Helium $0, :free i Web; ostatnie Low/Med/Hi/Max i Podstawowy/Średni/Rozszerzony w 13 plikach zamienione na LOW · MED · HIGH · MAX; format Zostało: X% (zużyte Y%) w paskach limitów; łuk szkła ::before przeniesiony pod goły tekst (izolacja + z-index -1) i przywrócone ukryte radio biegów; 17 kolizji kontrastu biały-na-jasnym (m.in. aktywny Prosty, LOW, Sieć ON, Auto-Dobór ON, potwierdzenie Batch, pusty WYŚLIJ — nadal rubinowy); ostre ikony SVG zamiast emotek na 5 pigułkach z oczkiem i 4 kafelkach startowych S24 Ultra; backtick w 3 plikach API zamieniony na \x60 (php -l OK, SQLite integrity ok, 9 person, pieczęć SHA-512); dziennik: czas #177, kolejność CHANGELOG, zsynchronizowana publiczna kopia dziennika + nowa zakładka 🛡️ Audyt Nocny 360° z raportem night-audit.md (mirror RAW GitHub). Wtyczka Chrome 3.0.49 bez zmian.

### #180 | 2026-12-20 02:33 | v1.20261220.023338 | commit: `bb3e157`
PROMPT #180: Naprawa kolizji przycisku [ ✨ Ulepsz prompt (3x) | 👁️ ] z przełącznikiem Prosty / Pełny (usunięcie starego position: absolute z button.chat-optimize, czysty układ flex-wrap w .composer-io) + zintegrowane oczko [ 📊 Szczegóły | 👁️ ] w src/scoreboard.tsx z ciemnym podglądem #23 (Szczegóły Tokenów & Kosztu Sesji Live + naprawiony podgląd #22 Przejmij wątek w src/feature-demos.tsx) + poprawa kontrastu licznika 0 / 1000 dziś na zielonym przycisku :free (śnieżnobiała pigułka #ffffff) + format procentów Zostało: X% (zużyte Y%) w src/lines.tsx + 100% ujednolicenia biegów myślenia LOW · MED · HIGH · MAX w identycznej skali błękit -> granat wszędzie (Gemini Web, AI Studio Helium $0, API, plakietki modeli i HQ Pocket, z zachowaniem wewnętrznego mapowania DOM Gemini Web) + prawdziwe kapsuły "Perfect Chrome-Bezel Curved Glass Buttons" (metaliczno-chromowana ramka, kolorowa soczewka szkła, zakrzywiony łuk odblasku ::before z z-index: 2 na tekście i SVG, głębszy wariant podwójnej oprawy na lewym pasku bocznym i rubinowo-czerwony WYŚLIJ na PC i S24 Ultra 384px) + naprawa pól at/git wpisu #179 w dziennik/timeline.json (zero unknown-date w carbon-feed.md). Wtyczka Chrome 3.0.49 bez zmian.

### #179 | 2026-12-20 02:04 | v1.20261220.020425 | commit: `de82396`
PROMPT #179: Design system klasy "$10,000 UI Studio" — wypukłe szkło 3D Pro dla wszystkich przycisków, pigułek dzielonych .hq-split-pill oraz lewego paska nawigacji HQ (anodyzowane tafle 3D z górnym blikiem, dolnym rantem, stanem aktywnym i dużymi ostrymi ikonami SVG) + umiarkowana harmonia kolorystyczna wg sekcji (#1 Silniki platyna-szmaragd, #2 Memory HUB błękit-indygo, #3 Pakiet Google mięta-szmaragd, Weryfikacja ametyst-fiolet, Auto-Dopytywacz i Przejmij wątek złoto-bursztyn, 7 Aren w szlachetnych barwach tematycznych) + zachowany rubinowo-czerwony 3D przycisk WYŚLIJ (PC oraz S24 Ultra 384px) + domknięte brakujące oczka [ ✨ Ulepsz prompt (3x) | 👁️ ] (czysty SVG IconSparkles, zero przycinania w kompozytorze) oraz [ ⚡ Przejmij wątek | 👁️ ] (chat.tsx + webchat.tsx) wraz z ciemnym podglądem #22 (płynny handoff Perplexity/Web $0 -> HQ). Wtyczka Chrome 3.0.49 bez zmian.

### #178 | 2026-12-20 01:48 | v1.20261220.014833 | commit: `2205a60`
PROMPT #178: Zintegrowane przyciski dzielone z oczkiem [ Funkcja | 👁️ ] (.hq-split-pill + SplitEyeButton z ostrą ikoną SVG IconEye, zero napisu Demo i zero osobnych przycisków Demo / Demo trybów) dla wszystkich narzędzi HQ, Trybów Bojowych i 7 Aren/Studio (21 bogatych ciemnych podglądów wyniku #0b1220 w src/feature-demos.tsx z kategoriami, nawigacją Poprzedni/Następny oraz zielonym przyciskiem uruchomienia funkcji: Fact-Check, Tryb Analityczny HQ, Auto-Wykresy, Porównaj karty/Link, Auto-Dopytywacz, Auto-Dobór, Reader, Sieć, Stress-Test, Failover, Ulepsz prompt 3x, Deep Research, Porównaj, Debata, Rada Mędrców, Sala Sądowa, Turniej Ewolucyjny, Ślepa Arena ELO, Biała Księga STORM, Batch -50%, Code Studio) + naprawa zdublowanych etykiet w sekcji Weryfikacja & Analiza HQ (konflikt .hq-btn-inline vs .task-short). Wtyczka Chrome 3.0.49 bez zmian.

### #177 | 2026-12-20 01:32 | v1.20261220.013225 | commit: `d8696d8`
PROMPT #177: Przebudowa mobilnego HQ pod Samsung Galaxy S24 Ultra (360px–384px) i tryb PWA Standalone — realny podgląd 384px na PC (zamiast 440px), twardy zakaz wycieków bocznych (overflow-x: hidden + ukrycie elementów PC, zero fioletowego paska z prawej), safe-area-inset-top/bottom i zaktualizowany manifest.webmanifest (display: standalone, theme_color #0f172a), przebudowany 2-rzędowy nagłówek mobilny (pełna czytelna pigułka silnika np. ⚡ Helium $0 · Hi bez ucinania na Gemin..., brak zbędnego klocka Auto w 1. rzędzie, pełna szerokość Memory HUB + 🎭 Styl w 2. rzędzie, Widok PC w menu ☰), uczciwe silniki mobilne $0 (Helium $0 + 15x OpenRouter :free, silniki Web oznaczone 🖥️ Tylko PC i zablokowane bez wtyczki), nowy 2-warstwowy kompozytor mobilny bez uciętych napisów (górny pasek: Sieć z twardą blokadą i 1-klikowym przełączeniem na API w trybie $0, Dopytywacz, Wykresy, Opcje z Trybami Bojowymi i Demo; dolny rząd: 📎 + 🎙️ + textarea + ➤ WYŚLIJ) oraz Mobilny Ekran Startowy HQ z 4 kafelkami szybkiego startu (Hub Filipiny, Hub Budowa HQ, Silniki $0, Tłumacz VIP PL ⇄ EN) znikający po pierwszej wiadomości. Wtyczka Chrome 3.0.49 bez zmian.

### #176 | 2026-12-20 01:17 | v1.20261220.011726 | commit: `17e3e92`
PROMPT #176: Jednolity dzienny tracker wywołań wszystkich silników HQ (hq_daily_engine_calls_v1 w src/coding-limits.tsx z live zdarzeniem hq-daily-calls-updated: AI Studio · Helium z resetem 09:00 PL, OpenRouter :free w formacie X / 1000 dziś · ⟳ 01:00, silniki Web $0 i API z resetem 00:00 PL na kafelkach Sekcji #1, w Sekcji #3 Pakiet Google, na aktywnej pigułce silnika nad czatem oraz w nowej sekcji Dzisiejsza aktywność silników HQ w Zegarze Limitów Kodowania Live) + nowy ciemny moduł interaktywnych podglądów wyniku Demo (src/feature-demos.tsx w stylu Auto-Wykresów #0b1220 z ostrymi ikonami SVG, przyciskami Demo bez przełączania ON/OFF przy Fact-Check, Trybie Analitycznym HQ, Auto-Dopytywaczu i pasku 5 Trybów Bojowych oraz zielonym przyciskiem Włącz tę funkcję teraz i zamknij podgląd) + poprawka formatowania Auto-Wykresów ($0,00 z paskiem 2px dla 3 darmowych silników oraz pełne $2,40 dla Gemini 4 Carbon API). Wtyczka Chrome 3.0.49 bez zmian.

## FULL CHRONOLOGICAL INDEX (ALL PROMPTS)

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
