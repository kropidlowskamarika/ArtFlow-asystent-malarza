# ArtFlow – Resource Analysis

## 1. Cel analizy

Celem Resource Analysis jest określenie zasobów niezbędnych do stworzenia, wdrożenia, utrzymania oraz dalszego rozwoju ArtFlow. Analiza obejmuje zasoby ludzkie, czasowe, finansowe, technologiczne i marketingowe, a także kompetencje wymagane do samodzielnej realizacji projektu.

**Podstawowe pytanie: czy ArtFlow jest projektem możliwym do zrealizowania przez jedną osobę, przy ograniczonym budżecie i bez konieczności zatrudniania dodatkowych specjalistów?**

Analiza uwzględnia wcześniejsze ustalenia z etapów ICP-Persona, Jobs to Be Done, GTM Strategy, Monetization Strategy oraz przede wszystkim MVP Scoping.

## 2. Project Baseline – podstawowe założenia projektu

| Kryterium | Przyjęte założenie |
|---|---|
| Nazwa | ArtFlow – asystent malarza |
| Rodzaj produktu | Aplikacja internetowa SaaS |
| Grupa docelowa | Malarze tradycyjni tworzący obrazy na indywidualne zamówienie |
| Wielkość zespołu | 1 osoba |
| Zakres MVP | 6 podstawowych modułów |
| Szacowany czas budowy MVP | 180 godzin |
| Maksymalny budżet czasowy budowy | 200 godzin |
| Model biznesowy | Freemium |
| Pakiet płatny | Starter – 24 zł/mies. |
| Pierwsi testerzy | 10–20 malarzy |
| Rynek początkowy | Polska |
| Rola AI | Dodatkowa funkcjonalność po walidacji MVP |

Podstawą analizy jest przygotowany wcześniej dokument MVP Scoping oraz [procedura Resource Analysis z repozytorium SaaS Architect](https://github.com/krzysztofsaja/architekt-biznesu-saas/blob/main/.agents/skills/saas-architect/references/resource-analysis.md). Nie udało się ponownie odczytać tego pliku z GitHuba, dlatego nie można zagwarantować dokładnej zgodności wszystkich sekcji z jego aktualną wersją.

## 3. Human Resources – zasoby ludzkie

ArtFlow jest projektem o stosunkowo niewielkim zakresie, dlatego wstępnie zakłada się jego realizację przez jedną osobę, która będzie odpowiadała zarówno za stronę techniczną, jak i biznesową przedsięwzięcia.

| Rola | Zakres odpowiedzialności | Potrzeba zatrudnienia |
|---|---|---|
| Product Owner | Określanie wymagań i kierunku rozwoju | Nie |
| Business Analyst | Analiza potrzeb użytkowników i rynku | Nie |
| Project Manager | Zarządzanie harmonogramem i zadaniami | Nie |
| Frontend Developer | Tworzenie interfejsu aplikacji | Nie |
| Backend Developer | Implementacja logiki biznesowej | Nie |
| UX/UI Designer | Projektowanie doświadczeń użytkownika | Nie |
| QA Tester | Testowanie poprawności działania | Nie |
| DevOps | Wdrożenie i utrzymanie infrastruktury | Nie |
| Marketing Specialist | Pozyskiwanie pierwszych użytkowników | Nie |
| Customer Support | Obsługa zgłoszeń użytkowników | Nie |

W początkowym etapie wszystkie powyższe role mogą być pełnione przez twórcę aplikacji, przy wykorzystaniu gotowych narzędzi i wsparcia AI. W razie problemów z bezpieczeństwem danych, płatnościami lub formalnościami związanymi z komercyjnym wdrożeniem warto przewidzieć możliwość skorzystania z konsultacji specjalistycznej.

### Przewaga twórcy ArtFlow – znajomość grupy docelowej

Istotnym zasobem jest doświadczenie twórczyni projektu związane z działalnością artystyczną. Jako malarka może spojrzeć na aplikację z perspektywy potencjalnego użytkownika i lepiej zrozumieć specyfikę obsługi indywidualnych zamówień.

Dodatkowo doświadczenia związane z wystawami, mediami społecznościowymi oraz kontaktami ze środowiskiem artystycznym mogą ułatwić dotarcie do pierwszych testerów.

Jest to potencjalna przewaga określana jako **Founder-Market Fit**, czyli dopasowanie kompetencji i doświadczenia twórcy do rynku, na którym rozwijany jest produkt. Nie zastępuje ona jednak badań z innymi malarzami.

## 4. Skills Audit – analiza wymaganych kompetencji

Realizacja ArtFlow wymaga połączenia kompetencji technicznych, biznesowych, projektowych i marketingowych.

| Kompetencja | Wymagany poziom | Znaczenie |
|---|---|---|
| HTML i CSS | Podstawowy–średni | Wysokie |
| JavaScript i TypeScript | Średni | Bardzo wysokie |
| React i Next.js | Średni | Bardzo wysokie |
| Projektowanie baz danych | Podstawowy–średni | Wysokie |
| Uwierzytelnianie użytkowników | Podstawowy–średni | Wysokie |
| Integracja API | Średni | Wysokie |
| Git i GitHub | Podstawowy | Wysokie |
| Projektowanie UX/UI | Podstawowy–średni | Wysokie |
| Testowanie aplikacji | Podstawowy–średni | Wysokie |
| Bezpieczeństwo aplikacji | Średni | Bardzo wysokie |
| Wdrażanie aplikacji | Podstawowy | Wysokie |
| Marketing internetowy | Podstawowy–średni | Średnie |
| Implementacja AI | Podstawowy–średni | Niskie na etapie MVP |
| Znajomość branży artystycznej | Wysoki | Bardzo wysokie |

### Skill Gap – potencjalne luki kompetencyjne

Największe trudności techniczne mogą pojawić się w następujących obszarach:

- projektowanie relacyjnej bazy danych;
- zapewnienie izolacji danych poszczególnych użytkowników;
- bezpieczne przechowywanie materiałów referencyjnych;
- integracja płatności i obsługa subskrypcji;
- testowanie aplikacji;
- obsługa błędów po wdrożeniu produkcyjnym.

Poziom umiejętności programistycznych twórczyni nie został zweryfikowany, dlatego tabela określa wymagane kompetencje, a nie ocenę obecnych umiejętności.

## 5. Time Resources – zasoby czasowe

Zgodnie z wcześniejszą analizą MVP Scoping szacowany czas stworzenia ArtFlow wynosi **180 godzin**, uwzględniając 20 godzin rezerwy czasowej.

### Podział czasu implementacji

| Obszar | Czas |
|---|---:|
| Główne funkcjonalności | 82 h |
| Infrastruktura i konta | 22 h |
| Rezerwa czasowa | 20 h |
| Testy i dokumentacja | 16 h |
| Monetyzacja | 15 h |
| Interfejs i dostępność | 14 h |
| Bezpieczeństwo i eksport danych | 11 h |
| **Łączny nakład pracy** | **180 h** |

### Dodatkowe czynności poza implementacją MVP

Samo zaprogramowanie aplikacji nie obejmuje wszystkich obowiązków związanych z uruchomieniem produktu.

| Czynność | Szacowany czas |
|---|---:|
| Wywiady z potencjalnymi użytkownikami | 8 h |
| Wstępna walidacja makiety | 5 h |
| Analiza gotowości do zapłaty | 3 h |
| Pozyskanie pierwszych testerów | 5 h |
| Przygotowanie materiałów promocyjnych | 4 h |
| Zebranie informacji zwrotnych od testerów | 5 h |
| **Łącznie** | **30 h** |

**Całkowity szacowany nakład pracy: 210 godzin (180 h implementacji + 30 h walidacji i marketingu).**

ArtFlow mieści się w przyjętym budżecie 200 godzin przeznaczonych na budowę MVP, jednak całkowity nakład pracy związany z realizacją i wstępną walidacją projektu będzie większy.

## 6. Time Availability – dostępność czasowa programisty

Czas realizacji ArtFlow będzie zależał od liczby godzin, które można przeznaczyć na projekt w ciągu tygodnia.

| Zaangażowanie tygodniowe | Budowa MVP | Budowa i walidacja |
|---:|---:|---:|
| 5 h | 36 tygodni | 42 tygodnie |
| 10 h | 18 tygodni | 21 tygodni |
| 15 h | 12 tygodni | 14 tygodni |
| 20 h | 9 tygodni | 11 tygodni |
| 25 h | 8 tygodni | 9 tygodni |
| 30 h | 6 tygodni | 7 tygodni |
| 40 h | 5 tygodni | 6 tygodni |

Czas zaokrąglono w górę do pełnych tygodni.

### Kalkulator dostępności czasowej

- Czas budowy (tygodnie) = (180 h + dodatkowy czas nauki) / liczba godzin pracy tygodniowo, zaokrąglony w górę.
- Czas całego projektu (tygodnie) = (210 h + dodatkowy czas nauki) / liczba godzin pracy tygodniowo, zaokrąglony w górę.
- Przykład: przy 20 h tygodniowo i bez dodatkowego czasu nauki budowa zajmie 9 tygodni, a cały projekt 11 tygodni.

W przypadku projektu akademickiego bardziej realistyczne może okazać się przeznaczenie 15–20 godzin tygodniowo niż założenie pracy w wymiarze zbliżonym do pełnego etatu.

## 7. Development Roadmap – harmonogram realizacji

Przy założeniu 30 godzin pracy tygodniowo proponuje się siedmiotygodniowy harmonogram uwzględniający budowę aplikacji i dodatkowe działania walidacyjne.

| Tydzień | Zakres prac | Kamień milowy | Czas |
|---|---|---|---:|
| 1 | Wywiady, prototyp, wstępna walidacja | Potwierdzenie podstawowych założeń | 30 h* |
| 2 | Konfiguracja, rejestracja i baza klientów | Działające konta i baza klientów | 30 h |
| 3 | Zarządzanie zamówieniami | Działający moduł zamówień | 30 h |
| 4 | Materiały referencyjne i dashboard | Kompletny Core Loop | 30 h |
| 5 | Filtrowanie, archiwizacja i płatności | Działająca monetyzacja | 30 h |
| 6 | Responsywność, bezpieczeństwo i testy | Gotowość do testów beta | 30 h |
| 7 | Poprawki, dokumentacja i wdrożenie | Uruchomienie MVP | 30 h |
| **Łącznie** | | | **210 h** |

*30 godzin walidacji przedstawiono jako osobny blok budżetowy. W praktyce część tych działań, szczególnie zbieranie opinii testerów, będzie realizowana również podczas wdrożenia i po nim.*

### Harmonogram obszarów prac

| Obszar | T1 | T2 | T3 | T4 | T5 | T6 | T7 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Walidacja i marketing* | ● | | | | | | |
| Infrastruktura | | ● | | | | | |
| Baza klientów | | ● | | | | | |
| Zamówienia | | | ● | ● | | | |
| Zdjęcia i dashboard | | | | ● | ● | | |
| Subskrypcje | | | | | ● | | |
| UI i bezpieczeństwo | | | | | ● | ● | |
| Testowanie | | | | | | ● | ● |
| Wdrożenie | | | | | | | ● |

Harmonogram zakłada odpowiednią znajomość technologii.

## 8. Technical Resources – zasoby technologiczne

Do stworzenia ArtFlow nie jest konieczne projektowanie własnej infrastruktury serwerowej. Najkorzystniejszym rozwiązaniem będzie wykorzystanie gotowych usług, bibliotek i narzędzi.

| Obszar | Narzędzie | Przeznaczenie |
|---|---|---|
| Środowisko programistyczne | Visual Studio Code | Tworzenie aplikacji |
| Kontrola wersji | GitHub | Przechowywanie kodu i dokumentacji |
| Zarządzanie zadaniami | GitHub Issues | Organizacja procesu realizacji |
| Projektowanie interfejsu | Figma | Przygotowanie makiet |
| Frontend | Next.js, React | Interfejs użytkownika |
| Język programowania | TypeScript | Implementacja aplikacji |
| Stylowanie | Tailwind CSS | Projekt wizualny |
| Komponenty interfejsu | shadcn/ui | Przyspieszenie tworzenia UI |
| Baza danych | PostgreSQL, Supabase | Klienci i zamówienia |
| Uwierzytelnianie | Supabase Auth | Logowanie i rejestracja |
| Przechowywanie plików | Supabase Storage | Zdjęcia referencyjne |
| Hosting | Vercel | Wdrożenie aplikacji |
| Płatności | Stripe | Obsługa subskrypcji |
| Poczta elektroniczna | Resend | Wiadomości systemowe |
| Testowanie | Vitest, Playwright | Testy aplikacji |

### Niezbędne zasoby sprzętowe

- Komputer umożliwiający pracę ze środowiskiem programistycznym.
- Stabilne połączenie internetowe.
- Dostęp do przeglądarki internetowej.
- Telefon lub emulator urządzenia mobilnego do testowania responsywności.
- Konta w wykorzystywanych usługach internetowych.

Projekt nie wymaga zakupu własnego serwera ani specjalistycznego sprzętu do obsługi modeli AI.

## 9. Build vs. Buy – budowa własnych rozwiązań czy wykorzystanie gotowych usług

Jednym z najważniejszych sposobów ograniczenia nakładów pracy jest unikanie samodzielnego tworzenia rozwiązań, które są już dostępne na rynku.

| Element | Decyzja | Uzasadnienie |
|---|---|---|
| Zarządzanie zamówieniami | Build | Główna wartość ArtFlow |
| Karta zamówienia malarskiego | Build | Specjalizacja produktu |
| Baza klientów | Build | Dopasowanie do potrzeb malarzy |
| Dashboard | Build | Istotny element doświadczenia użytkownika |
| System statusów | Build | Powiązanie ze specyfiką pracy artysty |
| System logowania | Buy / Use | Wykorzystanie Supabase Auth |
| Infrastruktura bazy danych | Buy / Use | Wykorzystanie Supabase |
| Przechowywanie plików | Buy / Use | Gotowa usługa Storage |
| System płatności | Buy / Use | Integracja Stripe |
| Wysyłanie e-maili | Buy / Use | Integracja Resend |
| Komponenty interfejsu | Buy / Use | Gotowa biblioteka shadcn/ui |
| Hosting | Buy / Use | Vercel |

**Główna zasada:** samodzielnie tworzymy te funkcjonalności, które wyróżniają ArtFlow na rynku. Pozostałe elementy opieramy na dostępnych rozwiązaniach.

## 10. Financial Resources – zasoby finansowe

### 10.1. Koszty infrastruktury

Należy rozróżnić koszty stworzenia niekomercyjnego prototypu akademickiego od kosztów uruchomienia działającej aplikacji komercyjnej.

Do przeliczeń przyjęto orientacyjny kurs budżetowy 1 USD = 4 PLN, a nie aktualny kurs walutowy.

| Zasób | Prototyp akademicki | Wersja komercyjna |
|---|---:|---:|
| Vercel | 0 zł | Około 80 zł/mies. |
| Supabase | 0 zł | Około 100 zł/mies. |
| Resend | 0 zł | 0 zł w granicach limitów |
| Domena | Opcjonalna | Szacunkowo 5–10 zł/mies. |
| GitHub i narzędzia programistyczne | 0 zł | 0 zł przy przyjętych planach |
| API modeli AI | 0 zł | 0 zł w podstawowym MVP |
| Rezerwa na dodatkowe zużycie | 0 zł | 20–40 zł/mies. |
| **Łącznie** | **Od 0 zł** | **205–230 zł/mies.** |

Według cenników sprawdzonych na etapie wcześniejszej analizy, Vercel Pro kosztuje 20 USD miesięcznie, natomiast Supabase Pro zaczyna się od 25 USD miesięcznie. Resend posiada bezpłatny plan obejmujący do 3000 wiadomości miesięcznie, z limitem 100 dziennie.

Źródła: [Vercel Pricing](https://vercel.com/pricing), [Supabase Pricing](https://supabase.com/pricing), [Resend Pricing](https://resend.com/pricing).

Bezpłatny plan Vercel Hobby przeznaczony jest do użytku osobistego i niekomercyjnego. Nie należy więc zakładać jego wykorzystania do prowadzenia płatnego ArtFlow. Źródło: [Vercel Terms of Service](https://vercel.com/legal/terms).

Podane koszty nie obejmują podatków, prowizji od płatności ani wynagrodzenia programisty.

### 10.2. Scenariusze finansowe

| Scenariusz | Miesięczny budżet | Charakterystyka |
|---|---:|---|
| Akademicki | Od 0 zł | Niekomercyjny prototyp, darmowe plany usług, testowe płatności. |
| Komercyjny | 220 zł | Przyjęty miesięczny budżet infrastruktury, wraz z niewielką rezerwą. |

Wcześniejsza analiza MVP Scoping zakładała docelowe koszty infrastruktury na poziomie około 20 USD miesięcznie. Po uwzględnieniu cen proponowanego hostingu i bazy danych okazuje się, że utrzymanie obu usług w płatnych planach będzie kosztowało co najmniej 45 USD miesięcznie przed dodatkowymi opłatami.

Osiągnięcie pierwotnego limitu będzie wymagało wyboru tańszej infrastruktury podczas Tech Stack Audit.

## 11. Total Cost of Ownership (TCO) – całkowity koszt posiadania

Koszt ArtFlow nie ogranicza się do opłat za infrastrukturę. Należy uwzględnić również wartość czasu przeznaczonego na stworzenie i utrzymanie produktu.

Przy hipotetycznej wartości godziny pracy wynoszącej 50 zł:

| Rodzaj kosztu | Wartość |
|---|---:|
| Implementacja MVP – 180 h | 9 000 zł |
| Walidacja i marketing – 30 h | 1 500 zł |
| Infrastruktura – 12 miesięcy | 2 640 zł |
| Utrzymanie po wdrożeniu – 120 h rocznie | 6 000 zł |
| **Łączny koszt ekonomiczny** | **19 140 zł** |

Koszt ekonomiczny nie oznacza, że trzeba dysponować taką kwotą. Jeżeli aplikacja jest tworzona samodzielnie, większość wydatków przyjmuje postać czasu i pracy własnej, a nie rzeczywiście poniesionych kosztów finansowych.

### Kalkulator TCO ArtFlow

- Wartość stworzenia i walidacji = 210 h × wartość godziny pracy.
- Roczny koszt infrastruktury = koszt miesięczny × 12.
- Wartość rocznego utrzymania = miesięczny czas utrzymania × 12 × wartość godziny pracy.
- Całkowity koszt ekonomiczny = suma trzech powyższych wartości.

Przykład: 210 × 50 zł + 12 × 220 zł + 10 × 12 × 50 zł = **19 140 zł**.

Model obejmuje stworzenie aplikacji i następne 12 miesięcy jej utrzymania. Nie obejmuje podatków, płatnej reklamy ani prowizji od transakcji.

## 12. Break-Even Analysis – próg rentowności

W początkowym MVP ArtFlow dostępny będzie jeden płatny pakiet – Starter, kosztujący 24 zł miesięcznie.

Przyjmuje się:

- miesięczne koszty stałe: 220 zł;
- miesięczny przychód na płatnego użytkownika: 24 zł;
- założony koszt zmienny na płatnego użytkownika: 4 zł, uwzględniający prowizje oraz dodatkowe zużycie zasobów.

**BEP = 220 / (24 − 4) = 11 płatnych użytkowników.**

Przy konwersji 5% oznacza to około 220 użytkowników ogółem.

Dla porównania, podstawowa prowizja Stripe dla standardowych kart z Europejskiego Obszaru Gospodarczego wynosi 1,5% + 1 zł, a standardowa stawka Stripe Billing wynosi dodatkowo 0,7% rozliczanego wolumenu. Przy abonamencie 24 zł oznacza to około 1,53 zł opłaty w tym konkretnym scenariuszu, bez dodatkowych usług i opłat.

Źródła: [Stripe Payments Pricing](https://stripe.com/en-pl/payments/pricing), [Stripe Billing Pricing](https://stripe.com/en-pl/billing/subscriptions/pricing).

### Scenariusze przychodów i kosztów

| Płatni użytkownicy | Przychód miesięczny | Koszty stałe i zmienne | Wynik operacyjny |
|---:|---:|---:|---:|
| 3 | 72 zł | 232 zł | −160 zł |
| 5 | 120 zł | 240 zł | −120 zł |
| 10 | 240 zł | 260 zł | −20 zł |
| 11 | 264 zł | 264 zł | 0 zł |
| 20 | 480 zł | 300 zł | +180 zł |
| 50 | 1 200 zł | 420 zł | +780 zł |
| 100 | 2 400 zł | 620 zł | +1 780 zł |

Jest to uproszczony próg rentowności infrastruktury. Pełna rentowność wymaga również pokrycia kosztów pracy twórcy, podatków, obsługi darmowych kont i ewentualnego marketingu. Model zakłada, że koszty stałe nie rosną wraz z liczbą użytkowników, co w praktyce należy monitorować.

## 13. Infrastructure Capacity – zapotrzebowanie na infrastrukturę

Najbardziej kosztownym zasobem technologicznym ArtFlow może okazać się nie sama baza danych, lecz przechowywanie materiałów referencyjnych, takich jak zdjęcia przesyłane przez klientów.

Przyjmijmy przykładowo:

- średnio 3 zdjęcia przypisane do zamówienia;
- średni rozmiar zdjęcia po kompresji: 1 MB;
- średnio 10 przechowywanych zamówień na użytkownika.

| Liczba użytkowników | Przybliżona liczba zdjęć | Potrzebna przestrzeń |
|---:|---:|---:|
| 20 | 600 | 600 MB |
| 100 | 3 000 | 3 GB |
| 500 | 15 000 | 15 GB |
| 1 000 | 30 000 | 30 GB |
| 1 400 | 42 000 | 42 GB |

Bezpłatny plan Supabase oferuje 1 GB przestrzeni na pliki, natomiast plan Pro obejmuje 100 GB w podstawowej cenie. Źródło: [Supabase Pricing](https://supabase.com/pricing).

### Sposoby optymalizacji zasobów

- Kompresowanie przesyłanych zdjęć.
- Ograniczenie maksymalnego rozmiaru pojedynczego pliku.
- Generowanie miniaturek zdjęć.
- Wprowadzenie limitów przestrzeni dyskowej zależnych od pakietu.
- Monitorowanie rzeczywistego zużycia zasobów.
- Usuwanie zbędnych plików po usunięciu zamówienia, zgodnie z przyjętą polityką przechowywania danych.

Ważne jest, aby nie utożsamiać limitu przestrzeni przyznawanego użytkownikowi z jego rzeczywistym wykorzystaniem. Przykładowo 20 kont Free z limitem 100 MB mogłoby łącznie wykorzystać 2 GB, przekraczając możliwości bezpłatnego planu Supabase.

## 14. AI Resources – zasoby związane ze sztuczną inteligencją

Zgodnie z wcześniejszymi założeniami sztuczna inteligencja nie powinna stanowić fundamentu ArtFlow.

Może jednak zostać wykorzystana w dwóch obszarach.

| Obszar | Przykładowe zastosowanie |
|---|---|
| Tworzenie aplikacji | Wsparcie programowania, debugowania, testowania i dokumentacji |
| Funkcjonalności produktu | Porządkowanie ustaleń z klientami, generowanie opisów obrazów, wsparcie przygotowywania ofert |

### Potencjalny czas implementacji funkcjonalności AI

| Funkcjonalność | Szacowany czas |
|---|---:|
| Integracja API modelu językowego | 5 h |
| Porządkowanie ustaleń z klientami | 8 h |
| Generowanie opisów obrazów | 5 h |
| Limity wykorzystania AI | 4 h |
| Testowanie i zabezpieczenia | 8 h |
| **Łącznie** | **30 h** |

Rekomendowanym kierunkiem rozwoju jest wdrożenie AI po potwierdzeniu użyteczności podstawowych funkcjonalności ArtFlow.

**Wyjątek:** jeżeli wymogiem zaliczenia zajęć jest działający agent AI, warto zamienić część zakresu MVP na jedną prostą funkcję AI, np. przekształcanie wklejonych ustaleń klienta w uporządkowany formularz zamówienia. W przeciwnym razie dodatkowe 30 godzin podniosłoby nakład budowy do 210 godzin, przekraczając wcześniejszy limit 200 godzin.

## 15. Marketing Resources – zasoby marketingowe

ArtFlow nie wymaga początkowo dużego budżetu reklamowego. Zgodnie z wcześniejszą strategią GTM pozyskiwanie pierwszych użytkowników powinno opierać się przede wszystkim na bezpośrednim kontakcie ze środowiskiem artystycznym.

| Zasób | Sposób wykorzystania | Początkowy koszt |
|---|---|---:|
| Instagram | Prezentowanie aplikacji i kontakt z malarzami | 0 zł |
| Facebook | Dotarcie do społeczności artystycznych | 0 zł |
| Kontakty ze środowiskiem artystycznym | Pozyskiwanie pierwszych testerów | 0 zł |
| Własne doświadczenie malarskie | Tworzenie wiarygodnych materiałów promocyjnych | 0 zł |
| Canva | Przygotowanie grafik marketingowych | 0 zł przy darmowym planie |
| Landing page | Prezentacja produktu i formularz zapisu | W ramach budowy MVP |
| Polecenia | Pozyskiwanie kolejnych użytkowników | 0 zł |

Dotychczasowa działalność artystyczna twórczyni może być szczególnie przydatna w przeprowadzeniu pierwszych testów i budowaniu zaufania do ArtFlow.

## 16. Operational Resources – zasoby operacyjne

Po wdrożeniu aplikacji konieczne będzie regularne wykonywanie czynności związanych z jej utrzymaniem.

| Czynność | Szacowany czas miesięczny |
|---|---:|
| Monitorowanie infrastruktury | 1 h |
| Obsługa zgłoszeń użytkowników | 3 h |
| Naprawianie drobnych błędów | 2 h |
| Aktualizowanie zależności | 1 h |
| Kontrola kosztów i subskrypcji | 1 h |
| Analiza opinii użytkowników | 2 h |
| **Łącznie** | **10 h** |

Dodatkowo na dalszy rozwój aplikacji i prowadzenie działań marketingowych warto przeznaczyć kolejne 10–20 godzin miesięcznie.

**Łączne przewidywane zaangażowanie po wdrożeniu: 20–30 godzin miesięcznie.**

## 17. Critical Resources – zasoby krytyczne

| Zasób | Poziom istotności | Konsekwencja jego braku |
|---|---|---|
| Dostępność czasowa programisty | Krytyczny | Opóźnienie realizacji projektu |
| Kompetencje techniczne | Krytyczny | Trudności z implementacją aplikacji |
| Dostęp do potencjalnych użytkowników | Krytyczny | Brak możliwości walidacji produktu |
| Bezpieczna baza danych | Krytyczny | Ryzyko utraty lub ujawnienia danych |
| Hosting | Krytyczny | Brak dostępności aplikacji |
| Budżet operacyjny | Wysoki | Trudności z utrzymaniem produktu |
| System płatności | Wysoki dla wersji komercyjnej | Brak możliwości monetyzacji |
| Materiały marketingowe | Średni | Wolniejsze pozyskiwanie użytkowników |
| Dostęp do modeli AI | Niski dla podstawowego MVP | Brak dodatkowych funkcjonalności |

Najbardziej ograniczonym zasobem ArtFlow może okazać się czas twórcy aplikacji, a nie sam kapitał finansowy.

## 18. Resource Optimization – optymalizacja zasobów

W celu ograniczenia kosztów i czasu realizacji należy przyjąć następujące zasady:

1. Wykorzystywać gotowe biblioteki i zarządzane usługi infrastrukturalne.
2. Nie tworzyć własnego systemu uwierzytelniania.
3. Nie budować samodzielnie systemu płatności.
4. Ograniczyć zakres funkcjonalności zgodnie z analizą MVP Scoping.
5. Rozpocząć działalność od dwóch pakietów subskrypcyjnych.
6. Wykorzystywać bezpłatne narzędzia podczas niekomercyjnego etapu akademickiego.
7. Nie wdrażać automatycznych integracji z mediami społecznościowymi przed walidacją produktu.
8. Wprowadzać funkcjonalności AI stopniowo.
9. Wykorzystywać istniejące kontakty do pozyskiwania testerów.
10. Śledzić rzeczywisty czas implementacji poszczególnych funkcjonalności w GitHub Issues.

## 19. Resource Risk Analysis – analiza ryzyka zasobowego

| Ryzyko | Poziom | Sposób ograniczenia |
|---|---|---|
| Niedoszacowanie czasu implementacji | Wysoki | Rezerwa czasowa i kontrola zakresu |
| Niewystarczające kompetencje programistyczne | Wysoki | Nauka, dokumentacja i wykorzystanie gotowych rozwiązań |
| Nadmierne obciążenie jednej osoby | Wysoki | Priorytetyzacja zadań i realistyczny harmonogram |
| Problemy z pozyskaniem testerów | Średni | Wykorzystanie kontaktów artystycznych |
| Przekroczenie limitów infrastruktury | Średni | Monitoring i limity zużycia |
| Wzrost kosztów usług zewnętrznych | Średni | Kontrola cenników i rozważenie alternatywnych dostawców |
| Uzależnienie od dostawców technologii | Średni | Standardowe technologie i możliwość eksportu danych |
| Nadmierne koszty funkcjonalności AI | Średni | Limity zapytań i kontrola kosztów |
| Brak środków na utrzymanie aplikacji | Wysoki | Walidacja gotowości do płacenia przed rozbudową produktu |

## 20. Resource Feasibility Score – ocena wykonalności projektu

Poniższa punktacja jest wstępną oceną ekspercką przygotowaną na potrzeby ArtFlow. Skala wynosi od 1 do 10, gdzie wyższy wynik oznacza większą wykonalność.

| Kryterium | Ocena |
|---|---:|
| Dostępność technologii | 9/10 |
| Dopasowanie twórcy do rynku | 9/10 |
| Możliwość samodzielnej realizacji | 8/10 |
| Dostępność zasobów finansowych | 8/10 |
| Potencjał ograniczenia kosztów | 9/10 |
| Wykonalność przyjętego harmonogramu | 7/10 |
| Dostęp do potencjalnych testerów | 8/10 |
| Łatwość dalszego utrzymania | 7/10 |

**Średnia ocena wykonalności: 65 / 8 = 8,13/10 (po zaokrągleniu) – wysoka wykonalność warunkowa.**

ArtFlow jest projektem o stosunkowo wysokiej potencjalnej wykonalności ze względu na dostępność technologii, ograniczony zakres MVP, możliwość wykorzystania gotowej infrastruktury oraz znajomość grupy docelowej przez twórcę.

Ocena nie stanowi jednak potwierdzenia dostępności budżetu ani kompetencji technicznych. Wymaga zweryfikowania po ustaleniu rzeczywistego czasu i zasobów, którymi dysponuje twórczyni.

## 21. Resource Readiness Checklist – lista kontrolna

- [x] Określenie zakresu MVP
- [x] Oszacowanie czasu implementacji
- [x] Określenie potrzebnych kompetencji
- [x] Wstępny wybór technologii
- [x] Oszacowanie kosztów infrastruktury
- [x] Określenie kosztów utrzymania
- [x] Przygotowanie harmonogramu realizacji
- [x] Określenie potencjalnych kanałów pozyskania testerów
- [x] Analiza ryzyka zasobowego
- [ ] Weryfikacja rzeczywistej dostępności czasowej
- [ ] Weryfikacja kompetencji programistycznych
- [ ] Potwierdzenie dostępnego budżetu
- [ ] Ostateczny wybór stosu technologicznego
- [ ] Konfiguracja środowiska programistycznego
- [ ] Pozyskanie pierwszych testerów
- [ ] Stworzenie działającego MVP

## 22. Podsumowanie Resource Analysis

| Element | Przyjęte założenie |
|---|---|
| Wielkość zespołu | 1 osoba |
| Czas implementacji MVP | 180 godzin |
| Czas walidacji i marketingu | 30 godzin |
| Całkowity nakład pracy | 210 godzin |
| Harmonogram bazowy | 7 tygodni przy 30 h tygodniowo |
| Koszt infrastruktury prototypu akademickiego | Od 0 zł |
| Budżet miesięczny wersji komercyjnej | 220 zł |
| Roczny budżet infrastruktury | 2 640 zł |
| Przykładowy próg pokrycia kosztów operacyjnych | 11 płatnych użytkowników |
| Podstawowy czas utrzymania | 10 h miesięcznie |
| Utrzymanie, rozwój i marketing | 20–30 h miesięcznie |
| Najważniejszy zasób | Czas i kompetencje twórcy |
| Przewaga twórcy | Znajomość środowiska artystycznego |
| Ocena wykonalności | 8,13/10 – warunkowa |

## 23. Wnioski końcowe

Analiza Resource Analysis wskazuje, że ArtFlow jest projektem potencjalnie możliwym do zrealizowania przez jednego programistę, bez konieczności zatrudniania dodatkowego zespołu i ponoszenia wysokich początkowych kosztów finansowych. Wykorzystanie gotowych bibliotek programistycznych, zarządzanych usług infrastrukturalnych oraz ograniczenie zakresu MVP pozwalają zmniejszyć zarówno nakład pracy, jak i złożoność techniczną aplikacji.

Najważniejszą przewagą projektu jest znajomość specyfiki działalności artystycznej przez jego twórcę, co może ułatwić identyfikację rzeczywistych potrzeb użytkowników oraz pozyskanie pierwszych testerów.

Największym wyzwaniem pozostaje natomiast odpowiednie zarządzanie czasem, zdobycie niezbędnych kompetencji technicznych i pogodzenie procesu tworzenia aplikacji z jej walidacją oraz późniejszym utrzymaniem.

**Rekomendacja: rozpocząć realizację ArtFlow jako niskokosztowego projektu akademickiego, a inwestowanie w płatną infrastrukturę i rozbudowę funkcjonalności uzależnić od wyników pierwszych testów z malarzami.**

---

**Ograniczenia analizy:** czas realizacji, prognozowane zużycie zasobów, wartość pracy własnej i punktacja wykonalności są szacunkami projektowymi. Ceny głównych usług infrastrukturalnych zweryfikowano podczas wcześniejszej analizy, natomiast dokument resource-analysis.md oraz aktualna zawartość repozytorium ArtFlow nie były dostępne do ponownego odczytu. Analizę oparto na wcześniejszych ustaleniach i dokumencie MVP Scoping. Dokument odtwarza poprzednią analizę w formacie Markdown: elementy interaktywne zastąpiono tabelami, wzorami i przykładami. Przy tworzeniu tego pliku nie przeprowadzano ponownego audytu repozytoriów ani cenników.

### Materiały odniesienia

- [Repozytorium projektu ArtFlow](https://github.com/kropidlowskamarika/ArtFlow-asystent-malarza/tree/main)
- [Resource Analysis – SaaS Architect](https://github.com/krzysztofsaja/architekt-biznesu-saas/blob/main/.agents/skills/saas-architect/references/resource-analysis.md)
- [Vercel Pricing](https://vercel.com/pricing)
- [Vercel Terms of Service](https://vercel.com/legal/terms)
- [Supabase Pricing](https://supabase.com/pricing)
- [Resend Pricing](https://resend.com/pricing)
- [Stripe Payments Pricing](https://stripe.com/en-pl/payments/pricing)
- [Stripe Billing Pricing](https://stripe.com/en-pl/billing/subscriptions/pricing)

**Kolejny rekomendowany etap: Tech Stack Audit** – szczegółowa ocena technologii pod kątem kosztów, możliwości technicznych i łatwości samodzielnej implementacji ArtFlow.
