# ArtFlow — Kill the Idea (Pre-Mortem)

**Data analizy:** 13 grudnia 2026
**Status:** wstępna ocena na podstawie opisu pomysłu i publicznych ofert konkurencji; brak wywiadów, testu płatności i danych o rynku.
**Powiązane dokumenty:** [analiza biznesowa](analiza-biznesowa.md), [zakres MVP](zakres-mvp.md).

## Założenie audytu

Domyślny scenariusz audytu: **ArtFlow nie znajdzie wystarczającej liczby artystów, którzy będą regularnie płacić za osobny organizer zamówień.** Poniższe filtry szukają powodów, dla których tak może się stać. To stress-test hipotezy, nie prognoza ani potwierdzenie, że projekt upadnie.

## Analiza pięciu zabójczych filtrów

### 1. Distribution Hell — problem dotarcia do klientów

**Ryzyko: wysokie, niezweryfikowane.**

Docelowi klienci to niezależni malarze przyjmujący zamówienia — rozproszona grupa bez wskazanego dotąd kanału, który zapewni powtarzalne pozyskiwanie użytkowników. Grupy artystyczne i media społecznościowe mogą dać pierwszych rozmówców, ale nie ma dowodu, że pozwolą tanio i stale zdobywać płacących klientów.

Przy niewykazanej gotowości do płacenia nie można założyć, że subskrypcja pokryje ręczny onboarding, wsparcie, przechowywanie zdjęć i marketing. Brakuje danych o CAC, retencji, ARPU i LTV — nie należy ich szacować jako faktów.

**Test przed budową:** znaleźć artystów przez ręczny outreach, przeprowadzić rozmowy o ich ostatnich zamówieniach i zaprosić do płatnego pilotażu. Mierzyć nie liczbę polubień, lecz przejście od rozmowy do używania prawdziwych zleceń i płatności.

### 2. Feature, Not a Product — ryzyko, że to tylko funkcja

**Ryzyko: bardzo wysokie.**

Podstawowe funkcje ArtFlow — klienci, zlecenia, etapy realizacji, terminy, zdjęcia i wiadomości — nie są same w sobie unikalne. Bezpłatne lub tanie alternatywy to arkusze, kalendarze, tablice projektowe i istniejące narzędzia dla artystów.

Istotny bezpośredni konkurent to **ArtistOS**: jego oficjalna strona wymienia prowadzenie zamówień od zapytania do dostawy, etapy, zaliczki, terminy i wiadomości. Bezpłatny plan Starter obejmuje m.in. zarządzanie zamówieniami, kontrakty, wiadomości i śledzenie faktur. Płatne plany są pozycjonowane szerzej jako platforma biznesowa artysty. Oznacza to, że ArtFlow nie może opierać wyróżnienia wyłącznie na „zamówieniach w jednym miejscu”.

Proponowana specjalizacja w tradycyjnym obrazie — technika, podłoże, wymiary, zdjęcia referencyjne i uzgodnione etapy akceptacji — może zawęzić pozycjonowanie, ale **nie jest jeszcze potwierdzoną przewagą**. Trzeba sprawdzić, czy malarze odczuwają brak tej specjalizacji i czy ArtistOS nie wystarcza im po skonfigurowaniu.

### 3. The Support Trap — pułapka wsparcia

**Ryzyko: średnie; zależy od zakresu.**

Prosty prywatny rejestr zamówień może być przyjazny solo developerowi. Ryzyko rośnie, jeśli ArtFlow od razu obejmie siedem rozbudowanych modułów, integracje z mediami społecznościowymi, klientowski portal, płatności i automatyczne przypomnienia. Każda integracja oznacza awarie i zmiany po stronie zewnętrznych usług.

Szczególnej ostrożności wymagają zdjęcia referencyjne — mogą przedstawiać klientów, członków rodziny lub zwierzęta i będą wymagać prywatnego dostępu, bezpiecznego przechowywania, usuwania oraz obsługi problemów z uploadem. Z kolei status „Do akceptacji” może powodować pytania o to, kto i jak potwierdził zmianę, jeśli aplikacja zacznie zastępować komunikację.

**Ograniczenie ryzyka:** zamknięty pilotaż, gotowe usługi do uwierzytelniania i przechowywania, ręczna obsługa płatności oraz brak integracji i automatycznych wiadomości w MVP.

### 4. The “Nice-to-Have” Vitamin — czy problem jest pilny?

**Ryzyko: wysokie, niezweryfikowane.**

Rozproszone ustalenia mogą prowadzić do błędów, opóźnień i nieporozumień, ale nie wiadomo, jak często to się zdarza ani ile artysta traci. Część malarzy może mieć niewiele aktywnych zamówień i radzić sobie z wiadomościami, notatkami lub arkuszem bez istotnego bólu.

Panel z licznikami, wyszukiwaniem klientów i statusem obrazu poprawi porządek, lecz nie gwarantuje oszczędności pieniędzy ani czasu. Pilność będzie większa, jeśli wywiady potwierdzą powtarzalne przypadki utraty ustaleń, nieopłaconych zaliczek, spóźnień albo kosztownych poprawek.

**Test przed budową:** pytać o ostatni konkretny problem i obecny workaround. Nie uznawać deklaracji „przydałoby mi się” za walidację.

### 5. Zero-Moat — brak bariery wejścia

**Ryzyko: wysokie.**

CRUD klientów i zamówień, statusy, przypomnienia oraz załączniki można skopiować lub odtworzyć w ogólnym narzędziu. Sam interfejs po polsku czy nazwanie statusów „szkic / akceptacja / gotowy obraz” nie tworzy trwałej bariery.

Potencjalna przewaga mogłaby powstać z bardzo dobrego dopasowania do procesu tradycyjnych malarzy, prostego onboardingu, zaufania i nawyku prowadzenia każdego zamówienia w ArtFlow. Na tym etapie są to hipotezy. Nie ma jeszcze społeczności, własnych danych o wartości dla klienta ani potwierdzonego kanału dystrybucji.

## 🚩 RED FLAGS — krytyczne

- **Silne nakładanie się z istniejącym produktem:** ArtistOS publicznie deklaruje większość podstawowego przepływu ArtFlow i oferuje bezpłatny plan z zarządzaniem zamówieniami.
- **Nieostre pozycjonowanie:** „platforma dla malarzy” nie wskazuje jeszcze konkretnego, kosztownego problemu, za którego rozwiązanie klient zapłaci.
- **Brak potwierdzenia pilności i częstotliwości:** nie wiadomo, czy problem dotyczy wystarczająco dużej części malarzy przyjmujących zamówienia.
- **Nieznana gotowość do płacenia:** nie ma testu cenowego ani transakcji; bezpłatny plan konkurenta zwiększa presję na wykazanie dodatkowej wartości.
- **Za szeroki pierwszy zakres:** siedem modułów może pochłonąć czas przed odpowiedzią na podstawowe pytanie o popyt.

## ⚠️ YELLOW FLAGS — ostrzegawcze

- **Niejasny model wejścia zamówienia:** opis raz sugeruje kontakt klienta „przez stronę ArtFlow”, a raz ręczne wprowadzenie zlecenia przez artystę po rozmowie w innym kanale.
- **Różne procesy twórców:** portret, pejzaż i obraz na prezent mogą mieć inne etapy, akceptacje, terminy i zasady zaliczek.
- **Możliwa nieregularność użycia:** jeśli zamówienia pojawiają się sezonowo, miesięczna subskrypcja może być trudniejsza do uzasadnienia.
- **Zaufanie i dane:** artyści mogą nie chcieć przechowywać prywatnych zdjęć oraz danych klientów w nowej usłudze bez jasnych zasad.
- **Niepotwierdzony rynek geograficzny:** trzeba zdecydować, czy produkt ma startować w Polsce, czy od razu konkurować międzynarodowo. Sama polska wersja językowa nie przesądza o popycie.

## 💀 The Death Scenario

ArtFlow powstaje jako pełna aplikacja z kontami, dashboardem, bazą klientów, zarządzaniem zamówieniami, załącznikami i przypomnieniami. Po premierze twórca promuje ją w społecznościach artystycznych. Malarze chwalą pomysł, ale część zostaje przy wiadomościach i arkuszach, a część wybiera istniejące narzędzie z bezpłatnym planem. Ci, którzy się rejestrują, dodają kilka zamówień, lecz nie wracają regularnie — ręczne przepisywanie rozmów do kolejnego systemu jest dla nich dodatkową pracą.

Bez regularnego użycia nie ma podstaw do płatnej subskrypcji. Pozyskiwanie klientów wymaga ciągłego, ręcznego promowania, a zgłoszenia dotyczące zdjęć, konfiguracji i działania kont pochłaniają czas. Projekt zostaje wstrzymany, zanim znajdzie segment, który płaci za konkretną przewagę. Przyczyną nie jest brak modułów, lecz brak potwierdzonego, pilnego problemu i dystrybucji.

## 📉 Werdykt

# PROCEED WITH CAUTION

**Kontynuować walidację, nie pełną budowę.** Opisany problem jest wiarygodny, ale obecna propozycja nie wykazuje jeszcze przewagi nad istniejącymi organizerami, a bezpośrednia konkurencja mocno podnosi próg wartości. Najpierw należy przetestować, czy malarze tradycyjni mają specyficzny problem z przebiegiem fizycznego zamówienia, którego nie rozwiązuje ArtistOS ani ich obecny sposób pracy.

### Warunki przejścia do MVP

Poniższe wartości są proponowanymi progami eksperymentu, nie danymi rynkowymi:

1. Przeprowadzić 12–15 rozmów z malarzami, którzy niedawno realizowali płatne zamówienia; zebrać konkretne przykłady kosztownych pomyłek i używanych obejść.
2. Porównać ten sam rzeczywisty przypadek z obecnym procesem artysty, prostym arkuszem i ArtistOS; ustalić, czego konkretnie brakuje.
3. Przetestować prototyp lub concierge MVP na prawdziwych zamówieniach, bez integracji i rozbudowanych modułów.
4. Uzyskać płatne przedłużenie pilotażu od części uczestników. Deklaracje zainteresowania bez użycia i płatności nie wystarczą.

Jeśli rozmowy nie wykażą wyraźnej przewagi ArtFlow, bezpieczniejszym testem będzie jednorazowy „zestaw obsługi zamówień malarskich” — szablon briefu klienta, checklista ustaleń i prosty rejestr — zamiast budowania kolejnej platformy subskrypcyjnej. To również hipoteza do przetestowania, nie gwarantowana alternatywa biznesowa.

## Źródła i ograniczenia

Publiczne strony produktów sprawdzone 13 grudnia 2026:

- [ArtistOS — funkcje](https://artistosapp.com/features)
- [ArtistOS — cennik](https://artistosapp.com/pricing)
- [Artwork Archive — cennik](https://www.artworkarchive.com/pricing)

To nie jest pełny audyt rynku. Nie przeprowadzono wywiadów z klientami, pomiaru rynku ani weryfikacji sprzedaży konkurentów. Informacje o funkcjach i cenach pochodzą z publicznych stron dostawców i mogą ulec zmianie.

**Pytanie napędzające projekt:** jaki konkretny problem z ostatniego zamówienia malarz tradycyjny uznałby za wystarczająco kosztowny, by zapłacić za rozwiązanie mimo dostępnego bezpłatnego planu konkurencji?
