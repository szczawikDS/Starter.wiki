Dyrektywy to wpisy w głównym pliku scenerii rozszerzające integrację scenerii z programem.

### Dyrektywy scenerii
Należy je umieścić przed słowem kluczowym **FirstInit**.
* `//$n` Wyświetlany tytuł scenerii.
* `//$d` Opis scenerii.
* `//$f` Nazwa załącznika.
* `//$i` 
* `//$l` identyfikator grupujący scenariusze do struktury drzewa.
* `//$a` oznaczenie scenariusza archiwalnego, niespełniającego bieżących standardów.

### Dyrektywy trainset
Należy je umieścić wewnątrz definicji **trainset**.
* `//$o` opis sceneriusza wybranego składu do wyświetlenia w programie.
* `//$o -` opis wybranego składu AI do wyświetlenia w programie. Skład ukryty, wyświetlany tylko jeśli zaznaczone **Pokazuj pociągi AI**.
* `//$r` nazwa pliku rozkładu `scenery/*.txt`
* `//$il` nazwa dedykowanego logo ładowania dla wybranego scenariusza z folderu `textures/logo`.
* `//$it` nazwa dedykowanej miniaturki wraz z rozszerzeniem dla wybranego scenariusza wyświetlanej w Starterze z folderu `scenery/images`.
* `//$decor` skład dekoracyjny, nie biorący udziału w realizacji scenariusza.