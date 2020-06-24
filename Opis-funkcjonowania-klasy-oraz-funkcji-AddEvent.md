  Klasa [Events](https://github.com/ppiwonski/Projekt-kalendarza-NPG2020/blob/master/Class.py), służy do przechowywania stworzonych przez użytkownika wydarzeń, składających się z nazwy wydarzenia, miejsca w którym się odbędzie oraz daty wydarzenia. 

  Do dodania wydarzenia służy funkcja [AddEvent](https://github.com/ppiwonski/Projekt-kalendarza-NPG2020/blob/master/AddEvent.py). W celu ustawienia daty wydarzenia korzystamy z modułu **datetime**, w celu zminimalizowania błędów przy wpisywaniu daty, tzn. uniknięcia błędnego formatu daty prosimy użytkownika o osobne wpisywanie roku, miesiąca i dnia.

Ponadto funkcja ta dodaje utworzony obiekt klasy do listy event. Rozwiązanie to pozwala na szybkie iterowania po utworzonych wydarzeniach.

Podczas iterowania po utworzonych obiektach i potrzebie "dostania się" do poszczególnego atrybutu należy używać nazw kwalifikowanych, np.:


    for el in event:
       el.name_event # dostęp do nazwy wydarzenia
       el.place_event #dostęp do miejsca wydarzenia
       el.date_event #dostęp do daty wydarzenia



  Funkcja [CountdownDays](https://github.com/ppiwonski/Projekt-kalendarza-NPG2020/blob/master/Class.py) pozwala na odliczanie dni do wybranego przez nas wydarzenia. Realizuje ona zaproponowaną przez nas dodatkową funkcjonalność programu.
  Dostęp do funkcji w programie jest możliwy, przez wykorzystanie listy event, np.:

    import Class
    for e in Class.event:
        print(e.CountdownDays())

Funkcja [CountDays](https://github.com/ppiwonski/Projekt-kalendarza-NPG2020/blob/master/Class.py) odpowiada za odliczenie dni od maksymalnej istniejącej daty, stosowana jest przy sortowaniu wydarzeń potrzebnych do wypisania.
