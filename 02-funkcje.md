# 02 — Funkcje

> Ten dokument opisuje funkcje, które aplikacja realizuje. Każda funkcja jest sformułowana jako user story z kryteriami akceptacji w formacie Given/When/Then. Funkcje są pogrupowane w obszary tematyczne.

> **Konwencja identyfikatorów:** `F[obszar]-[numer]`, np. `FM-01` to pierwsza funkcja w obszarze „Medications".

---

## Obszar A: Plan pacjenta (Patient Plan)

### FP-01: Edycja nazwy pacjenta

**Jako** użytkownik
**Chcę** zmienić nazwę pacjenta widoczną w nagłówku planu
**Aby** odróżnić plany różnych osób (mama, ja, tata)

**Kryteria akceptacji:**
- **Given** plan z nazwą pacjenta „Pacjentka"
- **When** użytkownik klika w nazwę i wpisuje nowy tekst
- **Then** nazwa zmienia się natychmiast w nagłówku
- **And** zmiana zapisuje się automatycznie (auto-zapis)

### FP-02: Reset planu do domyślnego

**Jako** użytkownik
**Chcę** przywrócić plan domyślny (przykład „Pacjentki")
**Aby** zobaczyć jak działa aplikacja albo zacząć od znanego stanu

**Kryteria akceptacji:**
- **Given** dowolny aktualny plan
- **When** użytkownik klika „Domyślne"
- **Then** wyświetla się dialog potwierdzenia
- **When** użytkownik potwierdza
- **Then** plan zostaje zastąpiony domyślnym (5 leków: Resutrox, Briviact, Oxepilax 300, Oxepilax 600, Egzysta)
- **And** wartości w polach „Dokupione" zostają wyzerowane

### FP-03: Wyczyść plan (pusty start)

**Jako** użytkownik
**Chcę** usunąć wszystkie leki i zacząć od pustego planu
**Aby** wprowadzić plan nowego pacjenta od zera

**Kryteria akceptacji:**
- **Given** plan z dowolną liczbą leków
- **When** użytkownik klika „Pusty plan" i potwierdza
- **Then** lista leków zostaje wyczyszczona
- **And** pory dnia zostają zresetowane do domyślnych („Rano", „Wieczór")
- **And** nazwa pacjenta zostaje ustawiona na „Nowy pacjent"

### FP-04: Edycja „Dziś" (data referencyjna)

**Jako** użytkownik
**Chcę** ustawić ręcznie dzisiejszą datę
**Aby** symulować przyszłe stany planu lub korygować błąd zegara systemowego

**Kryteria akceptacji:**
- **Given** plan z lekami i datami startu
- **When** użytkownik zmienia wartość pola „Dziś" w nagłówku
- **Then** wszystkie kalkulacje dni pozostałych (`daysLeft`) używają tej daty
- **And** kolory pilności (czerwony/bursztynowy/zielony) odświeżają się natychmiast

---

## Obszar B: Pory dnia (Dose Times)

### FT-01: Lista pór dnia

**Jako** użytkownik
**Chcę** widzieć listę pór dnia
**Aby** wiedzieć dla jakich pór mogę ustawiać dawkowanie leków

**Kryteria akceptacji:**
- **Given** plan z porami `["Rano", "Wieczór"]`
- **When** użytkownik otwiera aplikację
- **Then** w sekcji „Pory dnia" widzi obie pory jako klikalne etykiety

### FT-02: Dodaj porę dnia

**Jako** użytkownik
**Chcę** dodać nową porę (np. „Południe", „Noc", „Przed snem")
**Aby** rozszerzyć schemat dawkowania o pory niestandardowe

**Kryteria akceptacji:**
- **Given** plan z porami `["Rano", "Wieczór"]`
- **When** użytkownik klika „+ dodaj porę" i wpisuje „Południe"
- **Then** lista pór staje się `["Rano", "Wieczór", "Południe"]`
- **And** dla każdego leku w planie pojawia się nowe pole dawkowania „Południe" z wartością `0`

### FT-03: Zmień nazwę pory

**Jako** użytkownik
**Chcę** zmienić nazwę istniejącej pory
**Aby** poprawić literówkę lub dostosować nazewnictwo

**Kryteria akceptacji:**
- **Given** plan z porą „Wieczór"
- **When** użytkownik klika nazwę „Wieczór" i wpisuje „Wieczorem"
- **Then** nazwa pory zmienia się w globalnej liście
- **And** w każdym leku klucz w obiekcie `doses` zmienia się z `"Wieczór"` na `"Wieczorem"`, zachowując wartość

### FT-04: Usuń porę dnia

**Jako** użytkownik
**Chcę** usunąć porę, której nie używam
**Aby** uprościć interfejs

**Kryteria akceptacji:**
- **Given** plan z 3 porami
- **When** użytkownik klika ✕ przy nazwie pory i potwierdza
- **Then** pora znika z listy
- **And** pole dawkowania tej pory zostaje usunięte ze wszystkich leków
- **Given** plan z dokładnie 1 porą
- **When** użytkownik próbuje ją usunąć
- **Then** wyświetla się komunikat „Musi pozostać co najmniej jedna pora"
- **And** pora pozostaje na liście

---

## Obszar C: Leki (Medications)

### FM-01: Dodanie nowego leku

**Jako** użytkownik
**Chcę** dodać nowy lek do planu
**Aby** uwzględnić go w kalkulacjach zapasów i kaskadzie

**Kryteria akceptacji:**
- **Given** plan z dowolną listą leków
- **When** użytkownik klika „+ Dodaj lek"
- **Then** na końcu listy pojawia się nowy lek z polami:
  - nazwa: `"Nowy lek"`
  - dawka-etykieta: pusta
  - zapas: `0`
  - data startu: dzisiejsza
  - dawkowanie dla każdej pory: `0`
  - flaga łamania: `false`
  - kolor: kolejny z palety
  - notatka: pusta
- **And** lek otwiera się od razu w trybie edycji

### FM-02: Edycja podstawowych pól leku

**Jako** użytkownik
**Chcę** edytować nazwę, dawkę-etykietę, zapas i datę startu leku
**Aby** wprowadzić rzeczywiste dane z opakowania i recepty

**Kryteria akceptacji:**
- **Given** lek w planie
- **When** użytkownik klika „Edytuj" i zmienia wartość dowolnego pola
- **Then** wartość zapisuje się natychmiast
- **And** kalkulacje (kaskada, stan zapasów, daty) odświeżają się natychmiast
- **And** pole „Zapas" akceptuje tylko liczby nieujemne
- **And** pole „Data startu" akceptuje datę w formacie ISO

### FM-03: Edycja dawkowania per pora

**Jako** użytkownik
**Chcę** ustawić ile tabletek zażywać w każdej porze
**Aby** aplikacja prawidłowo liczyła dzienne zużycie

**Kryteria akceptacji:**
- **Given** lek z porami „Rano" i „Wieczór"
- **When** użytkownik wpisuje 2 w polu „Rano" i 1 w polu „Wieczór"
- **Then** suma dziennego zużycia (`perDay`) wynosi 3
- **And** kaskada przelicza się z tym zużyciem
- **Given** lek z flagą `canBreak = false`
- **Then** pole dawkowania akceptuje tylko liczby całkowite
- **Given** lek z flagą `canBreak = true`
- **Then** pole dawkowania akceptuje wartości × 0.5 (krok 0.5)

### FM-04: Flaga „można łamać"

**Jako** użytkownik
**Chcę** oznaczyć lek jako możliwy do łamania na pół
**Aby** móc dawkować pół tabletki

**Kryteria akceptacji:**
- **Given** lek z `canBreak = false`
- **When** użytkownik zaznacza checkbox „Można łamać"
- **Then** flaga zmienia się na `true`
- **And** w nagłówku karty leku pojawia się znacznik „łamanie OK"
- **And** pola dawkowania zmieniają krok na 0.5

### FM-05: Wybór koloru leku

**Jako** użytkownik
**Chcę** wybrać kolor identyfikujący lek
**Aby** szybko rozpoznać go w kaskadzie i kartach stanu

**Kryteria akceptacji:**
- **Given** lek z domyślnym kolorem
- **When** użytkownik klika kółko z innym kolorem z palety (10 dostępnych)
- **Then** kolor leku zmienia się
- **And** lewy pasek karty leku zmienia kolor
- **And** kółko z kolejnością na osi kaskady zmienia kolor

### FM-06: Notatka do leku

**Jako** użytkownik
**Chcę** dodać krótką notatkę do leku
**Aby** zapamiętać szczegóły (np. „brać z posiłkiem", „od 06.05.2026 zmiana dawki")

**Kryteria akceptacji:**
- **Given** lek bez notatki
- **When** użytkownik wpisuje tekst w polu „Notatka"
- **Then** tekst zapisuje się w polu `notes` leku
- **And** notatka zachowuje się przy eksporcie i imporcie JSON

### FM-07: Duplikowanie leku

**Jako** użytkownik
**Chcę** zduplikować istniejący lek
**Aby** szybko utworzyć wariant (np. ten sam lek w innej dawce)

**Kryteria akceptacji:**
- **Given** lek o nazwie „Briviact"
- **When** użytkownik klika ⎘ (duplikuj) przy leku
- **Then** na końcu listy pojawia się nowa pozycja o nazwie „Briviact (kopia)"
- **And** kopia ma wszystkie pola identyczne z oryginałem **z wyjątkiem `id`** (nowy unikalny)

### FM-08: Usuwanie leku

**Jako** użytkownik
**Chcę** usunąć lek z planu
**Aby** zaktualizować plan po odstawieniu leku przez lekarza

**Kryteria akceptacji:**
- **Given** lek w planie
- **When** użytkownik klika ✕ przy leku i potwierdza
- **Then** lek znika z listy
- **And** wartość w polach „Dokupione" przypisana do tego leku zostaje wyczyszczona

### FM-09: Zmiana kolejności leków

**Jako** użytkownik
**Chcę** zmienić kolejność leków na liście
**Aby** uporządkować je według ważności lub alfabetu

**Kryteria akceptacji:**
- **Given** lek nie jest pierwszy ani ostatni na liście
- **When** użytkownik klika ▲
- **Then** lek zamienia się miejscami z poprzednim
- **When** użytkownik klika ▼
- **Then** lek zamienia się miejscami z następnym
- **Given** lek jest pierwszy
- **Then** przycisk ▲ jest niedostępny
- **Given** lek jest ostatni
- **Then** przycisk ▼ jest niedostępny

---

## Obszar D: Kalkulacje i widoki (Calculations)

### FC-01: Sekcja „Dawkowanie dzienne"

**Jako** użytkownik
**Chcę** widzieć jakie leki zażywać w każdej porze dnia
**Aby** wiedzieć co wziąć rano, co wieczorem itd.

**Kryteria akceptacji:**
- **Given** plan z lekami mającymi dawkowanie > 0 dla danej pory
- **When** użytkownik otwiera aplikację
- **Then** w sekcji „Dawkowanie dzienne" pojawia się karta dla każdej pory
- **And** w karcie wymienione są tylko leki z dawkowaniem > 0 dla tej pory
- **And** dla każdego leku pokazana jest liczba tabletek na tę porę
- **Given** pora bez żadnego leku z dawkowaniem > 0
- **Then** karta dla tej pory **nie jest** wyświetlana

### FC-02: Karty „Stan zapasów"

**Jako** użytkownik
**Chcę** szybko zobaczyć stan każdego leku
**Aby** wiedzieć który kończy się pierwszy

**Kryteria akceptacji:**
- **Given** plan z lekami
- **When** użytkownik otwiera aplikację
- **Then** sekcja „Stan zapasów" pokazuje karty leków posortowane od najpilniejszego (najwcześniejsza data wyczerpania)
- **And** każda karta zawiera: numer kolejności, etykietę pilności, nazwę, dawkę, zapas, dzienne zużycie, liczbę dni starczania, ostatni dzień, datę zakupu
- **And** karta ma kolor lewej krawędzi zgodny z kolorem leku
- **And** tło karty ma kolor zgodny z pilnością:
  - czerwony, jeśli `daysLeft < 30`
  - bursztynowy, jeśli `30 ≤ daysLeft < 90`
  - zielony, jeśli `daysLeft ≥ 90` lub null

### FC-03: Kaskada wyczerpania

**Jako** użytkownik
**Chcę** widzieć oś czasu pokazującą kolejność wyczerpywania zapasów
**Aby** zaplanować wizyty w aptece

**Kryteria akceptacji:**
- **Given** plan z lekami
- **When** użytkownik otwiera aplikację
- **Then** sekcja „Kaskada wyczerpania" pokazuje listę leków posortowaną od najwcześniejszej daty wyczerpania
- **And** każdy element zawiera: numer kolejności, datę ostatniego dnia, dzień cyklu, nazwę, dawkę, deadline zakupu
- **And** elementy są połączone pionową linią (oś czasu)
- **And** numer kolejności ma kolor zgodny z kolorem leku

### FC-04: Sortowanie kaskady i kart stanu zapasów

**Jako** użytkownik
**Chcę** żeby leki były posortowane według daty wyczerpania
**Aby** widzieć w kolejności urgentności

**Kryteria akceptacji:**
- **Given** lista leków z różnymi datami wyczerpania
- **When** użytkownik otwiera sekcję „Stan zapasów" lub „Kaskada"
- **Then** leki są posortowane rosnąco po `lastDay`
- **And** leki bez daty wyczerpania (zerowe dawkowanie) są wykluczone z obu sekcji

---

## Obszar E: Symulator zakupów (Purchase Simulator)

### FS-01: Pole „Dokupione" per lek

**Jako** użytkownik
**Chcę** wpisać liczbę tabletek do dokupienia
**Aby** zobaczyć jak zakup wpłynie na kaskadę

**Kryteria akceptacji:**
- **Given** lek z zapasem 100 i dziennym zużyciem 2 (50 dni starczania)
- **When** użytkownik wpisuje 60 w polu „Dokupione"
- **Then** wartość `total` rośnie do 160
- **And** wartość `fullDays` rośnie do 80
- **And** karta „Stan zapasów" pokazuje „100 +60 tab" w polu „Masz"
- **And** kaskada przelicza się natychmiast

### FS-02: Wylicz pełny cykl

**Jako** użytkownik
**Chcę** jednym kliknięciem zaplanować zakup wyrównujący wszystkie leki
**Aby** kupić wszystko za jedną wizytą i wyzerować resztki

**Kryteria akceptacji:**
- **Given** plan z 5 lekami o różnych zapasach (lek A starczy 20 dni, B 110 dni, C 113 dni, D 122 dni, E 149 dni)
- **When** użytkownik klika „Wylicz: pełny cykl"
- **Then** wybierany jest lek o najpóźniejszej dacie wyczerpania (E, 149 dni) jako kotwica
- **And** dla każdego z pozostałych leków pole „Dokupione" wypełniane jest liczbą:
  - `Math.ceil(totalDni × perDay - stock)`
  - gdzie `totalDni` = liczba dni od `startDate` leku do `targetEndDate`
- **And** dla leku-kotwicy pole „Dokupione" pozostaje 0 (nie potrzebuje uzupełnienia)
- **And** wszystkie leki po zakupie kończą się tego samego dnia (`targetEndDate`)

### FS-03: Wyzeruj zakupy

**Jako** użytkownik
**Chcę** wyzerować wszystkie pola „Dokupione"
**Aby** zacząć symulację od czystego stanu

**Kryteria akceptacji:**
- **Given** pola „Dokupione" z dowolnymi wartościami
- **When** użytkownik klika „Wyzeruj"
- **Then** wszystkie pola „Dokupione" przyjmują wartość 0
- **And** kaskada pokazuje stan jak gdyby nie było planowanych zakupów

---

## Obszar F: Import / Eksport (Data Portability)

### FI-01: Eksport JSON do pliku

**Jako** użytkownik
**Chcę** pobrać plik JSON z planem
**Aby** mieć kopię zapasową

**Kryteria akceptacji:**
- **When** użytkownik klika „Eksportuj JSON"
- **Then** przeglądarka pobiera plik `plan-apteczny-{YYYY-MM-DD}.json`
- **And** zawartość pliku to obiekt JSON z polami `patient`, `doseTimes`, `medications`
- **And** JSON jest sformatowany czytelnie (pretty-print, indent 2)

### FI-02: Import JSON z pliku

**Jako** użytkownik
**Chcę** wczytać plik JSON
**Aby** odtworzyć plan z kopii zapasowej lub zaimportować plan z innego urządzenia

**Kryteria akceptacji:**
- **When** użytkownik klika „Wczytaj plik" i wybiera prawidłowy plik JSON
- **Then** plan zastępuje aktualny stan
- **And** wszystkie 5 leków, pory dnia i nazwa pacjenta są odtworzone
- **Given** plik z brakującymi polami w lekach (np. brak `color`)
- **Then** brakujące pola są uzupełniane domyślnymi wartościami
- **Given** plik niepoprawny (nie JSON, brak pola `medications`)
- **Then** wyświetla się komunikat błędu, plan pozostaje bez zmian

### FI-03: Import JSON z wklejonego tekstu

**Jako** użytkownik
**Chcę** wkleić JSON jako tekst
**Aby** zaimportować plan z aplikacji, w której nie ma dostępu do plików (np. webmail, czat)

**Kryteria akceptacji:**
- **When** użytkownik klika „Wklej JSON"
- **Then** otwiera się modal z polem tekstowym
- **When** użytkownik wkleja prawidłowy JSON i klika „Zastosuj"
- **Then** plan zostaje zaktualizowany, modal się zamyka
- **Given** wklejony tekst nie jest prawidłowym JSON-em
- **Then** w modalu wyświetla się komunikat błędu
- **And** modal pozostaje otwarty, użytkownik może poprawić tekst

---

## Obszar G: Persystencja (Auto-save)

### FA-01: Automatyczny zapis stanu

**Jako** użytkownik
**Chcę** żeby moje zmiany zapisywały się automatycznie
**Aby** nie tracić danych przy zamknięciu przeglądarki

**Kryteria akceptacji:**
- **Given** użytkownik wprowadza dowolną zmianę (lek, pora, nazwa, „Dziś", „Dokupione")
- **When** zmiana zostaje zaakceptowana
- **Then** stan aplikacji (`config`, `today`, `purchases`) zostaje zapisany w lokalnym storage przeglądarki
- **And** brak komunikatu o zapisie (zapis cichy, w tle)

### FA-02: Wczytanie stanu przy starcie

**Jako** użytkownik
**Chcę** żeby aplikacja pamiętała mój plan między sesjami
**Aby** nie wprowadzać go ponownie

**Kryteria akceptacji:**
- **Given** w lokalnym storage istnieje zapisany stan z poprzedniej sesji
- **When** użytkownik otwiera aplikację
- **Then** aplikacja wczytuje zapisany stan
- **And** wyświetla zapisany plan, nie domyślny
- **Given** brak zapisanego stanu w lokalnym storage
- **When** użytkownik otwiera aplikację
- **Then** aplikacja pokazuje plan domyślny (Pacjentka)
