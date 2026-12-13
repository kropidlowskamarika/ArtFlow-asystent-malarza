# ArtFlow — wstępna analiza biznesowa

**Status:** hipoteza do walidacji
**Data:** 13 grudnia 2026
**Podstawa:** opis pomysłu przekazany przez właściciela projektu oraz przegląd publicznych stron konkurencyjnych produktów. Nie przeprowadzono wywiadów z artystami ani badania wielkości rynku.

## 1. Podsumowanie i rekomendacja

ArtFlow adresuje wiarygodny problem organizacyjny: ustalenia o zamówieniu są rozproszone między wiadomościami, notatkami i kalendarzem. Dla artysty obsługującego kilka aktywnych zleceń naraz utrata informacji o wymiarach, cenie, terminie lub zaliczce może oznaczać poprawki, opóźnienie albo spór z klientem.

Sama obietnica „wszystkie zamówienia w jednym miejscu” jest jednak szeroka i łatwa do zastąpienia arkuszem, Notionem lub istniejącym narzędziem dla artystów. Jest też bezpośrednia konkurencja: ArtistOS deklaruje obsługę prowizji/zamówień od zapytania do realizacji, z etapami, zaliczkami, terminami i wiadomościami; plan Starter jest bezpłatny i obejmuje m.in. zarządzanie zamówieniami. To podważa założenie, że sam CRM dla artysty będzie wystarczającym wyróżnikiem.

**Rekomendacja: PROCEED WITH CAUTION.** Nie budować jeszcze pełnej platformy. Najpierw sprawdzić, czy malarze tradycyjni mają szczególny, częsty problem z prowadzeniem zamówień, którego nie rozwiązuje już dostępne narzędzie. Pozycjonować ArtFlow jako **lekki organizer procesu realizacji fizycznego obrazu na zamówienie**, a nie ogólną platformę dla wszystkich artystów.

### Hipoteza wartości

> ArtFlow pomaga niezależnym malarzom prowadzącym kilka zamówień równocześnie pilnować uzgodnień, zaliczek, terminów i etapów pracy — bez przenoszenia całej komunikacji z klientami do nowego systemu.

## 2. Problem i jego weryfikacja

### Problem deklarowany

- Szczegóły zlecenia są rozproszone między kanałami kontaktu i prywatnymi notatkami.
- Trudno szybko sprawdzić ustalony zakres, cenę, termin i oczekiwania klienta.
- Brakuje prostego widoku aktywnych prac i ich postępu.

To opis problemu, nie dowód jego skali. Do potwierdzenia pozostają: jak często dochodzi do pomyłek, ile kosztują artystę i czy obecne sposoby pracy są na tyle uciążliwe, by zmienił je na płatne narzędzie.

### Zadanie klienta (JTBD)

„Kiedy przyjmuję kilka indywidualnych zamówień na obrazy, chcę szybko odnaleźć uzgodnienia i wiedzieć, co wymaga kolejnego działania, żebym dotrzymał terminu i nie musiał odtwarzać szczegółów z wielu rozmów”.

### Oznaki realnego popytu, których warto szukać

- Niedawny konkretny przypadek pomyłki, utraconego ustalenia, nieopłaconej zaliczki lub przekroczonego terminu.
- Powtarzalny obecny workaround (arkusz, tablica, osobny kalendarz, przypięte wiadomości), który artysta sam utrzymuje.
- Kilka równoległych aktywnych zamówień i regularne przyjmowanie nowych.
- Gotowość do przeniesienia prawdziwego zlecenia do prototypu oraz zapłacenia za rozwiązanie, nie tylko deklaracja „to brzmi przydatnie”.

## 3. Klient i segment początkowy

### Najbardziej obiecujący ICP — do sprawdzenia

Samodzielny malarz tradycyjny, który:

- przyjmuje płatne zamówienia regularnie, a nie sporadycznie;
- sam prowadzi kontakt, wycenę, realizację i przekazanie obrazu;
- obsługuje kilka zleceń równocześnie;
- używa komunikatorów i prostych narzędzi, ale nie ma jednego wiarygodnego rejestru ustaleń;
- ceni prostotę bardziej niż rozbudowaną ewidencję galerii, kolekcji czy sprzedaży prac gotowych.

Warto rozmawiać osobno z portrecistami, malarzami pejzaży oraz twórcami obrazów na prezent. Nie zakładać, że mają identyczne etapy akceptacji, terminy i sposób pobierania zaliczek.

### Segmenty na później

- Hobbystyczni artyści przyjmujący jedno zamówienie kilka razy w roku — prawdopodobnie zbyt mały koszt problemu.
- Galerie i pracownie z zespołem — mogą wymagać wielu użytkowników, uprawnień, sprzedaży i ewidencji dzieł.
- Ilustratorzy cyfrowi i twórcy innych usług kreatywnych — mogą mieć inne potrzeby, a rozszerzenie na nich rozmyje produkt.

Nie ma jeszcze wiarygodnych danych o liczebności segmentu ani jego skłonności do płacenia. Nie należy na tym etapie podawać TAM/SAM/SOM jako faktów.

## 4. Konkurencja i alternatywy

| Alternatywa | Co już rozwiązuje | Implikacja dla ArtFlow |
|---|---|---|
| Wiadomości, notatnik, arkusz, kalendarz | Niski koszt i brak migracji; użytkownik zna te narzędzia | ArtFlow musi oszczędzać czas lub ograniczać konkretne błędy, a nie tylko ładniej porządkować dane |
| Notion, Trello i ogólne CRM-y | Elastyczne tablice, rekordy, przypomnienia i załączniki | Mogą wystarczyć osobom, które lubią samodzielnie konfigurować workflow |
| **ArtistOS** — konkurent bezpośredni | Według oficjalnej strony: zarządzanie zamówieniami od zapytania do dostawy, etapy, zaliczki, terminy i wiadomości; bezpłatny plan zawiera zarządzanie zamówieniami | Najważniejszy konkurent do porównania w testach. Ogólne „CRM dla artystów” nie jest unikalnym pozycjonowaniem |
| **Artwork Archive** — alternatywa sąsiednia | Ewidencja prac i kolekcji, CRM, śledzenie sprzedaży, fakturowanie online; strona cenowa pokazuje plany dla artystów od 10 USD miesięcznie przy rozliczeniu miesięcznym | Konkurencja silniejsza w ewidencji portfolio i prowadzeniu biznesu artystycznego niż w samym przebiegu zamówienia na nowy obraz |

Źródła, sprawdzone 13 grudnia 2026:

- [ArtistOS — funkcje](https://artistosapp.com/features) i [cennik](https://artistosapp.com/pricing)
- [Artwork Archive — cennik i zakres planów](https://www.artworkarchive.com/pricing)

To przegląd publicznych ofert, nie pełne badanie konkurencji. Funkcje, ceny i dostępność mogą się zmieniać; trzeba je sprawdzić ponownie przed decyzją produktową.

### Możliwe wyróżnienie do przetestowania

Nie „wszystko dla każdego artysty”, lecz workflow dopasowany do **fizycznego obrazu wykonywanego na zamówienie**:

- parametry dzieła: technika, podłoże, wymiary, kolorystyka i zdjęcia referencyjne;
- uzgodniony zakres, cena, zaliczka, termin oraz informacja, co klient zaakceptował;
- etapy pracy i opcjonalne punkty akceptacji, np. szkic/kompozycja → postęp → gotowy obraz;
- proste przypomnienia o terminie i kolejnym działaniu.

To jest hipoteza wyróżnienia, nie potwierdzona przewaga. Trzeba ustalić, czy artyści rzeczywiście oczekują takich funkcji i czy ArtistOS nie obsługuje ich wystarczająco dobrze.

## 5. Produkt i zakres MVP

### Niejednoznaczność do rozstrzygnięcia

Opis sugeruje, że klient może kontaktować się z malarzem „przez stronę ArtFlow”, ale dalszy przebieg zakłada, że malarz sam zakłada zamówienie po rozmowie prowadzonej gdzie indziej. To dwa różne produkty:

1. prywatny organizer pracy artysty;
2. publiczny formularz przyjmowania zamówień lub portal klienta.

**Rekomendacja na start:** wybrać prywatny organizer. Nie zmuszać artysty ani jego klientów do zmiany kanałów komunikacji. Sprawdzić najpierw, czy samo uporządkowanie zlecenia po rozmowie rozwiązuje wystarczająco kosztowny problem. Formularz przyjmowania zamówień przetestować jako osobną hipotezę.

### Minimalny test produktu

Zacząć od prototypu lub wersji concierge obsługującej jeden pełny rekord zamówienia:

- klient i dane kontaktowe;
- opis uzgodnionego obrazu oraz zdjęcia referencyjne;
- cena, zaliczka i prosty status rozliczenia;
- termin, status realizacji, notatki i najbliższe działanie;
- widok aktywnych zamówień oraz możliwość oznaczenia ukończenia.

Etapy powinny być łatwe do zmiany przez artystę. Nie zakładać jednego procesu dla wszystkich technik i typów obrazów.

### Poza MVP

- integracje i synchronizacja wiadomości z Instagramem, Facebookiem czy e-mailem;
- marketplace łączący klientów z artystami;
- rozbudowana księgowość, fakturowanie i przetwarzanie płatności;
- automatyczne umowy i porady prawne;
- natywna aplikacja mobilna;
- generowanie obrazów lub funkcje AI;
- rozbudowany portal klienta, jeśli wywiady nie potwierdzą potrzeby.

Każda z tych funkcji zwiększa koszty, zakres danych albo obsługę klienta, zanim wiadomo, czy podstawowy organizer jest używany.

## 6. Model przychodów

Najprostsza do sprawdzenia jest subskrypcja za aktywne prowadzenie zamówień. Ryzyko: liczba zleceń może być sezonowa lub nieregularna, a bezpłatny plan bezpośredniego konkurenta podnosi poprzeczkę dla płatnego produktu.

Do przetestowania, a nie przyjęcia jako gotowy cennik:

- darmowy okres pilotażowy dla ograniczonej liczby artystów;
- ceny testowe np. 19, 39 i 59 PLN miesięcznie, przedstawione rozmówcom jako eksperyment cenowy;
- porównanie subskrypcji z płatnym planem rocznym dopiero po potwierdzeniu regularnego użycia.

Pytanie o cenę zadane w ankiecie słabo przewiduje zakup. Lepiej obserwować rzeczywistą płatność lub wiążące zamówienie na pilotaż. Przed wyceną trzeba policzyć koszt przechowywania zdjęć, płatności, pozyskania użytkownika i wsparcia.

## 7. Pozyskiwanie użytkowników

Na początku sprzedaż powinna być ręczna i skupiona na jednym segmencie:

1. Rekrutować malarzy przyjmujących zamówienia przez grupy i społeczności artystyczne oraz bezpośredni kontakt z twórcami.
2. Proponować krótką rozmowę o ostatnim zrealizowanym zamówieniu, nie ogólną prezentację wizji produktu.
3. Zaprosić kilku artystów do pilotażu i pomagać im przenieść rzeczywiste zlecenia.
4. Sprawdzać, czy narzędzie prowadzą regularnie oraz czy poleciliby je innemu artyście.

Nie zakładać, że publikowanie w mediach społecznościowych samo zapewni dystrybucję. Potwierdzić, gdzie wybrany segment faktycznie szuka narzędzi i czy można dotrzeć do niego bez płatnych reklam.

## 8. Plan walidacji i kryteria decyzji

Poniższe liczby to **proponowane progi eksperymentu**, a nie dane o rynku.

### Etap A — wywiady

Przeprowadzić 12–15 rozmów z malarzami, którzy niedawno realizowali płatne zamówienia. Pytać o ostatni konkretny przypadek:

- gdzie zapisywali ustalenia i co musieli później odszukiwać;
- ile zleceń prowadzili równocześnie;
- co poszło źle lub zajęło nieproporcjonalnie dużo czasu;
- jak obecnie pilnują zaliczek, terminów i akceptacji;
- czy próbowali już narzędzi takich jak ArtistOS, Notion lub arkusz i dlaczego zostały albo odpadły.

Nie pytać wyłącznie „czy używał(a)byś ArtFlow?”. Prośba o dostęp do prawdziwego procesu jest mocniejszym sygnałem niż komplement dla pomysłu.

### Etap B — pilotaż bez dużej inwestycji

- Użyć klikalnego prototypu lub ręcznie wspieranego rejestru zleceń.
- Wprowadzić do niego co najmniej po kilka rzeczywistych zamówień od uczestników.
- Przez 4 tygodnie mierzyć powroty do narzędzia, aktualizacje statusów, użycie przypomnień i problemy przy wdrożeniu.
- Poprosić o płatność za przedłużenie lub wiążącą deklarację zakupu, nie tylko opinię.

### Kryteria kontynuacji

Kontynuować do małego MVP, jeśli powtarzają się konkretne i niedawne przypadki problemu, artyści wracają do pilotażu bez ponaglania, a część z nich płaci mimo dostępnych zamienników.

Zmienić zakres lub pozycjonowanie, jeśli problem koncentruje się np. na zaliczkach, akceptacji etapów albo samym przyjmowaniu zapytań — zamiast na ogólnym zarządzaniu zamówieniami.

Zatrzymać projekt, jeśli zainteresowanie jest wyłącznie deklaratywne, większość rozmówców prowadzi zlecenia bez istotnych pomyłek albo istniejące narzędzia rozwiązują problem wystarczająco dobrze.

## 9. Główne ryzyka

### [RISKS]

- **Brak przewagi:** ArtistOS już komunikuje bardzo podobny przepływ i oferuje bezpłatny plan.
- **Za mała częstotliwość problemu:** część malarzy przyjmuje zbyt mało zamówień, by płacić za osobny system.
- **Koszt zmiany nawyków:** artysta może nie chcieć ręcznie przepisywać danych z wiadomości do kolejnej aplikacji.
- **Zbyt szeroki zakres:** formularze, komunikacja, płatności, umowy i galerie szybko zmienią prosty organizer w rozbudowaną platformę.
- **Trudna dystrybucja:** rozproszona grupa twórców może wymagać ręcznego pozyskania użytkowników i wsparcia.
- **Dane i zdjęcia:** referencje mogą przedstawiać klientów lub inne osoby. Należy od początku zaplanować kontrolę dostępu, bezpieczne przechowywanie, retencję i usuwanie plików oraz jasne wyjaśnienie, jak dane są używane.
- **Nieznana ekonomika:** nie znamy gotowości do płacenia, churnu, kosztu obsługi ani kosztu pozyskania; nie da się rzetelnie ocenić LTV/CAC.
- **Nieustalony rynek geograficzny:** polski interfejs nie przesądza, czy sprzedaż ma być tylko w Polsce. Wpływa to na języki, ceny, płatności i obsługę.

## 10. Konkluzja

Problem może być realny, ale obecna propozycja jest zbyt ogólna względem istniejących alternatyw. Najrozsądniejsza następna rzecz to **audyt konkurencji skoncentrowany na ArtistOS oraz wywiady z malarzami tradycyjnymi**, a następnie test prototypu bez integracji i dużej inwestycji.

Nie rozpoczynać pełnej budowy, dopóki nie będzie wiadomo:

1. który konkretny etap zamówienia generuje największy koszt lub błędy;
2. dla jakiego typu malarza i przy jakiej częstotliwości zamówień problem jest pilny;
3. dlaczego ten artysta miałby wybrać ArtFlow zamiast darmowego planu i własnego obecnego procesu;
4. za co dokładnie i ile jest gotów zapłacić.
