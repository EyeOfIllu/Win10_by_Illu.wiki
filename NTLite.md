# Objasnienia
Polecam nie przestawiac Display the lock screen na wylaczone, a uzyc sposobu w tym pliku: Remove lock screen and login screen.txt

ShellExperienceHost to maly panel z Microsoft Whiteboard i Wycinek pelnoekranowy (Windows + W)

Jesli chcesz uzywac opcji Automatyzacja i w instalatorze jest wiecej niz jeden system do instalacji to musisz przerobic plik autounattend.xml to poprawnego dzialania. Wydobadz autounattend.xml z pliku ISO. Usus linie od `<ImageInstall> do </ImageInstall>`, a nastepnie wklej przerobiony plik ponownie do ISO. Mozna uzyc programu PowerISO.

Pomiń ekran powitalny (SkipMachineOOBE) i Skip Welcome Center (SkipUserOOBE). Tych dwoch opcji nie powinno sie ustawiac a nawet powinno sie je usuanac w Automatyzacji. Wylaczenie tych opcji powoduje problemy. Po instalacji systemu zamiast pulpitu uzytkownika mozna ujrzec ekran logowania. W pliku autounattend.xml:`
					<SkipMachineOOBE>true</SkipMachineOOBE>
					<SkipUserOOBE>true</SkipUserOOBE>`


Jak dodac zmodyfikowany hosts do windowsa w NTLite? Zamontowano obraz Windows, nastepnie prawym na zamontowana wersje i Przegladaj pliki obrazu, a nastepnie ok. Przejdz do plik hosts w folderze Windows>System32>drivers>etc. Wklei plik do folderu i zasta go. Plik hosts nie kopiuje sie na pozostale edycje dlatego trzeba zrobic zapisz obraz, a nastepnie zamontowac obraz kolejnej wersji i postap tak samo..

Instalacja biblioteki .Net Framework 4.8 nie jest wymagana. W Windowsie 10 od aktualizacji z maja 2019 ta biblioteka jest wdrozona w system.
Nie usuwac aplikacji Windows Defender (SecHealthUI) z Komponenty ze wzgledu na trwale usuniecie Windows Defendera z systemu
`
<ProtectYourPC>3</ProtectYourPC> 
`
Wylacza pytania podczas instalacji dotyczace personalizacji reklam, wysylania danym telemetrycznych do Microsoftu. Zrodlo: https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-oobe-protectyourpc 

Usunac ikone poczty z paska. Rozwiazanie: Usunac poczte. 
Usuniecie ikon Microsoft Store i poczty z paska statusu
![unnamed](https://user-images.githubusercontent.com/52331017/189496741-a224f79c-dc88-4836-9857-6a8df08d7b39.png)
Chyba nie ma tej funkcji 

Mozna dodawanie wpisow do pliku hosts zrealizowac przy pomocy batcha wpisanego na przyklad do pliku Dodatki po instalacyjne.bat ktory odpala sie przy pomocy wpisu w autounattend.xml: FirstLogonCommands>SynchronousCommand>CommandLine>Dodatki poinstalacyjne.bat.

Opcja: Nie zachowuj informacji ... oznacza chyba ze plik xml nie bedzie zapisywany w pliku iso.
