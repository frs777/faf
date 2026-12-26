# 🔨 Forge Agent — plan rozwoju

## Aktualna wersja: 2.0.0

Forge Agent to autonomiczny agent AI do programowania, który obsługuje internetowych asystentów AI za pomocą automatyzacji przeglądarki. Ten plan rozwoju przedstawia najważniejsze osiągnięte kamienie milowe oraz planowane kierunki dalszego rozwoju projektu.

## Ostatnio ukończone (v1.0.0 → v2.0.0)

Lista najważniejszych osiągniętych kamieni milowych:
- ✅ **Silnik podstawowy:** autonomiczna automatyzacja przeglądarki z użyciem Playwright.
- ✅ **Zestaw narzędzi:** ponad 37 wbudowanych narzędzi do obsługi plików, Git, powłoki, testów i innych zadań.
- ✅ **Wiele modeli:** obsługa DeepSeek, ChatGPT i Gemini.
- ✅ **Profile agenta:** wyspecjalizowane tryby `backend`, `frontend`, `data-science` i `devops`.
- ✅ **Inteligentna logika:** kompresja kontekstu, inteligentne skracanie danych i buforowanie wyników narzędzi.
- ✅ **Pamięć i historia:** trwała pamięć projektu oraz historia wykonywania zadań.
- ✅ **Interfejs interaktywny:** śledzenie postępu w czasie rzeczywistym i ulepszony interfejs terminalowy.
- ✅ **Zarządzanie sesjami:** wznawianie i ponowne uruchamianie zadań pomiędzy sesjami.
- ✅ **Możliwość dostosowania:** system własnych wtyczek i szablonów zadań.
- ✅ **Kontrola jakości i wydajność:** kompleksowy zestaw testów (ponad 1300 testów) i narzędzie do pomiarów wydajności.
- ✅ **Infrastruktura:** opublikowany pakiet npm i działająca witryna dokumentacji.
- ✅ **Odświeżenie marki:** zmiana nazwy na `forge-agent` i przejście na pakiet npm z zakresem.

---

## v1.5.0 — Faza 5: Skalowanie i integracja (planowane)
**Cel:** III kwartał 2026

### Bezpieczeństwo i zaufanie
- [ ] **Audyt bezpieczeństwa:** pełny przegląd wszystkich operacji na plikach i walidacji ścieżek.
- [ ] **Testy penetracyjne:** ukierunkowane testy pod kątem przechodzenia poza dozwolone ścieżki i ryzyka wstrzyknięć przez AI.
- [ ] **Zarządzanie zależnościami:** automatyczne skanowanie podatności w CI/CD.

### Konteneryzacja
- [x] **Obsługa Dockera:** oficjalny obraz Dockera w GitHub Container Registry (`ghcr.io`).
- [x] **Łatwość użycia:** `docker run forge-agent "task"` do szybkiego, izolowanego uruchamiania.
- [x] **Konfiguracja zespołowa:** przykłady Docker Compose dla środowisk programistycznych do współpracy.

### Rozszerzony zestaw narzędzi
- [ ] `pdf_reader`: wyodrębnianie i przetwarzanie tekstu z dokumentów PDF.
- [ ] `csv_reader`: wydajne odczytywanie i przeszukiwanie dużych zbiorów danych CSV.
- [ ] `image_describe`: wykorzystanie modeli multimodalnych do analizy zrzutów ekranu i zasobów projektu.
- [ ] `browser_goto`: umożliwienie agentowi przechodzenia pod dowolne adresy URL w celu prowadzenia badań.
- [ ] `api_call`: wykonywanie ustrukturyzowanych żądań HTTP do zewnętrznych API.
- [ ] `regex_replace`: wykonywanie złożonych, wielowierszowych edycji plików za pomocą wyrażeń regularnych.

### Wydajność i interfejs
- [ ] **Wykonywanie równoległe:** jednoczesne uruchamianie niezależnych wywołań narzędzi w celu oszczędzania czasu.
- [ ] **Strumieniowanie postępu:** wyświetlanie rozumowania AI i tokenów w czasie rzeczywistym, w miarę ich napływania.
- [ ] **Liczenie tokenów:** dokładniejsze zarządzanie kontekstem na podstawie rzeczywistego zużycia tokenów.

---

## v2.0.0 — Faza 6: Platforma (przyszłość)
**Cel:** 2027 rok i kolejne lata

### Systemy wieloagentowe
- [ ] **Orkiestracja:** równoległe uruchamianie wielu agentów przy złożonych, wielowarstwowych zadaniach.
- [ ] **Komunikacja:** protokoły umożliwiające agentom współdzielenie kontekstu i przekazywanie sobie pracy.
- [ ] **Tryb nadzorcy:** agent koordynujący, który deleguje zadania wyspecjalizowanym podagentom.

### Środowisko desktopowe
- [ ] **Aplikacja GUI:** w pełni funkcjonalna aplikacja desktopowa (Electron lub Tauri).
- [ ] **Wizualny kreator zadań:** tworzenie złożonych przepływów zadań za pomocą interfejsu przeciągnij i upuść.
- [ ] **Podgląd przeglądarki na żywo:** możliwość dokładnego obserwowania działań agenta w osadzonym oknie przeglądarki.

### Warstwa integracji
- [ ] **Serwer API:** uruchamianie Forge Agent jako usługi z API REST i WebSocket.
- [ ] **Webhooki:** wyzwalanie zadań agenta przez zdarzenia zewnętrzne (np. PR-y GitHub).
- [ ] **Synchronizacja w chmurze:** synchronizowanie pamięci, historii i szablonów pomiędzy wieloma komputerami.

### Społeczność i ekosystem
- [ ] **Rejestr wtyczek:** centralny katalog do udostępniania i odkrywania własnych narzędzi.
- [ ] **Giełda szablonów:** szablony zadań tworzone przez społeczność dla każdego stosu technologicznego.

---

## Współtworzenie planu rozwoju

Masz dobry pomysł lub propozycję funkcji?
- Otwórz **GitHub Discussion**, aby omówić nowe koncepcje.
- Prześlij **propozycję funkcji** za pomocą szablonu zgłoszenia.
- Pull Requesty dotyczące elementów planu rozwoju są zawsze mile widziane!
