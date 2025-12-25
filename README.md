Repozytorium zawiera pliki z paczki BaseBuilder RPG, ponieważ modele, sprites itd były wrzucone na inny hosting niż amxx, a juz ich nie ma.
Paczka plików może się lekko różnić od oryginalnej, natomiast nie mam pewności.
Link do paczki:
amxx - https://amxx.pl/topic/165768-basebuilder-rpg/

Dodatkowe informacje:
Pamiętaj, przy wrzucaniu paczki, by postępować zgodnie z tym co autor napisał w tym linku wyżej.
Ustaw bariery i bloki na samym końcu, ponieważ, gdy wgrasz jeszcze jakiś plugin/moduł metamod, który ingeruje w byty (entity), zapis może się psuć i bloki mogą ulec zmianie w ich położeniu.
Blokada FPS jest do obejścia, zaleca się użycia blokady z paczki BaseBuilder TURBO.
System bloków posiada krytyczny błąd, w którym gdy mamy limit bloków, możemy kopiować dalej bloki, a gdy osiągniemy limit PVS, czyli około 320 bloków (zależnie od mapy) to mogą występować problemy z widocznością bloków, ich kolizją, a finalnie spowodować crash serwera, którym można kopiować itemy.
Rozwiązaniem jest naprawienie logiki limitu bloków (basebuilder.sma chyba xd), natomiast należy pamietać, że ten limit może zostać przekroczony, gdy jest dużo osób na serwerze bądź gdy mapa posiada już dużo entity (np bb_christams2015), to nawet nie potrzeba dużo graczy, aby wystąpiły problemy, wtedy rozwiązaniem jest optymalizacja mapy w postaci stworzenia dużej ilości visleafs (https://gamebanana.com/tuts/13227), oczywiście w poprawny sposób.
Był jeszcze jakiś błąd, którym można było zcrashować serwer, natomiast nie pamiętam go, może nie w dosłowny sposób kopiować, ale można wykorzystać crash w postaci, ze respimy metin, gdy nie dropnie np najlepszy item to crashujemy serwer i w kółko (napisałem, aby uświadomić problem).

Wszelkie problemy, lub informacje przydatne, które nie zamieściłem, możecie mnie poinformować na dc: gienkoskyy
