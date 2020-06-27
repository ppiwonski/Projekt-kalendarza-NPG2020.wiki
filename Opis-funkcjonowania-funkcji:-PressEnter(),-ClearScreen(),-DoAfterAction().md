Funkcja PressEnter() wyświetla komunikat „Aby kontynuować, naciśnij Enter” czekając, aż użytkownik zdecyduje się przejść dalej. Funkcja jest używana prawie zawsze wtedy, gdzie na ekranie wyświetlany jest komunikat.

Funkcja ClearScreen() zawiera komendę os.system(‘cls’) – czyści aktualną zawartość ekranu konsoli.

Funkcja DoAfterAction() zawiera ClearScreen() oraz WriteTxt(). W pliku main jest ona wykonywana automatycznie po wykonaniu dowolnej funkcjonalności (i kontynuowaniu przyciskiem Enter). Ma ona na celu aktualizowanie wydarzeń zapisanych w pliku tekstowym po każdej wykonanej operacji oraz wyczyszczenie ekranu konsoli.
