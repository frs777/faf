# 🔨 Forge Agent

**Autonomiczny agent AI do programowania — bez klucza API**

Forge Agent obsługuje DeepSeek, ChatGPT lub Gemini za pomocą automatyzacji przeglądarki, aby pisać kod, testować i dostarczać oprogramowanie — całkowicie bezpłatnie.

[![wersja npm](https://img.shields.io/npm/v/@omar-azam/forge-agent)](https://www.npmjs.com/package/@omar-azam/forge-agent)
[![Licencja: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Testy](https://img.shields.io/badge/tests-1300%2B%20passing-brightgreen)](#)
[![Docker](https://img.shields.io/badge/docker-ghcr.io%2Fomar--azam%2Fforge--agent-blue)](https://github.com/Omar-Azam/forge-agent/pkgs/container/forge-agent)

---

## 💙 Sponsorzy

Forge Agent jest bezpłatnym oprogramowaniem open source. Jeśli oszczędza Ci czas:

[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?logo=github)](https://github.com/sponsors/Omar-Azam)
[![Ko-fi](https://img.shields.io/badge/Wsparcie-Ko--fi-ff5e5b?logo=ko-fi)](https://ko-fi.com/forgeagent)

---

## Dlaczego Forge Agent?

- **Bezpłatny** — bez klucza API. Korzysta z darmowego interfejsu internetowego DeepSeek, ChatGPT lub Gemini.
- **Autonomiczny** — odczytuje pliki, zapisuje kod i uruchamia testy. Powtarza cykl aż do ukończenia zadania.
- **Wieloplatformowy** — Linux, macOS, Windows i Docker.
- **50 dni rozwoju** — ponad 37 narzędzi, ponad 1300 testów, pełna dokumentacja i audyt bezpieczeństwa.

---

## Instalacja

```bash
# npm (zalecane)
npm install -g @omar-azam/forge-agent

# Docker (bez konieczności instalowania Node.js)
docker pull ghcr.io/omar-azam/forge-agent:latest
```

---

## Szybki start

```bash
# Pierwsza konfiguracja
forge-agent --setup

# Uruchomienie zadania
forge-agent "build a REST API with Express and JWT auth"

# Tryb interaktywny — wiele zadań, wspólny kontekst
forge-agent --interactive

# Krótki alias
fa "add TypeScript to this project"
```

---

## Funkcje

| Funkcja | Opis |
|---|---|
| 🌐 Automatyzacja przeglądarki | Obsługa DeepSeek, ChatGPT i Gemini — bez klucza API |
| 🔧 Ponad 37 wbudowanych narzędzi | Operacje na plikach, Git, powłoka, wyszukiwanie, testy, pakiety, różnice, zmienne środowiskowe i procesy |
| 💾 Trwała pamięć | Zapamiętuje stos technologiczny projektu i wcześniejsze zadania |
| 🎭 Profile agenta | default, backend, frontend, data-science, devops |
| 📋 Szablony zadań | 10 wbudowanych szablonów — dodawanie TypeScript, Jest lub Dockera jednym poleceniem |
| 🔄 Wznawianie sesji | Kontynuowanie zadań przerwanych w połowie |
| 👁 Tryb obserwowania | Automatyczne ponowne uruchamianie po zmianie plików |
| 🔌 Własne wtyczki | Dodaj dowolne narzędzie, umieszczając plik `.js` |
| 🔒 Piaskownica bezpieczeństwa | Blokuje dostęp do kluczy SSH, poświadczeń i niedozwolonych ścieżek |
| 🐳 Gotowość do użycia z Dockerem | Oficjalny obraz, bez lokalnej konfiguracji Node.js |
| ⚡ Inteligentne buforowanie | Pomija powtarzające się wywołania narzędzi tylko do odczytu |
| 🗜 Kompresja kontekstu | Automatycznie kompresuje długie rozmowy |
| 📊 Testy wydajnościowe | Pomiar i porównywanie wydajności |

---

## Wbudowane narzędzia (ponad 37)

**Pliki:** `read_file` · `write_file` · `append_to_file` · `replace_in_file` · `delete_file` · `move_file` · `copy_file` · `create_directory` · `list_directory` · `get_file_info` · `write_files`

**Wyszukiwanie:** `search_in_files` · `search_codebase` · `find_files`

**Powłoka:** `run_command` · `start_process` · `stop_process` · `list_processes` · `read_process_logs`

**Git:** `git_status` · `git_log` · `git_diff` · `git_branches` · `git_show` · `git_blame`

**Programowanie:** `run_tests` · `install_package` · `diff_files` · `patch_file`

**Środowisko:** `read_env` · `set_env_var` · `delete_env_var` · `list_env_files` · `check_env_vars`

**System:** `take_screenshot` · `read_clipboard` · `write_clipboard`

---

## Profile agenta

```bash
forge-agent --profile=backend      # Node.js, Python, Go, API REST
forge-agent --profile=frontend     # React, Vue, HTML/CSS
forge-agent --profile=data-science # Python, pandas, uczenie maszynowe
forge-agent --profile=devops       # Docker, CI/CD, skrypty powłoki
```

---

## Szablony zadań

```bash
forge-agent --template=add-typescript     # Dodaj TypeScript do dowolnego projektu JS
forge-agent --template=add-jest           # Skonfiguruj Jest
forge-agent --template=add-docker         # Dockerfile + docker-compose
forge-agent --template=add-github-actions # Potok CI/CD
forge-agent --template=fix-tests          # Uruchom i napraw wszystkie niezaliczone testy
forge-agent --template=code-review        # Kompleksowy przegląd kodu
forge-agent --list-templates              # Wyświetl wszystkie 10 szablonów
```

---

## Wznawianie sesji

```bash
forge-agent --history         # Przeglądaj wcześniejsze zadania
forge-agent --resume          # Wybierz i wznów wcześniejsze zadanie
forge-agent --resume=last     # Natychmiast wznów ostatnie zadanie
forge-agent --rerun           # Uruchom ponownie ostatnie zadanie od początku
```

---

## Docker

```bash
# Pojedyncze zadanie
docker run --rm -v "$(pwd):/workspace" --network host \\
  ghcr.io/omar-azam/forge-agent "build a REST API"

# Tryb interaktywny
docker run --rm -it -v "$(pwd):/workspace" --network host \\
  ghcr.io/omar-azam/forge-agent --interactive

# Z użyciem Make
make run TASK="build a REST API"
make interactive
```

---

## Własne wtyczki

```js
// ~/.deepseek-agent/tools/fetch_weather.js
module.exports = {
  name: 'fetch_weather',
  description: 'Get current weather for a city',
  parameters: { city: { type: 'string', required: true } },
  async execute({ city }) {
    const https = require('https');
    return new Promise((res, rej) => {
      https.get(`https://wttr.in/${city}?format=3`, r => {
        let d = ''; r.on('data', c => d += c); r.on('end', () => res(d));
      }).on('error', rej);
    });
  },
};
```

```bash
forge-agent --list-plugins       # wyświetl załadowane wtyczki
forge-agent --new-plugin my_tool # wygeneruj szkielet wtyczki
```

---

## Dokumentacja CLI (najważniejsze flagi)

```text
forge-agent [OPTIONS] [TASK]

Core:      --interactive -i  --dir  --model  --profile  --plan  --think
Sessions:  --resume  --rerun  --history  --no-memory
Templates: --template  --list-templates  --save-template
Output:    --format  --output  --no-tui  --compact
Watch:     --watch  --watch-pattern  --watch-debounce
Performance: --max-iterations  --timeout  --no-timeout
Plugins:   --list-plugins  --new-plugin
Config:    --setup  --config-path
Debug:     --debug  --headless  --diagnostics  --security
Help:      --help  --help=<topic>  --cheatsheet  --man
```

Pełna dokumentacja: `forge-agent --help` lub [docs/cli-reference.html](docs/cli-reference.html)

---

## Konfiguracja

```json
// ~/.deepseek-agent/config.json
{
  "MODEL": "deepseek",
  "MAX_ITERATIONS": 100,
  "RESPONSE_TIMEOUT": 600000,
  "ACTIVE_PROFILE": "default",
  "MEMORY_ENABLED": true,
  "CACHE_ENABLED": true
}
```

Uruchom `forge-agent --setup`, aby skorzystać z kreatora konfiguracji.

---

## Najważniejsze statystyki — v2.0.0

- 🔧 **Ponad 37 narzędzi** wbudowanych.
- 🧪 **Ponad 1300 testów** w 49 zestawach.
- 📁 **13 stron dokumentacji**, w tym pełna dokumentacja CLI.
- 📋 **10 szablonów zadań** wbudowanych.
- 💡 **10 przykładowych projektów** w galerii.
- ⚙️ **Ponad 40 flag CLI**.
- 🐳 **Obraz Dockera** opublikowany.
- 🔒 **Audyt bezpieczeństwa** wraz z piaskownicą ścieżek.
- 📦 **50 dni** rozwoju.

---

## Dokumentacja

Pełna dokumentacja: [https://omar-azam.github.io/forge-agent](https://omar-azam.github.io/forge-agent)

- [Pierwsze kroki](docs/getting-started.html)
- [Wszystkie narzędzia](docs/tools.html)
- [Dokumentacja CLI](docs/cli-reference.html)
- [Profile agenta](docs/profiles.html)
- [Szablony zadań](docs/templates.html)
- [Własne wtyczki](docs/plugins.html)
- [Przewodnik Dockera](docs/docker.html)
- [Konfiguracja](docs/configuration.html)
- [Bezpieczeństwo](docs/security.html)
- [Galeria przykładów](docs/examples.html)

---

## Współtworzenie projektu

Zobacz [CONTRIBUTING.md](CONTRIBUTING.md), aby poznać konfigurację środowiska programistycznego, styl kodu i sposób dodawania nowych narzędzi.

Wszelkie formy współpracy są mile widziane: nowe narzędzia, poprawki błędów, ulepszenia dokumentacji, nowe szablony i przykłady wtyczek.

---

## Wesprzyj projekt

Forge Agent jest bezpłatnym oprogramowaniem open source. Jeśli oszczędza Ci czas:

- ⭐ **Dodaj gwiazdkę repozytorium** — pomoże innym odkryć projekt.
- 💰 **[Wesprzyj rozwój](https://github.com/sponsors/Omar-Azam)**.
- 📢 **Udostępnij projekt** — napisz o nim, opowiedz zespołowi.
- 🐛 **Zgłaszaj błędy** — dobre zgłoszenia pomagają ulepszać projekt.
- 📝 **Ulepszaj dokumentację** — każdy PR pomaga.

---

## Licencja

MIT — zobacz [LICENSE](LICENSE)
