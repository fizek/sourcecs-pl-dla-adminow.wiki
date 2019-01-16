Z góry uprzedzam, że pomimo, iż piszę o podstawach, są to zawiłe tematy. Jeśli Cię to nie interesuje, wystarczy, że rzucisz okiem, nie musisz się wczytywać. Dopiero koncówka może zainteresować, bo pokażę do czego doszedłem.

Postaram się omijać mniej istotne rzeczy, żeby przedstawić Wam tylko najpotrzebniejsze informacje. Jeśli ktoś jest ciekaw więcej, wrzucę link lub dwa do zapoznania się.

Zaczynamy.



# ZAKRES

Nie od dziś wiadomo Wam, że poza banowaniem cheaterów przez steamid oraz adres IP, możemy banować także zakres. Ale nie każdy z Was wie, co to dokładnie jest ten zakres. Postaram się Wam przystępnie wytłumaczyć.

Adres IP składa się z czterech oktetów oddzielonych kropkami. Oktet to liczba dziesiętna przyjmująca wartości od 0 do 255.

Weźmy dla przykładu:
**89.45.100.239**

Każdy ISP (dostawca usług internetowych, z ang. Internet Service Provider) posiada pulę adresów, które rozdziela powiędzy swoich uzytkowników. I na tę pulę składa się jakiś zakres (lub kilka zakresów – zeleży od wielkości danego operatora) adresów.

Zakresy sprawdzamy od ostatniego oktetu. Najprostszy i najczęściej spotykany zakres to zmienna wartość ostatniego oktetu, czyli 256 adresów:
**89.45.100.0 - 89.45.100.255**

Jeśli wiemy, że cheater ma zmienne ip w ostatnim oktecie, wystarczy zbanować powyższy zakres. Jest to równoznaczne z nadaniem 256 banów w sourcebans.

Tylko skąd mamy wiedzieć czy ten zakres będzie wystarczający? Musimy zapytać u źródła.

RIPE: https://www.ripe.net/
to organizacja, która zajmuje się przydzielaniem adresów IP (w Europie i Azji mniejszej). (Resztę świata obsługują: IANA, AFRINIC, APNIC, ARIN oraz LACNIC). Dodatkowo udostępnia w Internecie bazę Whois (gdzie przechowuje informacje o każdym adresie IP). Na ich stronie w górnym prawym rogu znajduje się wyszukiwarka adresów.

Po wpisaniu naszego delikwenta pokazuje nam się okno z informacjami który ISP zarejestrował ten adres z bazie (tutaj fragment):

> `inetnum:        89.45.96.0 - 89.45.103.255`

> `netname:        DIGITAL-CABLE-SYSTEMS-SA`

> `descr:          DIGITAL CABLE SYSTEMS SA`

> `descr:          Conect Business Center, B-dul Dimitrie Pompei nr. 10A`

> `descr:          Bucuresti, 020337, Romania`

inetnum to jest faktyczny zakres należący do tego operatora, banując ten zakres, z bardzo dużym prawdopodobieństwem możemy przypuszczać, że ten cheater będzie miał spory problem, żeby dostać się na serwer. 

Jak zbanować ten zakres?

Ja już widzę, że skoro na ostatnim oktecie jest 256 możliwości, a na przedostatnim 8 (od 96 do 103), to wszystkich adresów jest 256 * 8 = 2048

Ilość adresów IP (czyli zakres) w danej sieci określa maska podsieci. Dla naszych potrzeb, uznajmy, że jest to to samo co CIDR.



# CIDR

CIDR jest krótkim zapisem zakresu.

Zgodnie z tabelą w tym artykule: https://pl.wikipedia.org/wiki/Classless_...in_Routing
CIDR dla 2048 adresów to /21, czyli CIDR tego zakresu to: **89.45.96.0/21**

Polecenie w konsoli cs:
**cidr_add 89.45.96.0/21**

Niestety to polecenie działa tylko na obecną mapę. Permanentnie mogę zbanować ja, poprzez dodanie wpisu do odpowiedniego pliku na serwerze. 



# VPN i proxy

Virtual Private Network to usługa anonimowego poruszania się po Internecie. VPN ma więcej zastosowań, ale nas interesuje to jedno.

Jak to działa? A no tak, że dany uługodawca ma porejestrowane przerózne zakresy na całym świecie. Za każdym razem gdy uzytkownik loguje się do bramki VPN, żeby przez nią wyjść na świat, jest mu przydzielany inny adres. Jeśli do tego korzysta ze steamid changera, w tym momencie niemożliwym jest jego poprawna identyfikacja.

Proxy ma to samo zadanie, ale proxy najczęściej to jeden adres, do którego łączy się ileś uzytkowników i wszyscy wychodzą na świat z jednym adresem IP. I znowu identyfikacja niemozliwa.




# I przechodzimy do najciekawszego.

Wrócę tutaj słowem do tematu, który zdarza mi się poruszać, a mianowicie "moich logów". Napisałem skrypt, który co minutę odpytuje każdy z naszych serwerów o smac_status. Dziesiątki godzin gapiłem się w te cyferki przeczesując je, wertując, przeglądając, sprawdzając, parsując, tak, że… trzy razy już na tym zęby zjadłem.

Zauważyłem, że z tych, co korzystają z VPN, często jest to jeden konkretny usługodawca. Może jest najtańszy? Może najszybszy? Nie wiem. Ten uslugodawca to m247.

Tutaj znalazłem bardzo szczegółowe informacje o nim, wszystkie posiadane przezeń zakresy, w pięknej tabelce CIDRów:
https://ipinfo.io/AS9009
Zazwyczaj sceptycznie podchodzę do takich wykazów, bo ipinfo.io to firma zajmujaca się odpytywaniem wszystkich baz danych rejestratorów IP i udostępniająca dodatkowe informacje po wykupieniu płatnego dostępu. A to oznacza, że udostępnione za darmo dane moga byc niekompletne lub po prostu błędne.

Ale postanowiłem to sprawdzić. Zgarnałem te tabelkę i odpytałem moje logi z serwerów, czy z tych zakresów ktoś u nas grał.

I oto co mi wyszło (dane są nieuporządkowane chronologicznie):
* https://fizek.pl/spr-m247-ffa.txt
* https://fizek.pl/spr-m247-dd2.txt
* https://fizek.pl/spr-m247-cod.txt
* https://fizek.pl/spr-m247-fun.txt

Mnóstwo steamid changerów, w większosci przypadków nie pokazuje identyfikatora kraju, a jak pokazuje, to wyskakują jakieś egzotyczne państwa.

Powiem tak: chcę ich wszystkich zbanować. Możemy nawet dodać do regulaminu, że na naszych serwerach zabronione jest używanie VPNów oraz proxy.

Proszę, żebyście przejrzeli te listy. Jeśli znajdziecie tam jakiegoś uczciwego gracza, za którego można poręczyć, będę pytał indywidualnie dlaczego korzysta z takiego rozwiązania zamiast pokazać swój prawdziwy adres IP.


I tyle miałem do napisania.

fizek