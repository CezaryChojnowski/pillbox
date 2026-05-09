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

---

## Persona 2: Tomek, 45 — sam się leczy

**Profil:** Architekt z własną pracownią, dużo podróżuje (Polska + Europa). Padaczka rozpoznana 7 lat temu, kontrola pełna, 4 leki codziennie. Programistyczny mindset — eksport JSON, kontrola nad danymi, brak chmury bez zgody.

**Czego nie chce:** Wozić ze sobą za dużo tabletek, ale jeszcze bardziej nie chce zostać bez leku za granicą.

**Sposób korzystania:** Laptop w domu, telefon w podróży. Synchronizacja przez eksport JSON → mail do siebie → import na drugim urządzeniu.

### Scenariusz 2.1 — Pakowanie na 10-dniowy wyjazd służbowy

**Cel:** Zabranie tabletek co do sztuki — bez nadmiaru i bez deficytu.

**Kontekst:** Niedziela wieczór. Tomek pakuje walizkę, wyjeżdża jutro do Berlina na 10 dni.

**Przebieg:**
1. Tomek otwiera Pillbox
2. Wchodzi w funkcję „Ile na wyjazd?"
3. Wpisuje: liczba dni = 10, bufor = +3 dni
4. Aplikacja pokazuje listę:
   - Briviact 50 mg — 52 tab (4/dzień × 13 dni)
   - Lacosamid 100 mg — 26 tab (2/dzień × 13 dni)
   - itd.
5. Tomek wkłada do organizera podróżnego dokładnie tyle ile potrzeba
6. Po powrocie otwiera Pillbox, klika „Wracam z wyjazdu" → opcjonalnie wpisuje, ile mu zostało (np. zostały 4 Briviacty bo wrócił dzień wcześniej)
7. Aplikacja aktualizuje stan zapasu w domu: odejmuje tabletki zużyte podczas wyjazdu, dodaje z powrotem niewykorzystane

### Scenariusz 2.2 — Symulacja „co jeśli" przed wyjazdem do Australii (3 tygodnie)

**Cel:** Sprawdzenie, czy zapas w domu wystarczy po powrocie + decyzja o zakupie przed wyjazdem.

**Kontekst:** Tomek leci 5 lipca, wraca 26 lipca. 22 dni z domu. Chce sprawdzić, czy 27 lipca będzie miał czym brać leki w domu i czy zdąży kupić co potrzeba przed wyjazdem.

**Przebieg:**
1. Tomek otwiera Pillbox
2. Wchodzi w funkcję „Planuj wyjazd"
3. Wpisuje: data wyjazdu 5.07, data powrotu 26.07, bufor +5 dni
4. Aplikacja pokazuje dwa widoki:
   - **Na wyjazd zabierz:** lista 4 leków × tabletki potrzebne na 27 dni (22 dni + 5 bufora)
   - **W domu po powrocie:** dla każdego leku pokazuje stan zapasu na 27 lipca i datę kiedy się skończy
5. Aplikacja sygnalizuje: „Dla Briviactu zapas w domu wystarczy do 30 lipca. Kup przed wyjazdem (do 4.07) lub od razu po powrocie."
6. Tomek dostaje 2 listy: pakowanie + zakupy do zrobienia przed wyjazdem
7. Decyduje: kupuję Briviact 1 lipca, pakuję wyjazdowe tabletki 4 lipca

### Scenariusz 2.3 — Awaria telefonu / migracja na nowe urządzenie

**Cel:** Kontrola nad danymi, niezależność od chmury.

**Kontekst:** Tomek zgubił telefon. Kupuje nowy. Chce odzyskać plan leków.

**Przebieg:**
1. Co tydzień Tomek robi „Eksportuj JSON" i wysyła plik na własny mail (rytuał zaufania)
2. Na nowym telefonie otwiera pillbox.app — aplikacja jest pusta lub pokazuje plan domyślny
3. Klika „Wczytaj plik" → wybiera ostatni eksport z maila
4. Plan się odtwarza — wszystkie leki, dawki, daty, zapasy, notatki
5. Aktualizuje pola „Zapas" do bieżącego stanu (eksport mógł być sprzed tygodnia)

---

## Persona 3: Pani Krystyna, 71 — sama, samodzielnie

**Profil:** Emerytowana nauczycielka, 6 leków (kardiologia, cukrzyca, tarczyca). Córka w Niemczech. Pani Krystyna sama jeździ do apteki — auto ma. Lubi planować z wyprzedzeniem.

**Czego nie chce:** Jeździć do apteki częściej niż raz na 2 miesiące, dzwonić do córki o pomoc, dzwonić w popłochu do lekarza po e-receptę, bo „skończyło się jutro".

**Sposób korzystania:** Tablet (Lenovo, kupiony przez córkę), Wi-Fi w domu. Otwiera aplikację rano przy kawie.

### Scenariusz 3.1 — Comiesięczne planowanie z kawą

**Cel:** Regularne zaplanowanie najbliższych zakupów.

**Kontekst:** Pierwszy poniedziałek miesiąca. Pani Krystyna sprawdza plan na najbliższe 2 miesiące.

**Przebieg:**
1. Otwiera Pillbox na tablecie
2. Patrzy na sekcję „Stan zapasów" — 6 kart kolorowych
3. Concor: czerwona krawędź („Pilne"), 18 dni, „Kupić do: 24.05.2026"
4. Eutyrox: bursztynowa („Wkrótce"), 45 dni, „Kupić do: 20.06.2026"
5. Pozostałe 4 leki: zielone („Stabilnie")
6. Decyzja: w piątek pojadę do apteki, kupię Concor i Eutyrox razem
7. Dla pewności otwiera „Symulator zakupów"
8. Wpisuje przy Concor: 60 tab (opakowanie), przy Eutyrox: 100 tab (też pełne opakowanie)
9. Sprawdza: po zakupie Concor starczy 4 miesiące, Eutyrox 6 miesięcy → super

### Scenariusz 3.2 — Tabletka się zgubiła (kot zjadł)

**Cel:** Aktualizacja stanu zapasu w 30 sekund.

**Kontekst:** Pani Krystyna upuściła tabletkę Bisocardu na podłogę. Kot pewnie zjadł. Nie chce, żeby kalkulacje były błędne.

**Przebieg:**
1. Otwiera Pillbox
2. Klika „Edytuj" przy Bisocardzie
3. W polu „Zapas (tab)" zmienia 23 → 22
4. Klika „Zwiń"
5. Kaskada się aktualizuje (deadline o 1 dzień wcześniej)

### Scenariusz 3.3 — Stary plan ze szpitala (import danych z notatki córki)

**Cel:** Pierwsza konfiguracja z pomocą zdalną.

**Kontekst:** Córka pani Krystyny przygotowała listę leków w notatniku Google Docs i wyeksportowała do JSON-a. Wysłała mamie SMS-em link do pliku.

**Przebieg:**
1. Pani Krystyna otwiera link na tablecie, plik się ściąga
2. W Pillboxie klika „Wczytaj plik" → wybiera pobrany JSON
3. Plan się ładuje — 6 leków, dawki, ilości tabletek
4. Pani Krystyna widzi gotowy plan, może zacząć korzystać

---

## To, czego aplikacja świadomie NIE robi

- Nie przypomina o porze wzięcia tabletki
- Nie śledzi czy pacjent wziął dawkę
- Nie ostrzega o interakcjach lekowych
- Nie sugeruje zmian dawkowania
- Nie zamawia leków
- Nie integruje się z e-receptą / IKP
- Nie pokazuje reklam, nie zbiera analityki

**Pillbox liczy logistykę. Resztę zostawiamy lekarzowi i pacjentowi.**
