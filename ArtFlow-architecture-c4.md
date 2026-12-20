# ArtFlow – architektura techniczna wysokiego poziomu (C4)

> **Status dokumentu:** propozycja architektury dla planowanego MVP. Repozytorium zawiera analizy i dokumentację produktu, a nie zaimplementowany system. Opisane komponenty, przepływy i decyzje nie oznaczają, że zostały już zbudowane lub ostatecznie zatwierdzone.

## 1. Cel i zakres

Dokument przedstawia architekturę ArtFlow na poziomie C4: kontekst systemu, kontenery i główne komponenty. Określa też najważniejsze przepływy, granice odpowiedzialności, model danych i podstawowe wymagania jakościowe. Ma stanowić punkt odniesienia do implementacji przez jednego programistę.

ArtFlow to aplikacja internetowa SaaS dla niezależnych malarzy tradycyjnych, którzy przyjmują indywidualne zamówienia. Malarz kontaktuje się z klientem poza ArtFlow i sam dodaje klienta oraz zamówienie do aplikacji. ArtFlow porządkuje dane klienta, szczegóły pracy, cenę, termin, status i materiały referencyjne; nie jest kanałem kontaktu ani marketplace’em.

Zakres pozostaje zgodny z MVP Scoping: uwierzytelnianie, klienci, zamówienia, dashboard, statusy i terminy, zdjęcia referencyjne, podstawowe wyszukiwanie i filtrowanie, archiwizacja, eksport danych oraz pakiety Free i Starter z limitami i płatną subskrypcją. Nie obejmuje natywnej aplikacji mobilnej, komunikatora, integracji z mediami społecznościowymi, księgowości, rozbudowanej analityki ani funkcji AI. AI może być rozważane dopiero po walidacji podstawowego produktu.

## 2. Jak czytać status informacji

- **Fakt z dokumentacji** – wymaganie lub rekomendacja zapisana już w analizach ArtFlow; nie oznacza wdrożenia.
- **Rekomendacja architektoniczna** – proponowany sposób realizacji zgodny z tymi analizami.
- **Założenie do potwierdzenia** – szczegół, którego dokumenty nie rozstrzygają albo którego wybór zależy od implementacji i wdrożenia.

### Ustalenia źródłowe

| Temat | Stan w istniejących analizach |
|---|---|
| Użytkownicy i problem | **Fakt z dokumentacji:** niezależni malarze tradycyjni, którzy organizują indywidualne zamówienia. |
| Kontakt z klientem | **Fakt z dokumentacji:** odbywa się poza ArtFlow; malarz samodzielnie dodaje klienta i zapisuje zamówienie. |
| Główne funkcje | **Fakt z dokumentacji:** klienci, zamówienia, statusy, terminy, cena, zdjęcia referencyjne, wyszukiwanie, archiwum i dashboard. |
| Stos technologiczny | **Rekomendacja z dokumentacji:** Next.js, React, TypeScript, Supabase/PostgreSQL/Auth/Storage, Vercel oraz Stripe dla subskrypcji; Resend wskazany dla wiadomości e-mail. |
| Architektura | **Rekomendacja z dokumentacji:** modularny monolit z zarządzanymi usługami; osobny backend i mikroserwisy nie są uzasadnione dla MVP. |
| Plany | **Fakt z dokumentacji:** Free i Starter oraz limity zamówień; kwoty i limity należy traktować jako założenia biznesowe do walidacji. |
| AI | **Fakt z dokumentacji:** poza zakresem MVP; produkt ma działać bez AI. |
| Dojrzałość projektu | **Fakt z dokumentacji:** analizy, cele i szacunki są planem, a nie wynikami pomiarów działającego systemu. |

Pozostałe ustalenia w tym dokumencie, w tym podział na komponenty, granice dostępu, przepływy i odpowiedzialności integracji, są rekomendacjami projektowymi.

## 3. Zasady architektury

1. **Jeden produkt, jeden wdrażany monolit.** Aplikacja Next.js zawiera interfejs i logikę serwerową podzieloną na moduły domenowe.
2. **Usługi zarządzane zamiast własnej infrastruktury.** Supabase zapewnia PostgreSQL, uwierzytelnianie i przechowywanie plików; proponowany hosting aplikacji to Vercel.
3. **Dane jednego malarza są odseparowane od danych innych.** Każdy rekord biznesowy ma właściciela, a autoryzacja jest egzekwowana również w bazie przez RLS.
4. **Pliki są prywatne.** W bazie przechowuje się metadane i ścieżkę, a nie zawartość zdjęcia; plik jest dostępny wyłącznie po autoryzacji.
5. **Płatności dotyczą subskrypcji ArtFlow, nie zamówień na obrazy.** ArtFlow nie pobiera prowizji za sprzedaż obrazów ani nie pośredniczy w płatnościach artysty z klientem.
6. **Najpierw podstawowy przepływ zamówienia.** Nie buduje się integracji społecznościowych, AI ani osobnych usług przed potwierdzeniem potrzeby.
7. **Dostawcy są granicami integracji.** Logika domenowa nie powinna zależeć od szczegółów API Stripe, Supabase Storage ani dostawcy e-mail.

## 4. C4 – poziom 1: kontekst systemu

Diagram przedstawia ArtFlow i podmioty zewnętrzne, z którymi system wymienia dane. Klient malarza nie korzysta z ArtFlow w MVP.

```mermaid
flowchart LR
    Painter["Malarz<br/>Użytkownik ArtFlow"]
    Customer["Klient malarza<br/>Kontaktuje się poza platformą"]
    ArtFlow["ArtFlow<br/>Aplikacja SaaS do organizacji zamówień"]
    Supabase["Supabase<br/>Tożsamość, dane i prywatne pliki"]
    Stripe["Stripe<br/>Subskrypcje ArtFlow"]
    Email["Dostawca e-mail<br/>np. Resend lub SMTP Supabase"]

    Painter -->|"Dodaje klientów, zamówienia,<br/>ceny, terminy i zdjęcia"| ArtFlow
    ArtFlow -->|"Pokazuje dashboard, szczegóły,<br/>statusy i limity planu"| Painter
    Customer -.->|"Kontakt poza ArtFlow;<br/>brak integracji"| Painter
    ArtFlow -->|"Uwierzytelnianie, dane<br/>i pliki"| Supabase
    Supabase -->|"Sesja, rekordy<br/>i autoryzowany dostęp"| ArtFlow
    ArtFlow -->|"Checkout subskrypcji<br/>i zarządzanie planem"| Stripe
    Stripe -->|"Zweryfikowane zdarzenia<br/>subskrypcji"| ArtFlow
    Supabase -.->|"Potwierdzenie konta i reset hasła<br/>(konfiguracja do potwierdzenia)"| Email
```

### Aktorzy i systemy zewnętrzne

| Element | Odpowiedzialność |
|---|---|
| Malarz | Rejestruje się, sam dodaje dane klientów, tworzy i aktualizuje zamówienia, dodaje materiały referencyjne oraz zarządza planem. |
| Klient malarza | Przekazuje szczegóły i materiały malarzowi poza aplikacją. Nie ma konta ani dostępu do ArtFlow w MVP. |
| ArtFlow | Zapewnia interfejs i logikę organizacji pracy; nie wysyła wiadomości do klientów i nie prowadzi komunikacji z nimi. |
| Supabase | Zarządzana usługa bazy PostgreSQL, uwierzytelniania i prywatnego Storage. |
| Stripe | Zewnętrzna obsługa płatności i cyklu życia subskrypcji ArtFlow, jeżeli integracja zostanie włączona. |
| Dostawca e-mail | Wysyła wiadomości uwierzytelniające, jeśli zostanie skonfigurowany; nie odpowiada za komunikację artysty z jego klientami. |

## 5. C4 – poziom 2: kontenery

W C4 „kontener” oznacza uruchamialną aplikację lub magazyn danych, a nie kontener Docker. MVP składa się z jednej aplikacji webowej i jednej zarządzanej platformy danych. Stripe i dostawca e-mail są zewnętrznymi zależnościami.

```mermaid
flowchart LR
    Painter["Malarz"]
    Browser["Przeglądarka<br/>Interfejs responsywny"]
    WebApp["ArtFlow Web App<br/>Next.js + React + TypeScript<br/>UI, Server Actions / Route Handlers,<br/>moduły domenowe"]
    Auth["Supabase Auth<br/>Rejestracja, sesja, reset hasła"]
    DB[("Supabase PostgreSQL<br/>Profile, klienci, zamówienia,<br/>załączniki, subskrypcje")]
    Storage["Supabase Storage<br/>Prywatny bucket zdjęć"]
    Stripe["Stripe<br/>Checkout, Billing i webhooki"]
    Email["E-mail<br/>Supabase Auth / Resend<br/>(wybór do potwierdzenia)"]

    Painter --> Browser
    Browser <-->|"HTTPS: strony i działania użytkownika"| WebApp
    WebApp <-->|"Uwierzytelniona sesja i operacje"| Auth
    WebApp <-->|"Zapytania i transakcje; RLS"| DB
    Browser <-->|"Upload/odczyt zdjęć po autoryzacji;<br/>prywatny dostęp"| Storage
    WebApp -->|"Utworzenie Checkout / portalu"| Stripe
    Stripe -->|"Webhook HTTPS"| WebApp
    Auth -.->|"E-mail potwierdzenia / resetu"| Email
```

### Kontenery i odpowiedzialności

| Kontener | Odpowiedzialność i granice |
|---|---|
| **Przeglądarka** | Wyświetla responsywny interfejs. Przesyła formularze i wywołuje operacje aplikacji. Może przesyłać plik wyłącznie z autoryzowaną sesją i zgodnie z politykami Storage. Nie przechowuje sekretów usług ani nie jest źródłem prawdy o limitach i uprawnieniach. |
| **ArtFlow Web App** | Jedyny kontener aplikacyjny. Renderuje widoki, weryfikuje wejście, sprawdza sesję i uruchamia logikę domenową. Obsługuje integracje Stripe, w tym endpoint webhooka. Proponowany stos to Next.js z TypeScript. |
| **Supabase Auth** | Rejestracja e-mail/hasło, potwierdzenie adresu, logowanie, sesja i odzyskiwanie hasła. Tożsamość użytkownika jest powiązana z profilem w bazie. |
| **Supabase PostgreSQL** | Trwałe dane domenowe. Polityki RLS ograniczają dostęp do rekordów właściciela. Kwoty są przechowywane jako liczba dziesiętna lub całkowita liczba groszy, nigdy jako typ zmiennoprzecinkowy. |
| **Supabase Storage** | Prywatne zdjęcia referencyjne, oddzielone od rekordów relacyjnych. Baza zawiera metadane i ścieżki plików. Dostęp jest sprawdzany na podstawie użytkownika i powiązania pliku z jego zamówieniem. |
| **Stripe** | Zewnętrzne Checkout i Billing dla subskrypcji ArtFlow. Status planu jest aktualizowany na podstawie zweryfikowanych zdarzeń webhook, nie samego przekierowania po Checkout. |
| **Dostawca e-mail** | Wysyłka potwierdzeń konta i resetu hasła. **Założenie do potwierdzenia:** czy korzystać z SMTP Supabase, czy Resend; nie należy utrzymywać dwóch równoległych ścieżek bez potrzeby. |

### Granice komunikacji i zaufania

- Przeglądarka, sieć, ArtFlow, Supabase, Stripe i dostawca e-mail są oddzielnymi granicami zaufania; komunikacja sieciowa odbywa się przez HTTPS.
- Klucz service-role Supabase i sekrety Stripe pozostają wyłącznie po stronie serwera. Klucz publiczny Supabase nie zastępuje autoryzacji ani RLS.
- Każda operacja nad danymi użytkownika wymaga sesji i jest ograniczona zarówno przez logikę aplikacji, jak i RLS.
- Upload do Storage nie omija polityk dostępu. Publiczny bucket na prywatne materiały referencyjne jest niedozwolony.
- Endpoint webhooka Stripe weryfikuje podpis i obsługuje powtórne dostarczenie zdarzenia bez podwójnego zastosowania skutku.

## 6. C4 – poziom 3: komponenty aplikacji ArtFlow

Komponenty są logicznymi modułami wewnątrz jednego wdrażanego monolitu Next.js, a nie osobnymi usługami. Diagram pokazuje przepływ żądania przez warstwy aplikacji oraz wywołania zewnętrzne.

```mermaid
flowchart TB
    Browser["Przeglądarka"]

    subgraph App["ArtFlow Web App — jeden wdrażany monolit Next.js"]
        UI["Warstwa UI<br/>Strony, formularze, dashboard"]
        Access["Uwierzytelnianie i autoryzacja<br/>Sesja, ochrona tras, kontekst użytkownika"]
        Orders["Moduł zamówień<br/>CRUD, statusy, terminy,<br/>wyszukiwanie, archiwum"]
        Clients["Moduł klientów<br/>CRUD i historia zamówień"]
        Dashboard["Moduł dashboardu<br/>Aktywne zamówienia i terminy"]
        Files["Moduł materiałów<br/>Metadane i autoryzacja plików"]
        Plans["Moduł planów i limitów<br/>Free / Starter, dostęp do funkcji"]
        Billing["Adapter billingowy<br/>Checkout, portal, weryfikacja webhooków"]
        Data["Warstwa dostępu do danych<br/>Zapytania Supabase/PostgreSQL"]
    end

    Auth["Supabase Auth"]
    DB[("PostgreSQL + RLS")]
    Storage["Prywatny Supabase Storage"]
    Stripe["Stripe"]

    Browser --> UI
    UI --> Access
    Access --> Clients
    Access --> Orders
    Access --> Dashboard
    Access --> Files
    Access --> Plans
    Access --> Billing
    Clients --> Data
    Orders --> Data
    Dashboard --> Data
    Files --> Data
    Plans --> Data
    Billing --> Data
    Access <-->|"Sesja"| Auth
    Data <-->|"Dane domenowe"| DB
    Files -->|"Weryfikacja własności / dostęp"| Storage
    Browser <-->|"Upload / odczyt po autoryzacji"| Storage
    Billing <-->|"Checkout / webhook"| Stripe
```

### Opis komponentów

| Komponent | Odpowiedzialność |
|---|---|
| Warstwa UI | Widoki dashboardu, list i kart klientów oraz zamówień, formularze, ustawienia konta i ekran planu. Nie zawiera sekretów ani ostatecznej logiki uprawnień. |
| Uwierzytelnianie i autoryzacja | Odczytuje sesję Supabase, chroni widoki i przekazuje identyfikator zalogowanego użytkownika do operacji domenowych. |
| Moduł klientów | Dodaje, edytuje, wyświetla i archiwizuje/usuwa dane klienta zgodnie z przyjętym zachowaniem produktu. Nie tworzy kanału komunikacji z klientem. |
| Moduł zamówień | Realizuje tworzenie i edycję zamówień, waliduje status i termin, wspiera filtrowanie/wyszukiwanie i archiwizację. Każde zamówienie jest przypisane do malarza i klienta tego samego właściciela. |
| Moduł dashboardu | Pobiera podsumowanie aktywnych zamówień i terminów. Jest widokiem danych istniejących, nie osobnym magazynem ani silnikiem analitycznym. |
| Moduł materiałów | Powiązuje pliki z zamówieniem, sprawdza uprawnienia, zapisuje metadane i inicjuje kontrolowany upload/odczyt prywatnych plików. |
| Moduł planów i limitów | Rozpoznaje Free/Starter i egzekwuje limity aktywnych zamówień oraz klientów. Limity są sprawdzane po stronie serwera i nie mogą polegać wyłącznie na stanie interfejsu. |
| Adapter billingowy | Izoluje integrację Stripe. Tworzy sesję Checkout lub portalu oraz weryfikuje podpis webhooka i idempotentnie aktualizuje subskrypcję. |
| Warstwa dostępu do danych | Centralizuje zapytania do Supabase/PostgreSQL i przekazuje kontekst użytkownika. Nie używa uprzywilejowanego klucza do zwykłych operacji użytkownika, jeśli ominęłoby to RLS. |

**Poziom kodu C4 (Level 4)** nie jest tu specyfikowany: nie ma jeszcze kodu, którego klasy, pliki lub moduły można opisać. Szczegółowa struktura katalogów powinna zostać zaprojektowana podczas implementacji, bez udawania istniejącej struktury.

## 7. Model informacji

Model jest logiczny i zgodny z encjami wymienionymi w audycie stosu technologicznego. Dokładne kolumny, indeksy i ograniczenia należy ustalić w migracjach.

```mermaid
erDiagram
    AUTH_USER ||--|| PROFILE : "ma"
    PROFILE ||--o{ CLIENT : "posiada"
    PROFILE ||--o{ ORDER : "jest właścicielem"
    CLIENT ||--o{ ORDER : "zamawia"
    ORDER ||--o{ ORDER_ATTACHMENT : "zawiera"
    PROFILE ||--o| SUBSCRIPTION : "ma plan"

    AUTH_USER {
        uuid id PK
    }
    PROFILE {
        uuid id PK
        string display_name
        datetime created_at
    }
    CLIENT {
        uuid id PK
        uuid user_id FK
        string name
        string email
        string phone
        string notes
    }
    ORDER {
        uuid id PK
        uuid user_id FK
        uuid client_id FK
        string title
        string description
        string technique
        string dimensions
        decimal price
        date deadline
        string status
        datetime created_at
    }
    ORDER_ATTACHMENT {
        uuid id PK
        uuid order_id FK
        string storage_path
        string file_name
        datetime created_at
    }
    SUBSCRIPTION {
        uuid user_id PK
        string plan
        string status
        string stripe_subscription_id
    }
```

### Reguły integralności i własności

- `PROFILE.id` odpowiada identyfikatorowi tożsamości Supabase Auth; profil nie przechowuje hasła.
- Każdy `CLIENT` i `ORDER` ma `user_id` właściciela. RLS ogranicza rekord do `auth.uid() = user_id`.
- `ORDER.client_id` musi wskazywać klienta należącego do tego samego `user_id`; nie wystarczy zweryfikować samego ID klienta.
- Załącznik należy do zamówienia użytkownika. Polityka Storage oraz operacje metadanych muszą egzekwować tę samą własność.
- Status zamówienia jest wartością kontrolowaną (Nowe, Oczekujące na realizację, W trakcie realizacji, Gotowe do odbioru, Zakończone, Anulowane), a jego zmiana jest ręczna.
- Cena jest opcjonalna i zapisywana bez błędów precyzji zmiennoprzecinkowej. Waluta MVP wymaga potwierdzenia; dokumenty pokazują ceny w PLN.
- Kwota zamówienia to ustalenie malarza z jego klientem i nie jest transakcją przetwarzaną przez Stripe.
- `SUBSCRIPTION` odzwierciedla uprawnienia w ArtFlow. Zdarzenie Stripe jest źródłem aktualizacji płatnego statusu; stan klienta nie może samodzielnie przyznać sobie planu.
- Usunięcie/archiwizacja klienta z zamówieniami wymaga jawnej reguły produktu. **Założenie rekomendowane:** archiwizować dane i nie usuwać klienta kaskadowo, jeśli prowadziłoby to do utraty historii zamówień.

## 8. Najważniejsze przepływy

### 8.1 Rejestracja i dostęp

1. Malarz rejestruje się przez ArtFlow e-mailem i hasłem.
2. Supabase Auth tworzy tożsamość i obsługuje potwierdzenie e-mail lub reset hasła.
3. Aplikacja odczytuje uwierzytelnioną sesję; profil powiązany jest z identyfikatorem Auth.
4. Chronione operacje przechodzą przez sprawdzenie sesji, a PostgreSQL dodatkowo stosuje RLS.

**Źródło prawdy:** Supabase Auth dla tożsamości i sesji; PostgreSQL/RLS dla dostępu do rekordów.

### 8.2 Dodanie klienta i zamówienia

1. Klient kontaktuje się z malarzem poza ArtFlow, np. przez media społecznościowe, e-mail lub telefon.
2. Malarz sam dodaje klienta i ręcznie przepisuje ustalone informacje do formularza ArtFlow.
3. Moduł klientów zapisuje rekord z `user_id` zalogowanego malarza.
4. Malarz tworzy zamówienie, wybiera własnego klienta i uzupełnia znane pola. Szczegóły nieustalone mogą pozostać puste.
5. Moduł zamówień sprawdza limit planu, poprawność danych i zgodność właściciela klienta, po czym zapisuje zamówienie.
6. Dashboard pobiera aktywne zamówienia i terminy z bazy; użytkownik ręcznie aktualizuje statusy.

**Poza zakresem:** formularz klienta, portal klienta, synchronizacja komunikatorów i automatyczne importowanie konwersacji.

### 8.3 Materiał referencyjny

1. Malarz wybiera plik w kontekście swojego zamówienia.
2. System weryfikuje sesję, powiązanie zamówienia z właścicielem, typ i rozmiar pliku oraz limit przestrzeni planu.
3. Aplikacja autoryzuje dostęp do prywatnego Supabase Storage; przeglądarka przesyła plik bezpośrednio zgodnie z politykami Storage. Metadane i ścieżka są zapisywane w PostgreSQL.
4. Przy wyświetleniu pliku aplikacja uzyskuje dostęp wyłącznie po ponownej autoryzacji. Można wykorzystać krótkotrwały podpisany URL.
5. Usunięcie pliku powinno usuwać zarówno obiekt Storage, jak i metadane, z obsługą błędu częściowego bez pozostawiania fałszywego rekordu.

**Rekomendacja:** limity rozmiaru, typów i liczby plików powinny być jawne oraz egzekwowane po stronie serwera/polityk Storage; publiczny dostęp do plików jest wyłączony.

### 8.4 Subskrypcja i limity

1. Malarz wybiera Starter w ArtFlow.
2. Serwer tworzy sesję Stripe Checkout; przeglądarka przechodzi do Stripe.
3. Po zakończeniu płatności Stripe wysyła webhook do ArtFlow.
4. Aplikacja weryfikuje podpis, rozpoznaje zdarzenie i aktualizuje subskrypcję w bazie idempotentnie.
5. Moduł planów odczytuje stan z bazy i egzekwuje limity Free/Starter. Przekierowanie powrotne z Checkout samo w sobie nie przyznaje uprawnień.
6. Anulowanie, nieudana płatność lub zmiana planu aktualizują uprawnienia po odpowiednim zdarzeniu dostawcy.

**Założenia do potwierdzenia:** aktualny operator, cena, okres próbny, zachowanie po wygaśnięciu planu i sposób obsługi istniejących danych po obniżeniu planu. Dokumenty wskazują Stripe jako rekomendację, a tryb testowy jako opcję dla projektu akademickiego.

### 8.5 Eksport danych

Użytkownik może pobrać własne dane klientów i zamówień w uzgodnionym formacie, zgodnie z zakresem MVP. Eksport musi respektować RLS/własność. Format, uwzględnienie plików oraz retencja eksportu są do ustalenia; nie tworzy się osobnego systemu raportowego.

## 9. Bezpieczeństwo i prywatność

ArtFlow przechowuje dane kontaktowe klientów, szczegóły zamówień, zdjęcia referencyjne i dane subskrypcji. Poniższe kontrole są rekomendacjami architektonicznymi opartymi na Security Audit; ich wdrożenie wymaga testów.

| Obszar | Wymaganie architektoniczne |
|---|---|
| Uwierzytelnianie | Supabase Auth; potwierdzanie e-maila, bezpieczne sesje, reset hasła. Nie implementować własnego magazynu haseł. |
| Autoryzacja | Zasada najmniejszych uprawnień; RLS dla każdej tabeli z danymi użytkownika; sprawdzanie właściciela również dla powiązanych rekordów. |
| Storage | Prywatny bucket, autoryzowane uploady i odczyty, walidacja typu/rozmiaru, limity przestrzeni, brak publicznych URL jako stałego mechanizmu dostępu. |
| Sekrety | Sekrety Supabase i Stripe wyłącznie po stronie serwera oraz w konfiguracji środowiska; nigdy w repozytorium ani klienckim bundle. |
| Webhooki | Weryfikacja podpisu Stripe, kontrola powtórnych zdarzeń i bezpieczna aktualizacja planu. |
| Walidacja | Walidacja schematu wejściowego po stronie serwera; kwoty i statusy nie są akceptowane jako zaufane wartości z przeglądarki. |
| Ochrona zasobów | Limity uploadu i subskrypcji; ograniczanie nadużyć/rate limiting adekwatne do wybranej platformy. |
| Dane testowe | Środowiska testowe nie używają rzeczywistych danych klientów; oddzielne klucze i testowa konfiguracja Stripe. |
| Kopie zapasowe | Plan musi uwzględniać osobno bazę i pliki Storage; backup bazy nie oznacza kopii samych zdjęć. Weryfikować dostępność oraz odzyskiwanie. |
| Prywatność | Przed komercyjnym uruchomieniem określić podstawę, zakres, retencję, eksport i usuwanie danych zgodnie z obowiązkami prawnymi. |
| AI | Nie przesyłać danych klientów ani zdjęć do modelu AI w MVP; nie istnieje zależność działania produktu od AI. |

## 10. Wdrożenie i środowiska

### Proponowany wariant

- **Aplikacja:** Next.js hostowany na Vercel.
- **Dane, Auth i pliki:** zarządzany projekt Supabase.
- **Płatności:** Stripe w trybie testowym w środowisku testowym; produkcyjnie dopiero po walidacji i decyzjach formalnych.
- **Kod i zmiany schematu:** GitHub; migracje bazy wersjonowane razem z kodem.

To wariant rekomendowany w audycie, nie istniejąca konfiguracja repozytorium.

### Środowiska

| Środowisko | Cel | Dane i sekrety |
|---|---|---|
| Lokalne | Implementacja i testy programisty | Lokalne/anonimowe dane, konfiguracja testowa. |
| Testowe / preview | Weryfikacja zmian i scenariuszy integracyjnych | Oddzielny projekt lub zasoby testowe Supabase, osobne klucze, Stripe test mode; bez rzeczywistych danych. |
| Produkcyjne | Usługa dla użytkowników | Oddzielne sekrety i usługi produkcyjne, dostęp ograniczony, monitorowane koszty oraz kopie zapasowe. |

**Rekomendacja KISS:** nie wprowadzać dodatkowych klastrów, kolejek, cache ani warstwy observability wymagającej utrzymania, dopóki rzeczywiste użycie nie uzasadni takiej potrzeby. Korzystać z logów hostingu i usług zarządzanych, nie logować haseł, tokenów, pełnych danych płatniczych ani wrażliwych treści klienta.

## 11. Wymagania jakościowe i kompromisy

Wartości liczbowe w dokumentach produktowych, np. dodanie zamówienia w mniej niż 3 minuty lub znalezienie informacji w mniej niż 15 sekund, są **celami walidacyjnymi**, a nie zmierzonymi parametrami architektury.

| Wymaganie | Kierunek realizacji |
|---|---|
| Prostota implementacji | Modularny monolit Next.js, managed services, mała liczba zależności. |
| Prywatność między malarzami | RLS w PostgreSQL i prywatny Storage. |
| Responsywność | Jedna aplikacja webowa dostosowana do telefonów i komputerów; bez natywnego klienta. |
| Integralność danych | Klucze obce, walidacja, ograniczenia i statusy kontrolowane. |
| Spójność subskrypcji | Stripe webhook jako potwierdzenie zmian planu; zdarzenia przetwarzane idempotentnie. |
| Koszt | Wykorzystanie darmowych/testowych planów podczas prototypowania; koszt komercyjny i limity dostawców wymagają weryfikacji przed wdrożeniem. |
| Odzyskiwanie | Świadome kopie bazy i plików; plan sprawdzony próbą odtworzenia. |
| Testowalność | Testy logiki i krytycznych przepływów, szczególnie izolacji danych, limitów, uploadu i webhooków. |

### Ograniczenia i ryzyka

- Zależność od Supabase/Vercel/Stripe jest akceptowanym kompromisem szybkości i prostoty; nie projektuje się abstrakcji wielochmurowej.
- Brak osobnego backendu ogranicza liczbę wdrażanych części, ale wymaga zachowania granic modułów i nieumieszczania logiki uprawnień wyłącznie w UI.
- Zdjęcia referencyjne wymagają osobnego planu kopii i retencji, ponieważ backup bazy nie obejmuje zawartości Storage.
- Limity Free/Starter muszą być spójne między interfejsem, logiką serwera i regułami bazy; dokładna polityka zachowania po przekroczeniu/obniżeniu planu pozostaje decyzją produktową.
- Płatności, ceny, wymogi podatkowe i dokumenty prawne wymagają weryfikacji przed komercyjnym uruchomieniem.
- Nie potwierdzono jeszcze, czy użytkownicy rzeczywiście mają wystarczająco częsty problem i gotowość do zapłaty; architektura nie powinna wyprzedzać tej walidacji.

## 12. Decyzje architektoniczne i kwestie otwarte

| Temat | Decyzja / rekomendacja | Status |
|---|---|---|
| Architektura aplikacji | Modularny monolit Next.js; bez mikroserwisów. | Rekomendacja zgodna z Tech Stack Audit. |
| Backend | Server Actions / Route Handlers w aplikacji Next.js. | Rekomendacja; szczegółowy podział zależy od implementacji. |
| Baza | PostgreSQL w Supabase, relacje i ograniczenia integralności. | Rekomendacja z audytu. |
| Uwierzytelnianie | Supabase Auth. | Rekomendacja z audytu. |
| Autoryzacja | RLS i sprawdzanie własności po stronie serwera. | Rekomendacja konieczna dla danych wieloużytkownikowych. |
| Pliki | Prywatny Supabase Storage; metadane w PostgreSQL. | Rekomendacja z audytu. |
| Płatności | Stripe Checkout/Billing, aktualizacja dostępu przez zweryfikowane webhooki. | Rekomendacja z audytu; zakres uruchomienia do potwierdzenia. |
| E-mail | Jedna ścieżka wysyłki wiadomości auth, np. SMTP Supabase lub Resend. | Dostawca i konfiguracja do potwierdzenia. |
| AI | Brak w MVP. | Zgodne z MVP Scoping. |
| Kontakt z klientem | Poza ArtFlow; malarz ręcznie wprowadza dane. | Zgodne z README i analizami produktu. |
| Płatność za obraz | Poza ArtFlow; nie mylić z subskrypcją SaaS. | Zgodne z modelem produktu. |
| Limit planu po obniżeniu | Nie usuwać automatycznie danych; ustalić ograniczenie tworzenia/aktywacji. | Otwarte do decyzji produktowej. |
| Usuwanie klienta z historią | Preferować archiwizację lub jawną regułę, nie niejawne kaskadowe usunięcie. | Rekomendacja; do zatwierdzenia. |
| Backup plików | Określić osobno mechanizm i test odzyskiwania. | Wymaga potwierdzenia w konfiguracji dostawcy. |
| Waluta i format ceny | PLN jest używane w przykładach; potwierdzić model zapisu i format wyświetlania. | Założenie dokumentów. |

## 13. Weryfikacja spójności diagramów z opisem

Diagramy zostały sprawdzone względem granic odpowiedzialności przedstawionych w tym dokumencie:

1. **Kontekst (C4 L1):** malarz korzysta z ArtFlow; klient pozostaje poza systemem. Stripe obsługuje subskrypcję ArtFlow, a nie płatność za obraz.
2. **Kontenery (C4 L2):** pojedyncza aplikacja Next.js komunikuje się z Supabase Auth, PostgreSQL, prywatnym Storage i Stripe. Nie pokazano osobnego backendu ani mikroserwisów.
3. **Komponenty (C4 L3):** moduły UI, klientów, zamówień, dashboardu, plików, planów i billing są częścią tej samej aplikacji. Dane domenowe trafiają do PostgreSQL, a pliki do Storage.
4. **Przepływ subskrypcji:** diagram kontenerów i moduł billingowy pokazują komunikację w obu kierunkach z Stripe; opis wskazuje webhook jako źródło potwierdzenia zmiany uprawnień.
5. **Przepływ plików:** diagramy przypisują pliki do Supabase Storage, a metadane do PostgreSQL; opis wymaga prywatnego dostępu i kontroli właściciela.
6. **Uwierzytelnianie i dane:** Supabase Auth obsługuje tożsamość, a PostgreSQL/RLS egzekwuje izolację rekordów, zgodnie z opisem kontenerów i bezpieczeństwa.
7. **Brak zakresu dodatkowego:** żaden diagram nie wprowadza portalu klienta, integracji społecznościowych, AI, kolejek, mikroserwisów ani niezależnego systemu raportowego.

## 14. Źródła projektowe

- [README.md](README.md) – opis produktu i przepływu zamówienia.
- [ArtFlow-mvp-scoping.md](ArtFlow-mvp-scoping.md) – zakres MVP, statusy, model danych, limity i funkcje wykluczone.
- [ArtFlow-tech-stack-audit.md](ArtFlow-tech-stack-audit.md) – rekomendowany stos, architektura, RLS, Storage, Stripe i testowanie.
- [ArtFlow-resource-analysis.md](ArtFlow-resource-analysis.md) – założenia jednoosobowej realizacji i budżetu.
- [ArtFlow-monetization-strategy.md](ArtFlow-monetization-strategy.md) – pakiety i hipotezy cenowe.
- [ArtFlow-kill-the-idea.md](ArtFlow-kill-the-idea.md) – ryzyka rynkowe i potrzeba walidacji przed pełną budową.
