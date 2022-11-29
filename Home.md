# Witaj na Wikipedii dotyczacej projektu Win10 by Illu!
[//]: <> (Dluzszy opis projektu)
Chcę stworzyć systemy jak najbardziej zoptymalizowane, zautomatyzowane i chroniące prywatności przy jak najmniejszej stracie funkcjonalności, skierowany do typowych użytkowników komputerów z systemem od firmy Microsoft.

# Objasnienia
### Instalacja
W przypadku moich systemow operacyjnych jest mozliwosc instalacji zarowno w trybie UEFI jak i Legacy. Jednak zalecam uzywania trybu UEFI na nowszym sprzecie, aby przyspieszyc uruchamianie systemu. 

### Nazewnictwo
Kazdy tworzony plik ISO ma swoja nazwe, a takze kazdy obraz ma swoja nazwe tworzona na podstawie takiej reguly:

Win10 $1 $2 by Illu

Gdzie $1 to numer wersji systemu w formacie skróconej do 4 znakow. Na przyklad: 21H2, 1909, 1709.
$2 to oznaczenie dotyczace typu systemu, czyli obslugiwanej ilosci bitów. Na przyklad: 64, 32.
Format nazw obrazow w plikach ISO (UDF) nie pozwala na uzycie wiekszej liczby niz 26 znakow, a takze nie pozwala uzywac spacji, wiec nazwa nie bedzie posiadala spacji a znak podkreślenia ("_").

# Brakujace funkcje
### Brak funkcji Napraw komputer podczas instalacji
Musialem podjac decyzje czy pozostawic funkcje Napraw komputer podczas instalacji i zdecydowalem, ze nie bedzie ona widoczna. Mozna ją jednak przywrocic, ale nie w samym instalatorze. Jest kilka mozliwosci:
1. Na juz zainstalowanym systemie operacyjnym mozna utworzyc obraz w formacie ISO, ktory bedzie mial identyczne funkcje co Napraw komputer podczas procesu instalacji. Nalezy wtedy przejsc do Kopia zapasowa i odzyskiwanie, a nastepnie wybrac Utworz dysk naprawy systemu. Kreator jest w stanie stworzyc bootowalny system odzyskiwania tylko i wylacznie na plycie CD/DVD, aby dalo sie wyeksportowac do formatu ISO nalezy zainstalowac na przyklad program Phantom Burner od Phantombility, Inc. W nim mozna wtedy stworzyc pustą wirtualna plyte i nagrac na nia wszystkie potrzebne plik. Tak stworzoną plyte nalezy zapisac i gotowe. 
2. Jest mozliwosc pobrania gotowego obrazu ISO stworzonego tak samo jak opisalem w kroku pierwszym. Taki obraz ma dopisek: "RepairPC". Link w sekcji Pobieranie. 
### Czemu nie moge zalogowac sie do konta Microsoft podczas instalacji?
Nie przewiduje odblokowanie mozliwosci zalogowania sie do konta Microsoft ze wzgledu na zbyt male zainteresowanie ta funkcja. 