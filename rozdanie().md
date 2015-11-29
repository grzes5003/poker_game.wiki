Metoda, która ma 2 zadania:
1. wywoływać funkcję `runda()`
2. updatować po każdej rundzie stan graczy (czy grają, czy nie)
3. zresetować odpowiednio stół i wybrać zaczynającego

Ma w sobie pętle trwającą aż grających zostanie 1 gracz //do poprawy pętla
```c++
while( grajacych(0).size() > 1 ) {
		runda( begginer_index );
}
```
i pętlę sprawdzającą każdego gracza czy ma jeszcze fundusz - czy może grać
```c++
for( unsigned int i = 0; i < playerList.size(); i++ ) {
		if( playerList.at( i ).money <= 0 )
			playerList.at( i ).stan = Niegra;
		else
			playerList.at( i ).stan = Gra;
	}
```
