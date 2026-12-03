# 001 — Notatnik: lokalny zapis i przegląd notatek

## Cel
Umożliwić szybkie zapisywanie krótkich notatek lokalnie i powrót do nich później bez konieczności otwierania edytora tekstu, przy pełnym zachowaniu czytelności i możliwości ręcznej edycji pliku poza aplikacją.

## Dla kogo
Dla jednej osoby pracującej na jednym komputerze, piszącej po polsku kilka krótkich notatek w ciągu dnia.

## Co robi
1. Wyświetla pole na tytuł notatki, pole na treść oraz akcję zapisu.
2. Wyświetla listę zapisanych notatek, ustawiając najnowszą na górze.
3. Po zapisie dodaje nową notatkę na początek jednego pliku Markdown zgodnie z decyzją 0001 (nagłówek z datą i tytułem oraz treść pod spodem).
4. Po ponownym uruchomieniu odczytuje wszystkie wpisy z pliku z notatkami i wyświetla je na liście.
5. Po wybraniu notatki z listy prezentuje jej pełną treść.

## Czego nie robi
- Nie wyszukuje, nie filtruje ani nie taguje notatek.
- Nie pozwala edytować ani usuwać zapisanych notatek z poziomu programu (odbywa się to ręcznie w edytorze).
- Nie obsługuje wielu użytkowników, logowania, synchronizacji w chmurze ani wysyłania danych do sieci.

## Kryteria akceptacji
K1. Kiedy zapiszę notatkę z tytułem „Zakupy” i treścią „mleko”, to w pliku z notatkami pojawia się na górze wpis z nagłówkiem zawierającym datę i tytuł „Zakupy” oraz treścią „mleko” pod spodem. Sprawdzenie: otworzyć plik z notatkami w edytorze tekstu i sprawdzić układ wpisu.
K2. Kiedy zapiszę pięć kolejnych notatek, to w pliku z notatkami znajdują się wszystkie pięć wpisów bez utraty wcześniejszych, a najnowszy jest pierwszy od góry. Sprawdzenie: policzyć wpisy w pliku i sprawdzić ich kolejność.
K3. Kiedy zapiszę notatkę z tytułem „Żółć” i treścią „Zażółć gęślą jaźń”, to w pliku i na liście w programie polskie znaki wyświetlają się poprawnie bez zniekształceń. Sprawdzenie: otworzyć plik w edytorze UTF-8 oraz sprawdzić listę w aplikacji.
K4. Kiedy zamknę program i uruchomię go ponownie, to liczba notatek na liście zgadza się z liczbą wpisów w pliku. Sprawdzenie: porównać liczbę wpisów w pliku z liczbą pozycji na liście po ponownym uruchomieniu.
K5. Kiedy pole tytułu jest puste (lub zawiera same spacje), to zapis jest niemożliwy, a plik z notatkami pozostaje bez zmian. Sprawdzenie: spróbować zapisać notatkę bez tytułu i sprawdzić zawartość oraz czas modyfikacji pliku.
K6. Kiedy plik z notatkami nie istnieje przy starcie aplikacji, to program uruchamia się z pustą listą i tworzy ten plik przy pierwszym poprawnym zapisie. Sprawdzenie: usunąć plik z dysku, uruchomić program, a następnie zapisać jedną notatkę.
K7. Kiedy uruchamiam polecenie budowania projektu, to proces kończy się bez błędów. Sprawdzenie: uruchomić budowanie projektu i sprawdzić wynik polecenia.

## Do ustalenia
- [DO USTALENIA] Co ma zrobić program, jeśli plik z notatkami jest w chwili zapisu otwarty lub zablokowany przez inny program (w tym jaki komunikat po polsku ma pokazać)?
- [DO USTALENIA] Jak dokładnie nazywa się plik z notatkami oraz jaki jest dokładny wzór nagłówka z datą, godziną i tytułem (decyzja 0001)?
- [DO USTALENIA] Czy treść notatki może być pusta, gdy tytuł jest wypełniony?
- [DO USTALENIA] Jak ustalana jest kolejność „od najnowszej”, jeśli plik z notatkami był modyfikowany ręcznie poza aplikacją?
