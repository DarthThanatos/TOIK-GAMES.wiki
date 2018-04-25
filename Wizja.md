**1. Opis problemu**

Celem projektu jest zaimplementowanie system webowego do rozwiązywania zadań i problemów w czasie rzeczywistym. Celem naszego modułu jest implementacja 4 modułów dostarczających funkcjonalność wybranych gier logicznych/zręcznościowych. Zadaniem każdego modułu jest poznanie zasad gry, uruchomienie gry, umożliwienie rozgrywki i zwrócenie wyniku do serwera. Ważną wspólną operacją wstępną, przed załadowaniem modułów, jest wpisanie swojego imienia i wieku, aby na jego podstawie skonfigurować trudność rozgrywki. Istotne jest także podanie mechaniki/reguł/zasad gry w postaci czytelnej instrukcji umieszczonej w widocznym miejscu.

**2. Opis produktu i użytkownika**

Produktem są moduły implementujące mechanizm rozgrywki w różne gry logiczne.
Funkcjonalności modułów używać będą gracze, biorący udział w rozgrywce. Moduły będą współpracować z serwerem - odbieranie żądania rozpoczęcia rozgrywki i przekazanie końcowego wyniku. 

**3. Wymagania funkcjonalne**
* inicjowanie rozgrywki, w tym pobranie wieku gracza
* przekazanie informacji na jakich zasadach odbywa się rozgrywka i jak się w nią gra (wyświetlenie instrukcji)
* liczenie punktów
* kontrolowanie rozgrywki
* zakończenie rozgrywki po zwycięstwie lub przegranej gracza
* przekazanie wyników do serwera po zakończonej rozgrywce

**4. Wymagania niefunkcjonalne i inne wymagania dotyczące produktu**
* dostosowanie trudności do wieku gracza
* styl i motyw interfejsu zgodny z interfejsem serwera
* brak zależności w internecie w przypadku korzystania z gotowych komponentów graficznych/js dostępnych w sieci
* zastosowana technologia - prawdopodobnie JavaScript, Angular, Java
* czas rozgrywki powinien wynosić 1-5 minut

**5. Podział prac**

Krzysztof Burkat - saper, snake  
Robert Bielas - memo, sudoku

**6. Opis i zasady gier**

Saper - [przykład](http://minesweeperonline.com/)

Zasady rozgrywki: Gra polega na odkrywaniu na planszy poszczególnych pól w taki sposób, aby nie natrafić na minę. Na każdym z odkrytych pól napisana jest liczba min, które bezpośrednio stykają się z danym polem (od zera do ośmiu). Jeśli oznaczymy dane pole flagą, jest ono zabezpieczone przed odsłonięciem, dzięki czemu przez przypadek nie odsłonimy miny. Gracz wygrywa jeśli poprawnie odsłoni lub oznaczy wszystkie pola. W przypadku odsłonięcia pola z miną, gracz przegrywa. W obu sytuacjach (wygranej i przegranej) gra kończy się i końcowy rezultat jest zwracany do serwera. Wynik końcowy jest obliczany proporcjonalnie do ilości pól, które gracz odkrył lub poprawnie oznaczył jako mina. Przykładowo dla planszy 10x10, rozwiązanie całości skutkuje otrzymaniem 1 punktu. Rozwiązanie częściowe w ilości na przykład 50 pól skutkuje otrzymaniem 50/(10x10) = 0.5 punktu.  Wstępny poziom trudności dla danego przedziału wiekowego wygląda następująco:

Wiek <=9: plansza 9x5, 7 min  
Wiek [10, 12]: plansza 10x6, 10 min  
Wiek [13, 15]: plansza 11x7, 13 min  
Wiek [16, 18]: plansza 12x8, 16 min  
Wiek [19, 25]: plansza 13x9, 19 min  
Wiek >=26: plansza 14x10, 22 miny

\-----------------------------------------------------------------------------------------------------

Snake - [przykład](https://playsnake.org/)

Zasady rozgrywki: W grze gracz kontroluje węża, który porusza się po obramowanej planszy zbierając jedzenie, próbując nie uderzyć własną głową o ściany otaczające planszę gry, a także o część własnego ciała. Kiedy wąż zje kawałek jedzenia, jego ogon robi się coraz dłuższy, co utrudnia grę. Gracz kontroluje kierunek ruchu węża za pomocą klawiszy strzałek (góra, dół, lewo, prawo). Gracz nie może zatrzymać węża, gdy gra jest w toku. W przypadku zetknięcia węża ze ścianą lub własnym ciałem węża, gracz przegrywa. Wygrana następuje w przypadku osiągnięcia pewnej odgórnie ustalonej długości węża. Wynik końcowy jest przeliczany proporcjonalnie do osiągniętej długości węża. Przykładowo dla ustalonego limitu długości węża wynoszącego 30 kratek, osiągnięcie tej długości skutkuje otrzymaniem 1 punktu. Niepełna długość wynosząca przykładowo 15 kratek skutkuje otrzymaniem 15/30 = 0.5 punktu. Wielkość mapy będzie stała dla wszystkich poziomów, za to może się różnić prędkość węża. Być może dodatkową trudnością będą przeszkody na planszy.  Wstępny poziom trudności dla danego przedziału wiekowego wygląda następująco:

Wiek <=9: prędkość węża 2 kratki/s  
Wiek [10, 12]: prędkość węża 2.5 kratki/s  
Wiek [13, 15]: prędkość węża 3 kratek/s  
Wiek [16, 18]: prędkość węża 4 kratek/s  
Wiek [19, 25]: prędkość węża 5 kratek/s  
Wiek >=26: prędkość węża 6 kratek/s  

\-----------------------------------------------------------------------------------------------------

Memo - [przykład](http://www.webgamesonline.com/memory/)

Zasady rozgrywki: Dysponujemy talią M kart posiadających N różnych par symboli (M = 2N). System wybiera liczby k (reprezntującą ilość kolumn) i r (reprezentującą liczbę rzędów) takie, że M = kr (zasady wybrania tych liczb poniżej). System dobiera N symboli i dla każdego symbolu utożsamia z nim losowo dwie karty, które do tej pory jeszcze nie zostały utożsamione z żadnym symbolem. Każdą z M kart układamy w jednym z r rzędów, w każdym rzędzie znajduje się k kart ułożonych spodem do góry w sposób nie ujawniający symbolu znajdującego się na przodzie karty. Symbol ten można odkryć tylko klikając na danej karcie. Po tej fazie graczowi przez pewien okres czasu jest prezentowany układ kart, by mógł zapamiętać z niego jak najwięcej. Po tym czasie system zakrywa je z powrotem spodem do góry i zaczyna się właściwa gra. Aby wygrać, gracz musi dokonać PARZYSTEJ ilości wyboru kart M' >= M w następującej sekwencji: każdy nieparzysty w sekwencji wybór karty odkrywa jej symbol. Poprawnym następnym (już parzystym) wyborem jest taki, który odsłania kartę (gracz może wybrać jedynie którąś z do tej pory nieodkrytych kart) o symbolu identycznym jak wybraną w kroku bezpośrednio poprzedzającym. Niepoprawnym następnym wyborem jest to, które odsłania kartę o symbolu innym niż ten, który posiada karta odkryta w kroku bezpośrednio poprzedzającym. W przypadku poprawnego wybrania karty w kroku parzystym obie karty pozostają odkryte i od tej pory widać ich symbole już do końca danej rozgrywki - nie da się ich już ponownie wybrać w kolejnych krokach. W przypadku niepoprawnego wyboru w kroku parzystym zarówno ta karta jak i karta wybrana w kroku bezpośrednio poprzedzającym są zakrywane (uwaga - tylko te, reszta poprawnych wyborów kart jest wciąż odkryta jak napisano powyżej).  Zadaniem gracza jest odsłonić wszystkie N par znajujących się w talii. 

Poziom trudności zależy bezpośrednio od doboru liczb r i k (im większe tym trudniej), okresu początkowej fazy wglądu w układ kart (im krótszy tym trudniej) oraz stopnia skomplikowania graficznego symboli (im bardziej jednorodne/mniej rozróżnialne kolorystycznie i im podobniejsze kształtami, tym trudniejsze zapamiętywanie układu kart podczas początkowej fazy gdy wszystkie są odsłonięte). Propozycja doboru tych czynników w zależności od wieku jest następująca: 

Wiek <=10: plansza 6x4 => 12 par, 25 sekund na zapamiętanie, proste symbole par o ogromnej wariancji kształtów i kolorów

Wiek [11, 15]: plansza 6x5 => 15 par, 20 sekund na zapamiętanie, proste symbole par o ogromnej wariancji kształtów i tych samych kolorach

Wiek [16, 20]: plansza 10x4 => 20 par, 15 sekund na zapamiętanie, proste symbole par o średniej wariancji kształtów i tych samych kolorach

Wiek [21, 25]: plansza 10x5 => 25 par, 10 sekund na zapamiętanie,  symbole par o małej wariancji kształtów i tych samych kolorach

Wiek >=26: plansza 10x6 => 30 par, 5 sekund na zapamiętanie, symbole par o minimalnej wariancji kształtów i tych samych kolorach


Punkty liczymy wg wzoru: W = M/M', gdzie M to ilość kart w talii, a M' to ilość odsłonięć kart w rozgrywce. Wg tego wzoru 1 pkt dostaje się po bezbłędnym kliknięciu w karty. Wynik spada proporcjonalnie do ilości złych par: mianownik podwyższamy o ilość złych wyborów w parzystych krokach x2, bo żeby wybrać parę, potrzeba dwóch kliknięć. Proszę zwrócić uwagę, że do podliczenia wyniku nie bierzemy pod uwagę ilości czasu poświęconego na rozwiązanie memo. 

UWAGA - podane liczby mogą się zmienić, gdyż są podane dla ustalenia uwagi, a ich wartości są szczegółem implementacyjnym i będą dostosowywane doświadczalnie w trakcie implementacji. Niezmienny jest natomiast sam opis rozwiązania konfiguracji poziomu trudności w tym komponencie. 

\-----------------------------------------------------------------------------------------------------

Sudoku - [przykład](https://www.websudoku.com/)

Zasady rozgrywki:
Ustalmy liczbę N. Sudoku jest opartę o planszę N x N kwadratów większych, zbudowanych z NxN kwadratów mniejszych. Najczęściej N = 3, wtedy mamy do czynienia z "większym kwadratem" złożonych z 9 "mniejszych kwadratów" ("większych kwadratów" jest wtedy 3x3 = 9, zaś wszystkich mniejszych (3x3) x 3 x 3 = 81). W mniejsze kwadraty wpisujemy liczby od 1 do N^2 według następującej zasady: żadna z tych liczb nie może się powtórzyć ani w ramach jednej kolumny i wiersza "mniejszych kwadratów", ani w ramach "większego kwadratu" który jest zbudowany z "mniejszych kwadratów" (z tego wynika, że wiersze, kolumny i "większe kwadraty" składają się z jakiejś permutacji N^2 liczb wpisanych w "mniejsze kwadraty"). Kwadraty większe są ułożone w N wierszach złożonych z N kolumn, podobnie ma się z "mniejszymi" kwadratami, z których zbudowane są te "większe". 

Dla N = 3, aby sudoku dało się je rozwiązać w jednoznaczny sposób, należy wypełnić je co najmniej 17 cyframi - dla mniejszej ilości cyfr rozwiązanie na pewno nie jest jednoznaczne. Nawet dla 17 cyfr nie ma gwarancji jednoznaczności. Wtedy propozycja poziomu trudności jest następująca: uzależniamy go od ilości wpisanych od samego początku cyfr na planszy. Wtedy rozgrywka jest tym prostsza, im mniej niewiadomych jest w planszy (więcej wpisanych i znancyh cyfr). 

W grę można bawić się aż do wypełnienia całej planszy poprawną konfiguracją cyfr (taka sytuacja jest wykrywana automatycznie i powoduje natychmiastowe zwycięstwo z wynikiem 1 pkt), albo poprzez przycisk "pasuję", wtedy gra jest przerywana i liczony jest wynik, który będzie niestety mniejszy niż 1 pkt.

Cały algorytm modułu przebiega następująco: 
1. Wygeneruj losową, pełną planszę sudoku dla N = 3. Utwórz jej kopię i trzymaj w pamięci. 
2. W zależności od wieku usuń P losowych liczb z oryginalnej planszy (P oznacza to samo co we wzorze poniżej). Reszta cyfr jest dobrze znana i niemodyfikowalna przez użytkownika.
3. Kontroluj po każdej wpisanej cyfrze czy układ użytkownika zgadza sięz wygenerowanym na początku rozwiązaniem - jeśli tak to zakończ, pogratuluj, wyślij 1 pkt do serwera.
4. Kontroluj, czy użytkownik nie kliknął w przycisk "pasuj", jeśli tak to zakończ, pociesz go, i wylicz punkty według wzoru poniżej i wyślij je do serwera.
 
Proponujemy taką konfigurację poziomów trudności rozgrywki:

Wiek <=10: 70 znanych od początku cyfr

Wiek [11, 15]:  65 znanych od początku cyfr

Wiek [16, 20]: 50 znanych od początku cyfr

Wiek [21, 25]: 45 znanych od początku cyfr

Wiek >=26: 40 znanych od początku cyfr 

Dla tego przypadku (tzn. N = 3) punkty liczymy według wzoru: W = (D - Z) / P jeśli D > Z, 0 w przeciwnym przypadku (bo nie obsługujemy ujemnych wyników),
gdzie:

D -> ilość dobrze wypełnionych cyfr (bez tych danych na wstępie)

Z -> ilość cyfr, które nie są dobrze wpisane

P -> 81 - ilość znanych od początku cyfr (czyli P oznacza ilość pustych kwadratów)

Puste kwadraty nie mają wkładu do wyniku (albo wkładają zera - to i tak lepsze niż ujemne punkty za strzelanie).

Na marginesie - można też przemyśleć wariant, gdy N = 2, albo zrobić warianty takie jak w ME:Andromeda (http://www.ign.com/wikis/mass-effect-andromeda/Remnant_Decryption_Puzzle_Solutions - w tym niekoniecznie tylko te "grzeczne" kwadraty, ale też przykładowo grupy symboli w kształcie krzyża - ALE TO TYLKO PROPOZYCJA, NIE MUSIMY TEGO ROBIĆ KONIECZNIE).   