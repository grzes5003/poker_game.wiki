Metoda inicjująca grę. 
Ma w sobie pętle działającą dopóki w grze jest co najmniej 2 graczy
```c++
while( grajacych( 0 ).size() > 1 ) {
		
		if( ile_rozdan == 3 ) {
			stol.minpool *= 2;
		}
		rozdanie();
		ile_rozdan++;
}
```
i wywołuje kolejną metode o nazwie `rozdanie()`