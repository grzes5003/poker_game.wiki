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
`
struct Gracz {
		Player *player;
		int money;
		std::vector<Card> karty;
		stanGry stan;
		int wygrane = 0;
	};
`
