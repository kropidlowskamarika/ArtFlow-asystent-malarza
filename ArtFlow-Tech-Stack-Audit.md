# ArtFlow – Tech Stack Audit

## 1. Cel analizy

Celem Tech Stack Audit jest dobór technologii, które pozwolą stworzyć, wdrożyć i rozwijać ArtFlow przy możliwie niskich kosztach, ograniczonej złożoności technicznej oraz stosunkowo krótkim czasie implementacji.

Wybór technologii powinien wynikać z rzeczywistych potrzeb produktu, a nie z ich popularności czy stopnia zaawansowania.

W przypadku ArtFlow szczególnie istotne są:

- możliwość samodzielnej realizacji projektu;
- ograniczenie czasu budowy MVP do 200 godzin;
- niski koszt infrastruktury;
- bezpieczeństwo danych klientów i materiałów referencyjnych;
- możliwość wdrożenia modelu subskrypcyjnego;
- łatwość dalszego rozwoju aplikacji;
- możliwość późniejszego wykorzystania agentów AI.

Analiza opiera się na wcześniejszych dokumentach MVP Scoping, Resource Analysis oraz Monetization Strategy. Dokument [tech-stack-audit.md](https://github.com/krzysztofsaja/architekt-biznesu-saas/blob/main/.agents/skills/saas-architect/references/tech-stack-audit.md) nie był dostępny do ponownego odczytu, dlatego audyt dostosowano do ArtFlow, bez gwarancji odwzorowania dokładnej struktury aktualnej procedury.

## 2. Project Requirements – wymagania technologiczne

| Kryterium | Wymagania ArtFlow |
|---|---|
| Rodzaj aplikacji | Responsywna aplikacja internetowa SaaS |
| Wielkość zespołu | 1 osoba |
| Czas budowy MVP | Około 180 godzin |
| Architektura | Prosta, modularna |
| Uwierzytelnianie | Rejestracja i logowanie użytkowników |
| Baza danych | Relacyjna |
| Przechowywanie plików | Zdjęcia i materiały referencyjne |
| Płatności | Subskrypcje miesięczne |
| Model biznesowy | Freemium |
| Pierwsi testerzy | 10–20 osób |
| Rynek początkowy | Polska |
| AI | Dodatkowe wsparcie organizacji zamówień |
| Integracja z social media | Poza podstawowym zakresem MVP |

ArtFlow nie wymaga infrastruktury przeznaczonej do obsługi milionów użytkowników, rozbudowanych mikroserwisów, samodzielnego trenowania modeli AI ani przetwarzania danych w czasie rzeczywistym.

## 3. Tech Stack Recommendation – rekomendowany stos technologiczny

| Technologia | Przeznaczenie |
|---|---|
| Next.js | Frontend i backend |
| TypeScript | Język programowania |
| Tailwind CSS | Stylowanie interfejsu |
| shadcn/ui | Komponenty UI |
| Supabase | Baza danych, logowanie i pliki |
| PostgreSQL | Relacyjna baza danych |
| Stripe | Subskrypcje |
| Vercel | Hosting |
| Resend | Wiadomości e-mail |
| GitHub | Kontrola wersji i zadania |

Podstawą rekomendowanego rozwiązania jest **Next.js + TypeScript + Supabase**. Pozostałe technologie stanowią rozszerzenie tego środowiska o konkretne funkcjonalności.

## 4. Architecture Audit – wybór architektury systemu

### Porównanie dostępnych architektur

| Architektura | Zalety | Wady | Dopasowanie |
|---|---|---|---:|
| Modular Monolith | Prosta implementacja i wdrożenie, jeden projekt | Wymaga utrzymania odpowiedniej struktury kodu | 10/10 |
| Microservices | Niezależny rozwój poszczególnych usług | Wysoka złożoność i koszty | 2/10 |
| Serverless | Ograniczona konieczność zarządzania serwerami | Limity usług i zależność od dostawców | 9/10 |
| Traditional Monolith | Prosta struktura początkowa | Ryzyko trudności przy dalszej rozbudowie | 7/10 |
| Event-Driven | Możliwość obsługi rozbudowanej automatyzacji | Nadmierna złożoność dla MVP | 3/10 |

### Rekomendacja: Modular Monolith + Managed Services

ArtFlow powinien być tworzony jako jedna aplikacja podzielona na logiczne moduły, wykorzystująca zewnętrzne, zarządzane usługi infrastrukturalne. Może być wdrażany w środowisku serverless, ponieważ jest to sposób uruchamiania aplikacji, a nie konkurencyjny sposób organizacji jej kodu.

```mermaid
flowchart TD
    U[Użytkownik: komputer lub telefon] --> A
    subgraph A[Next.js – ArtFlow, hosting Vercel]
        D[Dashboard]
        O[Zamówienia]
        C[Klienci]
        M[Materiały]
        K[Konto]
        S[Subskrypcja]
    end
    A --> B[Supabase]
    A --> P[Stripe]
    A --> E[Resend – wiadomości systemowe]
    B --> DB[PostgreSQL]
    B --> AUTH[Auth]
    B --> STORAGE[Storage]
    P --> CHECKOUT[Checkout]
    P --> BILLING[Billing]
    P --> WEBHOOKS[Webhooks]
```

**Uzasadnienie wyboru:**

- Brak konieczności utrzymywania oddzielnych aplikacji frontendowej i backendowej.
- Jeden główny kod źródłowy w repozytorium GitHub.
- Łatwiejsze testowanie i wdrażanie zmian.
- Możliwość stopniowego dodawania funkcjonalności.
- Brak konieczności zarządzania własną infrastrukturą serwerową.

## 5. Frontend Audit – wybór technologii frontendowej

### Porównanie rozwiązań

| Technologia | Łatwość wdrożenia | Wsparcie rozwoju | Dopasowanie |
|---|---|---|---:|
| HTML, CSS, JavaScript | Wysoka przy prostych stronach | Średnie | 5/10 |
| React + Vite | Wysoka | Wysokie | 9/10 |
| Next.js | Wysoka przy znajomości React | Bardzo wysokie | 10/10 |
| Vue.js + Nuxt | Średnia | Wysokie | 8/10 |
| Angular | Niska dla początkującego | Wysokie | 5/10 |
| SvelteKit | Średnia | Wysokie | 8/10 |

### Rekomendacja: Next.js + React

Next.js pozwala połączyć tworzenie interfejsu użytkownika z implementacją logiki po stronie serwera. App Router umożliwia organizowanie podstron na podstawie struktury plików oraz łączenie komponentów serwerowych i interaktywnych komponentów klienckich.

Źródła: [Next.js App Router](https://nextjs.org/docs/app), [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components).

W przypadku ArtFlow technologia ta zostanie wykorzystana do stworzenia:

- landing page;
- panelu logowania i rejestracji;
- dashboardu;
- listy zamówień;
- szczegółowych kart zamówień;
- bazy klientów;
- panelu subskrypcji;
- ustawień konta użytkownika.

### Stylowanie interfejsu: Tailwind CSS + shadcn/ui

Wykorzystanie gotowych komponentów pozwoli ograniczyć czas tworzenia formularzy, tabel, okien dialogowych, przycisków i elementów nawigacyjnych.

ArtFlow powinien posiadać prosty, estetyczny i intuicyjny interfejs dopasowany do środowiska artystycznego. Proponowane inspiracje wizualne: jasny, minimalistyczny dashboard pracowni artystycznej, neutralne ciepłe kolory, subtelna zieleń, przejrzyste karty zamówień i prosty widok bazy klientów. Nie jest to jeszcze gotowy projekt aplikacji.

## 6. Backend Audit – wybór technologii backendowej

| Rozwiązanie | Charakterystyka | Dopasowanie |
|---|---|---:|
| Next.js + Supabase | Logika serwerowa i gotowa infrastruktura danych | 10/10 |
| Node.js + Express | Osobny backend JavaScript | 7/10 |
| NestJS | Rozbudowana architektura backendowa | 6/10 |
| Python + Django | Kompleksowy framework backendowy | 8/10 |
| FastAPI | Lekki backend w Pythonie | 7/10 |
| Firebase | Zarządzane usługi backendowe | 8/10 |

### Rekomendacja: Next.js Server Actions / Route Handlers + Supabase

Backend ArtFlow będzie odpowiadał za:

- zapisywanie i pobieranie danych;
- zarządzanie klientami;
- tworzenie oraz edytowanie zamówień;
- zmianę statusów realizacji;
- weryfikowanie limitów pakietów;
- obsługę materiałów referencyjnych;
- integrację systemu płatności;
- autoryzację operacji użytkowników;
- komunikację z usługami AI.

Nie rekomenduje się tworzenia odrębnego backendu w Node.js, Express lub Pythonie, jeżeli wszystkie podstawowe potrzeby ArtFlow można zrealizować za pomocą Next.js i Supabase. Pozwoli to uniknąć utrzymywania dwóch oddzielnych projektów oraz dodatkowej infrastruktury.

## 7. Database Audit – wybór bazy danych

ArtFlow będzie przechowywać dane silnie powiązane ze sobą, dlatego najbardziej odpowiednim rozwiązaniem jest relacyjna baza danych.

### Porównanie baz danych

| Baza danych | Typ | Dopasowanie |
|---|---|---:|
| PostgreSQL | Relacyjna | 10/10 |
| MySQL | Relacyjna | 9/10 |
| SQLite | Relacyjna, plikowa | 6/10 |
| MongoDB | Dokumentowa | 6/10 |
| Firebase Firestore | Dokumentowa | 7/10 |

Firestore opiera się na dokumentach i kolekcjach, natomiast Supabase wykorzystuje pełną relacyjną bazę PostgreSQL. Ze względu na relacje pomiędzy klientami, zamówieniami i materiałami referencyjnymi model relacyjny jest w ArtFlow bardziej naturalnym wyborem.

Źródła: [Firestore Data Model](https://firebase.google.com/docs/firestore/data-model), [Supabase Database](https://supabase.com/docs/guides/database/overview).

### Rekomendacja: PostgreSQL za pośrednictwem Supabase

Podstawowy model danych będzie obejmował pięć encji.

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
    ORDER_ATTACHMENTS {
        uuid order_id FK
        string storage_path
    }
    SUBSCRIPTIONS {
        uuid user_id FK
        string plan
        string status
        string stripe_subscription_id
    }
```

Uproszczony model relacji danych ArtFlow.

| Encja | Przeznaczenie |
|---|---|
| Profiles | Przechowywanie profili malarzy korzystających z aplikacji |
| Clients | Dane klientów poszczególnych malarzy |
| Orders | Informacje dotyczące zamówień |
| Order Attachments | Metadane materiałów referencyjnych |
| Subscriptions | Informacje o aktualnych pakietach i subskrypcjach |

PostgreSQL umożliwi również przeprowadzanie w przyszłości analiz dotyczących liczby zamówień, średnich cen obrazów, liczby powracających klientów oraz wartości zrealizowanych zamówień.

Ważne jest przechowywanie kwot w typie dziesiętnym lub w groszach, a nie w typie zmiennoprzecinkowym, oraz stosowanie ograniczeń integralności danych.

## 8. Authentication Audit – uwierzytelnianie użytkowników

| Rozwiązanie | Dopasowanie |
|---|---:|
| Supabase Auth | 10/10 |
| Firebase Authentication | 8/10 |
| Clerk | 8/10 |
| Auth.js | 7/10 |
| Własny system uwierzytelniania | 3/10 |

### Rekomendacja: Supabase Auth

W MVP system powinien obsługiwać:

- rejestrację za pomocą adresu e-mail i hasła;
- potwierdzenie adresu e-mail;
- logowanie i wylogowanie;
- odzyskiwanie hasła;
- zarządzanie sesją użytkownika;
- ochronę podstron dostępnych wyłącznie po zalogowaniu.

Logowanie przez Google można wdrożyć w kolejnej aktualizacji.

Istotne znaczenie ma połączenie Supabase Auth z mechanizmem Row Level Security (RLS), który pozwala definiować zasady dostępu do poszczególnych rekordów bazy danych. Przykładowo malarz A nie powinien móc wyświetlić zamówień malarza B, nawet jeżeli zna identyfikator takiego zamówienia.

Źródło: [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security).

## 9. Storage Audit – przechowywanie materiałów referencyjnych

ArtFlow będzie umożliwiał przechowywanie zdjęć klientów, inspiracji oraz innych materiałów potrzebnych do wykonania obrazu.

| Rozwiązanie | Zalety | Dopasowanie |
|---|---|---:|
| Supabase Storage | Integracja z bazą danych i uwierzytelnianiem | 10/10 |
| Cloudinary | Rozbudowane możliwości przetwarzania zdjęć | 8/10 |
| Amazon S3 | Elastyczność i skalowalność | 7/10 |
| Cloudflare R2 | Alternatywa dla przechowywania dużej liczby plików | 8/10 |
| Przechowywanie zdjęć w bazie danych | Prosta koncepcja, ale niepotrzebne obciążenie bazy | 3/10 |

### Rekomendacja: Supabase Storage

Pliki powinny być przechowywane oddzielnie od właściwej bazy danych. W PostgreSQL zapisywane będą wyłącznie ich metadane, informacje o właścicielu oraz powiązanie z zamówieniem.

```mermaid
flowchart TD
    A[Malarz dodaje zdjęcie referencyjne] --> B[Weryfikacja i kompresja pliku: typ, rozmiar, limit przestrzeni]
    B --> C[Supabase Storage – przechowywanie zdjęcia]
    B --> D[PostgreSQL – metadane i powiązanie z zamówieniem]
```

Zdjęcia powinny być przechowywane w prywatnym obszarze Storage, z kontrolą dostępu i krótkotrwałymi podpisanymi adresami URL. Publiczne udostępnianie materiałów referencyjnych nie jest właściwym rozwiązaniem dla ArtFlow.

Źródło: [Supabase Storage Access Control](https://supabase.com/docs/guides/storage/security/access-control).

## 10. Payment Audit – wybór systemu płatności

ArtFlow ma funkcjonować w modelu freemium z płatnymi miesięcznymi subskrypcjami.

| Operator | Charakterystyka | Dopasowanie |
|---|---|---:|
| Stripe | Rozbudowana obsługa płatności i subskrypcji | 10/10 |
| Paddle | Operator działający w modelu Merchant of Record | 8/10 |
| PayU | Rozwiązanie popularne na polskim rynku | 7/10 |
| Przelewy24 | Integracja metod płatności popularnych w Polsce | 7/10 |
| Własny system płatności | Wysoka złożoność i odpowiedzialność | 1/10 |

### Rekomendacja: Stripe Checkout + Stripe Billing

Wprowadzenie gotowej infrastruktury płatniczej pozwoli ograniczyć konieczność samodzielnego programowania formularzy płatniczych oraz systemu zarządzania abonamentami.

System będzie obsługiwał:

- zakup pakietu Starter;
- automatyczne odnawianie subskrypcji;
- nieudane płatności;
- anulowanie abonamentu;
- zmianę pakietu użytkownika;
- udostępnienie panelu zarządzania subskrypcją.

```mermaid
flowchart TD
    A[Użytkownik wybiera Starter] --> B[Stripe Checkout]
    B --> C{Płatność zakończona?}
    C -->|Tak| D[Stripe Webhook]
    C -->|Nie| E[Brak aktywacji pakietu]
    D --> F[Weryfikacja zdarzenia]
    F --> G[Aktualizacja subskrypcji w bazie danych]
    G --> H[Dostęp do funkcji Starter]
```

Aktualizacja subskrypcji powinna następować po zweryfikowaniu zdarzenia przekazanego przez Stripe, a nie wyłącznie na podstawie przekierowania użytkownika po płatności. Stripe udostępnia również gotowy panel samodzielnego zarządzania abonamentem.

Źródła: [Stripe Subscription Webhooks](https://docs.stripe.com/billing/subscriptions/webhooks), [Stripe Customer Portal](https://docs.stripe.com/customer-management).

### Koszt pojedynczej subskrypcji

Dla standardowej karty z Europejskiego Obszaru Gospodarczego przyjmuje się:

- Stripe Payments: 1,5% + 1 zł;
- Stripe Billing: dodatkowe 0,7% wartości subskrypcji.

| Element | Kwota |
|---|---:|
| Abonament Starter | 24,00 zł |
| Szacowane prowizje Stripe | 1,53 zł |
| Kwota po odjęciu prowizji | 22,47 zł |

Obliczenie: 24 × (0,015 + 0,007) + 1 = 1,528 zł, czyli około 1,53 zł. Przykład nie uwzględnia podatków, dodatkowych usług ani innych metod płatności.

Źródła: [Stripe Pricing](https://stripe.com/en-pl/pricing), [Stripe Billing Pricing](https://stripe.com/en-pl/billing/subscriptions/pricing).

Na etapie projektu akademickiego możliwe jest wdrożenie płatności w środowisku testowym bez pobierania rzeczywistych opłat.

## 11. Hosting Audit – wybór infrastruktury wdrożeniowej

| Rozwiązanie | Łatwość wdrożenia | Zarządzanie infrastrukturą | Dopasowanie |
|---|---|---|---:|
| Vercel | Bardzo wysoka | Minimalne | 10/10 |
| Railway | Wysoka | Niewielkie | 8/10 |
| Render | Wysoka | Niewielkie | 8/10 |
| Netlify | Wysoka | Minimalne | 8/10 |
| Własny serwer VPS | Średnia–niska | Duże | 5/10 |
| AWS z samodzielną konfiguracją | Niska | Duże | 4/10 |

### Rekomendacja: Vercel

Główne zalety:

- łatwe połączenie z repozytorium GitHub;
- automatyczne wdrożenia kolejnych wersji;
- obsługa Next.js;
- możliwość bezpłatnego uruchomienia niekomercyjnego prototypu;
- ograniczona konieczność samodzielnego zarządzania serwerem.

**Istotne ograniczenie:** plan Vercel Hobby nie jest przeznaczony do komercyjnego użytkowania. Plan Pro kosztuje 20 USD miesięcznie przed dodatkowymi opłatami i podatkami.

Źródła: [Vercel Terms of Service](https://vercel.com/legal/terms), [Vercel Pricing](https://vercel.com/pricing).

### Możliwość zmiany hostingu

Next.js można również wdrożyć jako aplikację Node.js lub kontener Docker, co pozwala w przyszłości przenieść ArtFlow na inną platformę hostingową, np. Railway lub Render.

Railway oferuje plan Hobby od 5 USD miesięcznie, jednak koszty zależą od rzeczywistego zużycia zasobów, a dostawca wskazuje plan Pro jako rozwiązanie dla aplikacji produkcyjnych.

Nie ma więc gwarancji, że zmiana hostingu automatycznie spowoduje obniżenie całkowitych kosztów ArtFlow.

Źródła: [Next.js Deploying](https://nextjs.org/docs/app/getting-started/deploying), [Railway Pricing](https://docs.railway.com/pricing).

## 12. Email Infrastructure – infrastruktura wiadomości e-mail

Na początkowym etapie ArtFlow będzie wysyłał głównie wiadomości związane z:

- potwierdzeniem rejestracji;
- odzyskiwaniem hasła;
- informacjami systemowymi;
- obsługą konta.

| Narzędzie | Dopasowanie |
|---|---:|
| Resend | 10/10 |
| Brevo | 8/10 |
| Mailgun | 7/10 |
| Amazon SES | 7/10 |
| Własny serwer pocztowy | 2/10 |

### Rekomendacja: Resend

Resend oferuje bezpłatny plan pozwalający wysyłać do 3000 wiadomości miesięcznie, z ograniczeniem do 100 wiadomości dziennie. Powinno to wystarczyć do obsługi niewielkiej grupy pierwszych użytkowników ArtFlow.

W wersji komercyjnej należy skonfigurować własną domenę nadawczą oraz odpowiednie mechanizmy uwierzytelniania poczty.

Źródło: [Resend Pricing](https://resend.com/pricing).

## 13. AI Audit – wybór technologii sztucznej inteligencji

Zgodnie z założeniami ArtFlow sztuczna inteligencja ma wspomagać organizację działalności malarza, a nie zastępować jego pracę twórczą.

### Porównanie rozwiązań AI

| Rozwiązanie | Charakterystyka | Dopasowanie |
|---|---|---:|
| OpenAI API | Integracja modelu językowego z aplikacją | 9/10 |
| Google Gemini API | Alternatywny dostawca modeli językowych | 8/10 |
| Anthropic API | Alternatywne modele do przetwarzania tekstu | 8/10 |
| Lokalne modele językowe | Większa kontrola nad infrastrukturą, dodatkowe wymagania sprzętowe | 5/10 |
| Samodzielne trenowanie modelu | Bardzo wysokie koszty i złożoność | 1/10 |

### Rekomendowany agent AI: asystent tworzenia zamówień

Ponieważ ArtFlow jest projektem na zajęcia związane z tworzeniem aplikacji wykorzystujących agentów AI, proponuje się przewidzieć jedną konkretną funkcję agenta, która rozwiązuje rzeczywisty problem użytkownika.

Malarz wkleja wiadomość otrzymaną od klienta, a agent identyfikuje najważniejsze informacje, sprawdza ich kompletność i przygotowuje projekt zamówienia.

**Przykładowa wiadomość otrzymana od klienta:**

> Dzień dobry! Chciałabym zamówić portret rodzinny w technice olejnej, w rozmiarze 50 × 70 cm. Potrzebuję go na 15 marca. Zależy mi na jasnym tle, a budżet to 800 zł.

**Projekt karty zamówienia przygotowany przez agenta:**

| Pole | Rozpoznana wartość |
|---|---|
| Nazwa | Portret rodzinny |
| Technika | Olej |
| Wymiary | 50 × 70 cm |
| Budżet klienta | 800 zł |
| Termin | 15 marca – rok do potwierdzenia |
| Wymagania | Jasne tło |
| Status | Projekt zamówienia |

**Brakujące informacje:**

- Dane kontaktowe klienta.
- Rok realizacji zamówienia.
- Zdjęcia referencyjne.
- Ostateczna uzgodniona cena.

Agent przygotowuje projekt. Malarz sprawdza informacje i zatwierdza zapis.

Technicznie warto skorzystać ze struktury JSON o ściśle określonych polach, zamiast polegać na dowolnej tekstowej odpowiedzi modelu. OpenAI API udostępnia Structured Outputs, które umożliwia określenie oczekiwanego schematu odpowiedzi. Nadal konieczna jest walidacja poprawności biznesowej wygenerowanych danych.

Źródło: [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs).

Jeżeli wymagany jest rzeczywisty agent, a nie jedynie generator odpowiedzi, należy wyposażyć go w ograniczone narzędzia, np. sprawdzanie kompletności zamówienia i przygotowanie projektu rekordu do zapisu po zatwierdzeniu przez użytkownika.

### Funkcjonalności AI przewidziane do dalszego rozwoju

| Funkcjonalność | Priorytet |
|---|---|
| Agent porządkujący ustalenia klienta | Wysoki, jeśli AI jest wymogiem zaliczenia |
| Generowanie opisów ukończonych obrazów | Średni |
| Pomoc w przygotowaniu ofert | Średni |
| Generowanie propozycji treści na Instagram | Średni |
| Analiza statystyk działalności artysty | Niski |
| Automatyczne generowanie obrazów | Wykluczone |

Nie rekomenduje się wdrażania rozbudowanych frameworków wieloagentowych, wektorowej bazy danych ani samodzielnego trenowania modeli na początkowym etapie.

## 14. Security Audit – bezpieczeństwo aplikacji

ArtFlow będzie przechowywał dane kontaktowe klientów, szczegóły zamówień, zdjęcia oraz informacje dotyczące subskrypcji. Bezpieczeństwo musi stanowić integralną część MVP.

| Obszar | Rekomendowane rozwiązanie |
|---|---|
| Uwierzytelnianie | Supabase Auth |
| Autoryzacja | Row Level Security oraz weryfikacja operacji na serwerze |
| Szyfrowanie połączenia | HTTPS |
| Bezpieczeństwo materiałów | Prywatny Storage |
| Walidacja formularzy | Zod oraz walidacja po stronie serwera |
| Klucze API | Zmienne środowiskowe, bez zapisywania kluczy w repozytorium |
| Bezpieczeństwo płatności | Stripe Checkout i weryfikacja webhooków |
| Ograniczenie nadużyć | Rate limiting oraz limity zasobów |
| Aktualizacje bibliotek | Regularna kontrola zależności |
| Kopie zapasowe | Osobne kopie bazy danych i materiałów referencyjnych |
| Prywatność | Minimalizacja gromadzonych danych i kontrola dostępów |
| Bezpieczeństwo AI | Ograniczenie danych przekazywanych modelom oraz zatwierdzanie operacji |

W przypadku Supabase należy pamiętać, że automatyczne kopie zapasowe bazy danych nie uwzględniają samych plików przechowywanych w Storage. Plan zabezpieczenia danych musi obejmować oba rodzaje zasobów.

Źródło: [Supabase Database Backups](https://supabase.com/docs/guides/platform/backups).

### Red Lines – zasady, których nie należy naruszać

- Użytkownik nie może mieć dostępu do cudzych zamówień.
- Klucze o uprawnieniach administracyjnych nie mogą być dostępne w przeglądarce.
- Aplikacja nie powinna samodzielnie przechowywać danych kart płatniczych.
- Zasady dostępu muszą obowiązywać również poza interfejsem użytkownika.
- Limity abonamentów muszą być sprawdzane przez backend w sposób odporny na równoczesne żądania.
- Informacje o płatnościach nie mogą być modyfikowane bezpośrednio przez użytkownika.
- Dane klientów nie powinny być automatycznie przesyłane do modeli AI bez odpowiednich podstaw i zabezpieczeń.

## 15. Testing Audit – wybór narzędzi testowych

| Narzędzie | Przeznaczenie |
|---|---|
| Vitest | Testy jednostkowe logiki biznesowej |
| React Testing Library | Testy komponentów interfejsu |
| Playwright | Testy całych ścieżek użytkownika |
| pgTAP / Supabase CLI | Testowanie reguł dostępu do bazy danych |
| ESLint | Kontrola jakości kodu |
| TypeScript | Kontrola typów danych |
| GitHub Actions | Automatyczne uruchamianie testów |

### Najważniejsze scenariusze testowe

| Scenariusz | Priorytet |
|---|---|
| Rejestracja i logowanie użytkownika | Krytyczny |
| Dodanie klienta | Wysoki |
| Utworzenie zamówienia | Krytyczny |
| Edycja statusu zamówienia | Wysoki |
| Dodanie zdjęcia referencyjnego | Wysoki |
| Próba dostępu do danych innego malarza | Krytyczny |
| Przekroczenie limitu zamówień | Wysoki |
| Zakup subskrypcji | Krytyczny |
| Ponowne dostarczenie tego samego webhooka Stripe | Krytyczny |
| Anulowanie subskrypcji | Wysoki |
| Odzyskanie danych z kopii zapasowej | Krytyczny |
| Responsywność aplikacji | Wysoki |
| Odporność i poprawność odpowiedzi agenta AI | Wysoki, jeśli AI jest w MVP |

Nie jest konieczne osiąganie stuprocentowego pokrycia kodu testami, jednak wszystkie podstawowe funkcjonalności i mechanizmy bezpieczeństwa powinny być sprawdzone przed wdrożeniem.

## 16. DevOps Audit – proces rozwoju i wdrażania aplikacji

ArtFlow będzie rozwijany w repozytorium GitHub, które powinno pełnić zarówno funkcję przechowywania kodu, jak i dokumentacji projektowej.

### Rekomendowany proces CI/CD

```mermaid
flowchart TD
    A[GitHub Issues] --> B[Implementacja funkcjonalności]
    B --> C[Osobna gałąź Git]
    C --> D[Pull Request]
    D --> E[Automatyczne testy i kontrola kodu]
    E --> F{Testy poprawne?}
    F -->|Nie| B
    F -->|Tak| G[Wersja podglądowa]
    G --> H[Testy ręczne]
    H --> I[Połączenie z main]
    I --> J[Wdrożenie produkcyjne]
```

### Środowiska aplikacji

| Środowisko | Przeznaczenie |
|---|---|
| Development | Tworzenie funkcjonalności lokalnie |
| Preview / Testing | Testowanie zmian przed wdrożeniem |
| Production | Wersja dostępna dla użytkowników |

Środowiska testowe nie powinny korzystać z rzeczywistych danych klientów. W miarę możliwości powinny posiadać oddzielną bazę danych, osobne klucze i testową konfigurację Stripe.

## 17. Project Structure – struktura repozytorium

Po rozpoczęciu programowania proponuje się uporządkować repozytorium ArtFlow w następujący sposób:

```text
ArtFlow-asystent-malarza/
│
├── docs/
│   ├── business/
│   │   ├── gtm-strategy.md
│   │   ├── ice-ranking.md
│   │   ├── icp-persona.md
│   │   ├── job-to-be-done.md
│   │   ├── monetization-strategy.md
│   │   ├── mvp-scoping.md
│   │   └── resource-analysis.md
│   │
│   └── architecture/
│       ├── tech-stack-audit.md
│       ├── data-model.md
│       └── system-architecture.md
│
├── src/
│   ├── app/
│   │   ├── dashboard/
│   │   ├── orders/
│   │   ├── clients/
│   │   ├── settings/
│   │   ├── billing/
│   │   └── api/
│   │       ├── stripe/
│   │       └── ai/
│   │
│   ├── components/
│   ├── features/
│   │   ├── orders/
│   │   ├── clients/
│   │   ├── auth/
│   │   └── billing/
│   │
│   ├── lib/
│   │   ├── supabase/
│   │   ├── stripe/
│   │   └── validation/
│   │
│   └── types/
│
├── supabase/
│   ├── migrations/
│   └── tests/
│
├── tests/
├── public/
├── .github/
│   └── workflows/
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

Struktura pozwala wyraźnie oddzielić dokumentację biznesową od właściwego kodu aplikacji.

Jest to propozycja przyszłej organizacji repozytorium, a nie opis jego obecnego stanu.

## 18. Alternative Tech Stacks – porównanie alternatywnych stosów technologicznych

### Wariant A – Next.js + Supabase

- Frontend i logika serwerowa: Next.js.
- Baza danych: PostgreSQL.
- Logowanie i zdjęcia: Supabase.
- Hosting: Vercel.

### Wariant B – React + Vite + Supabase

- Frontend: React + Vite.
- Backend: Supabase i Edge Functions.
- Baza danych: PostgreSQL.
- Hosting: hosting statyczny.

### Wariant C – Python + Django

- Frontend: szablony Django lub React.
- Backend: Django.
- Baza danych: PostgreSQL.
- Hosting: zarządzana usługa lub VPS.

### Wariant D – React + Firebase

- Frontend: React.
- Backend: Firebase.
- Baza danych: Firestore.
- Uwierzytelnianie: Firebase Auth.
- Hosting: Firebase Hosting lub inna usługa.

### Weighted Scoring – ocena ważona

| Kryterium | Waga | A | B | C | D |
|---|---:|---:|---:|---:|---:|
| Szybkość implementacji | 30% | 9 | 8 | 6 | 8 |
| Dopasowanie do ArtFlow | 25% | 9 | 8 | 9 | 7 |
| Koszty infrastruktury | 20% | 7 | 9 | 8 | 8 |
| Łatwość utrzymania | 15% | 9 | 8 | 8 | 7 |
| Niezależność od dostawcy | 10% | 8 | 8 | 9 | 6 |
| **Wynik ważony** | **100%** | **8,50** | **8,20** | **7,75** | **7,40** |

Wynik ważony stanowi sumę iloczynów oceny każdego kryterium i przypisanej mu wagi.

**Rekomendowany wariant: Next.js + Supabase (8,50/10).**

Punktacja ma charakter ekspercki. Została opracowana na potrzeby ArtFlow i nie stanowi wyników testów wydajności technologii ani obiektywnego rankingu wszystkich dostępnych rozwiązań.

## 19. Cost Audit – analiza kosztów technologicznych

| Technologia | Prototyp akademicki | Wersja komercyjna |
|---|---:|---:|
| Next.js | 0 USD | 0 USD |
| TypeScript | 0 USD | 0 USD |
| Tailwind CSS | 0 USD | 0 USD |
| shadcn/ui | 0 USD | 0 USD |
| Vercel | 0 USD | 20 USD/mies. |
| Supabase | 0 USD | Od 25 USD/mies. |
| Resend | 0 USD | 0 USD przy małym zużyciu |
| GitHub | 0 USD | 0 USD przy przyjętym planie |
| Stripe | Tryb testowy | Prowizje od płatności |
| OpenAI API | Zależnie od wykorzystania | Zależnie od wykorzystania |
| **Podstawowa infrastruktura** | **Od 0 USD** | **Od 45 USD/mies.** |

Źródła cenników infrastruktury: [Vercel](https://vercel.com/pricing), [Supabase](https://supabase.com/pricing), [Resend](https://resend.com/pricing).

### Porównanie scenariuszy kosztowych

| Element | Prototyp niekomercyjny | Wersja komercyjna |
|---|---:|---:|
| Podstawowa infrastruktura (przy kursie 4 PLN/USD) | 0 zł | 180 zł/mies. |
| Przykładowy miesięczny budżet AI | 0 zł | 0 zł |
| Domena – koszt miesięczny | Opcjonalnie 10 zł | 10 zł |
| Rezerwa na dodatkowe opłaty | Opcjonalnie 30 zł | 30 zł |
| **Przykładowy budżet całkowity** | **0–40 zł/mies.** | **220 zł/mies.** |
| **Przykładowy budżet roczny** | **0–480 zł** | **2 640 zł** |

Kalkulator:

- Koszty miesięczne = podstawowa infrastruktura + budżet AI + koszt domeny + rezerwa.
- Koszty roczne = koszty miesięczne × 12.
- Przykład: 180 + 0 + 10 + 30 = 220 zł/mies., czyli 2 640 zł rocznie.

Przyjęty kurs budżetowy: 1 USD = 4 PLN. Kwoty nie uwzględniają podatków, prowizji od płatności i kosztów pracy.

Rekomendowany stos technologiczny jest zgodny z budżetem przyjętym w Resource Analysis, wynoszącym około 220 zł miesięcznie dla początkowej wersji komercyjnej bez AI. Nie spełnia jednak pierwotnego celu utrzymania infrastruktury poniżej 20 USD miesięcznie.

## 20. Scalability Audit – możliwości skalowania

Architektura ArtFlow powinna umożliwiać rozwój produktu bez konieczności jego całkowitego przepisywania.

| Etap | Liczba użytkowników | Planowane działania |
|---|---:|---|
| Prototyp | 1–20 | Darmowa infrastruktura, walidacja podstawowych funkcjonalności |
| MVP komercyjne | 20–100 | Płatna infrastruktura, monitorowanie wykorzystania zasobów |
| Wczesny rozwój | 100–500 | Optymalizacja zapytań i przechowywania zdjęć |
| Rozwój produktu | 500–1500 | Kontrola kosztów, rozbudowa funkcji i automatyzacja |
| Dalsze skalowanie | Powyżej 1500 | Analiza wydajności i ewentualne zmiany infrastruktury |

Przedziały stanowią proponowane etapy planowania, a nie potwierdzoną wydajność poszczególnych usług.

### Sposoby zwiększania wydajności

- Wprowadzenie indeksów bazy danych.
- Stronicowanie list klientów i zamówień.
- Kompresowanie materiałów referencyjnych.
- Ograniczenie zbędnych zapytań do bazy danych.
- Monitorowanie czasu odpowiedzi aplikacji.
- Optymalizacja kosztów wykorzystania AI.
- Zwiększanie zasobów infrastruktury dopiero w odpowiedzi na rzeczywiste zapotrzebowanie.

Nie należy rozbudowywać architektury na podstawie hipotetycznych scenariuszy masowego zainteresowania aplikacją.

## 21. Vendor Lock-In – uzależnienie od dostawców

| Technologia | Poziom zależności | Sposób ograniczenia |
|---|---|---|
| Next.js | Niski–średni | Możliwość wdrożenia na Node.js poza Vercel |
| PostgreSQL | Niski | Standardowa relacyjna baza danych |
| Supabase Auth | Średni | Oddzielenie logiki logowania od logiki biznesowej |
| Supabase Storage | Średni | Przechowywanie ścieżek i metadanych plików |
| Stripe | Średni–wysoki | Oddzielenie obsługi płatności od głównych modułów |
| Vercel | Średni | Unikanie zbędnych usług dostępnych wyłącznie na tej platformie |
| Resend | Niski | Wydzielenie warstwy wysyłania e-maili |
| Dostawca modeli AI | Średni | Oddzielenie integracji API od działania agenta |

Wykorzystanie PostgreSQL jest szczególnie korzystne ze względu na możliwość przeniesienia właściwych danych biznesowych do innej infrastruktury. Migracja kont użytkowników i aktywnych subskrypcji będzie jednak wymagała dodatkowego planowania.

## 22. Technical Debt – minimalizacja długu technologicznego

Dług technologiczny powstaje wtedy, gdy decyzje przyspieszające budowę aplikacji prowadzą do trudności w jej późniejszym utrzymaniu i rozwoju.

### Akceptowalne uproszczenia w MVP

- Podstawowy dashboard bez rozbudowanych wykresów.
- Ręczna zmiana statusów zamówień.
- Prosta struktura formularzy.
- Brak aplikacji mobilnej.
- Brak synchronizacji z mediami społecznościowymi.
- Ograniczona liczba pakietów abonamentowych.
- Brak rozbudowanego panelu administracyjnego.

### Nieakceptowalne uproszczenia

- Brak autoryzacji użytkowników.
- Brak testów podstawowych funkcjonalności.
- Duplikowanie kodu odpowiedzialnego za uprawnienia.
- Przechowywanie kluczy API w publicznym repozytorium.
- Brak kopii zapasowych.
- Brak walidacji danych.
- Zapisywanie niespójnych danych klientów i zamówień.

## 23. Technology Exclusion List – technologie wykluczone z MVP

| Technologia | Powód wykluczenia |
|---|---|
| Kubernetes | Nadmierna złożoność infrastruktury |
| Mikroserwisy | Brak uzasadnienia przy jednym programiście |
| Apache Kafka | Brak potrzeby rozbudowanego przetwarzania zdarzeń |
| RabbitMQ | Brak potrzeby osobnego systemu kolejkowania |
| Redis | Brak potwierdzonej potrzeby dodatkowej pamięci podręcznej |
| Elasticsearch | Podstawowe wyszukiwanie można realizować w PostgreSQL |
| GraphQL | Brak uzasadnienia dla dodatkowej warstwy API |
| Osobna wektorowa baza danych | Brak potrzeby wyszukiwania semantycznego w MVP |
| React Native / Flutter | Brak natywnej aplikacji mobilnej |
| Rozbudowane frameworki wieloagentowe | Zbyt duża złożoność względem planowanych funkcji AI |

Głównym celem jest zachowanie możliwie prostego stosu technologicznego, bez wdrażania narzędzi, których ArtFlow nie potrzebuje na obecnym etapie.

## 24. Proof of Concept – weryfikacja wyboru technologii

Przed rozpoczęciem właściwego programowania warto przygotować niewielki Proof of Concept (PoC), czyli prototyp techniczny potwierdzający możliwość połączenia najważniejszych technologii.

| Zadanie | Szacowany czas |
|---|---:|
| Uruchomienie projektu Next.js | 1 h |
| Konfiguracja Supabase | 1 h |
| Implementacja rejestracji i logowania | 2 h |
| Utworzenie przykładowego zamówienia w bazie danych | 2 h |
| Przesłanie zdjęcia referencyjnego | 2 h |
| Testy izolacji danych użytkowników | 2 h |
| Wdrożenie prototypu | 1 h |
| Test integracji Stripe | 1 h |
| **Łącznie** | **12 h** |

Czas PoC powinien zostać zaliczony do wcześniejszego budżetu implementacji MVP, o ile powstały kod i konfiguracja zostaną wykorzystane w docelowej aplikacji.

PoC można uznać za udany, jeżeli użytkownik jest w stanie samodzielnie założyć konto, utworzyć zamówienie, dodać zdjęcie i uzyskać dostęp do własnych danych w aplikacji działającej online.

## 25. Technical Readiness Checklist – lista kontrolna

- [x] Określenie wymagań technologicznych
- [x] Wybór architektury aplikacji
- [x] Porównanie stosów technologicznych
- [x] Wstępny wybór frontendu i backendu
- [x] Wybór bazy danych
- [x] Wybór systemu uwierzytelniania
- [x] Wybór systemu przechowywania plików
- [x] Wybór operatora płatności
- [x] Wybór hostingu
- [x] Określenie strategii AI
- [x] Analiza kosztów technologicznych
- [x] Analiza ryzyka technologicznego
- [x] Przygotowanie struktury repozytorium
- [ ] Weryfikacja kompetencji programistycznych
- [ ] Konfiguracja środowiska programistycznego
- [ ] Przygotowanie Proof of Concept
- [ ] Test integracji usług
- [ ] Testy bezpieczeństwa
- [ ] Potwierdzenie kosztów rzeczywistego zużycia
- [ ] Wdrożenie aplikacji

## 26. Podsumowanie Tech Stack Audit

| Obszar | Wybrane rozwiązanie |
|---|---|
| Architektura | Modular Monolith + Managed Services |
| Frontend | Next.js / React |
| Backend | Next.js Server Actions i Route Handlers |
| Język programowania | TypeScript |
| Stylowanie | Tailwind CSS |
| Komponenty UI | shadcn/ui |
| Baza danych | PostgreSQL |
| Backend as a Service | Supabase |
| Uwierzytelnianie | Supabase Auth |
| Przechowywanie plików | Supabase Storage |
| Subskrypcje | Stripe Checkout + Billing |
| Hosting | Vercel |
| Wiadomości e-mail | Resend |
| AI | OpenAI API – agent wspierający tworzenie zamówień |
| Kontrola wersji | Git / GitHub |
| Zarządzanie zadaniami | GitHub Issues |
| CI/CD | GitHub Actions i Vercel |
| Testowanie | Vitest, Playwright, pgTAP |
| Wstępny wynik oceny ważonej | **8,50/10** |
| Koszt niekomercyjnego prototypu | Od 0 zł, bez kosztów AI |
| Budżet infrastruktury komercyjnej | Około 220 zł/mies., bez kosztów AI |
| Szacowany czas PoC | 12 h |

## 27. Wnioski końcowe

Przeprowadzona analiza Tech Stack Audit wskazuje, że najbardziej odpowiednim stosem technologicznym dla ArtFlow jest połączenie Next.js, TypeScript oraz Supabase, uzupełnione o gotowe rozwiązania do obsługi subskrypcji, wysyłania wiadomości elektronicznych i wdrażania aplikacji.

Wybór ten wynika z możliwości ograniczenia czasu implementacji, kosztów infrastruktury oraz złożoności technicznej projektu. Zastosowanie architektury modularnego monolitu pozwoli rozwijać poszczególne funkcjonalności ArtFlow w sposób uporządkowany bez konieczności utrzymywania wielu niezależnych usług.

Szczególne znaczenie ma również możliwość wykorzystania sztucznej inteligencji jako narzędzia wspomagającego organizację zamówień, bez konieczności budowania zaawansowanej infrastruktury AI.

**Rekomendacja końcowa:** rozpocząć budowę ArtFlow w oparciu o Next.js, TypeScript i Supabase, wykorzystując darmowe plany usług podczas niekomercyjnego etapu akademickiego. Przed rozpoczęciem pełnej implementacji należy zweryfikować integrację najważniejszych technologii za pomocą Proof of Concept.

---

**Ograniczenia analizy:** zaproponowane technologie, punktacja, architektura i szacunki czasowe są wstępnymi decyzjami projektowymi. Dokumentację i cenniki głównych usług sprawdzono podczas wcześniejszej analizy, jednak aktualna zawartość repozytorium ArtFlow oraz procedura tech-stack-audit.md nie były dostępne do ponownego odczytu. Nie przeprowadzono jeszcze implementacji ani testów technicznych.

Jeżeli działający agent AI jest obowiązkowym elementem zaliczenia, jego zakres należy uwzględnić w ostatecznym harmonogramie MVP, odpowiednio ograniczając inne funkcjonalności.

Dokument odtwarza poprzednią analizę w formacie Markdown: elementy interaktywne zastąpiono tabelami i wzorami, diagramy przedstawiono w formacie Mermaid, a logotypy i inspiracje wizualne zastąpiono opisem tekstowym. Nie przeprowadzano ponownego audytu repozytoriów ani cenników przy tworzeniu tego pliku.

### Materiały odniesienia

- [Repozytorium projektu ArtFlow](https://github.com/kropidlowskamarika/ArtFlow-asystent-malarza/tree/main)
- [Tech Stack Audit – SaaS Architect](https://github.com/krzysztofsaja/architekt-biznesu-saas/blob/main/.agents/skills/saas-architect/references/tech-stack-audit.md)
- [Next.js App Router](https://nextjs.org/docs/app)
- [Next.js Deploying](https://nextjs.org/docs/app/getting-started/deploying)
- [Supabase Database](https://supabase.com/docs/guides/database/overview)
- [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Supabase Storage Access Control](https://supabase.com/docs/guides/storage/security/access-control)
- [Supabase Backups](https://supabase.com/docs/guides/platform/backups)
- [Supabase Pricing](https://supabase.com/pricing)
- [Firestore Data Model](https://firebase.google.com/docs/firestore/data-model)
- [Vercel Pricing](https://vercel.com/pricing)
- [Vercel Terms of Service](https://vercel.com/legal/terms)
- [Railway Pricing](https://docs.railway.com/pricing)
- [Stripe Pricing](https://stripe.com/en-pl/pricing)
- [Stripe Billing Pricing](https://stripe.com/en-pl/billing/subscriptions/pricing)
- [Stripe Subscription Webhooks](https://docs.stripe.com/billing/subscriptions/webhooks)
- [Stripe Customer Portal](https://docs.stripe.com/customer-management)
- [Resend Pricing](https://resend.com/pricing)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
