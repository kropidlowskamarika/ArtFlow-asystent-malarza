# ArtFlow – MVP Scoping

## 1. Cel analizy

Celem analizy MVP Scoping jest określenie minimalnego zakresu funkcjonalności ArtFlow, który pozwoli dostarczyć rzeczywistą wartość użytkownikom, zweryfikować założenia biznesowe oraz ograniczyć czas i koszty związane z tworzeniem aplikacji.

MVP (Minimum Viable Product) powinno umożliwić rozwiązanie najważniejszego problemu grupy docelowej bez konieczności implementowania wszystkich funkcjonalności przewidzianych w docelowej wersji produktu.

Grupą docelową pozostają **malarze tradycyjni tworzący obrazy na indywidualne zamówienie**, którzy samodzielnie odpowiadają za obsługę klientów i realizację zleceń.

Analiza uwzględnia wcześniejsze etapy projektowania ArtFlow: ICP-Persona, Jobs to Be Done oraz Monetization Strategy. Projekt powinien być możliwy do zrealizowania przez jednego programistę, a sztuczna inteligencja powinna pełnić funkcję dodatkową, a nie stanowić podstawy działania aplikacji.

## 2. Core Problem – główny problem

Malarze wykonujący obrazy na indywidualne zamówienie przechowują informacje dotyczące klientów, ustaleń, cen, terminów oraz materiałów referencyjnych w różnych narzędziach. Może to prowadzić do niepotrzebnej straty czasu, trudności organizacyjnych oraz błędów podczas realizacji zamówień.

| Element | Charakterystyka |
|---|---|
| Problem | Rozproszenie informacji dotyczących zamówień malarskich. |
| Grupa docelowa | Niezależni malarze tradycyjni realizujący indywidualne zamówienia. |
| Obecne rozwiązania | Komunikatory, notatniki, kalendarze, arkusze kalkulacyjne. |
| Oczekiwany rezultat | Sprawne zarządzanie całym procesem realizacji zamówienia. |
| Wartość biznesowa | Oszczędność czasu i profesjonalizacja obsługi klientów. |

## 3. Core Value Proposition – główna propozycja wartości

> ArtFlow umożliwia malarzom tworzącym obrazy na indywidualne zamówienie zarządzanie klientami, szczegółami zleceń, materiałami referencyjnymi i terminami w jednym miejscu, dzięki czemu mogą mniej czasu poświęcać na organizację pracy, a więcej na malowanie.

MVP powinno realizować tę propozycję wartości bez konieczności korzystania ze sztucznej inteligencji, automatycznych integracji z mediami społecznościowymi czy zaawansowanych narzędzi analitycznych.

Podstawą analizy jest [MVP Scoping – SaaS Architect](https://github.com/krzysztofsaja/architekt-biznesu-saas/blob/main/.agents/skills/saas-architect/references/mvp-scoping.md). Przyjęto założenie ograniczenia zakresu produktu tak, aby samodzielny programista mógł zweryfikować hipotezę biznesową w ciągu 4–8 tygodni, przy maksymalnym nakładzie około 200 godzin pracy.

## 4. Target Metrics – cele walidacji MVP

**Czy malarze tworzący obrazy na indywidualne zamówienie są gotowi płacić 24 zł miesięcznie za aplikację usprawniającą organizację ich pracy?**

| Metryka | Wartość docelowa |
|---|---:|
| Liczba pierwszych testerów | 10–20 |
| Liczba pierwszych płacących klientów | Minimum 3 |
| Docelowa liczba płacących klientów w kolejnej rundzie walidacji | 10 |
| Time to First Value | Poniżej 5 minut |
| Czas dodawania zamówienia | Poniżej 3 minut |
| Czas odnajdywania informacji o zamówieniu | Poniżej 15 sekund |
| Redukcja czasu poświęcanego na organizację pracy | Minimum 30% |
| Monthly Churn | Poniżej 10% |
| Maksymalny czas budowy MVP | 200 godzin |
| Czas realizacji projektu | 4–8 tygodni |

Wartości stanowią kryteria walidacyjne, a nie potwierdzone wyniki badań.

## 5. Core Loop – podstawowy cykl działania aplikacji

1. **Otrzymanie zamówienia od klienta** – Instagram, Facebook, e-mail lub kontakt bezpośredni.
2. **Dodanie zamówienia do ArtFlow** – dane klienta, opis, cena, termin.
3. **Uzupełnienie materiałów referencyjnych** – zdjęcia, inspiracje i wymagania klienta.
4. **Realizacja obrazu** – aktualizowanie statusu zamówienia.
5. **Zakończenie zamówienia** – przekazanie obrazu klientowi i archiwizacja.
6. Powtórzenie procesu dla kolejnego zamówienia.

### Pierwsza sesja użytkownika

| Czynność | Docelowy czas |
|---|---:|
| Rejestracja i potwierdzenie konta | 1 minuta |
| Dodanie klienta | 30 sekund |
| Utworzenie zamówienia | 2 minuty |
| Dodanie zdjęcia referencyjnego | 30 sekund |
| Wyświetlenie zamówienia na dashboardzie | Natychmiast |
| **Łącznie** | **Około 4 minut** |

Użytkownik powinien otrzymać pierwszą wartość jeszcze podczas pierwszej sesji.

## 6. Feature Audit – audyt funkcjonalności

Każdą funkcjonalność należy ocenić pod kątem znaczenia dla podstawowej wartości produktu, czasu implementacji, wpływu na pierwsze doświadczenie użytkownika oraz możliwości przeprowadzenia walidacji bez programowania.

| Funkcjonalność | Niezbędna? | Możliwa walidacja bez budowy? | Decyzja |
|---|---|---|---|
| Rejestracja i logowanie | Tak | Tak | MVP |
| Baza klientów | Tak | Tak | MVP – uproszczona |
| Zarządzanie zamówieniami | Tak | Tak | MVP |
| Dashboard zamówień | Tak | Tak | MVP |
| Statusy realizacji | Tak | Tak | MVP |
| Terminy realizacji | Tak | Tak | MVP |
| Materiały referencyjne | Tak | Tak | MVP |
| Zapisywanie ceny obrazu | Tak | Tak | MVP |
| Wyszukiwanie i filtrowanie | Tak | Tak | MVP – podstawowe |
| Archiwizacja zamówień | Tak | Tak | MVP |
| System subskrypcji | Tak – walidacja biznesowa | Tak | MVP |
| Kontrola zaliczek i płatności | Nie | Tak | Tier 2 |
| Przypomnienia e-mail | Nie | Tak | Tier 2 |
| Kalendarz zamówień | Nie | Tak | Tier 2 |
| Kalkulator wycen | Nie | Tak | Tier 2 |
| Eksport raportów biznesowych | Nie | Tak | Tier 2 |
| Asystent AI | Nie | Tak | Tier 3 |
| Statystyki działalności | Nie | Tak | Tier 3 |
| Planowanie publikacji w social media | Nie | Tak | Tier 3 |
| Integracja z Instagramem | Nie | Częściowo | Tier 3 |
| Aplikacja mobilna | Nie | Tak | Wykluczona z MVP |
| Generowanie obrazów przez AI | Nie | Tak | Wykluczone |

## 7. Tier Structure – podział funkcjonalności

### Tier 1 – Must-Have (MVP)

1. **Zarządzanie kontem użytkownika:** rejestracja, logowanie, wylogowanie, potwierdzenie adresu e-mail i odzyskiwanie hasła.
2. **Baza klientów:** dodawanie, edytowanie i wyświetlanie podstawowych danych klientów oraz ich zamówień.
3. **Zarządzanie zamówieniami:** tworzenie kart zamówień, zapisywanie wymagań klienta, techniki malarskiej, wymiarów obrazu, ceny i terminu realizacji.
4. **Dashboard zamówień:** wyświetlanie aktywnych zamówień, terminów, statusów, podstawowe wyszukiwanie i filtrowanie.
5. **Materiały referencyjne:** dodawanie, wyświetlanie i usuwanie zdjęć przypisanych do konkretnych zamówień.
6. **System monetyzacji:** obsługa pakietów Free i Starter, limitów aktywnych zamówień oraz płatnej subskrypcji.

Sześć podstawowych modułów wspólnie umożliwia realizację głównego zadania użytkownika.

### Tier 2 – Should-Have (pierwsza aktualizacja)

| Funkcjonalność | Wartość dla użytkownika |
|---|---|
| Kontrola zaliczek i płatności | Monitorowanie należności od klientów. |
| Przypomnienia o terminach | Ograniczenie ryzyka opóźnień. |
| Widok kalendarza | Łatwiejsze planowanie pracy. |
| Kalkulator wycen | Usprawnienie ustalania cen obrazów. |
| Eksport raportów CSV | Możliwość dalszej analizy działalności. |
| Dokumentacja fotograficzna postępów | Zapisywanie kolejnych etapów powstawania obrazu. |
| Logowanie przez Google | Uproszczenie procesu rejestracji. |
| Subskrypcja roczna | Zwiększenie elastyczności rozliczeń. |

### Tier 3 – Nice-to-Have (rozwój produktu)

| Funkcjonalność | Wartość dla użytkownika |
|---|---|
| Asystent AI | Porządkowanie ustaleń z klientami. |
| Generowanie opisów obrazów przez AI | Wsparcie promocji działalności artystycznej. |
| Planowanie publikacji w mediach społecznościowych | Regularność publikowania treści. |
| Analiza statystyk działalności | Monitorowanie rozwoju działalności. |
| Integracja z Instagramem i Facebookiem | Ograniczenie ręcznego przepisywania informacji. |
| Analiza rentowności zamówień | Lepsza kontrola kosztów i przychodów. |
| Automatyczne generowanie ofert | Usprawnienie komunikacji z klientami. |
| Pakiet Pro | Monetyzacja zaawansowanych funkcjonalności. |

Funkcjonalności związane z mediami społecznościowymi mogą stanowić dodatkowy kierunek rozwoju, jednak nie powinny zwiększać zakresu początkowego MVP.

## 8. MoSCoW – priorytetyzacja wymagań

### M – Must Have

- Rejestracja i logowanie.
- Baza klientów.
- Tworzenie i edytowanie zamówień.
- Statusy i terminy realizacji.
- Materiały referencyjne.
- Zapisywanie ceny obrazu.
- Dashboard, wyszukiwanie i filtrowanie.
- Archiwizacja zamówień.
- Pakiety Free i Starter.
- Bezpieczeństwo i prywatność danych.

### S – Should Have

- Kontrola płatności i zaliczek.
- Przypomnienia o terminach.
- Kalendarz zamówień.
- Kalkulator wycen.
- Eksport raportów biznesowych.
- Dokumentacja fotograficzna postępów.

### C – Could Have

- Asystent AI.
- Statystyki działalności.
- Planowanie publikacji.
- Generowanie opisów obrazów.
- Automatyczne przygotowywanie ofert.
- Integracje z mediami społecznościowymi.

### W – Won't Have

- Natywna aplikacja mobilna.
- Marketplace obrazów.
- Rozbudowany sklep internetowy.
- Generowanie obrazów przez AI.
- Wbudowany komunikator.
- System wieloosobowych zespołów.
- Rozbudowany system księgowy.

## 9. Product Structure – struktura aplikacji

MVP ArtFlow powinno posiadać prostą strukturę nawigacyjną, ograniczoną do najważniejszych obszarów działalności użytkownika.

```mermaid
flowchart TD
    A[ArtFlow] --> B[Dashboard]
    A --> C[Zamówienia]
    A --> D[Klienci]
    A --> E[Ustawienia konta]
    A --> F[Subskrypcja]
    B --> B1[Aktywne zlecenia, terminy i statusy]
    C --> C1[Nowe zamówienie, karta zamówienia, archiwum]
    D --> D1[Lista klientów, nowy klient, historia zleceń]
```

| Widok | Przeznaczenie |
|---|---|
| Landing page | Prezentacja aplikacji i jej wartości. |
| Rejestracja / logowanie | Uzyskanie dostępu do aplikacji. |
| Dashboard | Podsumowanie aktywnych zamówień. |
| Zamówienia | Lista wszystkich zamówień. |
| Karta zamówienia | Szczegóły konkretnego obrazu. |
| Klienci | Zarządzanie bazą klientów. |
| Karta klienta | Dane klienta i historia zamówień. |
| Cennik i subskrypcja | Wybór i zarządzanie pakietem. |
| Ustawienia | Zarządzanie kontem użytkownika. |

Formularze dodawania klientów i zamówień mogą być elementami istniejących widoków, bez tworzenia dodatkowych podstron.

## 10. Core Feature – projekt karty zamówienia

Karta zamówienia powinna stanowić najważniejszy element ArtFlow. To właśnie w niej użytkownik będzie przechowywał wszystkie informacje potrzebne do wykonania obrazu.

### Przykładowa karta zamówienia – #0001

**Portret rodzinny – w trakcie realizacji**

| Pole | Przykładowa wartość |
|---|---|
| Klient | Anna Kowalska |
| Termin realizacji | 15.02.2027 |
| Technika malarska | Olej na płótnie |
| Wymiary | 50 × 70 cm |
| Ustalona cena | 850 zł |
| Data przyjęcia | 20.12.2026 |
| Opis | Portret przedstawiający trzy osoby. Stonowana kolorystyka, jasne tło, realistyczny styl. Obraz przeznaczony na prezent. |
| Materiały referencyjne | Zdjęcie 1, zdjęcie 2, inspiracja |
| Dodatkowe ustalenia | Klient prosi o przesłanie zdjęcia ukończonego obrazu przed odbiorem. |

*Makieta poglądowa – dane fikcyjne.*

### Dane przechowywane w karcie zamówienia

| Pole | Typ danych | Wymagane |
|---|---|---|
| Nazwa zamówienia | Tekst | Tak |
| Klient | Powiązanie z bazą klientów | Tak |
| Opis zamówienia | Tekst | Nie |
| Technika malarska | Tekst | Nie |
| Wymiary obrazu | Tekst | Nie |
| Cena | Liczba | Nie |
| Data przyjęcia | Data | Automatycznie |
| Termin realizacji | Data | Nie |
| Status | Lista wyboru | Tak |
| Materiały referencyjne | Pliki graficzne | Nie |
| Dodatkowe ustalenia | Tekst | Nie |

Ograniczenie liczby obowiązkowych pól pozwoli szybko zarejestrować zamówienie, nawet jeżeli nie wszystkie szczegóły zostały jeszcze ustalone.

### Statusy zamówienia

1. **Nowe** – zamówienie zostało zarejestrowane.
2. **Oczekujące na realizację** – szczegóły zostały ustalone.
3. **W trakcie realizacji** – malarz rozpoczął pracę.
4. **Gotowe do odbioru** – obraz został ukończony.
5. **Zakończone** – obraz został przekazany klientowi.

Dodatkowy status: Anulowane. Statusy powinny być aktualizowane ręcznie, bez rozbudowanych mechanizmów automatyzacji.

## 11. Technical MVP Map – mapa techniczna i czas implementacji

Szacunki zakładają wykorzystanie gotowych bibliotek, komponentów interfejsu oraz zarządzanych usług infrastrukturalnych.

| Funkcjonalność | Tier | Czas (h) | Decyzja |
|---|---:|---:|---|
| Konfiguracja projektu | 1 | 4 | MVP |
| Rejestracja i logowanie | 1 | 6 | MVP |
| Potwierdzenie e-mail i reset hasła | 1 | 3 | MVP |
| Projekt bazy danych | 1 | 5 | MVP |
| Baza klientów | 1 | 12 | MVP |
| Zarządzanie zamówieniami | 1 | 22 | MVP |
| Karta zamówienia | 1 | 12 | MVP |
| Dashboard | 1 | 12 | MVP |
| Statusy i terminy | 1 | 6 | MVP |
| Materiały referencyjne | 1 | 10 | MVP |
| Wyszukiwanie i filtrowanie | 1 | 5 | MVP |
| Archiwizacja zamówień | 1 | 3 | MVP |
| Limity pakietów | 1 | 5 | MVP |
| Integracja płatności | 1 | 10 | MVP |
| Eksport danych użytkownika | 1 | 3 | MVP |
| Landing page i cennik | 1 | 6 | MVP |
| Responsywność i dostępność | 1 | 8 | MVP |
| Bezpieczeństwo i walidacja danych | 1 | 8 | MVP |
| Testowanie aplikacji | 1 | 12 | MVP |
| Wdrożenie produkcyjne | 1 | 4 | MVP |
| Dokumentacja | 1 | 4 | MVP |
| Rezerwa czasowa | 1 | 20 | MVP |
| **Łącznie** | | **180** | |

Szacowany czas budowy: 180 h. Maksymalny budżet czasowy: 200 h. Wykorzystanie: 90%. Pozostaje dodatkowe 20 godzin do limitu metodycznego.

### Podział czasu według obszarów

| Obszar | Godziny |
|---|---:|
| Główne funkcjonalności | 82 |
| Infrastruktura i konta | 22 |
| Monetyzacja | 15 |
| Interfejs i dostępność | 14 |
| Bezpieczeństwo i eksport danych | 11 |
| Testy i dokumentacja | 16 |
| Rezerwa | 20 |
| **Łącznie** | **180** |

Bezpośrednia implementacja głównych funkcjonalności stanowi około 46% całkowitego czasu. Po wyłączeniu rezerwy czasowej jest to około 51%. Nie osiąga to zalecanego w metodyce poziomu 60%, dlatego warto dodatkowo uprościć infrastrukturę, formularze i system rozliczeniowy, zamiast ograniczać bezpieczeństwo aplikacji.

## 12. What's Intentionally Cut – świadome ograniczenie zakresu

Zgodnie z zasadą 80/20 należy skoncentrować się na funkcjonalnościach zapewniających największą wartość przy możliwie niewielkiej złożoności technicznej.

| Rozbudowane rozwiązanie | Uproszczone rozwiązanie MVP |
|---|---|
| Rozbudowany CRM | Podstawowa baza klientów. |
| Interaktywny kalendarz | Lista zamówień uporządkowana według terminów. |
| System Kanban z przeciąganiem kart | Lista zamówień i zmiana statusu. |
| Automatyczna synchronizacja wiadomości | Ręczne wprowadzanie ustaleń. |
| Automatyczny kalkulator wycen | Pole z ustaloną ceną obrazu. |
| Rozbudowana galeria obrazów | Zdjęcia przypisane do zamówienia. |
| System księgowy | Zapisywanie ceny zamówienia. |
| Zaawansowany system uprawnień | Jeden właściciel każdego konta i jego danych. |
| Własny system płatności | Zewnętrzny operator płatności. |
| Trzy pakiety subskrypcyjne | Free i Starter. |
| Asystent AI | Ręczne zapisywanie ustaleń. |
| Natywna aplikacja mobilna | Responsywna aplikacja internetowa. |
| Wbudowany system obsługi klienta | Kontakt przez e-mail. |

Nie należy tworzyć funkcjonalności AI przed potwierdzeniem, że podstawowa wersja ArtFlow rozwiązuje rzeczywisty problem użytkowników.

## 13. Tech Stack – proponowany stos technologiczny

| Obszar | Technologia | Przeznaczenie |
|---|---|---|
| Frontend | Next.js / React | Interfejs użytkownika. |
| Język programowania | TypeScript | Implementacja aplikacji. |
| Stylowanie | Tailwind CSS | Wygląd interfejsu. |
| Komponenty UI | shadcn/ui | Gotowe komponenty. |
| Backend | Next.js + Supabase | Logika biznesowa. |
| Baza danych | PostgreSQL | Przechowywanie danych. |
| Authentication | Supabase Auth | Rejestracja i logowanie. |
| Storage | Supabase Storage | Materiały referencyjne. |
| Payments | Stripe Checkout + Billing | Obsługa subskrypcji. |
| Hosting | Vercel | Wdrożenie aplikacji. |
| Email | Resend | Wiadomości systemowe. |
| Version Control | Git / GitHub | Kontrola wersji. |
| Testing | Vitest / Playwright | Testowanie aplikacji. |

```mermaid
flowchart TD
    A[Użytkownik] --> B[Next.js / React – Vercel]
    B --> C[Supabase]
    B --> D[Stripe – subskrypcje]
    B --> E[Resend – e-mail]
    C --> F[PostgreSQL – baza danych]
    C --> G[Auth – uwierzytelnianie]
    C --> H[Storage – zdjęcia]
```

Ostateczny wybór technologii powinien zostać zweryfikowany podczas kolejnego etapu Tech Stack Audit, z uwzględnieniem umiejętności programisty, aktualnych limitów usług oraz kosztów komercyjnego wykorzystania.

## 14. Data Model – minimalny model danych

| Encja | Przeznaczenie |
|---|---|
| Profiles | Dane kont użytkowników aplikacji. |
| Clients | Dane klientów poszczególnych malarzy. |
| Orders | Informacje dotyczące zamówień. |
| Order Attachments | Informacje o materiałach referencyjnych. |
| Subscriptions | Informacje o pakietach i subskrypcjach. |

```mermaid
erDiagram
    PROFILES ||--o{ CLIENTS : posiada
    PROFILES ||--o{ ORDERS : posiada
    PROFILES ||--o{ SUBSCRIPTIONS : posiada
    CLIENTS ||--o{ ORDERS : zamawia
    ORDERS ||--o{ ORDER_ATTACHMENTS : zawiera
    PROFILES {
        uuid id PK
        string display_name
        datetime created_at
    }
    CLIENTS {
        uuid id PK
        uuid user_id FK
        string name
        string email
        string phone
        string notes
    }
    ORDERS {
        uuid id PK
        uuid user_id FK
        uuid client_id FK
        string title
        decimal price
        date deadline
        string status
        string description
    }
    SUBSCRIPTIONS {
        uuid id PK
        uuid user_id FK
        string plan
        string status
        string stripe_subscription_id
    }
    ORDER_ATTACHMENTS {
        uuid id PK
        uuid order_id FK
    }
```

Uproszczony diagram relacji encji (ERD) nie przedstawia wszystkich pól technicznych. Każdy klient, zamówienie i materiał referencyjny musi być przypisany do właściciela konta. Użytkownik nie może mieć dostępu do danych innych malarzy.

## 15. Monetization Scope – monetyzacja w MVP

Zgodnie z wcześniejszą analizą Monetization Strategy pierwsza wersja ArtFlow powinna zawierać wyłącznie dwa pakiety.

| Funkcjonalność | Free | Starter |
|---|---|---|
| Cena | 0 zł, bezterminowo | 24 zł/mies., subskrypcja miesięczna |
| Aktywne zamówienia | 3 | 20 |
| Baza klientów | 10 | Bez limitu |
| Statusy i terminy | Tak | Tak |
| Miejsce na zdjęcia | 100 MB | 2 GB |
| Historia zamówień | Tak | Tak |

W początkowym MVP płatny pakiet będzie różnił się przede wszystkim limitami. Przypomnienia, kalkulator wycen oraz kontrola płatności zostaną dodane w kolejnych aktualizacjach. Stanowi to uproszczenie względem docelowej strategii monetyzacji. Należy zweryfikować, czy same zwiększone limity będą wystarczającym argumentem do zakupu abonamentu.

## 16. Development Roadmap – harmonogram realizacji

| Tydzień | Zakres prac | Kamień milowy | Czas |
|---|---|---|---:|
| 1 | Konfiguracja, baza danych, konta, klienci | Działające konta i baza klientów | 30 h |
| 2 | Zarządzanie zamówieniami | Możliwość tworzenia zamówień | 30 h |
| 3 | Karta zamówienia, zdjęcia, dashboard | Działający Core Loop | 30 h |
| 4 | Filtrowanie, archiwizacja, płatności | Działająca monetyzacja | 30 h |
| 5 | Interfejs, bezpieczeństwo, testy | Wersja beta | 30 h |
| 6 | Poprawki, dokumentacja, wdrożenie | Uruchomienie MVP | 30 h |
| **Łącznie** | | | **180 h** |

### Harmonogram obszarów prac (6 tygodni)

| Obszar | T1 | T2 | T3 | T4 | T5 | T6 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Konfiguracja i konta | ● | | | | | |
| Baza klientów | ● | | | | | |
| Zamówienia | | ● | ● | | | |
| Materiały referencyjne | | | ● | | | |
| Dashboard | | | ● | ● | | |
| Monetyzacja | | | | ● | | |
| UI i bezpieczeństwo | | | | ● | ● | |
| Testowanie | | | | | ● | ● |
| Wdrożenie | | | | | | ● |

### Kalkulator czasu realizacji

- Czas realizacji (tygodnie) = szacowany nakład pracy / liczba godzin pracy tygodniowo, zaokrąglony w górę.
- Czas realizacji (miesiące) = nakład pracy / liczba godzin pracy tygodniowo / 4,345.
- Przykład: 180 h / 30 h tygodniowo = 6 tygodni, około 1,4 miesiąca.

Jeśli nakład przekracza 200 godzin lub przy dostępności programisty termin przekracza 8 tygodni, należy ponownie ograniczyć zakres MVP.

## 17. Red Lines – elementy, których nie wolno usuwać

| Obszar | Minimalne wymaganie |
|---|---|
| Core Feature | Działający proces zarządzania zamówieniami. |
| Walidacja danych | Sprawdzanie poprawności formularzy. |
| Uwierzytelnianie | Bezpieczne logowanie i odzyskiwanie dostępu. |
| Autoryzacja | Izolacja danych poszczególnych użytkowników. |
| Bezpieczeństwo plików | Prywatne przechowywanie zdjęć referencyjnych. |
| HTTPS | Szyfrowanie połączenia. |
| RODO | Odpowiednie zasady przetwarzania danych osobowych. |
| Dostępność | Obsługa klawiaturą, czytelne formularze i odpowiedni kontrast. |
| Płatności | Działająca obsługa płatnego abonamentu. |
| Kopie zapasowe | Możliwość odzyskania danych po awarii. |
| Zarządzanie danymi | Możliwość eksportu i usunięcia danych użytkownika. |
| Koszty infrastruktury | Docelowo około 20 USD miesięcznie lub mniej na początkowym etapie. |

Ograniczenie zakresu MVP nie powinno odbywać się kosztem poprawności działania ani bezpieczeństwa użytkowników. Podstawowa responsywność i dostępność pozostają częścią MVP.

## 18. Manual Operation – walidacja przed programowaniem

| Eksperyment | Narzędzie | Cel |
|---|---|---|
| Wywiady z malarzami | Rozmowy indywidualne | Potwierdzenie problemu. |
| Symulacja ArtFlow | Google Sheets | Sprawdzenie wartości centralizacji informacji. |
| Makieta interfejsu | Figma | Weryfikacja struktury aplikacji. |
| Landing page | Prosta strona z formularzem | Pomiar zainteresowania produktem. |
| Test cennika | Makieta Free i Starter | Wstępna ocena gotowości do zapłaty. |
| Test użyteczności | Klikalny prototyp | Sprawdzenie łatwości dodawania zamówień. |

Przeprowadzenie eksperymentów może pozwolić wyeliminować niepotrzebne funkcjonalności przed rozpoczęciem programowania.

## 19. Beta Testing – testowanie MVP

Pierwsza wersja ArtFlow powinna zostać udostępniona grupie 10–20 malarzy odpowiadających wcześniej zdefiniowanemu profilowi ICP.

### Scenariusze testowe

| Scenariusz | Kryterium sukcesu |
|---|---|
| Utworzenie konta | Użytkownik samodzielnie uzyskuje dostęp do aplikacji. |
| Dodanie klienta | Dane zostają poprawnie zapisane. |
| Utworzenie zamówienia | Zamówienie zostaje dodane w mniej niż 3 minuty. |
| Dodanie zdjęcia | Materiał jest dostępny w karcie zamówienia. |
| Odnalezienie zamówienia | Użytkownik odnajduje informacje w mniej niż 15 sekund. |
| Zmiana statusu | Aktualny status jest widoczny na dashboardzie. |
| Zakończenie zamówienia | Zamówienie trafia do historii. |
| Zakup subskrypcji | Pakiet Starter zostaje poprawnie aktywowany. |
| Anulowanie subskrypcji | Użytkownik samodzielnie zarządza abonamentem. |
| Próba dostępu do cudzych danych | System odrzuca niedozwolone żądanie. |

Testowanie powinno obejmować zarówno poprawność techniczną, jak i rzeczywistą przydatność aplikacji w codziennej pracy malarza.

## 20. Post-Launch Metrics – monitorowanie po wdrożeniu

| Metryka | Cel | Znaczenie |
|---|---:|---|
| Time to First Value | Poniżej 5 min | Łatwość rozpoczęcia korzystania. |
| Activation Rate | Minimum 70% | Odsetek użytkowników dodających pierwsze zamówienie. |
| Weekly Retention | Minimum 50% | Powracanie aktywowanych użytkowników. |
| Free-to-Paid Conversion | Docelowo 5% | Gotowość do zakupu abonamentu. |
| Monthly Churn | Poniżej 10% | Utrzymanie płacących klientów. |
| Efficiency | Minimum 30% | Oszczędność czasu organizacyjnego. |
| Support Load | Poniżej 2 h tygodniowo podczas bety | Obciążenie twórcy aplikacji. |
| Feature Requests | 3 najczęściej zgłaszane potrzeby | Kierunek dalszego rozwoju. |

### Scale, Pivot or Kill – decyzja o przyszłości produktu

- **SCALE – rozwój produktu:** użytkownicy regularnie korzystają z ArtFlow, potwierdzają oszczędność czasu i dokonują rzeczywistych zakupów. Można rozpocząć implementację Tier 2.
- **PIVOT – zmiana kierunku:** problem istnieje, ale użytkownicy nie korzystają regularnie z aplikacji lub nie chcą płacić. Należy zmienić funkcjonalności, sposób obsługi, segment klientów lub strategię cenową.
- **KILL – zakończenie projektu:** kolejne eksperymenty nie potwierdzają występowania istotnego problemu ani gotowości użytkowników do korzystania z rozwiązania. Dalsza rozbudowa produktu nie ma uzasadnienia biznesowego.

Decyzja nie powinna opierać się wyłącznie na pojedynczym wskaźniku uzyskanym w niewielkiej grupie testerów.

## 21. Risk Analysis – analiza ryzyka

| Ryzyko | Poziom | Sposób ograniczenia |
|---|---|---|
| Nadmierny zakres MVP | Wysoki | Przestrzeganie priorytetów MoSCoW. |
| Przekroczenie czasu implementacji | Wysoki | Gotowe komponenty i usługi zewnętrzne. |
| Niska gotowość do zapłaty | Wysoki | Wczesna walidacja cennika. |
| Brak regularnego korzystania | Wysoki | Testowanie rzeczywistych zamówień. |
| Zbyt skomplikowany interfejs | Średni | Ograniczenie liczby obowiązkowych pól. |
| Problemy z przechowywaniem zdjęć | Średni | Limity rozmiaru i przestrzeni. |
| Nieautoryzowany dostęp do danych | Wysoki | Polityki dostępu i testy bezpieczeństwa. |
| Problemy z integracją płatności | Średni | Wykorzystanie Stripe Checkout. |
| Nadmierne koszty infrastruktury | Średni | Monitoring wykorzystania zasobów. |
| Rozbudowa AI przed walidacją | Wysoki | Przeniesienie AI do Tier 3. |

## 22. MVP Readiness Checklist – lista kontrolna

- [x] Zdefiniowanie głównego problemu użytkownika
- [x] Określenie grupy docelowej
- [x] Zdefiniowanie Core Loop
- [x] Określenie funkcjonalności Tier 1
- [x] Przeprowadzenie klasyfikacji MoSCoW
- [x] Ograniczenie szacowanego czasu budowy do 200 godzin
- [ ] Przeznaczenie minimum 60% czasu na Core Feature
- [x] Wstępny wybór stosu technologicznego
- [x] Przygotowanie modelu danych
- [x] Określenie strategii monetyzacji
- [x] Przygotowanie harmonogramu realizacji
- [x] Określenie mierników sukcesu
- [x] Przygotowanie planu pozyskania testerów
- [x] Przygotowanie strategii Scale, Pivot or Kill
- [ ] Przeprowadzenie wywiadów z malarzami
- [ ] Potwierdzenie gotowości do zapłaty
- [ ] Przygotowanie i przetestowanie prototypu
- [ ] Implementacja MVP
- [ ] Testy bezpieczeństwa i użyteczności
- [ ] Wdrożenie produkcyjne
- [ ] Pozyskanie pierwszych płacących klientów

## 23. Podsumowanie MVP ArtFlow

| Element | Przyjęte założenie |
|---|---|
| Nazwa produktu | ArtFlow – asystent malarza |
| Grupa docelowa | Malarze tradycyjni tworzący obrazy na indywidualne zamówienie |
| Główny problem | Rozproszenie informacji dotyczących zamówień |
| Core Feature | Zarządzanie procesem realizacji zamówienia |
| Forma produktu | Responsywna aplikacja internetowa SaaS |
| Liczba podstawowych modułów | 6 |
| Szacowany czas implementacji | 180 godzin |
| Harmonogram | 6 tygodni przy 30 h tygodniowo |
| Model biznesowy | Freemium |
| Pakiet darmowy | Free – 0 zł |
| Pakiet płatny | Starter – 24 zł/mies. |
| Liczba pierwszych testerów | 10–20 |
| Pierwszy cel sprzedażowy | Minimum 3 płacących klientów |
| Rola AI | Dodatkowa funkcjonalność po walidacji MVP |
| Integracje z social media | Poza zakresem MVP |

## 24. Wnioski końcowe

Analiza MVP Scoping wskazuje, że pierwsza wersja ArtFlow powinna koncentrować się na rozwiązaniu jednego konkretnego problemu, jakim jest organizacja procesu realizacji indywidualnych zamówień malarskich. Podstawowe funkcjonalności aplikacji powinny umożliwiać zarządzanie klientami, zapisywanie szczegółów zamówień, przechowywanie materiałów referencyjnych oraz kontrolowanie terminów i statusów realizacji.

Funkcjonalności związane ze sztuczną inteligencją, mediami społecznościowymi, automatyzacją oraz zaawansowaną analizą działalności powinny być wdrażane dopiero po potwierdzeniu wartości biznesowej podstawowej wersji produktu.

Najważniejszym celem MVP nie jest stworzenie kompletnego asystenta malarza, lecz zweryfikowanie, czy potencjalni użytkownicy dostrzegają wystarczającą wartość w ArtFlow, aby regularnie korzystać z aplikacji i ponosić koszty subskrypcji.

**Definicja MVP ArtFlow w jednym zdaniu:**

> ArtFlow to aplikacja internetowa umożliwiająca malarzom tworzącym obrazy na indywidualne zamówienie zarządzanie klientami, szczegółami zleceń, materiałami referencyjnymi i terminami realizacji w jednym miejscu.

---

**Ograniczenia analizy:** Zaproponowany stos technologiczny, harmonogram, model danych, zakres funkcjonalności oraz szacunek 180 godzin są wstępnymi decyzjami projektowymi. Nie uwzględniają jeszcze rzeczywistego poziomu umiejętności programisty ani wyników badań użytkowników. Świadomie pozostawiono podstawową responsywność i dostępność w MVP oraz dostosowano kryteria sprzedażowe do wcześniejszej strategii monetyzacji. Dokument odtwarza poprzednią analizę w formacie Markdown: elementy interaktywne zastąpiono tabelami, diagramami Mermaid, listami i wzorami. Repozytoriów nie weryfikowano ponownie przy tworzeniu tego pliku.

**Materiały odniesienia:**

- [Repozytorium projektu ArtFlow](https://github.com/kropidlowskamarika/ArtFlow-asystent-malarza/tree/main)
- [MVP Scoping – SaaS Architect](https://github.com/krzysztofsaja/architekt-biznesu-saas/blob/main/.agents/skills/saas-architect/references/mvp-scoping.md)

**Kolejny etap: User Journey Map** – szczegółowa analiza ścieżki użytkownika, jego interakcji z aplikacją oraz potencjalnych trudności na poszczególnych etapach korzystania z ArtFlow.
