# Autorzy:
Michał Pluta

# Gry:
* Sokoban
* BoulderDash

# Wizja
Celem projektu jest stworzenie dwóch komponentów posiadających wspólny interfejs udostępniający komunikację przez stronę webową użytkownika ze znalezioną już wcześniej zaimplementowaną grą webową.

Pierwszy z komponentów będzie obsługiwał komunikację z grą Sokoban https://github.com/paskhaver/sokoban gdzie użytkownik za pomocą udostępnionego graficznego interfejsu będzie mógł kontrować ruchy osoby oraz zrestartować poziom. Gra natomiast będzie zwracać output w formie informacji czy dany poziom został ukończony czy też nie. Informacja ta będzie decydować o punktacji użytkownika, która zostanie wysłana do serwera. 

Drugi z komponentów będzie obsługiwał komunikację z grą Boulderdash https://github.com/jakesgordon/javascript-boulderdash, gdzie użytkownik analogicznie jak dla pierwszego komponentu będzie mógł kontrolować ruchy oraz zrestartować poziom. Gra będzie zwracać również analogiczny output.

Każdy z komponentów będzie miał możliwość doboru poziomu w zależności od wieku użytkownika od prostszych do trudniejszych.

