# ArtFlow — zakres MVP

**Status:** propozycja do walidacji z malarzami
**Cel:** sprawdzić, czy malarze tradycyjni będą regularnie używać i opłacać prosty organizer zamówień. To nie jest jeszcze specyfikacja techniczna ani zobowiązanie do zbudowania wszystkich opisanych modułów.

## 1. Ocena propozycji siedmiu modułów

Moduły obejmują logiczny obszar produktu, ale nie powinny być traktowane jako siedem równorzędnych części MVP. Rdzeniem wartości jest szybkie zapisanie zamówienia i sprawdzenie, co wymaga działania. Konto, klient, statusy, zdjęcia i terminy wspierają ten przepływ; rozbudowane zarządzanie i automatyzacje można dodać po obserwacji pilotażu.

| Proponowany moduł | Decyzja dla pilotażu | Zakres początkowy |
|---|---|---|
| Rejestracja i konto | **Musi być, ale możliwie prosto** | Prywatne konto artysty i logowanie; pilotaż może być dostępny na zaproszenie. Skorzystać z gotowego mechanizmu uwierzytelniania, zamiast budować własną obsługę haseł. |
| Dashboard | **Musi być, w wersji operacyjnej** | Aktywne zamówienia, najbliższe terminy, zaległe sprawy i szybkie dodanie zamówienia. Bez rozbudowanych wykresów. |
| Klienci | **Musi być, jako część przepływu zamówienia** | Utworzenie klienta przy dodawaniu zamówienia, lista, wyszukiwanie, karta klienta i historia jego zamówień. Nie wymaga osobnego, rozbudowanego CRM. |
| Zamówienia | **Rdzeń produktu** | Utwórz, edytuj, wyświetl i wyszukaj zamówienie; klient, parametry obrazu, cena, termin, notatka i załączone referencje. |
| Statusy | **Musi być, z jedną listą nazw** | Zmiana statusu i filtrowanie; status realizacji oddzielony od statusu płatności. |
| Zdjęcia i notatki | **Ważne, ale ograniczyć** | Notatki oraz bezpieczne załączniki referencyjne do zamówienia; bez rozbudowanej galerii i pełnego dziennika zmian. Sprawdzić w wywiadach, czy zdjęcia muszą znaleźć się już w pierwszym pilotażu. |
| Terminy i przypomnienia | **Musi być w lekkiej wersji** | Termin na karcie, oznaczenie zaległych prac i widok najbliższych terminów w aplikacji. Bez wysyłania e-maili i powiadomień push. |

## 2. Proponowany przepływ podstawowy

1. Artysta loguje się do prywatnego konta.
2. Dodaje zamówienie i wybiera istniejącego klienta albo tworzy nowego bez opuszczania formularza.
3. Zapisuje ustalenia dotyczące obrazu, cenę, termin i ewentualną zaliczkę.
4. Dodaje notatkę oraz zdjęcie referencyjne, jeśli są potrzebne.
5. Zmienia status w miarę pracy; dashboard wskazuje zamówienia wymagające uwagi.
6. Oznacza pracę jako przekazaną i zamyka zamówienie.

W pilotażu komunikacja nadal odbywa się w dotychczasowych kanałach. Artysta ręcznie zapisuje wynik ustaleń w ArtFlow. Formularz zamówienia dla klientów, portal klienta i integracje z komunikatorami są osobnymi hipotezami, nie częścią tego MVP.

## 3. Proponowane statusy

W przedstawionej propozycji nazwy w rodzaju „Oczekujące / Nowe” i „W realizacji / Aktywne” wyglądają na synonimy. Jedno zamówienie powinno mieć jeden status z jasno określonym znaczeniem. Proponowany początkowy przepływ:

1. **Oczekuje na rozpoczęcie** — zamówienie przyjęte do realizacji, ale praca jeszcze się nie rozpoczęła.
2. **W realizacji** — artysta wykonuje obraz.
3. **Do akceptacji** — klient ma zatwierdzić uzgodniony etap; status może być pomijany.
4. **Gotowe do przekazania** — praca ukończona, ale nie została jeszcze przekazana klientowi.
5. **Przekazane** — obraz oddany lub wysłany; zamówienie jest zamknięte.
6. **Anulowane** — zamówienie przerwane; przyczyna może być opcjonalną notatką.

Status **płatności** powinien być osobnym polem (np. nieopłacone / częściowo opłacone / opłacone), a nie ukrytym warunkiem statusu realizacji. Zamówienie może być przekazane, ale nadal nierozliczone. Na start wystarczy kwota uzgodniona, kwota zaliczki i ręcznie aktualizowany status — bez operatora płatności.

Nazwy i przejścia należy potwierdzić z artystami. Nie każdy malarz używa zaliczek ani wysyła etap do akceptacji.

## 4. Minimalne dane

### Klient

- imię lub nazwa klienta;
- e-mail lub telefon — wystarczy co najmniej jeden kanał kontaktu;
- notatka opcjonalna;
- data utworzenia i powiązane zamówienia.

Nie zbierać dodatkowych danych kontaktowych „na zapas”. Usunięcie klienta powiązanego z historią zamówień wymaga decyzji produktowej: proponowane zachowanie to archiwizacja/anonymizacja zamiast automatycznego usuwania historii.

### Zamówienie

- tytuł;
- klient;
- opis i tematyka;
- technika, wymiary i podłoże — pola opcjonalne, by nie blokować szybkiego zapisu;
- uzgodniona cena i waluta;
- kwota zaliczki oraz ręczny status płatności;
- data przyjęcia i termin realizacji;
- status realizacji;
- notatki;
- zdjęcia referencyjne (jeśli pilotaż potwierdzi ich potrzebę).

„Data przyjęcia” nie powinna jednocześnie oznaczać terminu rozpoczęcia pracy. Warto ustalić definicję każdego pola i nie wymagać daty rozpoczęcia, jeśli artyści jej nie używają.

## 5. Dashboard: proste reguły zamiast niejednoznacznych liczników

Proponowany widok początkowy:

- **Aktywne** — zamówienia, których status nie jest „Przekazane” ani „Anulowane”.
- **Oczekujące na rozpoczęcie** — tylko zamówienia w tym konkretnym statusie.
- **Do uwagi** — zamówienia z terminem w ciągu najbliższych 7 dni albo po terminie, o ile nie są zamknięte/anulowane.
- **Ostatnie** — ostatnio utworzone lub zmienione zamówienia z klientem, tytułem i statusem.
- **Szybkie dodanie** — jedno główne działanie: nowe zamówienie; klient może być dodany w tym samym formularzu.

„Ukończone” i „przekazane” nie powinny być dwiema nazwami tej samej liczby. Obraz może być gotowy, ale jeszcze nieodebrany przez klienta.

## 6. Granice MVP

### Włączyć do pilotażu

- konto jednego artysty na przestrzeń danych;
- prywatne, izolowane dane klientów i zamówień;
- dodawanie i edycję klienta oraz zamówienia;
- podstawową listę, wyszukiwanie i filtrowanie zamówień po statusie;
- dashboard terminów i aktywnych prac;
- podstawowe notatki;
- zdjęcia referencyjne, jeżeli rozmowy potwierdzą ich kluczową rolę;
- ręcznie aktualizowany status płatności.

### Odłożyć

- rejestrację publiczną, zespoły i role użytkowników;
- odzyskiwanie skomplikowanych procesów przez własną obsługę haseł (wykorzystać gotowe auth);
- integracje z Instagramem, Facebookiem, Messengerem i e-mailem;
- automatyczne przypomnienia e-mail/SMS/push;
- publiczny formularz, portal klienta i akceptowanie pracy online;
- faktury, księgowość, płatności online i automatyczne rozliczenia;
- zaawansowany CRM, raporty i eksporty;
- rozbudowany dziennik audytowy.

Pilotaż należy jednak realnie opłacić, jeśli testuje gotowość do płacenia. Można obsłużyć płatność ręcznie lub linkiem płatniczym; integracja billingowa nie musi powstać przed walidacją.

## 7. Bezpieczeństwo i prywatność — wymagania bazowe

ArtFlow przechowuje dane kontaktowe i potencjalnie prywatne zdjęcia referencyjne. Minimalne wymagania nie są funkcjami „na później”:

- serwer musi sprawdzać, czy użytkownik ma dostęp do danego klienta, zamówienia i pliku — samo ukrycie elementu w interfejsie nie wystarcza;
- pliki muszą być prywatne i dostępne wyłącznie uprawnionemu artyście;
- trzeba określić limity i obsługiwane formaty plików;
- użytkownik powinien móc usunąć załącznik oraz zamknąć konto i usunąć lub wyeksportować swoje dane;
- należy jasno opisać przechowywanie i wykorzystanie zdjęć; nie używać ich do trenowania modeli bez odrębnej, świadomej zgody.

Przed publicznym uruchomieniem należy zweryfikować obowiązki prawne dla wybranego rynku i modelu przetwarzania danych.

## 8. Kryteria walidacji MVP

Proponowane progi są kryteriami eksperymentu, nie danymi rynkowymi:

- 5 artystów prowadzi w pilotażu rzeczywiste zamówienia przez 4 tygodnie;
- każdy uczestnik potrafi utworzyć zamówienie bez pomocy po krótkim onboardingu;
- uczestnicy wracają, aktualizują statusy lub terminy i nie prowadzą równoległego „źródła prawdy” w arkuszu;
- przynajmniej część uczestników płaci za dalsze używanie po pilotażu;
- zbieramy konkretne powody, dla których uczestnicy nadal używają lub porzucają produkt.

Mierzyć: czas od logowania do pierwszego zapisanego zamówienia, liczbę aktywnych zamówień na artystę, powroty w kolejnych tygodniach, użycie widoku terminów, liczbę problemów przy dodawaniu danych oraz konwersję pilotażu na płatne używanie. Nie optymalizować jeszcze wskaźników wzrostu ani rozbudowanych statystyk.

## 9. Decyzja

Siedem modułów opisuje sensowną wizję produktu, ale razem stanowią więcej niż minimalny test. Pierwszą wersję należy organizować wokół jednego zadania: **wprowadzić prawdziwe zamówienie i bez wysiłku kontrolować jego status oraz termin**. Konto i izolacja danych są warunkiem bezpiecznego pilotażu; dashboard, klienci, notatki i podstawowe przypomnienia mają wspierać to zadanie, nie rozrastać się w osobne produkty.

Przed implementacją trzeba potwierdzić w rozmowach, czy zdjęcia referencyjne, zaliczki oraz akceptacja etapów są częstym i istotnym elementem pracy badanej grupy. Jeśli nie, odłożyć odpowiadające im pola lub funkcje.
