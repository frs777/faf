# Polityka bezpieczeństwa

## Wspierane wersje

| Wersja | Wsparcie |
| ------- | --------- |
| 1.4.x   | ✅ Tak    |
| 1.3.x   | ✅ Tak    |
| < 1.3   | ❌ Nie    |

## Zgłaszanie podatności

**NIE** otwieraj publicznego zgłoszenia GitHub dotyczącego podatności bezpieczeństwa.

Jeśli wykryjesz podatność bezpieczeństwa, zgłoś ją jedną z poniższych metod:

1. **GitHub Security Advisory (preferowana metoda):**
   Przejdź na stronę [https://github.com/Omar-Azam/forge-agent/security/advisories/new](https://github.com/Omar-Azam/forge-agent/security/advisories/new), aby utworzyć prywatne zgłoszenie.

2. **Kontakt bezpośredni:**
   Jeśli nie możesz skorzystać z systemu GitHub Security Advisory, skontaktuj się bezpośrednio z opiekunem projektu pocztą elektroniczną w sprawie krytycznych podatności.

### Zgłoszenie powinno zawierać:
- Szczegółowy opis podatności.
- Jasne kroki pozwalające odtworzyć problem.
- Potencjalny wpływ i poziom zagrożenia.
- Proponowaną poprawkę lub sposób ograniczenia ryzyka (jeśli go znasz).

## Czego możesz oczekiwać
- **Potwierdzenie otrzymania:** w ciągu 48 godzin.
- **Ocena:** w ciągu 7 dni.
- **Poprawka i wydanie:** w ciągu 30 dni w przypadku krytycznych podatności.
- **Podziękowanie:** jeśli sobie tego życzysz, z przyjemnością wymienimy Cię w informacjach o wydaniu.

## Funkcje bezpieczeństwa Forge Agent

### Piaskownica ścieżek
Forge Agent sprawdza wszystkie operacje na plikach pod kątem zgodności z rygorystycznie utrzymywaną listą zablokowanych ścieżek. Wrażliwe pliki systemowe, klucze SSH, poświadczenia AWS i klucze GPG są zawsze chronione. Opcjonalny tryb `STRICT_SANDBOX` można włączyć, aby zablokować dostęp do plików poza bieżącym katalogiem roboczym.

### Maskowanie sekretów
Podczas odczytu plików `.env` Forge Agent automatycznie wykrywa i maskuje wartości pasujące do wzorców sekretów (takich jak tokeny, hasła i klucze API). Wartości te nigdy nie są wysyłane do usługi AI; agent widzi wyłącznie nazwy zmiennych.

### Brak trwałego przechowywania kluczy API
Forge Agent nie przechowuje ani nie przesyła kluczy API usług, które automatyzuje. Korzysta z automatyzacji przeglądarki, aby obsługiwać internetowe interfejsy AI tak samo jak człowiek, wykorzystując lokalne sesje przeglądarki.

### Izolacja sesji przeglądarki
Każdy model AI korzysta z osobnej, trwałej sesji przeglądarki przechowywanej lokalnie na komputerze użytkownika w `~/.deepseek-agent/session/`. Sesje te nigdy nie są współdzielone ani przesyłane do usług zewnętrznych.

## Zakres

Poniższe kwestie **należą do zakresu** zgłoszeń bezpieczeństwa:
- Ataki polegające na przechodzeniu poza dozwolone ścieżki, umożliwiające dostęp do chronionych plików.
- Przypadkowe ujawnienie sekretów lub poświadczeń.
- Możliwość zdalnego wykonania kodu za pomocą specjalnie spreparowanych odpowiedzi AI.
- Przejęcie sesji lub wyciek danych pomiędzy lokalnymi sesjami przeglądarki.

Poniższe kwestie **nie należą do zakresu**:
- Bezpieczeństwo samych usług AI (DeepSeek, ChatGPT, Gemini).
- Problemy wymagające fizycznego dostępu do komputera.
- Self-XSS lub drobne problemy interfejsu witryny dokumentacji.
