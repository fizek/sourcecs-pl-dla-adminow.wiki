Poradnik ma na celu ułatwienie nowym osobom wdrożenie się na stanowisku admina serwera. A może podpowie jakieś ułatwienie i doświadczonemu adminowi.

***

## 1. Config

W katalogu cstrike/cfg/ znajdują się pliki konfiguracyjne.
Osobiście trzymam swój config w pliku fizek.cfg

Jest kilka plików wczytywanych automatycznie po włączeniu gry. Jednym z nich jest: autoexec.cfg
Jeśli takiego pliku nie ma w Waszych katalogach, możecie go utworzyć.
Wszystkie komendy, które się w nim znajdą, zostaną automatycznie uruchomione.

W moim pliku autoexec.cfg znajduje się tylko jedna linijka:

`exec fizek.cfg`

Dlaczego przeładowuję config przy każdym uruchomieniu gry? Ano dlatego, że mam w nim aliasy, które by się nie wczytały bez wykonania tej akcji.



## 2. Bindy i aliasy

Przedstawię Wam fragment mojego configu, który ułatwia mi działania admina:

`alias c4 "setinfo pw mojehaslo;connect 185.40.199.106:27085"`
- alias pozwala mi ustawic hasło i połączyc się z serwerem, po wejsciu do gry nawet nie patrzę na listę serwerów, tylko wywołuję konsolę, wpisuję c4 i naciskam [Enter]

`bind p "sm_troll"`
- wyświetlenie troll menu - jeśli mamy pewność, że na serwie jest cheat i kick lub ban wiąże się z tym, że ta sama osoba za chwilę połączy się z innego ip/steamid, możemy mu np. ustawić strzelanie ślepakami (fired blanks) - chwilę mu zajmie zanim się zorientuje, że coś nie działa, a reszta graczy w tym czasie może prowadzić normalna rozgrywkę

`bind [ "sm_admin"`
- wyświetlenie admin menu - z tym menu każdy powinien być zaznajomiony

`bind l "say !slay @aim"`
`bind k "say !kick @aim AFK"`
- napisałem o tym wątek tutaj: http://sourcecs.pl/showthread.php?tid=3002
ważne: jeśli obserwujemy gracza z pierwszej osoby i postanowimy go wykopać, to czasami poleci gracz a czasami osoba w którą celuje, więc najbezpieczniej jest to zrobić z trzeciej osoby (patrząc a jego plecy) lub na free-look.

`bind MOUSE4 "sm_who;smac_status;toggleconsole"`
- mój faworyt - listuje graczy z sm_who oraz smac_status i wywołuje konsolę, żeby od razu zobaczyć output tych komend

`bind kp_minus "sm_admin;menuselect 3;menuselect 9;menuselect 2;menuselect 1"`
- anulowanie wszystkich obecnie trwających głosowań - przydatne jeśli voteban leci zbyt szybko, a chcemy jeszcze zweryfikować czy delikwent rzeczywiście jest persona-non-grata czy to tylko hejt reszty graczy (chyba tak samo zadziała sm_cancelvote, ale szybciej było mi napisać bind niż sprawdzać czy taka komenda istnieje)

Oczywiście jaki klawisz ma być zbindowany to Wasza decyzja. Tylko upewnijcie się, że pod tym klawiszem nie ma innego binda. Config jest czytany z góry na dół, czyli przy duplikatach bindów, ten ostatni nadpisze poprzednie.



## 3. sm_who, smac_status, sm_ban, sm_psay

sm_who listuje graczy i pokazuje wszystkie flagi, jakie oni posiadają, dzięki niej rozpoznamy, kto jest adminem, a kto vipem lub zwykłem graczem

smac_status
przykładowy output:
> *  4720  STEAM_1:0:498075918   85.163.69.160    69 ms    SVK|҂  ϐ ɑ r ɳ ϵ ү  ҂
> *  4743  STEAM_1:0:2025878604  185.18.133.92    29 ms    POL|█▬█ █ ▀█▀
> *  4878  STEAM_1:0:2048002978  188.108.190.138   76 ms    DEU|[BHK] GrZyBiArZ pRo Ψ
> *  4892  STEAM_1:0:1947391760  80.110.104.207   68 ms    AUT|ismail boom
> *  278  STEAM_1:0:1781220403  185.138.236.228   58 ms    |rezigiusz
- pokazuje kolejno: id sesji, steamid, ip, ping, kraj z którego nastąpiło połączenia oraz nick gracza

Bardzo wygodna komenda wspomagająca inne akcje.
Jeśli gracz ma w nicku niedrukowalne znaczki jak w powyższych przykładach, możemy oczywiście skopiować jego nick (ale trzeba to zrobić dokładnie i przy wywołaniu umieścić go w cudzysłowie), a możemy posłużyć się id sesji.

Perm ban dla ҂  ϐ ɑ r ɳ ϵ ү  ҂ wyglądałby następująco:
`sm_ban #4720 0 "powód zawierający spację dajemy w cudzysłów"`
Po # nie dajemy spacji, bo zostanie to odczytane błędnie.

Prywatną wiadomość do gracza wysyłamy tak:
`sm_psay #278 "treść wiadomości"`