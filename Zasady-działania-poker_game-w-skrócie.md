#Klasy

W programie znajdują takie klasy się:

1. [GameManager](https://github.com/grzes5003/poker_game/wiki/Zasady-dzia%C5%82ania-poker_game-w-skr%C3%B3cie#gamemanager) 
2. [Card](https://github.com/grzes5003/poker_game/wiki/Zasady-dzia%C5%82ania-poker_game-w-skr%C3%B3cie#card) 
3. [Table](https://github.com/grzes5003/poker_game/wiki/Zasady-dzia%C5%82ania-poker_game-w-skr%C3%B3cie#table) 
4. [Player](https://github.com/grzes5003/poker_game/wiki/Zasady-dzia%C5%82ania-poker_game-w-skr%C3%B3cie#player)
5. PlayerExamp - przykład bota

***

####GameManager
***

#####Metody
1. [`play()`](https://github.com/grzes5003/poker_game/wiki/play())
2. [`rozdanie()`](https://github.com/grzes5003/poker_game/wiki/rozdanie())
3. [`runda( int zaczyna )`](https://github.com/grzes5003/poker_game/wiki/runda(-int-zaczyna-))
4. [`whoWon()`](https://github.com/grzes5003/poker_game/wiki/whoWon())

***

   Jest podstawowym systemem sterującym. Zawiera Tablice `Graczy` która składa sie z:
```c++
struct Gracz {
		Player *player;
		int money;
		std::vector<Card> karty;
		stanGry stan;
		int wygrane = 0;
	};
```
Czyli wskaźnika na gracza, jego aktualny stan finansowy, jego karty (może być puste jeśli gracz w danej chwili nie ma kart), stan gracza który może być: 
```c++
enum stanGry { Gra = 1, Pass = 0, Niegra = -1 };
```
i ile razy wygrał.
#####Działanie gameManagera
W gameManagerze istnieje metoda `play()`, która rozpoczyna całą rozgrywkę, a kończy jej działanie po tym jak pozostanie jeden gracz z jakimkolwiek funduszem. Po jej wywołaniu następuje zainicjowanie metody `rozdanie()`, która z kolei wywołuje pojedynczą `runda()` która jest odpowiednikiem jednej rundy, która na koniec wyłania wygranego. 

***

####Card
Klasa będąca przedstawicielem pojedynczej karty. Każdy obiekt jest kartą dodaną potem do tablicy kart w `gameManagerze`. Karty są obiektami stałymi, których nie można zmienić.

***

####Table
Klasa symbolizująca stół na który znajdują się karty, aktualna stawka, wszystkie pieniądze licytowane przez graczy i minimalna stawka licytacyjna.

***

####Player
Gracz mający wgląd w swoje karty, i licytujący w grze jako bot. Klasa wirtualna na której podstawie można potem budować własnego bota. Po więcej informacji na ten temat zobacz artykuł dotyczący botów w grze
