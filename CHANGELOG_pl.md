# Dziennik zmian — Forge Agent

W tym miejscu dokumentowane są wszystkie istotne zmiany.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
Wersjonowanie: [Semantic Versioning](https://semver.org/)

---

## [2.0.0] — Ukończenie 50-dniowego etapu rozwoju

### Faza 5: Społeczność, skalowanie i uruchomienie (dni 41–50)

#### Zmieniono
- Zmieniono nazwę polecenia CLI z `forge` na `forge-agent`.
- Zmieniono nazwę pakietu npm na `@omar-azam/forge-agent`.
- **Kompatybilność wsteczna**: zachowano alias `fa`; nadal obsługiwany jest istniejący plik `deepseek-agent.config.json`.

#### Dodano
- **Witryna dokumentacji** — statyczna witryna HTML z 13 stronami w katalogu `docs/`, obejmująca wprowadzenie, dokumentację CLI, wszystkie narzędzia, profile, szablony, wtyczki, konfigurację, bezpieczeństwo, Docker, testy wydajności, stronę sponsorów i blog (dzień 41).
- **Galeria przykładowych projektów** — 10 wyselekcjonowanych planów projektów z kompletnymi poleceniami zadań: API Express, lista zadań React, CLI w Pythonie, blog Next.js, zestaw Docker, analiza danych, CI GitHub Actions, FastAPI, panel Vue i gra terminalowa. Polecenie `forge-agent --examples` (dzień 42).
- **Zestaw testów wydajnościowych** — system pomiaru wydajności w 5 kategoriach: parser, narzędzia, wyszukiwanie, obcinanie danych i pamięć. Polecenie `forge-agent --benchmark` (dzień 43).
- **Pliki dotyczące kondycji społeczności** — `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `ROADMAP.md`, `SUPPORTERS.md`, uporządkowane szablony zgłoszeń GitHub (błąd, funkcja, udostępnianie wtyczek) oraz szablon PR (dzień 44).
- **Audyt bezpieczeństwa** — `src/security.js`: wzmocnienie ochrony przed przechodzeniem poza dozwolone ścieżki, zapobieganie wstrzyknięciu bajtu null, dodatkowe blokowane ścieżki (`~/.npmrc`, `~/.netrc`, `~/.git-credentials`, `~/.docker/config.json`), ochrona przed wstrzykiwaniem poleceń, oczyszczanie historii z sekretów, walidacja parametrów wszystkich wywołań narzędzi i system rejestrowania audytowego (dzień 45).
- **Obsługa Dockera** — wieloetapowy `Dockerfile`, `docker-compose.yml`, `docker-compose.dev.yml`, `Makefile` z poleceniami pomocniczymi, GitHub Actions `docker.yml` do automatycznej publikacji w GitHub Container Registry oraz `src/docker.js` do wykrywania kontenera (dzień 46).
- **Infrastruktura sponsoringu** — `src/sponsor.js`: 5 poziomów finansowania, nienachalna zachęta do wsparcia (maksymalnie raz na 7 dni, prawdopodobieństwo 20%, wyłączona w CI), `.github/FUNDING.yml`, `SUPPORTERS.md` i `docs/sponsor.html` (dzień 47).
- **Materiały premierowe** — `src/launch-assets.js`: hasło i opis dla Product Hunt, wpis Show HN na Hacker News, 7-wpisowy wątek na Twitterze, post na LinkedIn, artykuł na dev.to oraz polecenie `forge-agent --launch-assets` (dzień 48).
- **Blog** — katalog `docs/blog/` z ogłoszeniem premiery i wpisami o planie rozwoju na 2026 rok oraz stroną główną bloga (dzień 48).
- **Audyt końcowy** — kompleksowy audyt obejmujący 32 kontrole wszystkich plików źródłowych, testów, dokumentacji, plików społecznościowych i plików Dockera. Usunięto wszystkie wykryte niedociągnięcia. Czas uruchamiania zoptymalizowano do mniej niż 2 sekund (dzień 49).

---

## [1.4.0] — Faza 4: UX i doświadczenie programisty (dni 31–40)

#### Dodano
- **Przebudowa interfejsu terminalowego** — `src/tui.js`: uporządkowana oś postępu, wyświetlanie wywołań narzędzi z ikonami ⚡/✓/✗, stopka podsumowująca, flagi `--no-tui` i `--compact` (dzień 31).
- **Historia zadań** — `src/history.js`: trwały dziennik JSONL każdego zadania, opcje `--history`, `--history=N`, `--history-stats`, `--history-search`, `--history-clear` (dzień 32).
- **Kreator konfiguracji** — `src/wizard.js`: interaktywny, 10-etapowy kreator konfiguracji, `forge-agent --setup` (dzień 33).
- **Tryb obserwowania** — `src/watcher.js`: klasy `FileWatcher` i `WatchSession`, opcje `--watch`, `--watch-pattern`, `--watch-debounce`, `--watch-max`, `--watch-cooldown` (dzień 34).
- **Szablony zadań** — `src/templates.js`: 10 wbudowanych szablonów (`add-typescript`, `add-jest`, `add-docker`, `add-github-actions`, `add-eslint`, `add-env-setup`, `write-readme`, `add-auth`, `fix-tests`, `code-review`), opcje `--template`, `--list-templates`, `--save-template`, `--remove-template` (dzień 35).
- **Formatowanie wyników** — `src/formatter.js`: formaty text, markdown, json, json-raw, minimal i silent; opcje `--format`, `--output`, `--timestamp` (dzień 36).
- **Uzupełnianie poleceń powłoki** — `src/completions.js`: skrypty dla bash, zsh i fish; opcje `--completion-bash/zsh/fish/install` (dzień 37).
- **Wznawianie sesji** — `src/session-resume.js`: `--resume`, `--resume=last`, `--resume=<id>`, `--rerun`, interaktywny wybór z historii z numerowanymi pozycjami i wstrzykiwanie kontekstu do kontynuowanych zadań (dzień 38).
- **System pomocy** — `src/help-topics.js`, `src/manpage.js`: 9 przewodników tematycznych, `--help=<topic>`, `--cheatsheet`, `--man`, `--man-install` (dzień 39).

#### Zmieniono
- Podniesiono wersję do 1.4.0.
- Liczba flag CLI: ponad 40 dla wszystkich funkcji.
- Liczba testów: ponad 1000 zaliczonych.

---

## [1.3.0] — Faza 3: Udoskonalenia inteligencji (dni 21–30)

#### Dodano
- **Planowanie zadań** — `src/planner.js`: `buildPlanPrompt`, `parsePlan`, flaga `--plan` wyświetlająca numerowany plan wykonania (dzień 21).
- **Kompresja kontekstu** — `src/compressor.js`: automatyczna kompresja długich rozmów po osiągnięciu konfigurowalnego progu tokenów (dzień 22).
- **Obsługa wielu modeli** — katalog `src/adapters/`: `BaseAdapter`, `DeepSeekAdapter`, `ChatGPTAdapter`, `GeminiAdapter`, `AdapterFactory`, opcja `--model=deepseek/chatgpt/gemini` (dzień 23).
- **Tryb rozumowania R1** — `src/thinking.js`: `ThinkingTracker`, usuwanie i wyodrębnianie bloków rozumowania, flaga `--think` (dzień 24).
- **Trwała pamięć** — `src/memory.js`: `MemoryStore`, zapisywanie wiedzy na poziomie projektu pomiędzy sesjami oraz wykrywanie stosu technologicznego, flaga `--no-memory` (dzień 25).
- **Własne wtyczki** — `src/plugin-loader.js`: umieszczanie plików `.js` w `~/.deepseek-agent/tools/`, opcje `--list-plugins`, `--new-plugin` (dzień 26).
- **Buforowanie narzędzi** — `src/tool-cache.js`: pamięć podręczna LRU w obrębie sesji, buforowanie operacji tylko do odczytu, unieważnianie po zapisie, flaga `--no-cache` (dzień 27).
- **Inteligentne skracanie danych** — `src/truncator.js`: `detectContentType`, strategia zależna od typu treści (kod/test/lista plików/git/json/ogólna) (dzień 28).
- **Profile agenta** — `src/profiles.js`: default, backend, frontend, data-science, devops; flaga `--profile`, opcja `--list-profiles` (dzień 29).
- **Zmiana nazwy i identyfikacji wizualnej** — wszystkie komunikaty widoczne dla użytkownika i dokumentacja prezentują Forge Agent oraz polecenia CLI `forge`/`fa` (dzień 30).

#### Zmieniono
- Podniesiono wersję do 1.3.0.

---

## [1.2.0] — Faza 2: Narzędzia programistyczne (dni 11–20)

#### Dodano
- **Narzędzia Git (6)** — `git_status`, `git_log`, `git_diff`, `git_branches`, `git_show`, `git_blame` (dzień 11).
- **Wyszukiwanie semantyczne** — `src/searcher.js`: ekstrakcja symboli LCS, dopasowanie rozmyte, ocena trafności, narzędzie `search_codebase` (dzień 12).
- **Uruchamianie testów** — `src/test-runner.js`: automatyczne wykrywanie Jest/Vitest/Mocha/pytest/Go/Cargo, `spawnSync` do przechwytywania stderr, narzędzie `run_tests` (dzień 13).
- **Instalator pakietów** — `src/package-manager.js`: npm/yarn/pnpm/pip/cargo/go, pomijanie już zainstalowanych pakietów, instalacja grupowa, narzędzie `install_package` (dzień 14).
- **Silnik różnic i poprawek** — `src/differ.js`: generowanie zunifikowanych różnic na podstawie LCS, stosowanie poprawek, narzędzia `diff_files` i `patch_file` (dzień 15).
- **Narzędzia środowiskowe (5)** — `src/env-manager.js`: `read_env`, `set_env_var`, `delete_env_var`, `list_env_files`, `check_env_vars` — maskowanie sekretów (dzień 16).
- **Menedżer procesów (4)** — `src/process-manager.js`: `start_process`, `stop_process`, `list_processes`, `read_process_logs` (dzień 17).
- **Narzędzie zrzutów ekranu** — `src/screenshot.js`: `take_screenshot` (dzień 18).
- **Narzędzia schowka** — `src/clipboard.js`: `read_clipboard`, `write_clipboard` (dzień 19).

#### Zmieniono
- Podniesiono wersję do 1.2.0.
- Łączna liczba narzędzi: ponad 35 (wcześniej 15).

---

## [1.1.0] — Faza 1: Fundamenty i stabilność (dni 1–10)

#### Dodano
- **Zestaw testów** — konfiguracja Jest, 49 testów narzędzi, 40 testów parsera, 37 testów jednostkowych przeglądarki, test kondycji selektorów na żywo (dni 1–3).
- **CI/CD** — GitHub Actions: `ci.yml` (macierz Node 18/20/22), `release.yml` (automatyczna publikacja po utworzeniu tagu), `stale.yml` (dzień 4).
- **Kompatybilność z Windows** — zastąpienie uniksowych `find`/`grep` czystym Node.js: `list_directory`, `find_files`, `search_in_files`, `globToRegex` (dzień 5).
- **Ustrukturyzowane błędy** — `src/errors.js`: `AgentError` z polami what/why/how, 20 nazwanych fabryk, `classifyFsError`, `classifyCommandError` (dzień 6).
- **System ponawiania prób** — `src/retry.js`: `withBrowserRetry`, `withSendRetry`, `withResponseRetry`, `withNetworkRetry`, wykładniczy odstęp między próbami (dzień 7).
- **Kondycja sesji** — `src/health.js`: 6 kontroli poprawności podczas uruchamiania, automatyczne ponowne uwierzytelnianie po wygaśnięciu sesji (dzień 8).
- **Śledzenie postępu** — `src/progress.js`: `ProgressTracker`, podsumowanie częściowych wyników po przekroczeniu limitu czasu (dzień 9).
- **Piaskownica ścieżek** — `assertSafePath()`, tryb `STRICT_SANDBOX`, naprawa błędu automatycznego tworzenia nowego czatu (dzień 10).

#### Zmieniono
- Podniesiono wersję do 1.1.0.

---

## [1.0.0] — Pierwsze wydanie

### Dodano
- Podstawowy silnik automatyzacji przeglądarki oparty na Playwright.
- 15 wbudowanych narzędzi: `read_file`, `write_file`, `append_to_file`, `replace_in_file`, `delete_file`, `move_file`, `copy_file`, `get_file_info`, `list_directory`, `create_directory`, `write_files`, `search_in_files`, `find_files`, `run_command`, `read_url`.
- Interaktywny tryb REPL (`--interactive` / `-i`).
- Tryb CLI do pojedynczego zadania.
- Trwała sesja przeglądarki (logowanie raz, działanie bez końca).
- Parser odpowiedzi wykorzystujący 6 strategii.
- Automatyczne odzyskiwanie działania, gdy AI miesza zwykły tekst z wywołaniami narzędzi.
- Przechodzenie po drzewie DOM w celu wyodrębniania odpowiedzi.
- `forge-agent --calibrate` do automatycznego wykrywania selektorów.
- `forge-agent --debug` do inspekcji surowych odpowiedzi AI.
- `forge-agent --headless` do niewidocznej pracy przeglądarki.
- `forge-agent --save-log` do zapisywania rozmów.
- `forge-agent --dir` do ustawiania katalogu roboczego.
- Konfiguracja globalna: `~/.deepseek-agent/config.json`.
- Konfiguracja projektu: `forge-agent.config.json`.
- Kolorowe komunikaty terminala ANSI z postępem krok po kroku.
- Pakiet npm: `@omar-azam/forge-agent`.
- Polecenia CLI: `forge-agent` i `fa`.
