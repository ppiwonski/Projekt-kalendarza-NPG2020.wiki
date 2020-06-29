  Funkcja PrintNFromDate() prosi użytkownika o wpisanie daty, po czym informuje, ile wydarzeń od podanej daty jest zapisanych w kalendarzu. Następnie funkcja pyta użytkownika, ile kolejnych wydarzeń od tej daty chce wyświetlić. Na koniec funkcja wypisuje na ekran wybraną przez użytkownika liczbę kolejnych wydarzeń od wpisanej wcześniej daty.

 Funkcja jest zabezpieczona w razie próby wpisania niepoprawnych danych przez użytkownika.

  Wewnątrz funkcji zdefiniowano kilka funkcji pomocniczych – funkcję służącą do stworzenia listy  wszystkich zapisanych wydarzeń po danej dacie oraz funkcję sortującą listę wydarzeń według daty.

  Funkcja WriteTxt() zapisuje aktualną zawartość listy event[] zawierającej wydarzenia, do pliku tekstowego. Plik tekstowy znajduje się w tej samej lokalizacji, co plik .py wywołujący funkcję. Jeśli plik nie istnieje, tworzony jest nowy pusty plik tekstowy.

  Funkcja ReadTxt() odczytuje zawartość pliku tekstowego, a jeżeli nie istnieje, tworzy pusty plik tekstowy i wypisuje odpowiedni komunikat. Funkcja ta zabezpieczona jest na wypadek, gdyby użytkownik zmodyfikował ręcznie zawartość pliku tekstowego, uniemożliwiając odczyt zawartości - funkcja wyświetla odpowiedni komunikat i modyfikuje plik tekstowy usuwając jego nieczytelną część, tak, by plik był możliwy do odczytu.
