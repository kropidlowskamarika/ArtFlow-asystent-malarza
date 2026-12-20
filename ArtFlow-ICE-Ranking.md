# ICE Ranking – ArtFlow: asystent malarza

## Cel analizy

ICE Ranking służy do wstępnej oceny pomysłu ArtFlow pod kątem trzech kryteriów:

- **Impact (wpływ)** – potencjalna wartość rozwiązania dla grupy docelowej.
- **Confidence (pewność)** – poziom pewności, że przyjęte założenia i przewidywane korzyści są trafne.
- **Ease (łatwość realizacji)** – szacunkowa łatwość wdrożenia rozwiązania, szczególnie w formie MVP.

W analizie przyjęto skalę od 1 do 10, gdzie 10 oznacza najwyższą ocenę. Wynik obliczany jest według wzoru:

**ICE = Impact × Confidence × Ease / 10**

Maksymalny wynik wynosi 100 punktów.

## Charakterystyka pomysłu

ArtFlow to aplikacja internetowa przeznaczona dla malarzy tworzących obrazy na indywidualne zamówienie. Jej głównym zadaniem jest uporządkowanie procesu obsługi zamówień – od pierwszego kontaktu z klientem, przez ustalenie szczegółów i wycenę, aż po realizację oraz przekazanie gotowego obrazu.

Aplikacja może umożliwiać między innymi:

- prowadzenie bazy klientów;
- zapisywanie informacji o zamówieniach;
- przechowywanie ustaleń, wycen i materiałów referencyjnych;
- śledzenie statusu oraz postępów realizacji;
- porządkowanie informacji dotyczących poszczególnych zleceń.

ArtFlow ma wspierać organizację pracy malarza, a nie zastępować bezpośrednią komunikację z klientem ani służyć do automatycznego generowania obrazów. Funkcje wykorzystujące AI mogą stanowić dodatkowe wsparcie, ale nie powinny być podstawą działania aplikacji.

## Ocena ICE

| Kryterium | Ocena | Uzasadnienie |
|---|---:|---|
| Impact (wpływ) | 8/10 | ArtFlow może wspierać cały cykl obsługi zamówienia i pomagać w uporządkowaniu informacji, które malarz obecnie może przechowywać w różnych miejscach, np. w wiadomościach, notatkach lub arkuszach. Narzędzie wyspecjalizowane dla malarzy może być lepiej dopasowane do ich sposobu pracy niż ogólne aplikacje do zarządzania zadaniami. Jednocześnie grupa docelowa jest stosunkowo wąska, ponieważ rozwiązanie kierowane jest przede wszystkim do osób przyjmujących indywidualne zamówienia. |
| Confidence (pewność) | 7/10 | Założenie, że malarze potrzebują wygodniejszego sposobu organizowania zamówień, jest logiczne i spójne z funkcjonalnościami projektu. Nie zostało jednak jeszcze potwierdzone badaniami z udziałem potencjalnych użytkowników. Ocena odzwierciedla więc wstępną ocenę ekspercką, a nie potwierdzony popyt rynkowy. |
| Ease (łatwość realizacji) | 9/10 | Podstawowa wersja aplikacji może mieć ograniczony zakres: bazę klientów, rejestr zamówień i statusy realizacji. Takie funkcjonalności można opracować z wykorzystaniem popularnych technologii webowych, bez konieczności tworzenia zaawansowanych algorytmów czy rozbudowanych integracji. Należy jednak uwzględnić m.in. uwierzytelnianie, bezpieczeństwo danych, obsługę plików i testowanie aplikacji. |

### Obliczenie wyniku

ICE = 8 × 7 × 9 / 10

**ICE = 50,4/100**

Przy przyjętych progach interpretacyjnych:

- **High:** 60–100 punktów
- **Medium:** 30–59 punktów
- **Low:** poniżej 30 punktów

Wynik **50,4/100 oznacza średni potencjał (Medium)**.

## Interpretacja wyniku

ArtFlow uzyskuje stosunkowo wysoką ocenę łatwości realizacji, ponieważ jego podstawowe funkcje można wdrożyć w ograniczonym MVP. Potencjalny wpływ również oceniono wysoko: aplikacja może rozwiązywać konkretny problem organizacyjny osób realizujących indywidualne zamówienia malarskie.

Największą niepewnością pozostaje jednak rzeczywiste zapotrzebowanie na takie narzędzie. Nie wiadomo jeszcze, ilu malarzy doświadcza tego problemu, jak obecnie organizują swoją pracę ani czy byliby skłonni korzystać z osobnej aplikacji. Z tego powodu poziom Confidence nie powinien być sztucznie zawyżany.

Wynik wskazuje, że pomysł warto dalej rozwijać, ale przed rozbudową funkcjonalności należy zweryfikować jego przydatność wśród potencjalnych użytkowników.

## Co może poprawić wynik ICE?

Najbardziej wartościowym działaniem będzie zwiększenie poziomu pewności (Confidence) poprzez zebranie danych od malarzy. Można to zrobić poprzez:

1. **Wywiady z potencjalnymi użytkownikami** – rozmowy z malarzami przyjmującymi indywidualne zamówienia, dotyczące sposobu organizowania klientów, ustaleń i postępów prac.
2. **Analizę obecnych rozwiązań** – sprawdzenie, czy malarze korzystają z arkuszy kalkulacyjnych, notatek, kalendarzy lub ogólnych aplikacji do zarządzania zadaniami.
3. **Test prototypu** – przygotowanie prostego projektu interfejsu i sprawdzenie, czy użytkownicy uznają go za intuicyjny i przydatny.
4. **Weryfikację zainteresowania MVP** – zaproszenie niewielkiej grupy malarzy do przetestowania podstawowej wersji aplikacji i zebranie opinii na temat jej użyteczności.

Przykładowo, gdyby po przeprowadzeniu walidacji można było uzasadnić podniesienie Confidence do 9/10, wynik wyniósłby:

ICE = 8 × 9 × 9 / 10 = **64,8/100 (High)**

Jest to jednak wyłącznie scenariusz przykładowy. Nie należy traktować go jako aktualnego wyniku, dopóki nie zostanie poparty wynikami rozmów, testów lub innymi danymi.

## Wniosek

Wstępny wynik ICE dla ArtFlow wynosi **50,4/100**, co oznacza średni potencjał projektu. Pomysł ma mocne strony w postaci jasno określonej grupy docelowej, konkretnego problemu organizacyjnego oraz możliwości stworzenia stosunkowo prostego MVP. Najważniejszym kolejnym krokiem powinno być sprawdzenie, czy malarze tworzący obrazy na indywidualne zamówienie rzeczywiście potrzebują takiego rozwiązania i czy chcieliby z niego korzystać. Dopiero wyniki tej walidacji pozwolą wiarygodnie podnieść ocenę Confidence i ponownie obliczyć ICE.

---

*Uwaga metodologiczna: oceny ICE są wstępnymi szacunkami, a nie obiektywnym pomiarem. Przyjęte progi High/Medium/Low służą do interpretacji wyniku w ramach tej analizy i mogą zostać dostosowane do wymagań projektu.*
