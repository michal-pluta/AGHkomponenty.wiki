# Autorzy:
Michał Pluta

# Gry:
* Sokoban
* BoulderDash

# Wizja
Celem projektu jest stworzenie dwóch komponentów posiadających wspólny interfejs udostępniający komunikację przez stronę webową użytkownika ze znalezioną już wcześniej zaimplementowaną grą webową.

Pierwszy z komponentów będzie obsługiwał komunikację z grą Sokoban https://github.com/borgar/jquery-sokoban gdzie użytkownik za pomocą udostępnionego graficznego interfejsu będzie mógł kontrować ruchy osoby oraz zrestartować poziom. Gra natomiast będzie zwracać output w formie informacji czy dany poziom został ukończony czy też nie. Informacja ta będzie decydować o punktacji użytkownika, która zostanie wysłana do serwera. 
Poziom trudności gry będzie uzależniony od wieku osoby:
* [0-10] - proste przesunięcią bloków najprawdopodobniej w prostej lini bez skomplikowanych łamigłówek
* [11-16] - poziomy których średnie rozwiązanie sprowadza się do około 30 sekund przez osobę dorosłą.
* [16+] - poziomy których rozwiązanie trwa 1 minutę lub więcej.


Drugi z komponentów będzie obsługiwał komunikację z grą Google Dino run https://github.com/wayou/t-rex-runner, gdzie użytkownik będzie mógł skakać lub kucać biegnącym dinozaurem aby uniknąć przeszkód. W zależności od wieku gra będzie miała inne wymagania punktowe, które użytkownik musi osiąganć, aby wygrać grę.
* [0-10] - przebiegnięcie dinozaurem dystansu wynoszącego 200
* [11-16] - przebiegnięcie dinozaurem dystansu wynoszącego 400
* [16+] - przebiegnięcie dinozaurem dystansu wynoszącego 700
