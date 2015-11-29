###Klasy
W programie znajdują takie klasy się:
    -GameManager
    -Card
    -Table
    -Player
       i
    -PlayerExamp - przykład bota

#####GameManager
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
w gameManagerze istnieje metoda `play()`, która rozpoczyna całą rozgrywkę, a kończy jej działanie po tym jak pozostanie jeden gracz z jakimkolwiek funduszem 

