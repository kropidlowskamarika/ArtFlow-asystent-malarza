# ArtFlow — Design System

> **Wersja:** 1.0  
> **Status:** propozycja systemu projektowego dla planowanego MVP; nie opisuje istniejącego interfejsu.  
> **Zasada nadrzędna:** interfejs ma porządkować pracę malarza i prezentować jego dzieła, a nie konkurować z nimi.

## 1. Cel i zgodność z produktem

ArtFlow to responsywna aplikacja SaaS dla niezależnych malarzy tradycyjnych, którzy przyjmują zamówienia na obrazy. Klient kontaktuje się z malarzem **poza ArtFlow**; malarz samodzielnie dodaje klienta i zapisuje zamówienie. Produkt pomaga uporządkować dane, ustalenia, cenę, termin, status oraz materiały referencyjne.

System projektowy wspiera główne zadanie użytkownika: szybko dodać zamówienie, odnaleźć jego szczegóły i kontrolować realizację. Zakłada ograniczoną znajomość narzędzi cyfrowych i małego wykonawcę, który powinien móc wdrożyć go bez tworzenia rozbudowanej biblioteki UI.

**Zakres widoków MVP:** landing page, rejestracja/logowanie, dashboard, lista i karta zamówienia, formularz zamówienia, lista i karta klienta, subskrypcja oraz ustawienia konta. **Poza zakresem:** portal klienta, komunikator, integracje społecznościowe, natywna aplikacja mobilna, funkcje AI i rozbudowana analityka.

**Konwencja:** wartości w tym dokumencie są specyfikacją projektową. Kontrast został obliczony dla par wskazanych w tabelach i kodzie; zgodność całego produktu z WCAG 2.2 AA wymaga sprawdzenia gotowego interfejsu, treści, klawiatury i czytników ekranu.

## 2. Visual Identity — identyfikacja wizualna

### Charakter i atmosfera

- **Charakter:** spokojny, uważny, rzemieślniczy, uporządkowany i profesjonalny.
- **Atmosfera:** jasna pracownia połączona z czytelnym narzędziem do prowadzenia działalności; bez „kreatywnego chaosu”.
- **Wartości:** kontrola bez biurokracji, zaufanie, dbałość o szczegół, szacunek dla pracy twórczej i prywatności materiałów.
- **Styl UI:** ciepła, neutralna powierzchnia; głęboka zieleń jako kolor działania; terakota wyłącznie jako oszczędny akcent; dużo oddechu i konsekwentna typografia.
- **Inspiracje:** papier, płótno, pigmenty ziemiste, etykiety archiwalne i porządek katalogu pracowni. To kierunek wizualny, nie imitacja konkretnego produktu ani prac artysty.

### Znak i stosowanie marki

- Wordmark zapisuj jako **ArtFlow**; zachowaj wielkie `A` i `F`. Nie dodawaj sloganów do małych nagłówków aplikacji.
- Proponowany znak pomocniczy: prosty, autorski monogram `A` z jedną płynną linią przypominającą pociągnięcie pędzla. Zachowaj czytelność w 24 × 24 px; nie używaj tekstury farby jako tła nawigacji.
- Wordmark w aplikacji używa `Lato 700`; w materiałach promocyjnych można wyróżnić słowo „Art” krojem Lora, ale nie rozdzielaj nazwy w formularzach ani nawigacji.
- Kolor znaku na jasnym tle: `brand.primary`. W wersji jednobarwnej używaj `text.primary`. Nie używaj terakoty ani ochry jako jedynego koloru logotypu na białym tle bez sprawdzenia kontrastu.
- Zachowuj pole ochronne co najmniej wysokości dużej litery `A`. Nie rozciągaj, nie obracaj, nie nakładaj na zdjęcia o nieprzewidywalnym kontraście i nie dodawaj cieni.
- Interfejs po zalogowaniu pozostaje neutralny. Kolorowe obrazy użytkownika są głównym akcentem wizualnym.

## 3. Color Palette — paleta kolorów

Kolory statusów i podstawowych tekstów dobieraj z uwzględnieniem kontrastu tekst/tło. Podane kontrasty są stosunkiem WCAG dla wskazanej pary; nie oznaczają automatycznie zgodności dowolnego użycia tokena.

### Kolory marki i neutralne

| Nazwa | Token CSS | HEX | RGB | Przeznaczenie i przykład |
|---|---|---:|---:|---|
| Zieleń pracowni | `--color-brand-primary` | `#285D52` | `40, 93, 82` | Główne CTA, aktywna nawigacja, linki na jasnym tle; kontrast z bielą `7.56:1`. |
| Zieleń hover | `--color-brand-primary-hover` | `#214B43` | `33, 75, 67` | Hover/pressed primary; kontrast z bielą `9.76:1`. |
| Zieleń jasna | `--color-brand-tint` | `#E8F2EF` | `232, 242, 239` | Delikatne wyróżnienie wybranego obszaru; nie stosuj jako tekstu. |
| Terakota | `--color-brand-accent` | `#A9513B` | `169, 81, 59` | Nieliczne akcenty promocyjne i dekoracyjne; biały tekst na tym kolorze `5.35:1`. |
| Ochra | `--color-brand-secondary` | `#B58A52` | `181, 138, 82` | Małe akcenty ilustracyjne, znaczniki dekoracyjne; nie dla tekstu ani statusów. |
| Atrament | `--color-text-primary` | `#242822` | `36, 40, 34` | Nagłówki, treść, etykiety; kontrast na bieli `14.98:1`. |
| Grafit | `--color-text-secondary` | `#545B55` | `84, 91, 85` | Tekst pomocniczy, opisy, metadane; kontrast na bieli `6.99:1`. |
| Szary tekstu | `--color-text-muted` | `#5C655F` | `92, 101, 95` | Drugorzędne informacje i placeholdery wyłącznie pomocnicze; kontrast na bieli `6.03:1`. |
| Obramowanie mocne | `--color-border-strong` | `#89928B` | `137, 146, 139` | Obramowanie wymagające większej widoczności; na bieli kontrast `3.14:1`. |
| Obramowanie | `--color-border` | `#D7DCD7` | `215, 220, 215` | Separatory i obramowania przy widocznym labelu; samo ma niski kontrast, nie może być jedyną wskazówką pola. |
| Neutral 200 | `--color-neutral-200` | `#E7E8E3` | `231, 232, 227` | Wewnętrzne separatory, stan disabled jako tło. |
| Neutral 100 | `--color-neutral-100` | `#F1EEE7` | `241, 238, 231` | Powierzchnie pomocnicze i sekcje. |
| Tło aplikacji | `--color-bg-canvas` | `#F7F5F0` | `247, 245, 240` | Główne tło zalogowanej części aplikacji. |
| Powierzchnia | `--color-bg-surface` | `#FFFFFF` | `255, 255, 255` | Karty, formularze i modale. |
| Powierzchnia subtelna | `--color-bg-subtle` | `#F1EEE7` | `241, 238, 231` | Tło filtrów, sekcji i obszarów nieinteraktywnych. |
| Fokus | `--color-focus` | `#205EA8` | `32, 94, 168` | Obramowanie/ring fokus; kontrast na bieli `6.51:1`. |

### Komunikaty i statusy

| Rodzina | Token tekstu | HEX / RGB tekstu | Token tła | HEX / RGB tła | Kontrast | Użycie |
|---|---|---|---|---|---:|---|
| Success | `--color-success-text` | `#176B45` / `23, 107, 69` | `--color-success-bg` | `#E7F4EC` / `231, 244, 236` | `5.75:1` | Zapisano, zakończone; z ikoną i tekstem. |
| Warning | `--color-warning-text` | `#7A4A08` / `122, 74, 8` | `--color-warning-bg` | `#FFF2D6` / `255, 242, 214` | `6.73:1` | Zbliżający się termin, uwaga; nie sygnalizuj błędu krytycznego. |
| Error | `--color-error-text` | `#A12B24` / `161, 43, 36` | `--color-error-bg` | `#FDEBE9` / `253, 235, 233` | `6.32:1` | Błąd pola, operacji lub usuwania. |
| Information | `--color-info-text` | `#1F4F82` / `31, 79, 130` | `--color-info-bg` | `#EAF2FA` / `234, 242, 250` | `7.43:1` | Informacja neutralna, np. wskazówka formularza. |
| Gotowe do odbioru | `--color-status-ready-text` | `#5B3F8C` / `91, 63, 140` | `--color-status-ready-bg` | `#F1ECF8` / `241, 236, 248` | `7.14:1` | Odmienny etap realizacji; etykieta i ikona. |
| Anulowane | `--color-status-cancelled-text` | `#4B534D` / `75, 83, 77` | `--color-status-cancelled-bg` | `#ECEFEA` / `236, 239, 234` | `6.85:1` | Status końcowy; tekst „Anulowane”, nie sam szary kolor. |

**Reguły użycia:** kolor tekstu podstawowego i pomocniczego zawsze spełnia minimum `4.5:1` na tle; duży tekst (`≥24 px` regularny lub `≥18.66 px` bold) minimum `3:1`. Granica/ikona kontrolki lub wskaźnik stanu, jeśli jest niezbędny do rozpoznania, powinien osiągać `3:1` względem sąsiedniego koloru. Nie umieszczaj tekstu na zdjęciu bez jednolitej nakładki i sprawdzonego kontrastu. Disabled nie może ukrywać informacji o tym, dlaczego akcja jest niedostępna.

## 4. Typography — typografia

| Rola | Krój | Licencja / zakres |
|---|---|---|
| Podstawowy UI | **Lato**: `400`, `500`, `600`, `700` | SIL Open Font License 1.1; szerokie wsparcie języków łacińskich. |
| Akcent nagłówków marketingowych | **Lora**: `500`, `600`, `700` | SIL Open Font License 1.1; obsługuje ekranowe nagłówki i polskie znaki w wariancie Latin Extended. Używaj oszczędnie. |
| Zastępczy UI | `Arial, "Helvetica Neue", sans-serif` | Dostępne systemowo. |
| Zastępczy akcent | `Georgia, "Times New Roman", serif` | Dostępne systemowo. |

**Rekomendacja wdrożeniowa:** pobierz statyczne lub variable pliki WOFF2 z oficjalnych repozytoriów Google Fonts/Lato, dołącz właściwe pliki `OFL.txt` i hostuj je lokalnie. Ogranicz zestaw znaków do Latin + Latin Extended, po czym zweryfikuj `ą ć ę ł ń ó ś ź ż` w każdym używanym kroju. Nie ładuj fontów z zewnętrznego CDN w runtime bez decyzji o prywatności i wydajności.

| Styl | Rozmiar / wysokość linii | Waga | Tracking | Zastosowanie |
|---|---:|---:|---:|---|
| H1 | `32 / 40 px` (mobile `28 / 36`) | 700, Lato | `-0.02em` | Tytuł widoku; jeden na stronę. |
| H2 | `24 / 32 px` | 700, Lato | `-0.01em` | Nagłówek sekcji. |
| H3 | `20 / 28 px` | 700, Lato | `-0.01em` | Tytuł karty/obszaru. |
| H4 | `18 / 26 px` | 700, Lato | `0` | Podsekcja, modal. |
| H5 | `16 / 24 px` | 700, Lato | `0` | Nagłówek małego komponentu. |
| H6 | `14 / 20 px` | 700, Lato | `0.01em` | Podtytuł/sekcja małej skali. |
| Body | `16 / 24 px` | 400, Lato | `0` | Tekst podstawowy. |
| Body small | `14 / 20 px` | 400, Lato | `0` | Tabela, opis drugorzędny. |
| Caption | `12 / 16 px` | 400–600, Lato | `0.01em` | Metadane; nie stosuj do ważnych instrukcji. |
| Label | `14 / 20 px` | 600, Lato | `0` | Zawsze widoczna etykieta formularza. |
| Button | `14 / 20 px` | 700, Lato | `0.01em` | Etykieta akcji. |
| Marketing H1 | `48 / 56 px`, mobile `36 / 44` | 600, Lora | `-0.02em` | Hero landing page; nie w panelu aplikacji. |

Nie używaj więcej niż dwóch rodzin fontów, nie ustawiaj akapitów ciągłych kursywą ani wersalikami. Długość wiersza treści: `45–80` znaków, preferowane `65–75`. Nie obniżaj tekstu pomocniczego poniżej 12 px; najważniejsze instrukcje i błędy mają minimum 14 px.

## 5. Spacing System — odstępy

Bazą jest skala 4 px. Stosuj tokeny dla paddingu, marginesu i gap; unikaj arbitralnych wartości pośrednich.

| Token | Wartość | Typowe zastosowanie |
|---|---:|---|
| `--space-0` | `0 px` | Reset/ciasne układy. |
| `--space-1` | `4 px` | Ikona–tekst, mały detal. |
| `--space-2` | `8 px` | Elementy w jednej grupie, label–hint. |
| `--space-3` | `12 px` | Mały gap, zawartość badge. |
| `--space-4` | `16 px` | Standardowy odstęp i padding kontrolki. |
| `--space-5` | `20 px` | Odstęp wewnątrz karty. |
| `--space-6` | `24 px` | Odstęp między komponentami. |
| `--space-8` | `32 px` | Odstęp sekcji/karty. |
| `--space-10` | `40 px` | Duży odstęp sekcji. |
| `--space-12` | `48 px` | Przerwa między głównymi obszarami. |
| `--space-16` | `64 px` | Pionowy rytm landing page. |
| `--space-20` | `80 px` | Wyjątkowo duża sekcja marketingowa. |

**Zasady:** label do pola `8 px`; między polami formularza `16–20 px`; pole do kolejnej grupy `24 px`; padding karty `20–24 px`; między sekcjami aplikacji `32 px`; między sekcjami landing page `64–80 px`. W siatce ustaw `gap` zamiast ręcznych marginesów. Unikaj zagnieżdżonych paddingów, które powodują nadmierne spłaszczenie treści na mobile.

## 6. Grid and Layout — siatka i układ

- **Desktop:** 12 kolumn, gutter `24 px`, treść do `1440 px`; nawigacja boczna `248 px`. Główna część ma `padding-inline: 32 px`.
- **Laptop:** 12 kolumn, gutter `20 px`; boczny panel `232–248 px`; treść może rozciągnąć się do szerokości ekranu bez przekraczania 1440 px.
- **Tablet:** 8 kolumn, gutter `16–20 px`; nawigacja zwinięta do raila `72 px` lub schowana w panelu.
- **Mobile:** 4 kolumny, gutter `16 px`, margines zewnętrzny `16 px`; jedna kolumna treści; bez stałego sidebaru.
- **Content:** formularz standardowy `max-width: 720 px`; karta szczegółowa `max-width: 960 px`; szerokie listy mogą wykorzystać cały obszar roboczy.
- **Dashboard:** pasek tytułu i głównej akcji u góry; pod nim krótkie podsumowanie liczbowe i lista najważniejszych aktywnych zamówień/terminów. Na mobile układaj bloki pionowo. Nie dodawaj wykresów analitycznych poza MVP.
- **Formularze:** jedna kolumna domyślnie. Dwie kolumny wyłącznie dla krótkich, logicznie powiązanych pól (np. imię/nazwisko lub technika/wymiary); opis i dodatkowe ustalenia na pełną szerokość.
- **Karty zamówień:** desktop 2–3 kolumny tylko dla kart z krótką treścią; listy z wieloma polami pozostają tabelą/listą. Mobile jedna kolumna.
- **Sidebar:** logo i nawigacja główna; akcje konta/subskrypcji na dole. Ikona zawsze z etykietą, gdy sidebar rozwinięty.
- Używaj wyrównania do lewej, spójnego rytmu i ogranicz liczbę równocześnie widocznych akcji. Główna akcja widoku ma jeden styl `Primary`.

## 7. Responsive Design — breakpointy

Breakpointy są punktami zmiany układu, nie docelowymi urządzeniami.

| Nazwa | Szerokość viewportu | Układ |
|---|---:|---|
| `sm` | `640 px` | Większy mobile; formularz może przejść na 2 kolumny dla pól krótkich. |
| `md` | `768 px` | Tablet; 8 kolumn, nawigacja jako rail lub drawer. |
| `lg` | `1024 px` | Desktop; sidebar rozwinięty, 12 kolumn, widoczne tabele. |
| `xl` | `1280 px` | Desktop szeroki; max-width treści, większy gutter. |
| `2xl` | `1440 px` | Główna treść przestaje rosnąć, puste marginesy rosną na zewnątrz. |

- Poniżej `768 px`: górny pasek z przyciskiem menu, nawigacja w dostępnym drawerze; CTA nie może znikać.
- Poniżej `640 px`: tabele zamówień i klientów przekształć w karty z nazwanymi polami albo zapewnij osobny widok listy; nie wymagaj poziomego przewijania do odczytu kluczowych danych.
- Filtry mobilne otwieraj w panelu/drawerze z widocznym przyciskiem „Zastosuj” i „Wyczyść”; aktywne filtry pokazuj jako usuwalne chipy.
- Formularze na mobile: pojedyncza kolumna, kontrolki na pełną szerokość, przyciski akcji w kolejności logicznej; sticky footer wyłącznie gdy nie zasłania pola ani fokusu.
- Obszary dotykowe celuj w `44 × 44 px`; minimum WCAG 2.2 AA `24 × 24 CSS px` z wyjątkami kryterium 2.5.8.
- Nie ukrywaj istotnych informacji przy zwężaniu; skracaj dekorację, nie treść ani etykiety.

## 8. Border Radius — zaokrąglenia

| Token | Wartość | Zastosowanie |
|---|---:|---|
| `--radius-xs` | `4 px` | Mały znacznik, element w tabeli. |
| `--radius-sm` | `6 px` | Badge i małe kontrolki. |
| `--radius-md` | `8 px` | Inputy, selecty, przyciski, menu. |
| `--radius-lg` | `12 px` | Karty i panele. |
| `--radius-xl` | `16 px` | Modal, większa karta promocyjna. |
| `--radius-pill` | `999 px` | Status badge, chip, avatar. |

Przyciski, pola, dropdowny i nawigacja używają `md`; karty używają `lg`; modal `xl`. Nie mieszaj wielu promieni w jednym komponencie i nie stosuj „pigułki” do wszystkich kart.

## 9. Shadows and Elevation — cienie i warstwy

```css
--shadow-0: none;
--shadow-1: 0 1px 2px rgb(36 40 34 / 6%);
--shadow-2: 0 4px 12px rgb(36 40 34 / 8%);
--shadow-3: 0 12px 32px rgb(36 40 34 / 14%);
--shadow-focus: 0 0 0 3px rgb(32 94 168 / 28%);
```

- Poziom 0: tło i sekcje — bez cienia, rozróżnienie powierzchni kolorem.
- Poziom 1: karta lub dropdown — `shadow-1`, zwykle wraz z obramowaniem.
- Poziom 2: menu, popover i element aktywny — `shadow-2`.
- Poziom 3: modal — `shadow-3` i backdrop `rgb(36 40 34 / 40%)`.
- Fokus jest odrębnym ringiem, nie cieniem dekoracyjnym.
- Nie podnoś każdej karty cieniem; granice i hierarchia typografii powinny wystarczyć.

## 10. Iconography — ikonografia

- **Biblioteka:** Lucide React (`lucide-react`) — spójna z React/Next.js, otwarta licencja ISC. Używaj komponentów z biblioteki, nie emoji ani własnych mieszanek ikon.
- Styl liniowy, `strokeWidth={1.75}` (zakres dopuszczalny `1.5–2`), rozmiar `20 px` w nawigacji/kontrolkach, `16 px` w badge, `24 px` w pustym stanie.
- Kolor domyślny dziedziczony z tekstu; nie koloruj ikony samodzielnie, jeśli nie niesie semantycznego statusu.
- Ikona dekoracyjna ukryta przed czytnikiem (`aria-hidden="true"`); ikona bez tekstu musi mieć dostępną nazwę i pole klikalne minimum 44 × 44 px.

| Funkcja | Ikona Lucide |
|---|---|
| Dashboard | `LayoutDashboard` |
| Zamówienia | `ClipboardList` |
| Klienci | `UsersRound` |
| Termin | `CalendarDays` |
| Cena | `Wallet` |
| Zdjęcia | `Image` |
| Wyszukiwanie | `Search` |
| Filtry | `SlidersHorizontal` |
| Dodaj | `Plus` |
| Edycja | `Pencil` |
| Archiwum | `Archive` |
| Ustawienia | `Settings2` |
| Subskrypcja | `CreditCard` |
| Sukces/błąd/info | `CircleCheck`, `CircleAlert`, `Info` |

## 11. UI Components — specyfikacja komponentów

Wymiary są wysokościami kontrolki, chyba że podano inaczej. Wszystkie interaktywne komponenty powinny być dostępne z klawiatury, mieć widoczny focus i etykietę dostępną dla technologii asystujących.

| Komponent | Przeznaczenie, wygląd i wymiary | Warianty i zasady |
|---|---|---|
| Button | `40 px` standard, `48 px` duży, `32 px` kompaktowy; padding inline `16 px`; radius `8 px`; tekst 14/20 bold. | Primary: zieleń/biały tekst; Secondary: białe tło, zielony tekst, border; Tertiary: transparentny tekstowy; Destructive: error. Ikona przed tekstem. Loading zachowuje szerokość i nazwę akcji. |
| Text input / textarea | Input `44 px`, textarea minimum `96 px`, tło białe, border neutralny, label powyżej. | Default, error, disabled; hint i error poniżej. Widoczny label nie może być zastąpiony placeholderem. |
| Select / combobox | `44 px`, natywne zachowanie lub dostępny select z biblioteką UI. | Wybór klienta/statusu; wyszukiwany select tylko jeśli liczba opcji to uzasadnia. |
| Checkbox | Pole `20 × 20 px`, hit area min. `44 × 44 px`. | Zaznaczenie czytelne kształtem/ikoną, nie wyłącznie kolorem. Etykieta klikalna. |
| Radio | Wizualnie `20 px`, hit area min. `44 × 44 px`. | Dla dokładnie jednego wyboru z małego zestawu; pogrupowane w `fieldset` z legendą. |
| Switch | Tor `40 × 24 px`, suwak `20 px`. | Tylko dla ustawienia on/off, którego skutek jest natychmiastowy; etykieta opisuje stan. |
| Date picker | Input `44 px`, kalendarz z nawigacją klawiaturą i nazwami dni. | Użyj natywnego pola daty jeśli zapewnia odpowiednie wsparcie; format w UI `DD.MM.RRRR`, waliduj datę. |
| Search | Input `44 px`, ikona lupy, opcjonalne czyszczenie. | Etykieta dostępna; debounce nie może opóźniać czytnika ekranu. Pokazuj liczbę wyników/empty state. |
| Filter / chip | Chip `32–36 px`, target usunięcia min. `24 px` z odstępem. | Aktywne filtry mają etykietę i przycisk usunięcia; „Wyczyść filtry” jest dostępne. |
| Card | Padding `20–24 px`, border `1 px`, radius `12 px`, bez cienia lub shadow-1. | Tylko cała karta klikalna, gdy ma jednoznaczne działanie; inaczej osobne linki/przyciski. |
| Table | Wiersz minimum `52 px`, nagłówek 14/20 semibold, padding komórki `12–16 px`. | Sortowalne nagłówki jako przyciski z kierunkiem sortowania; etykiety statusów; mobile konwertuje na kartę/listę. |
| Top bar | Wysokość `64 px` desktop, `56 px` mobile. | Breadcrumb/tytuł, podstawowa akcja i menu konta. Nie powtarza całego sidebara. |
| Sidebar | `248 px` rozwinięty, `72 px` rail, pełny drawer mobile. | Aktywna pozycja ma ikonę + etykietę + kształt/znacznik; na mobile fokus pozostaje w otwartym dialogu. |
| Tabs | Wysokość `44 px`; aktywny underline/zmiana wagi fontu. | Tylko przełączanie paneli tej samej hierarchii; poprawne role ARIA i obsługa klawiszy strzałek. |
| Modal / dialog | Szerokość `min(560 px, calc(100vw - 32px))`, padding `24 px`, radius `16 px`. | Tylko decyzja lub krótki formularz; tytuł, opis, akcja, zamknięcie. Focus trap, Escape, przywrócenie fokusu; dłuższe formularze jako strona. |
| Alert / inline message | Pełna szerokość sekcji, padding `12–16 px`, ikona + tekst + opcjonalne działanie. | Success/info/warning/error; komunikat opisuje zdarzenie i następny krok. Błąd formularza inline oraz podsumowanie przy wielu błędach. |
| Toast | Maks. szerokość `420 px`, minimum 48 px, pozycja nie zasłaniająca akcji. | Sukces/neutral; automatyczne znikanie po 5–8 s, błąd nie znika automatycznie. Dostępny `aria-live="polite"`. |
| Status badge | Wysokość `24–28 px`, padding `8 px`, radius pill, 12–14 px medium/bold. | Kolor + tekst + opcjonalna ikona. Nie używaj samej kropki bez nazwy statusu. |
| Image upload | Obszar min. `120 px`, border dashed, ikona, opis formatu/limitu i przycisk wyboru. | Stany empty/uploading/success/error; alternatywnie drag-and-drop, ale zawsze dostępny przycisk. Pokaż nazwę, rozmiar i usuwanie pliku. |
| Progress | Pasek `8 px` z nazwą i wartością procentową. | Tylko przy zadaniu o rzeczywistym postępie, np. upload; `role="progressbar"` i opis tekstowy. |
| Skeleton / loading | Powierzchnia neutralna z subtelnym shimmerem lub pulsowaniem. | Zachowuje docelowy kształt layoutu, zapobiega skokom treści; reduced motion wyłącza animację. |
| Empty state | Ikona/mała ilustracja, H3, krótki opis i jedno CTA. | Rozróżnij „brak danych”, „brak wyników” i „błąd ładowania”. CTA: np. „Dodaj pierwsze zamówienie”. Nie używaj niepowiązanych zdjęć stockowych. |

## 12. Component States — stany komponentów

| Stan | Wskazówka wizualna | Zachowanie |
|---|---|---|
| Default | Kolor, border i typografia z wariantu komponentu. | Akcja dostępna; tekst i etykieta zawsze widoczne. |
| Hover | Lekkie przyciemnienie tła lub borderu; bez zmiany rozmiaru. | Tylko urządzenia z kursorem; nie jedyny sposób przekazania informacji. |
| Focus | Ring `0 0 0 3px` `--color-focus` o odpowiednim kontraście, odstęp 2 px. | Widoczny dla klawiatury (`:focus-visible`); nie usuwaj outline bez równoważnego wskaźnika. |
| Active / pressed | Primary `--color-brand-primary-hover`; subtelne wypełnienie dla pozostałych. | Bez przesunięcia layoutu i bez samej zmiany cienia. |
| Selected | Wypełnienie `brand.tint`/border `brand.primary`, plus check/underline/etykieta. | Stan wybrany semantycznie odzwierciedlony (`aria-selected`, `checked`). |
| Disabled | Tło `neutral-100`, tekst `text-muted`, brak interakcji. | Nie polegaj wyłącznie na kolorze; zapewnij widoczne uzasadnienie, jeśli użytkownik nie może wykonać akcji. |
| Loading | Spinner lub skeleton, tekst akcji „Zapisywanie…”, przycisk zabezpieczony przed wielokrotnym submit. | Zachowaj szerokość i położenie; ogłoś zmianę stanu bez przejmowania fokusu. |
| Error | `error-text`, tło/border error, ikona i precyzyjny opis. | Błąd przypięty do pola; fokus przechodzi do pierwszego błędnego pola lub podsumowania po submit. |
| Success | Ikona/komunikat success, nie wyłącznie zielona ramka. | Potwierdź zapis i zachowaj kontekst użytkownika. |

## 13. Order Status System — statusy zamówień

Nazwy i kolejność odpowiadają MVP Scoping. Zawsze pokazuj pełną etykietę; kolor jest dodatkowym kodem, nie jedyną informacją.

| Status | Token tła / tekstu | Etykieta widoczna | Ikona | Zasady |
|---|---|---|---|---|
| Nowe | `--color-info-bg` / `--color-info-text` | **Nowe** | `Sparkles` | Nowo zarejestrowane zamówienie; na listach obok tytułu lub klienta. |
| Oczekujące na realizację | `--color-warning-bg` / `--color-warning-text` | **Oczekujące** | `Clock3` | Ustalenia zapisane, praca jeszcze się nie rozpoczęła. |
| W trakcie realizacji | `--color-brand-tint` / `--color-brand-primary` | **W realizacji** | `Paintbrush` | Praca rozpoczęta; standardowy status aktywny. |
| Gotowe do odbioru | `--color-status-ready-bg` / `--color-status-ready-text` | **Gotowe do odbioru** | `PackageCheck` | Obraz ukończony, czeka na przekazanie. |
| Zakończone | `--color-success-bg` / `--color-success-text` | **Zakończone** | `CircleCheck` | Przekazane klientowi; status końcowy. |
| Anulowane | `--color-status-cancelled-bg` / `--color-status-cancelled-text` | **Anulowane** | `CircleX` | Status końcowy; neutralny, nie success. |

W ciasnej tabeli można użyć krótszej etykiety „Oczekujące” i opisać pełne znaczenie w karcie zamówienia. Termin przeterminowany to osobny komunikat ostrzegawczy oparty o datę, a nie kolejny status realizacji. Statusy zmienia malarz ręcznie; UI potwierdza zmianę, a przy błędzie zachowuje poprzednią wartość.

## 14. Imagery — materiały wizualne

- Landing page może zawierać jedno autentyczne, spokojnie skadrowane zdjęcie pracowni lub fragmentu obrazu. Interfejs po zalogowaniu korzysta przede wszystkim ze zdjęć referencyjnych dodanych do zamówienia, nie z dekoracyjnych stocków.
- Miniatura zamówienia: ramka `4:3` lub `1:1`, neutralne tło `--color-bg-subtle`. Domyślnie `object-fit: contain`, by nie ucinać istotnego fragmentu referencji. Kadrowanie jest akcją użytkownika, nie domyślnym przetworzeniem.
- Galeria: siatka 2–4 kolumn w zależności od szerokości; mobile 2 kolumny lub przewijana lista miniatur z widoczną nazwą pliku. Kliknięcie otwiera powiększony podgląd w dostępnym dialogu.
- Podgląd pełnego rozmiaru nie zmienia oryginału; utrzymuje proporcje, ma kontrolki zamknięcia i dostęp klawiaturą. Nie dodawaj tekstu interfejsu na dzieło.
- Placeholder ma neutralną powierzchnię, ikonę `Image` i etykietę „Brak zdjęcia referencyjnego”. Nie udawaj rzeczywistej pracy artystycznej.
- Tekst alternatywny odzwierciedla cel obrazu: dla materiału referencyjnego użytkownik może podać opis; miniatura powtórzona przy tej samej informacji może mieć pusty alt. Ikony dekoracyjne mają pusty alt/`aria-hidden`.
- Przed uploadem jasno pokaż ograniczenia formatu i rozmiaru. Nie twórz funkcji rozpoznawania obrazu ani generowania grafiki w MVP.

## 15. Motion Design — animacje

| Token | Czas | Zastosowanie |
|---|---:|---|
| `--motion-fast` | `120 ms` | Hover, focus i zmiana koloru. |
| `--motion-base` | `180 ms` | Otwieranie dropdownu, tabów, panelu. |
| `--motion-slow` | `240 ms` | Modal/drawer, tylko jeśli pomaga zrozumieć zmianę. |
| `--ease-standard` | `cubic-bezier(0.2, 0, 0, 1)` | Wspólny easing. |

Animuj `opacity`, kolor i transformację o małej amplitudzie. Nie animuj dekoracyjnie obrazów ani każdego odświeżenia. Toast wsuwa się krótko, ale nie przesuwa layoutu. Loading używa skeletonu lub prostego indeterminate progress.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

## 16. Accessibility — WCAG 2.2 AA

- **Kontrast:** tekst zwykły minimum `4.5:1`, duży `3:1`; granice kontrolek i grafiki niezbędne do rozpoznania minimum `3:1`. Statusy zawsze mają tekst/ikonę.
- **Klawiatura:** wszystkie funkcje obsługiwane z klawiatury; kolejność Tab odpowiada kolejności wizualnej; brak pułapek poza świadomie modalnym dialogiem; Escape zamyka dialog, a fokus wraca do wyzwalacza.
- **Fokus:** widoczny ring minimum 2 px z offsetem; fokus nie jest zasłaniany przez sticky header/footer; testuj WCAG 2.2 Focus Not Obscured.
- **Obszary kliknięcia:** minimum AA `24 × 24 CSS px` lub spełniony wyjątek kryterium 2.5.8; standard produktu celuje w `44 × 44 px` dla częstych akcji i dotyku.
- **Formularze:** widoczne label, instrukcja przed błędem, błąd tekstowy skojarzony przez `aria-describedby`, `aria-invalid="true"`; nie komunikuj błędu tylko czerwonym obramowaniem.
- **Semantyka:** nagłówki w logicznej kolejności, landmarki `header/nav/main/footer`, przyciski do akcji, linki do nawigacji, `fieldset/legend` dla grup.
- **Czytniki ekranu:** nazwy ikonowych przycisków; statusy i wyniki asynchroniczne ogłaszane przez właściwy `aria-live`; nie umieszczaj całej karty w jednym nieczytelnym linku.
- **Powiększenie i reflow:** treść pozostaje użyteczna przy powiększeniu 200%; dla szerokości 320 CSS px unikaj poziomego przewijania strony (z wyjątkiem treści, która wymaga dwuwymiarowego układu, np. tabela z odpowiednim alternatywnym widokiem).
- **Formularze mobilne:** natywne typy inputów, czytelne błędy, zachowany fokus przy klawiaturze ekranowej; nic istotnego nie może być ukryte za sticky CTA.
- **Testy:** kontrast automatycznie i ręcznie; pełny przepływ klawiaturą; VoiceOver/NVDA w krytycznych formularzach; zoom/reflow; reduced motion. Deklaruj WCAG AA dopiero po audycie implementacji.

## 17. Design Tokens — CSS

Poniższy zestaw jest źródłem prawdy dla UI. Nowy widok powinien używać tokenów semantycznych zamiast wpisywać kolory, odstępy i promienie bezpośrednio w komponentach.

```css
:root {
  /* Brand */
  --color-brand-primary: #285d52;
  --color-brand-primary-hover: #214b43;
  --color-brand-tint: #e8f2ef;
  --color-brand-accent: #a9513b;
  --color-brand-secondary: #b58a52;

  /* Text, surfaces, borders */
  --color-text-primary: #242822;
  --color-text-secondary: #545b55;
  --color-text-muted: #5c655f;
  --color-bg-canvas: #f7f5f0;
  --color-bg-surface: #ffffff;
  --color-bg-subtle: #f1eee7;
  --color-neutral-200: #e7e8e3;
  --color-border: #d7dcd7;
  --color-border-strong: #89928b;
  --color-focus: #205ea8;

  /* Feedback */
  --color-success-text: #176b45;
  --color-success-bg: #e7f4ec;
  --color-warning-text: #7a4a08;
  --color-warning-bg: #fff2d6;
  --color-error-text: #a12b24;
  --color-error-bg: #fdebe9;
  --color-info-text: #1f4f82;
  --color-info-bg: #eaf2fa;
  --color-status-ready-text: #5b3f8c;
  --color-status-ready-bg: #f1ecf8;
  --color-status-cancelled-text: #4b534d;
  --color-status-cancelled-bg: #ecefea;

  /* Typography */
  --font-sans: "Lato", Arial, "Helvetica Neue", sans-serif;
  --font-serif: "Lora", Georgia, "Times New Roman", serif;
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;
  --text-3xl: 2rem;
  --text-display: 3rem;
  --leading-tight: 1.25;
  --leading-normal: 1.5;

  /* Spacing: 4px base */
  --space-0: 0;
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-5: 1.25rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-10: 2.5rem;
  --space-12: 3rem;
  --space-16: 4rem;
  --space-20: 5rem;

  /* Shape, border, elevation */
  --radius-xs: 0.25rem;
  --radius-sm: 0.375rem;
  --radius-md: 0.5rem;
  --radius-lg: 0.75rem;
  --radius-xl: 1rem;
  --radius-pill: 999px;
  --border-width: 1px;
  --shadow-0: none;
  --shadow-1: 0 1px 2px rgb(36 40 34 / 6%);
  --shadow-2: 0 4px 12px rgb(36 40 34 / 8%);
  --shadow-3: 0 12px 32px rgb(36 40 34 / 14%);
  --shadow-focus: 0 0 0 3px rgb(32 94 168 / 28%);

  /* Motion */
  --motion-fast: 120ms;
  --motion-base: 180ms;
  --motion-slow: 240ms;
  --ease-standard: cubic-bezier(0.2, 0, 0, 1);
}
```

Breakpointy (Tailwind `screens` lub media queries): `sm: 640px`, `md: 768px`, `lg: 1024px`, `xl: 1280px`, `2xl: 1440px`. Zachowaj ten sam zestaw nazw i wartości w konfiguracji stylowania.

### Tokeny komponentów (mapowanie semantyczne)

| Token semantyczny | Wartość / mapowanie |
|---|---|
| `--button-primary-bg` | `var(--color-brand-primary)` |
| `--button-primary-bg-hover` | `var(--color-brand-primary-hover)` |
| `--button-primary-text` | `var(--color-bg-surface)` |
| `--control-bg` | `var(--color-bg-surface)` |
| `--control-border` | `var(--color-border-strong)` dla elementu, którego granica jest konieczna do rozpoznania |
| `--control-text` | `var(--color-text-primary)` |
| `--control-placeholder` | `var(--color-text-muted)` |
| `--control-focus` | `var(--color-focus)` |
| `--card-bg` | `var(--color-bg-surface)` |
| `--card-border` | `var(--color-border)` plus strukturalny label/kontrast |
| `--status-in-progress-bg` | `var(--color-brand-tint)` |
| `--status-in-progress-text` | `var(--color-brand-primary)` |

## 18. Przykładowe widoki

Widoki korzystają z tych samych tokenów i komponentów; nie wprowadzają osobnych palet ani wariantów bez potrzeby.

| Widok | Struktura i hierarchia | Główne komponenty / akcje |
|---|---|---|
| Landing page | Jasne tło, wordmark, krótka nawigacja, hero z obietnicą i jeden obraz/fragment pracowni; poniżej 3 konkretne korzyści, podgląd karty zamówienia, CTA. | `Button Primary`, `Button Tertiary`, `Card`, H1 Lora. CTA „Rozpocznij bezpłatnie”; wyraźnie zaznacz, że klient kontaktuje się z malarzem poza platformą. |
| Rejestracja/logowanie | Jedna karta o szerokości max 440 px, krótka instrukcja, e-mail i hasło; link do resetu/zmiany trybu. | `Text input`, `Button Primary`, `Alert`; bez rozpraszającej nawigacji aplikacji. |
| Dashboard | Sidebar/topbar, tytuł „Dzień dobry”, akcja „Dodaj zamówienie”, krótki rząd podsumowań i lista nadchodzących/aktywnych zamówień. | `Card`, `Status badge`, `Search/filter` jeśli lista tego wymaga, `Empty state`. Bez wykresów analitycznych. |
| Lista zamówień | Tytuł + CTA, search i filtry statusu/terminu, lista tabelaryczna na desktopie, karty na mobile. | `Table`, `Filter chip`, `Status badge`, paginacja tylko jeśli liczba rekordów tego wymaga; dostępny stan braku wyników. |
| Karta zamówienia | Tytuł + status, dane klienta i terminu, opis/technika/wymiary/cena, galerie materiałów, dodatkowe ustalenia. | `Card`, `Status badge`, `Image gallery`, menu edycji; przycisk zmiany statusu jasno nazwany. |
| Dodawanie zamówienia | Prosty formularz z wymaganymi polami na początku; dane nieobowiązkowe zwinięte/niżej, bez rozbudowanych kroków. | `Text input`, `Select`, `Date picker`, `Image upload`, `Button Primary`; label i informacja o polach opcjonalnych. |
| Baza klientów | Search i przycisk „Dodaj klienta”; desktopowa tabela, mobile lista kart; karta klienta pokazuje jego zamówienia. | `Table/Card`, `Search`, modal lub strona formularza; nie dodawaj CRM-owych pól spoza MVP. |
| Subskrypcja | Obecny plan, prosty limit wykorzystania i jeden wybór Starter/Free zgodny z aktualną polityką. | `Card`, progress z wartością tekstową, `Button`; brak ciemnych wzorców upsell. Ceny oznacz jako ofertę wymagającą walidacji. |
| Ustawienia konta | Sekcje: dane profilu, e-mail/hasło, preferencje podstawowe, usunięcie/eksport jeśli wdrożone. | `Text input`, `Button Secondary`, `Button Destructive`, `Alert`; destrukcyjne działanie wymaga potwierdzenia i wyjaśnienia skutku. |

## 19. Implementation Guidelines for AI Agent

### Zasady obowiązkowe

1. Najpierw czytaj ten dokument i używaj istniejących tokenów; nie wpisuj wartości hex, spacing, radius ani shadow bezpośrednio w nowych widokach.
2. Przed tworzeniem nowego komponentu sprawdź, czy istnieje wariant komponentu w bibliotece projektu. Dodawaj wspólny komponent dopiero, gdy zachowanie i wygląd powtarzają się.
3. Komponenty interaktywne mają jawne typy propsów, semantyczny HTML, stany loading/error/disabled i test klawiaturą.
4. Zachowuj nazwy statusów, kolejność i znaczenie z sekcji 13. Kolor nigdy nie jest jedynym nośnikiem statusu.
5. Używaj Lato dla UI i Lora wyłącznie dla marketingowego akcentu; fonty obsługują polskie znaki i są lokalnie hostowane.
6. Wszystkie formularze mają widoczne etykiety, opis wymaganych pól, inline error i informację po zapisie.
7. Każdy nowy widok ma wersję mobile od 320 px, czytelne focus states, prawidłowy reflow i obsługę reduced motion.
8. Obrazy referencyjne domyślnie wyświetlaj bez kadrowania (`object-fit: contain`); nie generuj ani nie modyfikuj dzieł użytkownika.
9. Interfejs nie może zakładać, że klient korzysta z platformy. Malarz dodaje klienta i zamówienie samodzielnie.
10. Utrzymuj zakres MVP. Nie dodawaj czatu, kalendarza, integracji społecznościowych, AI, rozbudowanej analityki ani funkcji Tier 2/3 bez jawnej decyzji produktowej.

### Elementy wymagające decyzji projektowej, nie autonomicznego override

- wartości tokenów i semantyczne znaczenie kolorów;
- kolejność i nazwy statusów, ograniczenia Free/Starter oraz teksty cen;
- wzorce nawigacji, formularze, hierarchia głównej akcji i breakpointy;
- nowe fonty, biblioteki UI/ikon, animacje lub tokeny;
- dostęp do/udostępnianie materiałów klienta;
- funkcje spoza zdefiniowanego MVP.

Jeśli wymaganie nie mieści się w systemie, agent powinien wskazać konflikt i zaproponować najmniejszy wariant zgodny z tokenami zamiast samodzielnie rozszerzać design system.

### Kryteria akceptacji widoku

- Widok używa zdefiniowanych komponentów, tokenów i jednego wyraźnego CTA.
- Teksty nie są ucinane, a puste, loading, success i error states są zaprojektowane.
- Działa od 320 px do szerokiego desktopu bez poziomego przewijania całej strony.
- Obsługa klawiaturą jest kompletna, a focus widoczny i niezasłonięty.
- Kontrast par tekst/tło spełnia wskazane minima; status ma etykietę, nie sam kolor.
- Etykiety formularzy, błędy, nazwy ikonowych przycisków i komunikaty asynchroniczne są dostępne dla czytnika ekranu.
- Powiększenie 200% i `prefers-reduced-motion` nie blokują przepływu.
- Treść i działania są zgodne z zakresem MVP oraz z przepływem „malarz dodaje klienta ręcznie”.

## 20. Uzasadnienie najważniejszych decyzji

- **Ciepły neutral + głęboka zieleń:** daje skojarzenie z pracownią i buduje spokojną hierarchię, a zielony primary ma wysoki kontrast i czytelność dla częstych działań.
- **Terakota/ochra tylko jako akcent:** wnosi kolor pigmentów, ale nie zamienia panelu biznesowego w dekoracyjną galerię ani nie konkuruje z obrazami użytkownika.
- **Lato + ograniczone Lora:** Lato jest czytelne w tabelach i formularzach; Lora wnosi subtelny editorialny ton na stronie marketingowej. Dwie rodziny zachowują prostotę implementacji.
- **Karty i tabele zamiast tablicy kanban:** odpowiadają istniejącemu MVP i nie wprowadzają gestów drag-and-drop ani dodatkowej logiki.
- **Pełne etykiety statusów:** pomagają osobom z różnym doświadczeniem cyfrowym, osobom z zaburzeniami widzenia barw i użytkownikom czytników ekranu.
- **Responsywny web zamiast aplikacji mobilnej:** odpowiada stosowi i scope’owi MVP, zachowując możliwość sprawdzenia zamówienia z telefonu.

## Źródła i licencje

- Dokumenty produktu: [README](README.md), [ICP-Persona](ArtFlow-icp-persona.md), [JTBD](ArtFlow-job-to-be-done.md), [MVP Scoping](ArtFlow-mvp-scoping.md), [Resource Analysis](ArtFlow-resource-analysis.md), [Tech Stack Audit](ArtFlow-tech-stack-audit.md), [User Journey Map](ArtFlow-user-journey-map.md), [C4 Architecture](ArtFlow-architecture-c4.md).
- Lato: [repozytorium źródłowe i licencja OFL](https://github.com/latofonts/lato-source).
- Lora: [Google Fonts](https://fonts.google.com/specimen/Lora) oraz [repozytorium fontów i plik OFL](https://github.com/google/fonts/tree/main/ofl/lora).
- Lucide React: [repozytorium i licencja ISC](https://github.com/lucide-icons/lucide).
- WCAG: [WCAG 2.2 Recommendation](https://www.w3.org/TR/WCAG22/).
