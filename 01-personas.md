# 01 — Personas i scenariusze użycia

> **Cztery cele użytkowników:**
> 1. Minimalizacja wyjść do apteki
> 2. Minimalizacja dzwonienia do lekarza po recepty
> 3. Minimalizacja marnowania leków (zerowe resztki)
> 4. Planowanie na X miesięcy do przodu (w tym wyjazdy)

---

## Persona 1: Magda, 38 — opiekunka mamy

**Profil:** Programistka w Warszawie. Mama (68 lat, padaczka + nadciśnienie + tarczyca, 6 leków codziennie) mieszka w Łomży. Magda odwiedza raz w miesiącu. Sąsiadka pomaga mamie ogarniać leki na bieżąco.

**Czego nie chce:** Jeździć dodatkowo do mamy z lekami, dzwonić do lekarza w panice po e-receptę, bo „mamie skończyło się przedwczoraj".

**Sposób korzystania:** Jeden plan w przeglądarce, telefon i laptop synchronizowane przez eksport/import JSON. Magda jest właścicielką danych.

### Scenariusz 1.1 — Plan na pół roku (jedna wielka wizyta w aptece)

**Cel:** Minimalizacja wyjść do apteki + zerowe resztki.

**Kontekst:** Magda jedzie do mamy 5 października. Chce kupić wszystkie leki na pół roku przy jednej wizycie, żeby do marca nie wracać.

**Przebieg:**
1. Magda otwiera Pillbox — plan mamy załadowany z poprzedniej sesji
2. Aktualizuje pole „Zapas" dla każdego leku (sąsiadka podała aktualne ilości przez SMS)
3. Przewija do sekcji „Symulator zakupów"
4. Klika „Wylicz: pełny cykl"
5. Aplikacja wypełnia pola „Dokupione" dla każdego leku — liczbą która sprawia, że wszystkie skończą się tego samego dnia
6. Magda spisuje wartości z pól „Dokupione" na kartkę (lista zakupów)
7. W aptece kupuje wszystko za jednym zamachem
8. Po powrocie do tych samych pól „Dokupione" wpisuje rzeczywiste ilości (jeśli różne od planowanych — np. apteka miała tylko 30 zamiast 80)
9. Kaskada się aktualizuje — Magda widzi nowy obraz: które leki starczą do marca, które trzeba uzupełnić wcześniej

### Scenariusz 1.2 — Sąsiadka kupiła mniej niż planowano

**Cel:** Aktualizacja planu po niepełnym zakupie + planowanie domknięcia.

**Kontekst:** Sąsiadka miała kupić 60 tabletek Briviactu, apteka miała tylko 30. Magda dostaje SMS „kupiłam 30, reszta za tydzień jak przyjdą".

**Przebieg:**
1. Magda otwiera Pillbox
2. W „Symulatorze zakupów" przy Briviacie zmienia pole „Dokupione" z planowanych 60 na rzeczywiste 30
3. Kaskada aktualizuje się — Briviact teraz starczy krócej, deadline kolejnego zakupu wcześniej, kolor karty zmienia się z zielonego na bursztynowy
4. Magda widzi w karcie „Stan zapasów": Briviact „Kupić do: 18.10.2026" zamiast „16.04.2027"
5. W kalendarzu zapisuje przypomnienie na 11.10 → SMS do sąsiadki

### Scenariusz 1.3 — Lekarz mamy zmienia dawkowanie

**Cel:** Aktualizacja planu po zmianie zaleceń lekarza.

**Kontekst:** Mama była u neurologa. Lekarz zmienił Briviact z 50 mg 2×rano + 2×wieczór na 50 mg 3×rano + 2×wieczór (łącznie z 4 do 5 tabletek dziennie). Mama dzwoni do Magdy z relacją.

**Przebieg:**
1. Magda otwiera Pillbox, klika „Edytuj" przy Briviacie
2. W sekcji „Dawkowanie" zmienia liczbę przy „Rano": 2 → 3 (Wieczór bez zmian)
3. W polu „Notatka" wpisuje: „od 06.05.2026 — zmiana po wizycie u dr X"
4. Klika „Zwiń"
5. Kaskada przelicza się natychmiast — Briviact starcza krócej, deadline zakupu przesuwa się wcześniej
6. Magda widzi w kaskadzie: Briviact awansował w kolejności wyczerpania (z 4. miejsca na 2.)
7. Otwiera „Symulator zakupów" → klika ponownie „Wylicz pełny cykl" → dostaje skorygowane ilości na kolejną wizytę w aptece
