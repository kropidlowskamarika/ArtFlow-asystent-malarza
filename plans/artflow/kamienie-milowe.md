# ArtFlow — kamienie milowe projektu

**Status projektu:** wstępna walidacja
**Zasada planowania:** przechodzimy dalej po spełnieniu kryteriów danego etapu, a nie po upływie arbitralnie ustalonego czasu. Daty i estymaty prac technicznych należy ustalić po walidacji oraz wyborze technologii.

## Plan etapów

| Nr | Kamień milowy | Rezultat |
|---|---|---|
| 0 | Ustalenie hipotez i segmentu | Jedna grupa docelowa, jeden problem do sprawdzenia i jasna granica produktu |
| 1 | Wywiady i audyt alternatyw | Dowody z rozmów oraz porównanie obecnych sposobów pracy z konkurencją |
| 2 | Test popytu bez pełnej aplikacji | Płatny lub wiążący pilotaż potwierdzający zainteresowanie użyciem |
| 3 | Zatwierdzenie MVP | Ostateczny zakres, prototyp głównego przepływu i kryteria sukcesu |
| 4 | Prywatna wersja Alpha | Bezpieczny, działający przepływ klient → zamówienie → status/termin |
| 5 | Zamknięty pilotaż | Użycie na prawdziwych zamówieniach i sprawdzenie powrotów oraz płatności |
| 6 | Decyzja o modelu komercyjnym | Zweryfikowana oferta, cena do testu i gotowość operacyjna |
| 7 | Ograniczone uruchomienie | Dostępność dla pierwszej grupy płacących klientów i pomiar wyników |
| 8 | Rozwój lub zmiana kierunku | Decyzja oparta na retencji, płatnościach, kosztach i informacji zwrotnej |

## Szczegóły i kryteria ukończenia

### M0 — Ustalenie hipotez i segmentu

**Działania**

- Wybrać początkowy segment, np. samodzielnych malarzy tradycyjnych regularnie przyjmujących płatne zamówienia.
- Zdefiniować problem do sprawdzenia: gubienie uzgodnień, pilnowanie terminów, etapów akceptacji czy zaliczek.
- Rozstrzygnąć, że pierwszym testem jest prywatny organizer artysty; publiczny formularz, portal klienta i integracje pozostają poza zakresem.

**Ukończone, gdy**

- Istnieje jednozdaniowa hipoteza wartości.
- Wiadomo, kogo rekrutować do wywiadów i jakie fakty będą dowodem problemu.
- Nie traktujemy wszystkich siedmiu modułów jako obowiązkowego zakresu MVP.

**Bramka:** jeśli nie da się wskazać konkretnego segmentu i problemu, nie rozpoczynać projektowania aplikacji.

### M1 — Wywiady i audyt alternatyw

**Działania**

- Przeprowadzić 12–15 rozmów z malarzami, którzy niedawno realizowali płatne zlecenia.
- Pytać o ostatnie zamówienia i rzeczywiste problemy, nie o abstrakcyjne zainteresowanie pomysłem.
- Porównać używany dziś proces z arkuszem/Notionem i bezpośrednim konkurentem ArtistOS.
- Zanotować liczbę aktywnych zleceń, częstotliwość problemu, obecny workaround oraz powód ewentualnego niezadowolenia z alternatyw.

**Ukończone, gdy**

- Zebrano zapisane obserwacje i wspólne wzorce, oddzielając cytaty/fakty od interpretacji.
- Wiadomo, który problem jest najczęstszy i dla jakiego segmentu.
- Jest przynajmniej jedna konkretna hipoteza, dlaczego ArtFlow może być lepszy od istniejącego rozwiązania.

**Bramka:** jeśli rozmówcy nie opisują niedawnych, kosztownych problemów albo obecne narzędzia im wystarczają, zawęzić segment lub zatrzymać pomysł.

### M2 — Test popytu bez pełnej aplikacji

**Działania**

- Pokazać klikalny prototyp albo przeprowadzić ręcznie wspierany test jednego zamówienia.
- Zaprosić kilku artystów do użycia procesu na prawdziwych zleceniach.
- Przetestować konkretną ofertę pilotażową oraz poprosić o rzeczywistą płatność lub wiążące zamówienie.

**Ukończone, gdy**

- Uczestnicy przekazali prawdziwe zamówienia do testu, nie tylko opinię o makiecie.
- Zarejestrowano miejsca, w których artysta wraca do wiadomości, arkusza albo innego „źródła prawdy”.
- Uzyskano mierzalny sygnał gotowości do zapłaty albo udokumentowano, dlaczego uczestnicy odmawiają.

**Bramka:** bez użycia i sygnału płatności nie budować pełnego MVP; zmienić propozycję lub wrócić do M1.

### M3 — Zatwierdzenie MVP

**Działania**

- Zdefiniować jeden główny przepływ: logowanie → zapis zamówienia i klienta → aktualizacja statusu/terminu → sprawdzenie spraw wymagających uwagi.
- Potwierdzić z artystami nazwy statusów, wymagane pola, sposób rejestrowania płatności i potrzebę zdjęć referencyjnych.
- Zdecydować o minimalnym zakresie prywatności, dostępu do plików, usuwania danych i obsługi konta.
- Przygotować prototyp oraz warunki sukcesu pilotażu.

**Ukończone, gdy**

- Zakres MVP jest spisany i każda funkcja jest powiązana z hipotezą lub wyraźnie odłożona.
- Artysta z grupy docelowej potrafi przejść główny przepływ w prototypie i wskazać niezrozumiałe elementy.
- Ustalono metryki pilotażu oraz kryteria decyzji „kontynuuj / zmień / zatrzymaj”.

**Bramka:** nie dodawać integracji, płatności online, portalu klienta ani rozbudowanego CRM bez osobnych dowodów potrzeby.

### M4 — Prywatna wersja Alpha

**Zakres bazowy**

- Logowanie dla zaproszonych artystów z użyciem gotowego mechanizmu uwierzytelniania.
- Serwerowa izolacja danych między kontami.
- Dodawanie i edycja klientów oraz zamówień.
- Lista zamówień z filtrowaniem po statusie.
- Status realizacji oddzielony od ręcznego statusu płatności.
- Termin, prosty dashboard i widok zadań zaległych/nadchodzących.
- Notatki; załączniki referencyjne tylko jeśli ich potrzebę potwierdził test popytu.

**Ukończone, gdy**

- Główny przepływ działa od zalogowania do zamknięcia testowego zamówienia.
- Testy potwierdzają, że jedno konto nie może odczytać ani zmienić danych innego konta.
- Użytkownik potrafi usunąć załącznik i ma opisany sposób usunięcia konta/danych.
- Brak krytycznych błędów w tworzeniu, edycji i odczycie zamówień.

**Bramka:** jeśli bezpieczeństwo danych lub niezawodność podstawowego przepływu nie są potwierdzone, nie zapraszać użytkowników do prawdziwych danych.

### M5 — Zamknięty pilotaż

**Działania**

- Zaprosić około 5 artystów do używania Alpha na rzeczywistych zamówieniach.
- Prowadzić pilotaż przez około 4 tygodnie i zbierać krótkie, regularne informacje zwrotne.
- Obserwować powroty, aktualizacje statusów i terminów, porzucone formularze oraz równoległe arkusze.
- Proponować płatne przedłużenie; płatność może być obsłużona ręcznie.

**Ukończone, gdy**

- Zebrano dane o regularnym użyciu, a nie wyłącznie deklaracje.
- Wiadomo, które elementy pomagają, które są ignorowane i gdzie nadal pojawia się praca ręczna.
- Ustalono, czy uczestnicy zapłacą za dalsze korzystanie i jakie warunki są dla nich akceptowalne.

**Bramka:** jeśli użytkownicy nie wracają lub nie widzą powodu, by zapłacić, nie rozszerzać funkcji; wrócić do problemu, segmentu albo zatrzymać projekt.

### M6 — Decyzja o modelu komercyjnym

**Działania**

- Wybrać model do kolejnego testu: subskrypcja, plan ograniczony liczbą aktywnych zamówień lub inna oferta wynikająca z zachowań pilotażowych.
- Przetestować cenę przez rzeczywistą ofertę, a nie wyłącznie pytanie ankietowe.
- Policzyć koszty hostingu, przechowywania plików, obsługi, płatności i pozyskania użytkowników.
- Przygotować podstawowe zasady obsługi danych, wsparcia i zamknięcia konta.

**Ukończone, gdy**

- Jest jedna oferta płatna, którą użytkownik pilotażu rozumie.
- Znamy faktyczne koszty jednostkowe na użytkownika lub mamy plan ich pomiaru.
- Wiadomo, jak pozyskać kolejną grupę użytkowników bez niekontrolowanego wzrostu kosztów.

### M7 — Ograniczone uruchomienie

**Działania**

- Udostępnić stabilną wersję małej grupie płacących użytkowników.
- Utrzymać wąski zakres, mierzyć aktywne użycie, płatności, rezygnacje i zgłoszenia wsparcia.
- Ustalić jeden powtarzalny kanał pozyskania kolejnych artystów.

**Ukończone, gdy**

- Użytkownicy spoza najbliższego kręgu twórcy przechodzą onboarding i samodzielnie prowadzą zamówienia.
- Płatności, usuwanie danych, kopie zapasowe i obsługa zgłoszeń działają w praktyce.
- Zebrano wystarczające obserwacje, by ocenić retencję i koszt obsługi.

**Bramka:** nie zwiększać wydatków na marketing ani nie rozszerzać grupy docelowej, dopóki użytkownicy nie wracają i nie płacą.

### M8 — Rozwój, pivot albo zatrzymanie

Na podstawie danych z pilotażu i ograniczonego uruchomienia wybrać jedną decyzję:

- **Rozwój:** utrzymać wąski segment i dodać tylko funkcje wspierające potwierdzony problem.
- **Pivot:** zmienić segment lub ofertę, np. skupić się na obsłudze zaliczek, etapów akceptacji albo zestawie szablonów dla malarzy.
- **Zatrzymanie:** zakończyć projekt, jeśli użycie i płatności nie potwierdzają wartości, a przewagi nad istniejącymi alternatywami nie da się wykazać.

## Kolejność zależności

`M0 → M1 → M2 → M3 → M4 → M5 → M6 → M7 → M8`

M2 może zakończyć się decyzją o pivocie lub zatrzymaniu, bez realizowania dalszych etapów. Każda bramka ma chronić czas i budżet przed budową funkcji, których popyt nie potwierdza.

## Najbliższy krok

Zacząć od **M0 i M1**: wybrać konkretny segment malarzy do rozmów i przygotować pytania o ostatnie zrealizowane zamówienie. Nie rozpoczynać jeszcze implementacji siedmiu modułów.
