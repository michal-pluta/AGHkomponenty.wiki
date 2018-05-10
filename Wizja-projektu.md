# Autorzy:
Michał Pluta

# Gry:
* Sokoban
* BoulderDash

# Wizja
Celem projektu jest stworzenie dwóch komponentów posiadających wspólny interfejs udostępniający komunikację przez stronę webową użytkownika ze znalezioną już wcześniej zaimplementowaną grą webową.

Pierwszy z komponentów będzie obsługiwał komunikację z grą Sokoban https://github.com/paskhaver/sokoban gdzie użytkownik za pomocą udostępnionego graficznego interfejsu będzie mógł kontrować ruchy osoby oraz zrestartować poziom. Gra natomiast będzie zwracać output w formie informacji czy dany poziom został ukończony czy też nie. Informacja ta będzie decydować o punktacji użytkownika, która zostanie wysłana do serwera. 
Poziom trudności gry będzie uzależniony od wieku osoby:
* [0-10] - proste przesunięcią bloków najprawdopodobniej w prostej lini bez skomplikowanych łamigłówek
* [11-16] - poziomy których średnie rozwiązanie sprowadza się do około 30 sekund przez osobę dorosłą.
* [16+] - poziomy których rozwiązanie trwa 1 minutę lub więcej.


Drugi z komponentów będzie obsługiwał komunikację z grą Boulderdash https://github.com/jakesgordon/javascript-boulderdash, gdzie użytkownik analogicznie jak dla pierwszego komponentu będzie mógł kontrolować ruchy oraz zrestartować poziom. Gra będzie zwracać również analogiczny output.
* [0-10] - proste przesunięcią bloków najprawdopodobniej w prostej lini bez skomplikowanych łamigłówek
* [11-16] - poziomy których średnie rozwiązanie sprowadza się do około 30 sekund przez osobę dorosłą.
* [16+] - poziomy których rozwiązanie trwa 1 minutę lub więcej.
