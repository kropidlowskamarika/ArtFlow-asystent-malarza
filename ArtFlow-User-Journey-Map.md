# ArtFlow – analiza User Journey Map

Analizę opracowano na podstawie dokumentu [User Journey Map – SaaS Architect](https://github.com/krzysztofsaja/architekt-biznesu-saas/blob/main/.agents/skills/saas-architect/references/user-journey-map.md) oraz dokumentacji w [repozytorium ArtFlow](https://github.com/kropidlowskamarika/ArtFlow-asystent-malarza/tree/main), uwzględniając wcześniejsze analizy ICP-Persona, Jobs to Be Done, GTM Strategy, Monetization Strategy i MVP Scoping.

## 1. Cel analizy

Celem User Journey Map jest zaprojektowanie ścieżki użytkownika ArtFlow od pierwszego kontaktu z aplikacją, poprzez rejestrację i doświadczenie rzeczywistej wartości produktu, aż do regularnego korzystania z systemu i ewentualnego wykupienia płatnej subskrypcji.

Analiza powinna pozwolić odpowiedzieć na następujące pytania:

- Dlaczego użytkownik zacznie korzystać z ArtFlow?
- Jak szybko aplikacja rozwiąże jego problem?
- W którym momencie użytkownik dostrzeże jej wartość?
- Jakie przeszkody mogą spowodować rezygnację?
- Co sprawi, że użytkownik będzie regularnie wracał?
- W którym momencie będzie skłonny zapłacić za korzystanie z aplikacji?

Najważniejszym założeniem jest ograniczenie czasu i wysiłku potrzebnego do osiągnięcia pierwszego sukcesu.

## 2. Fundamental Principle – podstawowa zasada

Zgodnie z analizowaną metodyką sukces użytkownika zależy od trzech elementów:

| Element | Znaczenie |
|---|---|
| First Touch Value | Natychmiastowe dostrzeżenie wartości produktu. |
| Minimal Friction | Minimalna liczba przeszkód i czynności. |
| Aha Moment | Moment zrozumienia, że produkt rozwiązuje realny problem. |

W przypadku ArtFlow użytkownik nie powinien poświęcać czasu na konfigurację systemu, poznawanie skomplikowanego interfejsu czy przenoszenie całej historii zamówień.

Powinien możliwie szybko uporządkować informacje dotyczące pierwszego rzeczywistego zamówienia.

## 3. Success Metric – definicja sukcesu użytkownika

Głównym sukcesem użytkownika ArtFlow będzie:

> Utworzenie kompletnej karty pierwszego zamówienia w ciągu maksymalnie 5 minut od wejścia na stronę oraz możliwość odnalezienia wszystkich najważniejszych informacji dotyczących tego zamówienia w mniej niż 15 sekund.

| Metryka | Cel |
|---|---:|
| Czas do osiągnięcia pierwszej wartości (TTFV) | Poniżej 5 minut |
| Czas rejestracji | Do 1 minuty |
| Czas dodawania zamówienia wraz z klientem | Poniżej 3 minut |
| Czas odnalezienia informacji | Poniżej 15 sekund |
| Czas sprawdzenia nadchodzących terminów | Poniżej 30 sekund |
| Czas zmiany statusu zamówienia | Poniżej 10 sekund |
| Liczba ekranów potrzebnych do pierwszego sukcesu | Maksymalnie 4 |
| Redukcja czasu poświęcanego na organizację pracy | Minimum 30% |

Wszystkie wartości są celami projektowymi wymagającymi późniejszej walidacji.

## 4. Persona użytkownika

Analiza ścieżki użytkownika będzie opierała się na personie wypracowanej podczas wcześniejszej analizy ICP-Persona.

### Anna – niezależna malarka

*Hipotetyczna persona ArtFlow.*

- Tworzy portrety olejne i akrylowe na zamówienie.
- Samodzielnie zajmuje się obsługą klientów.
- Pozyskuje zamówienia przez Instagram, Facebook i polecenia.
- Jednocześnie realizuje kilka obrazów.
- Posiada podstawowe lub średnie umiejętności technologiczne.

**Główny problem:** informacje dotyczące zamówień Anny są rozproszone pomiędzy wiadomościami, notatkami, kalendarzem i galerią zdjęć.

**Główna motywacja:** Anna chce poświęcać więcej czasu na malowanie, a mniej na obowiązki administracyjne.

**Oczekiwanie wobec ArtFlow:** prosta aplikacja, która nie będzie wymagała zmiany całego dotychczasowego sposobu pracy.

---

## 5. User Journey Map – siedem etapów ścieżki użytkownika

| Etap | Działanie | Docelowy czas |
|---|---|---:|
| 1. Landing Page | Odkrycie ArtFlow | 20 sekund |
| 2. Sign-Up | Rejestracja i dostęp do aplikacji | 60 sekund |
| 3. First Data Input | Dodanie klienta i zamówienia | 150 sekund |
| 4. Processing | Zapisanie danych | 5 sekund |
| 5. First Output | Aha Moment – pierwsza wartość | 15 sekund |
| 6. Second Action | Powrót do aplikacji | 1–3 dni |
| 7. Conversion to Paid | Przejście na pakiet Starter | 7–30 dni |

**Docelowy czas do Aha Moment: 4 minuty i 10 sekund.**

```mermaid
flowchart TD
    A["1. Landing Page – 20 s"] --> B["2. Sign-Up – 60 s"]
    B --> C["3. First Data Input – 150 s"]
    C --> D["4. Processing – 5 s"]
    D --> E["5. First Output – 15 s: Aha Moment"]
    E --> F["6. Second Action – 1–3 dni"]
    F --> G["7. Conversion to Paid – 7–30 dni"]
    style E fill:#dcece4,stroke:#315b4b,color:#244d39
```

### 5.1. Stage 1 – Landing Page

**Czas: 0–30 sekund**

#### Cel użytkownika

Zrozumienie, czym jest ArtFlow, dla kogo jest przeznaczony i czy rozwiązuje jego problem.

#### Punkt styku z aplikacją

Użytkownik może dowiedzieć się o ArtFlow poprzez:

- Instagram,
- Facebook,
- grupy zrzeszające artystów,
- polecenia innych malarzy,
- wyniki wyszukiwania Google,
- bezpośrednią prezentację produktu.

#### Rekomendowany komunikat na stronie głównej

**ArtFlow**

Nawigacja: Funkcje · Cennik · Logowanie.

> **Więcej czasu na malowanie. Mniej czasu na organizację.**
>
> ArtFlow pomaga Ci zarządzać klientami, indywidualnymi zamówieniami na obrazy, terminami i zdjęciami referencyjnymi w jednym miejscu.
>
> **CTA: Rozpocznij bezpłatnie**
>
> Bez podawania danych karty płatniczej.

*Propozycja wizualna: jasna pracownia malarska, płótno, sztaluga i materiały malarskie.*

#### Friction Points – potencjalne przeszkody

- Niezrozumiały opis produktu.
- Brak jasnego wskazania grupy docelowej.
- Nadmiar informacji technicznych.
- Promowanie sztucznej inteligencji zamiast rzeczywistej wartości aplikacji.
- Brak możliwości bezpłatnego rozpoczęcia korzystania.

#### Oczekiwana reakcja użytkownika

*„Właśnie takiego narzędzia potrzebuję, żeby uporządkować swoje zamówienia”.*

#### Rekomendacje

- [ ] Jasny nagłówek przedstawiający wartość produktu.
- [ ] Widoczny przykład karty zamówienia.
- [ ] Jeden główny przycisk CTA.
- [ ] Przejrzysta informacja o bezpłatnym pakiecie.
- [ ] Strona dostosowana do urządzeń mobilnych.

### 5.2. Stage 2 – Sign-Up

**Czas docelowy: 1 minuta**

#### Cel użytkownika

Szybkie uzyskanie dostępu do aplikacji.

#### Ścieżka rejestracji

1. Kliknięcie przycisku „Rozpocznij bezpłatnie”.
2. Podanie adresu e-mail i hasła.
3. Potwierdzenie adresu e-mail.
4. Przejście bezpośrednio do dodawania pierwszego zamówienia.

#### Makieta formularza rejestracyjnego

**Utwórz konto w ArtFlow**

| Pole | Przykład |
|---|---|
| Adres e-mail | twoj@email.pl |
| Hasło | •••••••• |

**Przycisk: Utwórz bezpłatne konto**

Masz już konto? Zaloguj się.

*Makieta poglądowa formularza.*

#### Friction Points

| Przeszkoda | Potencjalny skutek |
|---|---|
| Długi formularz rejestracyjny | Rezygnacja z założenia konta |
| Wymóg podania numeru telefonu | Brak zaufania |
| Konieczność podania danych firmy | Dodatkowy wysiłek |
| Wymóg podania karty płatniczej | Obawa przed opłatami |
| Długie potwierdzanie adresu e-mail | Przerwanie procesu |
| Rozbudowany onboarding | Opóźnienie pierwszego sukcesu |

#### Rekomendacje

Rejestracja powinna wymagać wyłącznie niezbędnych danych. Informacje dotyczące specjalizacji malarskiej, doświadczenia zawodowego, rodzaju działalności czy liczby realizowanych zamówień nie powinny być obowiązkowe.

Po rejestracji użytkownik nie powinien trafiać na stronę ustawień ani pusty dashboard pozbawiony wskazówek.

### 5.3. Stage 3 – First Data Input

**Czas docelowy: 2 minuty i 30 sekund**

Jest to potencjalnie najważniejszy etap całej ścieżki użytkownika.

#### Cel użytkownika

Dodanie pierwszego rzeczywistego zamówienia oraz uporządkowanie związanych z nim informacji.

#### Przykładowy scenariusz

Anna otrzymuje przez Instagram zamówienie na portret rodzinny. Klient przesyła zdjęcie, określa oczekiwane wymiary, termin realizacji i uzgadnia cenę.

Anna chce przenieść te informacje do ArtFlow.

#### Makieta – Nowe zamówienie

| Pole | Przykładowa wartość |
|---|---|
| Klient | Jan Kowalski |
| Nazwa zamówienia | Portret rodzinny |
| Technika malarska | Olej na płótnie |
| Wymiary | 50 × 70 cm |
| Cena | 850 zł |
| Termin realizacji | 15.02.2027 |
| Opis i ustalenia | Portret trzech osób, jasne tło, realistyczny styl. Obraz na prezent. |
| Materiały referencyjne | 1 zdjęcie rodzinne; możliwość dodania kolejnych zdjęć |

**Przycisk: Zapisz zamówienie**

*Makieta poglądowa – dane fikcyjne.*

#### Pola formularza

| Pole | Obowiązkowe przy pierwszym zapisie |
|---|---|
| Nazwa lub oznaczenie klienta | Tak |
| Nazwa zamówienia | Tak |
| Dane kontaktowe klienta | Nie |
| Technika malarska | Nie |
| Wymiary obrazu | Nie |
| Cena | Nie |
| Termin realizacji | Nie |
| Opis zamówienia | Nie |
| Status | Tak – ustawiony domyślnie |
| Zdjęcia referencyjne | Nie |
| Dodatkowe ustalenia | Nie |

Rekomenduje się umożliwienie zapisania również niekompletnego zamówienia. Nie wszystkie szczegóły obrazu muszą być znane przy pierwszym kontakcie z klientem.

#### Friction Points

- Zbyt duża liczba obowiązkowych pól.
- Konieczność przechodzenia do osobnej zakładki w celu dodania klienta.
- Problemy z przesyłaniem zdjęć z telefonu.
- Konieczność ręcznego przepisywania całych rozmów.
- Utrata danych po przypadkowym opuszczeniu formularza.
- Wymóg przeniesienia wszystkich dotychczasowych zamówień.

#### Rekomendacje

- Dodawanie klienta bezpośrednio podczas tworzenia zamówienia.
- Jeden prosty formularz.
- Domyślne ustawienie statusu zamówienia.
- Możliwość późniejszego uzupełnienia danych.
- Czytelna walidacja formularza.
- Możliwość dodawania zdjęć z telefonu.

### 5.4. Stage 4 – Processing

**Czas docelowy: do 5 sekund w typowym przypadku**

#### Cel użytkownika

Bezpieczne zapisanie wprowadzonych informacji.

W przypadku ArtFlow etap przetwarzania danych nie musi obejmować złożonych obliczeń ani wykorzystania sztucznej inteligencji. Powinien polegać przede wszystkim na:

1. Zapisaniu danych klienta.
2. Utworzeniu zamówienia.
3. Przypisaniu materiałów referencyjnych.
4. Ustawieniu statusu.
5. Wyświetleniu zamówienia na dashboardzie.

#### Friction Points

- Długi czas oczekiwania.
- Brak informacji o postępie przesyłania zdjęć.
- Błędy zapisu.
- Brak potwierdzenia wykonania operacji.
- Konieczność ponownego wprowadzania danych.

#### Rekomendacja

Po zapisaniu zamówienia użytkownik powinien otrzymać jednoznaczny komunikat:

> **Zamówienie zostało zapisane!**
>
> Portret rodzinny jest dostępny na Twoim dashboardzie.

W przypadku dużych zdjęć zapis zamówienia nie powinien być blokowany przez trwające przesyłanie materiałów. Użytkownik powinien móc śledzić postęp i ponowić nieudany upload.

### 5.5. Stage 5 – First Output / Aha Moment

**Czas docelowy: 15 sekund od zapisania zamówienia**

Jest to najważniejszy moment pod względem dostarczenia wartości produktu.

#### Definicja Aha Moment dla ArtFlow

> Użytkownik widzi wszystkie informacje dotyczące własnego zamówienia w jednym miejscu i uświadamia sobie, że nie musi już przeszukiwać wiadomości, notatek i galerii zdjęć.

#### Przykładowy rezultat – Moje zamówienia

| Aktywne zamówienia | Ukończone zamówienia | Wartość zleceń |
|---:|---:|---:|
| 1 | 0 | 850 zł |

**Portret rodzinny**

| Element | Wartość |
|---|---|
| Klient | Jan Kowalski |
| Status | Przyjęte |
| Technika i wymiary | Olej na płótnie · 50 × 70 cm |
| Cena | 850 zł |
| Termin | 15 lutego 2027 |
| Materiały referencyjne | 1 zdjęcie |

**Przycisk: Otwórz zamówienie**

*Przykładowy dashboard po dodaniu pierwszego zlecenia.*

#### Zmiana sytuacji użytkownika

| Przed ArtFlow | Po zastosowaniu ArtFlow |
|---|---|
| Przeszukiwanie wiadomości | Jedna karta zamówienia |
| Zdjęcia w galerii telefonu | Zdjęcia przypisane do obrazu |
| Cena zapisana w notatniku | Cena przypisana do zamówienia |
| Termin w osobnym kalendarzu | Termin widoczny na dashboardzie |
| Brak kontroli postępów | Aktualny status realizacji |
| Rozproszone informacje | Uporządkowana dokumentacja |

#### Oczekiwana reakcja użytkownika

*„Wszystko, czego potrzebuję do wykonania obrazu, mam teraz w jednym miejscu”.*

#### Kryteria osiągnięcia Aha Moment

- Użytkownik zapisał rzeczywiste zamówienie.
- Widzi zamówienie na dashboardzie.
- Potrafi odnaleźć opis, cenę i termin, jeżeli zostały uzupełnione.
- Potrafi otworzyć materiały referencyjne, jeżeli zostały dodane.
- Nie potrzebuje dodatkowej instrukcji obsługi.

Samo założenie konta lub wyświetlenie przykładowego zamówienia nie powinno być uznawane za osiągnięcie pierwszej rzeczywistej wartości.

### 5.6. Stage 6 – Second Action

**Czas docelowy: 1–3 dni**

#### Cel użytkownika

Ponowne wykorzystanie ArtFlow podczas rzeczywistej pracy artystycznej.

Użytkownik powinien wrócić do aplikacji nie dlatego, że chce ponownie ją przetestować, ale dlatego, że potrzebuje zapisanych w niej informacji.

#### Przykładowe sytuacje

- Anna rozpoczyna malowanie portretu i potrzebuje zdjęcia referencyjnego.
- Klient prosi o zmianę kolorystyki obrazu.
- Anna chce sprawdzić termin ukończenia zamówienia.
- Otrzymuje kolejne zamówienie.
- Aktualizuje status realizowanego obrazu.

#### Core Loop – podstawowy cykl korzystania z ArtFlow

```mermaid
flowchart TD
    A[Otrzymanie zamówienia] --> B[Dodanie do ArtFlow]
    B --> C[Sprawdzenie ustaleń i zdjęć]
    C --> D[Aktualizacja statusu]
    D --> E[Ukończenie obrazu]
    E --> F[Archiwizacja zamówienia]
    F --> A
```

#### Friction Points

- Brak potrzeby powrotu do systemu.
- Trudności z odnalezieniem istniejących zamówień.
- Skomplikowane dodawanie kolejnego zlecenia.
- Brak dostępu do aplikacji podczas malowania.
- Łatwiejsze korzystanie z dotychczasowych notatek.

#### Rekomendacje

- Sortowanie zamówień według terminów.
- Szybkie wyszukiwanie klientów i zleceń.
- Możliwość przypisania kolejnego zamówienia istniejącemu klientowi.
- Widoczny przycisk dodawania nowego zamówienia.
- Responsywność aplikacji.
- Szybka zmiana statusu.

Przypomnienia e-mail i automatyczne powiadomienia mogą zwiększyć częstotliwość powrotów, jednak zgodnie z MVP Scoping pozostają funkcjonalnościami przewidzianymi na późniejszym etapie rozwoju.

### 5.7. Stage 7 – Conversion to Paid

**Czas orientacyjny: 7–30 dni lub później, zależnie od częstotliwości zamówień**

#### Cel użytkownika

Podjęcie decyzji o wykupieniu płatnego pakietu po dostrzeżeniu rzeczywistej wartości ArtFlow.

Zgodnie z wcześniejszą analizą Monetization Strategy ArtFlow powinno funkcjonować w modelu freemium.

| Funkcjonalność | Free | Starter |
|---|---|---|
| Cena miesięczna | 0 zł | 24 zł |
| Przeznaczenie | Pakiet bezpłatny | Pakiet dla regularnie pracujących malarzy |
| Aktywne zamówienia | 3 | 20 |
| Klienci | 10 | Bez limitu |
| Miejsce na zdjęcia | 100 MB | 2 GB |
| Historia zamówień | Tak | Tak |
| Statusy i terminy | Tak | Tak |

Pakiet Pro za 49 zł miesięcznie pozostaje przewidziany na późniejszy etap rozwoju ArtFlow.

#### Najbardziej naturalny moment konwersji

Anna korzysta z bezpłatnego pakietu i ma zapisane trzy aktywne zamówienia. Otrzymuje kolejne zlecenie, co powoduje osiągnięcie limitu pakietu Free.

> **Rozwijasz swoją działalność?**
>
> Wykorzystujesz 3 z 3 aktywnych zamówień.
>
> Przejdź na ArtFlow Starter i zarządzaj nawet 20 aktywnymi zamówieniami jednocześnie.
>
> **24 zł miesięcznie**
>
> **CTA: Przejdź na Starter**
>
> Możesz również pozostać przy pakiecie Free i zwolnić miejsce po zakończeniu zamówienia.

#### Friction Points

- Zbyt wczesne proponowanie subskrypcji.
- Ukryte opłaty.
- Brak przejrzystego cennika.
- Ograniczanie dostępu do wcześniej zapisanych informacji.
- Trudności z anulowaniem subskrypcji.
- Zbyt mała różnica wartości pomiędzy pakietami.

#### Rekomendacja

ArtFlow nie powinno agresywnie nakłaniać użytkownika do zakupu. Konwersja powinna wynikać z rosnących potrzeb organizacyjnych malarza i rzeczywistej użyteczności aplikacji.

---

## 6. Customer Journey Map – podsumowanie doświadczeń użytkownika

| Etap | Działanie | Potrzeba | Emocje użytkownika | Ryzyko rezygnacji |
|---|---|---|---|---|
| Awareness | Odkrycie ArtFlow | Znalezienie rozwiązania problemu | Ciekawość | Średnie |
| Consideration | Zapoznanie się z aplikacją | Zrozumienie jej wartości | Zainteresowanie | Średnie |
| Sign-Up | Założenie konta | Szybki dostęp | Oczekiwanie | Wysokie |
| First Data Input | Dodanie zamówienia | Uporządkowanie informacji | Niepewność, wysiłek | Bardzo wysokie |
| Aha Moment | Wyświetlenie zamówienia | Poczucie kontroli | Ulga, satysfakcja | Niskie |
| Retention | Regularne korzystanie | Sprawna organizacja | Zaufanie | Średnie |
| Conversion | Zakup subskrypcji | Większe możliwości | Zadowolenie lub wahanie | Średnie |
| Advocacy | Polecanie ArtFlow | Dzielenie się rozwiązaniem | Zaufanie do produktu | Niskie |

## 7. Emotional Journey – emocjonalna ścieżka użytkownika

Hipotetyczny poziom zadowolenia użytkownika w skali 1–10:

| Etap | Zadowolenie |
|---|---:|
| Odkrycie | 6/10 |
| Rejestracja | 5/10 |
| Wprowadzanie danych | 4/10 |
| Aha Moment | 9/10 |
| Powrót | 8/10 |
| Subskrypcja | 8/10 |
| Polecenie | 9/10 |

```mermaid
xychart-beta
    title "Hipotetyczna ścieżka emocjonalna"
    x-axis ["Odkrycie", "Rejestracja", "Dane", "Aha Moment", "Powrót", "Subskrypcja", "Polecenie"]
    y-axis "Zadowolenie (1–10)" 0 --> 10
    line [6, 5, 4, 9, 8, 8, 9]
```

*Model poglądowy, nie wynik badania użytkowników.*

Największe obniżenie zadowolenia może pojawić się na etapie ręcznego wprowadzania informacji. Następnie powinien nastąpić wyraźny wzrost po zobaczeniu uporządkowanego zamówienia.

Jeżeli użytkownik nie doświadczy poprawy komfortu pracy, prawdopodobieństwo jego powrotu do aplikacji będzie mniejsze.

## 8. THE Bottleneck – główne wąskie gardło

**First Data Input – priorytet krytyczny**

> Konieczność ręcznego przenoszenia informacji z dotychczasowych kanałów komunikacji do ArtFlow.

Malarz może uznać, że ArtFlow generuje dodatkową pracę administracyjną zamiast ją ograniczać.

### Dlaczego jest to największe zagrożenie?

Użytkownicy posiadają już wypracowane sposoby organizowania zamówień, nawet jeśli są one nieefektywne. Wdrożenie nowej aplikacji oznacza konieczność zmiany dotychczasowych zachowań.

Anna musi:

- otworzyć rozmowę z klientem;
- odnaleźć wszystkie ustalenia;
- przepisać najważniejsze informacje;
- pobrać zdjęcia;
- dodać materiały do ArtFlow.

Jeżeli proces ten będzie zbyt czasochłonny, użytkowniczka może powrócić do wcześniej wykorzystywanych narzędzi.

### Rozwiązanie

ArtFlow powinno umożliwić rozpoczęcie korzystania od jednego nowego zamówienia, bez konieczności przenoszenia całej historii działalności.

W przyszłości asystent AI mógłby dodatkowo analizować wklejoną przez użytkownika treść rozmowy i proponować automatyczne uzupełnienie karty zamówienia, po zaakceptowaniu danych przez malarza.

**Na obecnym etapie jest to hipoteza dotycząca największego wąskiego gardła. Jej potwierdzenie wymaga obserwacji rzeczywistych użytkowników.**

## 9. Time to Value – czas do osiągnięcia pierwszej wartości

Docelowa długość pierwszej sesji ArtFlow:

| Czynność | Czas |
|---|---:|
| Zapoznanie się ze stroną | 20 s |
| Rejestracja i potwierdzenie konta | 60 s |
| Dodanie klienta | 30 s |
| Utworzenie zamówienia | 90 s |
| Dodanie zdjęcia | 30 s |
| Zapisanie danych | 5 s |
| Wyświetlenie rezultatu | 15 s |
| **Łącznie** | **250 s = 4 min 10 s** |

```mermaid
xychart-beta
    title "Docelowy czas poszczególnych czynności"
    x-axis ["Strona", "Rejestracja", "Klient", "Zamówienie", "Zdjęcie", "Zapis", "Rezultat"]
    y-axis "Sekundy" 0 --> 100
    bar [20, 60, 30, 90, 30, 5, 15]
```

**Łączny docelowy Time to First Value: 4 minuty i 10 sekund – poniżej 5 minut.**

ArtFlow spełniłoby w ten sposób kryterium maksymalnego czasu do osiągnięcia pierwszej wartości określone w metodyce User Journey Map.

Czas ten musi jednak zostać zweryfikowany podczas testów użyteczności, szczególnie w przypadku rejestracji, potwierdzania adresu e-mail i przesyłania zdjęć.

## 10. Conversion Funnel – lejek konwersji

```mermaid
flowchart TD
    A[Wejście na stronę] --> B[Rejestracja]
    B --> C[Pierwsze zamówienie]
    C --> D[Aha Moment]
    D --> E[Ponowne korzystanie]
    E --> F[Subskrypcja]
```

*Schemat etapów konwersji, nie proporcje rzeczywistego ruchu.*

### Docelowe wskaźniki konwersji

| Przejście | Wartość docelowa |
|---|---:|
| Landing Page → Sign-Up | Powyżej 5% |
| Sign-Up → First Output | Powyżej 70% |
| First Output → powrót następnego dnia | Powyżej 40% – próg referencyjny |
| First Output → wartościowy powrót w ciągu 7 dni | Minimum 50% – propozycja dla ArtFlow |
| Free → Paid | Powyżej 5% |
| Monthly Churn | Poniżej 10% |

Ze względu na specyfikę pracy malarzy użytkownicy ArtFlow niekoniecznie będą korzystać z aplikacji każdego dnia. Realizacja jednego obrazu może trwać kilka dni lub tygodni.

Dlatego w przypadku ArtFlow szczególnie istotne powinny być wskaźniki powrotów w okresie 7 i 30 dni oraz ponowne wykorzystanie aplikacji przy następnym zamówieniu.

## 11. Friction Points – analiza przeszkód

| Przeszkoda | Wpływ | Priorytet | Rekomendowane rozwiązanie |
|---|---|---|---|
| Ręczne przepisywanie danych | Bardzo wysoki | Krytyczny | Minimalny formularz |
| Rozbudowana rejestracja | Wysoki | Wysoki | E-mail i hasło |
| Pusty dashboard | Wysoki | Wysoki | Bezpośrednie dodanie zamówienia |
| Zbyt wiele obowiązkowych pól | Wysoki | Wysoki | Możliwość późniejszej edycji |
| Trudności z dodawaniem zdjęć | Wysoki | Wysoki | Prosty upload, obsługa telefonu |
| Nieintuicyjna nawigacja | Wysoki | Wysoki | Ograniczenie liczby zakładek |
| Brak zaufania do bezpieczeństwa danych | Wysoki | Wysoki | Jasne zasady prywatności |
| Zbyt skomplikowana zmiana statusu | Średni | Średni | Prosta lista wyboru |
| Niejasny cennik | Średni | Średni | Przejrzyste porównanie pakietów |
| Brak automatycznych przypomnień | Średni | Średni | Wdrożenie w kolejnej wersji |
| Brak integracji z Instagramem | Średni | Niski w MVP | Rozwój po walidacji |

Oceny wpływu są obecnie szacunkami projektowymi.

## 12. Quick Wins – szybkie usprawnienia

Zgodnie z analizowaną metodyką należy wskazać trzy zmiany możliwe do wdrożenia w krótkim czasie.

| Usprawnienie | Szacunkowy czas | Oczekiwany efekt |
|---|---:|---|
| Bezpośrednie przekierowanie po rejestracji do pierwszego zamówienia | 1 h | Szybszy Time to Value |
| Ograniczenie liczby obowiązkowych pól i zastosowanie domyślnego statusu | 1 h | Mniejszy wysiłek użytkownika |
| Dodanie przykładowego, odseparowanego od rzeczywistych danych zamówienia | 1,5 h | Łatwiejsze zrozumienie funkcjonalności |
| **Łącznie** | **3,5 h** | **Ograniczenie tarcia w pierwszej sesji** |

Szacunki zakładają, że podstawowe moduły aplikacji zostały już zbudowane.

## 13. Critical Checkpoints – sygnały ostrzegawcze

| Red Flag | Prawdopodobny problem |
|---|---|
| Aha Moment następuje po ponad 5 minutach | Zbyt skomplikowana pierwsza sesja |
| Mniej niż 70% zarejestrowanych tworzy pierwsze zamówienie | Problemy z onboardingiem |
| Mniej niż 30% użytkowników wraca następnego dnia | Możliwy problem z wartością produktu; wymaga uwzględnienia cyklu pracy malarza |
| Konwersja do płatnej wersji poniżej 3% | Potencjalny problem z wartością, ceną, limitami lub ścieżką zakupu |
| Użytkownicy pytają, jak dodać zamówienie | Nieintuicyjny interfejs |
| Użytkownicy zapisują informacje równolegle w ArtFlow i notatniku | Brak zaufania do systemu |
| Malarze wracają do poprzednich narzędzi | Produkt nie ogranicza wystarczająco obowiązków organizacyjnych |

Wystąpienie któregoś z tych sygnałów powinno skutkować analizą przyczyn, a nie automatycznym dodawaniem nowych funkcji.

## 14. Monitoring Post-Launch – monitorowanie po wdrożeniu

### Codziennie

- Liczba wejść na stronę.
- Liczba rejestracji.
- Liczba utworzonych pierwszych zamówień.
- Średni i medianowy czas do osiągnięcia pierwszej wartości.
- Liczba nieudanych zapisów i przesłań zdjęć.

### Cotygodniowo

- Liczba aktywnych użytkowników.
- D1 Return Rate – powroty następnego dnia.
- D7 Return Rate – powroty w ciągu siedmiu dni, zgodnie z przyjętą definicją.
- Liczba nowych zamówień.
- Liczba przejść na pakiet Starter.
- Najczęściej występujące problemy użytkowników.

### Comiesięcznie

- Monthly Churn.
- Retencja użytkowników.
- Liczba aktywnych subskrypcji.
- Popularność poszczególnych funkcjonalności.
- Powody anulowania subskrypcji.
- Rzeczywista oszczędność czasu deklarowana i obserwowana podczas testów.

## 15. Analytics Events – zdarzenia analityczne

Aby możliwe było przeprowadzenie rzeczywistej analizy User Journey Map po wdrożeniu, ArtFlow powinno rejestrować podstawowe zdarzenia związane z działaniami użytkownika.

| Zdarzenie | Znaczenie |
|---|---|
| `landing_viewed` | Wyświetlenie strony głównej |
| `signup_started` | Rozpoczęcie rejestracji |
| `signup_completed` | Zakończenie rejestracji |
| `email_verified` | Potwierdzenie adresu e-mail |
| `order_creation_started` | Rozpoczęcie dodawania zamówienia |
| `client_created` | Dodanie klienta |
| `order_created` | Zapisanie zamówienia |
| `reference_uploaded` | Dodanie zdjęcia referencyjnego |
| `first_order_viewed` | Wyświetlenie pierwszego rzeczywistego zamówienia |
| `order_status_changed` | Aktualizacja statusu |
| `user_returned` | Powrót do aplikacji |
| `order_completed` | Zakończenie zamówienia |
| `plan_limit_reached` | Osiągnięcie limitu pakietu |
| `subscription_started` | Zakup subskrypcji |
| `subscription_cancelled` | Anulowanie subskrypcji |

W systemie analitycznym nie należy przechowywać treści prywatnych rozmów, danych kontaktowych klientów ani ich zdjęć. Wystarczające będą informacje dotyczące wykonania określonych operacji.

## 16. Anti-Patterns – błędy, których ArtFlow powinno unikać

| Błędne rozwiązanie | Konsekwencja | Rekomendowane rozwiązanie |
|---|---|---|
| Rejestracja → ustawienia → konfiguracja → dashboard → zamówienie | Opóźnienie pierwszej wartości | Rejestracja → zamówienie → dashboard |
| Obowiązkowe przeniesienie całej historii | Zbyt duży nakład pracy | Rozpoczęcie od jednego zamówienia |
| Wymaganie karty płatniczej | Obawa przed opłatami | Pakiet Free bez karty |
| Obowiązkowa konfiguracja AI | Nadmierna złożoność | AI jako opcjonalne wsparcie |
| Rozbudowany system ról | Funkcjonalności niepotrzebne indywidualnym malarzom | Jeden właściciel konta |
| Kilkuetapowy poradnik przed użyciem aplikacji | Wydłużenie onboardingu | Nauka podczas wykonywania czynności |
| Wymóg integracji z Instagramem | Dodatkowa bariera techniczna | Opcjonalna integracja w przyszłości |
| Agresywne komunikaty sprzedażowe | Utrata zaufania | Oferta po osiągnięciu limitu pakietu |

## 17. Rola sztucznej inteligencji w User Journey

Sztuczna inteligencja może w przyszłości znacząco ograniczyć największe wąskie gardło ArtFlow.

| Etap ścieżki | Potencjalne zastosowanie AI | Priorytet |
|---|---|---|
| Dodawanie zamówienia | Wyodrębnienie ustaleń z wklejonej rozmowy | Wysoki |
| Tworzenie briefu | Uporządkowanie wymagań klienta | Wysoki |
| Przygotowanie wyceny | Wsparcie w uwzględnianiu kosztów i czasu pracy | Średni |
| Realizacja zamówienia | Podsumowanie kolejnych ustaleń | Średni |
| Komunikacja | Przygotowanie propozycji wiadomości do klienta | Średni |
| Promocja działalności | Generowanie opisów postów i obrazów | Niski dla głównej ścieżki |

Najbardziej wartościowym rozwiązaniem AI byłby agent wspierający tworzenie zamówienia na podstawie ustaleń z klientem.

Nie powinien on jednak być wymagany do korzystania z aplikacji. Podstawowa ścieżka użytkownika powinna działać w pełni bez AI, zgodnie z wcześniejszym MVP Scoping.

## 18. Plan walidacji User Journey Map

Do pierwszych testów należy zaprosić 10–20 malarzy tradycyjnych wykonujących indywidualne zamówienia.

### Zadania dla testerów

1. Zapoznaj się ze stroną główną bez dodatkowego wyjaśnienia.
2. Utwórz konto.
3. Dodaj klienta.
4. Utwórz zamówienie na obraz.
5. Dodaj zdjęcie referencyjne.
6. Odnajdź informacje dotyczące zamówienia.
7. Zmień jego status.
8. Wróć do aplikacji podczas wykonywania kolejnego zadania organizacyjnego.

### Kryteria sukcesu testu

| Kryterium | Cel |
|---|---:|
| Zrozumienie przeznaczenia ArtFlow bez dodatkowych instrukcji | Minimum 90% testerów |
| Samodzielne dodanie zamówienia | Minimum 80% |
| Osiągnięcie pierwszej wartości w ciągu 5 minut | Minimum 80% |
| Odnalezienie informacji w ciągu 15 sekund | Minimum 80% |
| Ponowne wykorzystanie aplikacji w ciągu 7 dni | Minimum 50% |
| Pierwsi płacący klienci | Minimum 3 |

Przy tak niewielkiej liczbie testerów należy analizować również bezwzględną liczbę osób, które wykonały dane zadanie, oraz ich indywidualne doświadczenia. Procenty będą miały charakter orientacyjny.

## 19. Ocena projektowanej ścieżki użytkownika

| Kryterium | Ocena |
|---|---:|
| Zrozumiałość propozycji wartości | 9/10 |
| Prostota rejestracji | 9/10 |
| Łatwość dodawania zamówień | 8/10 |
| Time to Value | 9/10 |
| Znaczenie Aha Moment | 9/10 |
| Potencjał regularnego korzystania | 8/10 |
| Naturalność monetyzacji | 8/10 |
| Możliwość ograniczenia tarcia | 8/10 |
| **Ogólna ocena projektowa User Journey** | **8,5/10** |

**Wysoki potencjał.**

Autorska ocena koncepcji, a nie standaryzowany wskaźnik ani wynik przeprowadzonych badań.

## 20. Final Summary – podsumowanie analizy

| Element | ArtFlow |
|---|---|
| Target User | Malarze tradycyjni tworzący obrazy na indywidualne zamówienie |
| Core Job | Organizacja procesu realizacji zamówień |
| Success Metric | Dodanie pierwszego zamówienia w ciągu 5 minut |
| Time to First Value | Docelowo 4 minuty i 10 sekund |
| Aha Moment | Wszystkie informacje o zamówieniu w jednym miejscu |
| Biggest Friction Point | Ręczne wprowadzanie i przenoszenie danych |
| Core Loop | Zamówienie → realizacja → aktualizacja → zakończenie → kolejne zamówienie |
| Retention Trigger | Potrzeba sprawdzenia informacji lub dodania zamówienia |
| Conversion Trigger | Osiągnięcie limitu pakietu Free |
| Monetization | Freemium |
| Starter | 24 zł miesięcznie |
| Rola AI | Dodatkowe ograniczenie pracy administracyjnej |
| Ogólna ocena projektowa | 8,5/10 |

## 21. Wnioski końcowe

Analiza User Journey Map wskazuje, że największym potencjałem ArtFlow jest możliwość dostarczenia użytkownikowi rzeczywistej wartości już podczas pierwszej sesji. Aplikacja nie wymaga długotrwałej konfiguracji ani gromadzenia dużych ilości danych, aby zacząć rozwiązywać problem malarza.

Największym wyzwaniem będzie przekonanie użytkowników, że przeniesienie informacji dotyczących zamówień do ArtFlow nie stanowi dodatkowego obowiązku, ale pozwala ograniczyć przyszłą pracę administracyjną.

Rekomenduje się zachowanie prostego procesu rejestracji, ograniczenie liczby obowiązkowych pól oraz umożliwienie tworzenia klienta bezpośrednio w formularzu zamówienia. To niewielkie zmiany względem wcześniejszych założeń MVP, które mogą istotnie poprawić pierwsze doświadczenie użytkownika.

Przyjęto również, zgodnie z wcześniejszymi analizami biznesowymi, że w MVP kontakt z klientem odbywa się poza ArtFlow. W README repozytorium znajduje się wzmianka o kontakcie przez samą platformę, jednak wdrożenie osobnego komunikatora nie jest konieczne do realizacji głównej wartości produktu.

Wszystkie metryki czasowe, oceny i wskaźniki konwersji pozostają hipotezami do zweryfikowania po wdrożeniu aplikacji.

**Najważniejsza zasada projektowania ścieżki użytkownika ArtFlow:**

> Malarz powinien korzystać z ArtFlow nie dlatego, że chce zarządzać zamówieniami, lecz dlatego, że chce mieć więcej czasu na malowanie.
