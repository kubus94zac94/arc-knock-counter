# Licznik knocków na stream – ARC Raiders

Darmowy program dla streamerów. Sam czyta ekran podsumowania rundy, liczy knocki i pokazuje je na pasku w OBS.
Nie dotyka gry: robi tylko zrzuty ekranu, tak jak OBS.

![Style paska](style.png)

## Instalacja
1. Pobierz **INSTALATOR.exe** z [najnowszego wydania](../../releases/latest) i uruchom go.
2. Windows może ostrzec, bo program nie ma płatnego podpisu cyfrowego: „Więcej informacji” → „Uruchom mimo to”.
3. W OBS: **Narzędzia → Skrypty → „+”** → wybierz `arc_knock_counter.lua` z folderu programu → „Dodaj pasek do bieżącej sceny”.

Potrzebny jest Windows 10 lub 11 i gra po polsku albo po angielsku.

## Co potrafi
- knocki, gry, W/L, K/D, średnia, rekord, seria ekstrakcji
- własne elementy: profit / loss, liczniki, cele, teksty i grafiki, wszystkie nazwy do zmiany
- 6 stylów, 18 kolorów i animacje po rundzie
- historia streamów i karta podsumowania (można wyłączyć)
- aktualizacje z panelu; ustawienia i statystyki zostają

![Karta podsumowania](karta.png)

## Prywatność
Statystyki i ustawienia zostają na Twoim komputerze. Program łączy się z GitHubem tylko po to, żeby sprawdzić i pobrać nową wersję. Sprawdzanie można wyłączyć w Ustawieniach. Pasek i panel pobierają też czcionki z Google Fonts.

Program nieoficjalny, niepowiązany z Embark Studios. Zasady używania: [LICENCJA.txt](LICENCJA.txt).
