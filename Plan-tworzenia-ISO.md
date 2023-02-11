1. Wybierz ISO, ktore bedzie edytowane. 
2. Wypakuj pliki z niego
3. Otworz dokument [ISO by Illu Changelog](https://github.com/EyeOfIllu/Win10_by_Illu/releases) i spisuj wszystkie zmiany
4. Wprowadz do niego odpowiednie pliki. Dla moich modyfikacji jest to folder `$OEM$\$1\Mods for 10 by Illu i $OEM$\$1\Install Guest Additions.bat`. Mozna takze wprowadzic plik autounattend.xml z poprzedniej modyfikacji, bo nie bedzie sie pewnie roznil.
5. Wprowadz caly folder do NTLite
6. Zamontuj system ktory chcesz edytowac
7. Przejsc do wypakowywanych plikow systemu ktory wybrales i wklej tam plik hosts. Zamknij wszystkie otwarte foldery dotyczace tej lokalizacji.
8. Wczytaj plik xml wprowadzonych wczesniej zmian aby nie wprowadzac ich ponownie 
9. Wprowadz odpowiednie zmiany w obrazie
10. Sprawdz czy w Po-instalacji widnieje wpis: call `"C:\Mods for 10 by Illu\Podstawowe biblioteki\Visual C++ Runtimes AIO 2020.exe"`
11. Zapisz zmiany w obrazie. Pamietaj o naniesieniu odpowiednich zaznaczen w Zastosuj aby zmiany obowiazywaly takze w innych wersjach systemu. 
12. Jesli byly modyfikowane pliki w punkcie 5 to zastosuj taki same zmiany na pozostalych wersjach systemu. Jesli potrzebujesz naniesc takie zmiany to nie musisz zapisywac obrazu ISO a mozesz to zrobic pozniej aby oszczedzil nawet 30 minut, albo jeszcze szybciej. Wystarczy poczekaj na pojawienie sie komunikatu o tym ze w wersji free bedzie sie zatrzymywal podczas modyfikacji kolejnej wersji i w tym momencie jest wypakowana juz ta wersja i mozna wprowadzic w niej zmiany w plikach. 
13. Sprawdz czy zmiany na pewno zadzialaly.
14. Wygeneruj hash SHA-256, na przyklad za pomoca: HashMyFiles.exe od firmy NirSoft