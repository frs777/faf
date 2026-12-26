# Współtworzenie Forge Agent

Dziękujemy za rozważenie współtworzenia Forge Agent! Zapraszamy do udziału wszystkich zainteresowanych. Ten dokument przedstawia zasady wnoszenia wkładu w projekt.

## Sposoby współpracy
- 🐛 **Zgłaszanie błędów:** użyj szablonu zgłoszenia błędu w GitHub dla `@omar-azam/forge-agent`.
- 💡 **Proponowanie funkcji:** użyj szablonu propozycji funkcji.
- 📝 **Ulepszanie dokumentacji:** poprawiaj literówki, wyjaśniaj niejasne fragmenty lub dodawaj przykłady.
- 🔧 **Naprawianie błędów:** sprawdź listę zgłoszeń oznaczonych etykietą „bug”.
- ⚡ **Dodawanie narzędzi:** implementuj nowe możliwości w `src/tools.js`.
- 🔌 **Udostępnianie wtyczek:** twórz i udostępniaj własne wtyczki w GitHub Discussions.

## Konfiguracja środowiska programistycznego

### Wymagania wstępne
- Node.js w wersji 18 lub nowszej.
- npm w wersji 8 lub nowszej.
- Git.

### Klonowanie i instalacja
```bash
git clone https://github.com/Omar-Azam/forge-agent
cd forge-agent
npm install
```

### Weryfikacja konfiguracji
```bash
npm test                      # Wszystkie testy muszą przejść
node src/index.js --version   # Powinno wyświetlić: Forge Agent v2.0.0
```

### Uruchamianie w trybie deweloperskim
```bash
# Korzystanie z lokalnego punktu wejścia
node src/index.js --interactive
node src/index.js "your test task"

# Korzystanie z polecenia globalnego (jeśli zainstalowano przez npm link)
forge-agent --interactive
```

## Struktura projektu

- `src/index.js`: punkt wejścia CLI i analiza argumentów.
- `src/agent.js`: główna pętla agenta i zarządzanie stanem.
- `src/browser.js`: warstwa automatyzacji przeglądarki Playwright.
- `src/adapters/`: logika interfejsu przeglądarkowego specyficzna dla modeli.
- `src/tools.js`: implementacja wszystkich narzędzi agenta.
- `src/planner.js`: planowanie zadań i generowanie kroków.
- `src/memory.js`: system długoterminowej pamięci projektu.
- `src/history.js`: historia zadań i dzienniki wykonania.
- `src/config.js`: centralne zarządzanie konfiguracją.
- `src/logger.js`: komunikaty terminala i renderowanie interfejsu.
- `src/parser.js`: analiza odpowiedzi AI i wyodrębnianie wywołań narzędzi.
- `src/benchmarks/`: zestaw pomiarów wydajności.
- `src/calibrate.js`: narzędzie do automatycznego wykrywania selektorów przeglądarki.
- `src/postinstall.js`: skrypt konfiguracji po instalacji.
- `tests/`: kompleksowy zestaw testów wykorzystujący Jest.
- `docs/`: źródła witryny dokumentacji.

## Dodawanie nowego narzędzia

1. Otwórz `src/tools.js`.
2. Dodaj definicję narzędzia do obiektu `TOOLS`, zgodnie z istniejącym wzorcem.
3. Jeśli operacja służy wyłącznie do odczytu, dodaj ją do `shouldCache()` w `src/tool-cache.js`.
4. Napisz co najmniej 3 testy w `tests/tools.test.js` (lub w nowym pliku testowym).
5. Opisz narzędzie w `docs/tools.html`.
6. Uruchom `npm test`, aby upewnić się, że wszystko działa.

Przykładowe minimalne narzędzie:
```javascript
my_tool: {
  description: 'What this tool does.',
  parameters: {
    input: { type: 'string', required: true, description: 'The input value' },
  },
  async execute({ input }) {
    return `Result: ${input}`;
  },
},
```

## Dodawanie nowego szablonu

1. Otwórz `src/templates.js`.
2. Dodaj szablon do obiektu `BUILT_IN_TEMPLATES`.
3. Napisz co najmniej 2 testy w `tests/templates.test.js`.
4. Dodaj szablon do `docs/templates.html`.

## Pisanie testów
- **Lokalizacja:** wszystkie testy umieszczaj w katalogu `tests/`.
- **Framework:** używamy Jest.
- **Wymagania:** każda nowa funkcja wymaga co najmniej 10 testów.
- **Izolacja:** testy nie mogą zależeć od rzeczywistej przeglądarki ani sieci. W razie potrzeby używaj atrap (mocków).
- **Sprzątanie:** zawsze usuwaj pliki tymczasowe w `afterAll()`.
- **Środowisko:** używaj `os.tmpdir()` do testów operujących na plikach. Nigdy nie modyfikuj `~/.deepseek-agent/`.

## Styl kodu
- Używaj średników i zachowuj spójne wcięcia (zgodnie z istniejącym kodem).
- Używaj `const` i `let`, nigdy `var`.
- Preferuj `async/await` zamiast callbacków lub `.then()`.
- Stosuj opisowe nazwy zmiennych i funkcji.
- Złożoną logikę objaśniaj komentarzami.
- Utrzymuj funkcje poniżej **80 wierszy**; dziel je, jeśli stają się dłuższe.
- Komunikaty o błędach powinny stosować schemat what/why/how (co/dlaczego/jak).

## Format komunikatów commitów
Używamy ustrukturyzowanego formatu komunikatów commitów:
`type: krótki opis (mniej niż 72 znaki)`

**Typy:**
- `feat`: nowa funkcja lub narzędzie.
- `fix`: poprawka błędu.
- `docs`: zmiany w dokumentacji.
- `test`: dodanie lub aktualizacja testów.
- `refactor`: zmiany w kodzie, które nie naprawiają błędu ani nie dodają funkcji.
- `perf`: usprawnienia wydajności.
- `chore`: prace utrzymaniowe (zależności, skrypty budowania itp.).

Przykład: `feat: add xml_reader tool for parsing XML files`

## Proces zgłaszania Pull Request

1. Utwórz fork repozytorium.
2. Utwórz gałąź funkcji: `git checkout -b feat/my-new-tool`.
3. Wprowadź zmiany i dodaj testy.
4. Uruchom `npm test` i upewnij się, że wszystkie testy przechodzą.
5. Zaktualizuj odpowiednią dokumentację w `docs/`.
6. Otwórz PR z jasnym opisem tego, co się zmieniło i dlaczego.
7. Wypełnij kompletnie szablon PR.

### Cechy dobrego PR
- ✅ Obejmuje jeden, jasno określony zakres.
- ✅ Wszystkie testy przechodzą.
- ✅ Zawiera nowe testy dla nowych funkcji.
- ✅ Dokumentacja jest zaktualizowana.
- ✅ Nie zawiera niezwiązanych zmian ani porządkowania kodu.
- ✅ Przestrzega formatu komunikatów commitów.

## Uzyskiwanie pomocy
- Jeśli masz pytania, otwórz **GitHub Discussion**.
- Błędy zgłaszaj jako **GitHub Issue**.
- Przed utworzeniem nowego zgłoszenia sprawdź istniejące problemy i dyskusje.
