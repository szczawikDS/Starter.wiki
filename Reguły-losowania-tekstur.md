Starter umożliwia losowanie pojazdów występujących na scenerii. Aby losowanie nie zmieniało istotnych parametrów (np. zmiana lokomotywy pasażerskiej na manewrową) losowanie jest oparte o reguły zapisane w pliku _starter/reguly.txt_ .<br>

Reguły definiują grupy pojazdów o zbliżonych parametrach. Pojazdy są rozpoznawane poprzez nazwę miniatury.

Przykład pliku składającego się z dwóch linii (dwóch reguł grupujących):<br>
`ep09,ep05`<br>
`181,182,et21`<br>
Reguła pierwsza oznacza, że każda lokomotywa EP09 może zostać zamieniona na EP05 i na odwrót. Reguła druga definiuje 3 typy pojazdów które mogą być stosowane zamiennie.<br>

Jeśli pliki _textures.txt_ zawierają wpisy sprzęgające możemy tworzyć reguły dla pojazdów wieloczłonowych, np. EZT- także o różnej ilości członów. W takim przypadku w regule podajemy tylko mini pierwszego członu- pozostałe człony zostaną zmienione automatycznie.<br>
`en57-ra,en57akl-ra,en71-ra`

Oprócz filtra reguł sprawdzany jest także typ pojazdu, operator pojazdu a także jego okres występowania. Losowanie pojazdu jest prowadzone wśród pojazdów spełniających wszystkie filtry.

Po losowaniu wszystkie pojazdy mają automatycznie ustawiane sprzęgi na najwyższy dopuszczalny.