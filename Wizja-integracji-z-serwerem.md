# Wizja integracji z serwerem i klientem dla gier: memo i sudoku.

## Wstęp
Komponenty zostaną dostarczone w postaci folderu z plikami .js, .css, .html w odpowiednich podfolderach.
Zakładamy, że nawet jeśli folder skompresujemy i wyślemy jego skompresowane archiwum, to administratorzy serwera go rozpakują i włożą do odpowiedniego repozytorium/folderu, w którym będą składowane komponenty gier (jako jednorazowa operacja, brak automatyzacji rozpakowania nie powinno sprawić problemów).

W katalogu głównym komponentu znajduje się plik manifest.json. 
Istnienie pliku manifest.json w katalogu jest oznaką, że pliki składowane w tym folderze są częściami komponentu.

## Przykładowa konfiguracja
Przykładowa konfiguracja komponentu w pliku manifest.json w katalogu angular_sudoku-gh-pages:

	{
		"game-name":"sudoku",
		"main-adapter-dir": "apps/js/",
		"main-adapter-file": "adapter.js",
		"main-html-dir": "./",
		"main-html-file": "index.html",

		"main-adapter-interface": {
			"set-name" : {
				"funName" : "setNameOfUser",
				"args" :  [
					{
						"type": "string",
						"name" : "userName"

					}
				]
			},
			"set-age" : {
				"funName" : "setAgeOfUSer",
				"args" :  [
					{
						"type": "int",
						"name" : "userAge"

					}
				]
			},
			"set-room" : {
				"funName" : "setServerRoom",
				"args": [
					{
						"type": "string",
						"name" : "serverRoomName"

					}
				]
			},
			

			"setup-fun" : 
			{
				"funName": "main_sudoku",
				"args" : [
					{
						"type": "json",
						"name" : "parsedManifest"
					},
					{
						"type": "string",
						"name": "homeLink"
					}
				]
			}
			
		}
	}

Plik manifest.json jest plikiem konfiguracyjnym, którego klucze/nazwy opcji należy uzgodnić z serwerem i klientem. Podane powyżej wartości kluczy są jedynie propozycjami. 

Zauważmy, że konfiguracja składa się z dwóch części: części opisującej lokalizacje różnego rodzaju plików, oraz części tzw. "interfejsu adaptera". Adapter z technicznego punktu widzenia jest zbiorem funkcji umieszczonych w pliku o wyspecyfikowanej w manifeście ścieżce, pełniącym rolę "warstwy opakowującej" komponent, jest fasadą zaprojektowaną tak, by klient lub serwer mogli swobodnie, bez znajomości szczegółów implementacyjnych komponentu, uruchomić go w przeglądarce, wykonując tylko kilka prostych kroków, które są opisane poniżej (wraz z propozycją działającej implementacji w javascript).  

Teraz jednak skupmy się na opisie znaczenia opcji konfigurowalnych w pliku manifestu.

## Znaczenie opcji w manifest.json
* "game-name" - oznacza nazwę komponentu, która w domyśle powinna być unikalna w systemie, i być związana z nazwą gry
* "main-adapter-dir" - oznacza ścieżkę względną do katalogu, w którym znajduję się plik adaptera, zaczynając od katalogu głównego komponentu
* "main-adapter-file" - oznacza nazwę pliku adaptera
* "main-html-dir" - oznacza ścieżkę względną do katalogu, w którym znajduje się główny(startowy) plik html komponentu (widok), zaczynając od katalogu głównego komponentu
* "main-html-file" - oznacza główny(startowy) plik html komponentu (zazwyczaj index.html, ale pozwalamy to konfigurować, żeby uzyskać mniejsze sprzężenie)

## Interfejs adaptera
Opis interfejsu adaptera znajduje się pod kluczem "main-adapter-interface", i składa się głównie z sygnatur metod interfejsu, które adapter implementuje. Sygnatura metody składa się z jej nazwy (pod kluczem "funName") i listy argumentów(jsonarray pod kluczem "args"). Każdy argument w liście posiada swój typ (string, int lub json pod kluczem "type") i opcjonalną nazwę (pod kluczem "name"). 
Zakładamy 4 metody, które muszą być obowiązkowo umieszczone w fasadzie interfejsu i zaimplementowane przez adapter, ze względu na specyfikę projektu. Przede wszystkim komponent musi znać nazwę pokoju, w którym toczy się rozgrywka (oczywiste), musi też znać nazwę gracza (by odsyłać wyniki na poprawne konto) i jego wiek (aby dostosować na podstawie tego poziom trudności). Ustawienie tych parametrów odbywa się poprzez odpowiednie settery (w sumie 3). Czwartą metodą jest metoda wskazywana przez opcję "setup-fun". Klient wywołuje ją w momencie, kiedy wszystkie settery zostały użyte (jeśli wywoła wcześniej, setup-fun zaalarmuje o błędzie). setup-fun pobiera sparsowanego jsona manifestu (można przerobić na bezargumentową wersję, ale wtedy komponent będzie musiał ponownie wysłać prośbę o manifest do serwera, a przecież to już ma na miejscu od klienta, więc może pobrać jako argument). Po wywołaniu setup-fun powinna odbyć się inicjalizacja komponentu (np. generacja plansz w zależności od wieku w adapterze, lub przynajmniej zmapowanie wieku na trudność, tak by na podstawie tego odwzorowania sam komponent był w stanie wygenerować planszę) i przejście do startowego ekranu gry (plik pod kluczem "main-html-file").

Zwróćmy uwagę na to, że nazwy implementacji setterów i funkcji startowej w adapterze nie muszą pokrywać się z nazwami kluczy. (np. implementacją settera wieku w powyższym manifeście jest setAgeOfUSer, mimo że kluczem jest "set-age") - jednak wartości pod kluczem "funName" muszą istnieć w adapterze (w przykładzie: musi istnieć funkcja o nazwie setAgeOfUSer przyjmująca jeden argument). 

## Przepływ kontroli klient-koponent
Obecnie zakładamy, że po ukończeniu rozgrywki, komponent liczy punkty uzyskane za rozgrywkę, i wywołuje funkcję sendScoreAndReturnControl(score). Funkcja ta wysyła punkty na konto użytkownika o ustawionym w setterze imieniu, znajdujące się w pokoju o ustawionej w setterze nazwie. Następnie zwraca kontrolę do klienta, który prosi serwer o wylosowanie kolejnej rozgrywki, i postępuje w podobny sposób (wywołuje setery, odpala setup-fun). Sposób uzyskania danych od użytkownika przez klienta znajduje się poza zakresem tej wiki - jednak zdefiniowanie różnych setterów dla różnych parametrów (zamiast np. wywoływać jedną funkcję setup-fun ze wszystkimi parametrami) bierze pod uwagę ew. implementację, w której pobiera się dane od użytkownika stopniowo w kolejnych formularzach. Pamiętajmy, priorytetem jest maksymalna elastyczność.  

## Atrapa klienta
Na potrzeby testowania adapterów utworzono atrapę klienta. Aby zadziałała, należy uruchomić serwer http na localhost. Pełny kod atrapy znajduje się w plikach client.html i (w szczególności) w client.js. 
Warto jednak zwrócić uwagę na to, jak klient może odwołać się do metody adaptera skonfigurowanej w manifeście (który jest tekstem). Przypuśćmy, że chcemy wywołać implementację set-room mając sparsowany json manifestu. Kod wygląda wtedy następująco: 

	function setRoom(parsedManifest, room){
		evalFunFromManifest(parsedManifest, "set-room" , "\"" + room + "\""); //w room znajduje się nazwa pokoju, która dla evala jest stałą
	}

	function evalFunFromManifest(parsedManifest, funKey, arg){
		var funName = parsedManifest["main-adapter-interface"][funKey]["funName"];
		var evaluationTxt = funName + "(" + arg + ")";
		eval(evaluationTxt);
	}

Atrapa nie korzysta z żadnych endpointów, jedynie mockuje rezultaty otrzymywane w wersji produkcyjnej od prawdziwego serwera. W naszej propozycji klienta to on odpowiada za poproszenie serwera o wylosowanie gry i zainicjalizowanie jej we współpracy z adapterem. To jest prawdziwe zawsze dla pierwszego odpalenia klienta w przeglądarce przez użytkownika (kiedy nie znamy jeszcze jego imienia, wieku i nazwy pokoju), jednak należy omówić co ma się dziać w późniejszych cyklach po wygranej - czy kontrola podobnie ma być zwracana do klienta (jak to robimy w naszej atrapie), czy raczej mechanizm prośby kierowanej do serwera o wylosowanie kolejnej gry ma być wbudowany w adapter i następować w funkcji sendScoreAndReturnControl(score).