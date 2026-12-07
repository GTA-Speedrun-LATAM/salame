# SA:LAME

[English](README.md) · [Español](README.es.md) · [Português](README.pt.md) · **Polski**

> ## Projekt zarchiwizowany: serwer Online Races jest wyłączony
> Mod nadal się instaluje, ale nie połączy się z żadnym pokojem. Jeśli ktoś ze społeczności przejmie projekt i z powrotem uruchomi serwer, ogłosimy to na [Discordzie](https://discord.gg/DcGSeSgkFG).
>
> Ten mod narodził się z długich nocy i prostego pomysłu: speedrun San Andreas nie musi być czymś, co robi się w pojedynkę. To były tygodnie zarwanych nocy: pierwsza rzecz, którą otwierałem po przebudzeniu, i ostatnia, którą zamykałem. Były pokoje, które padały w środku runu, i poranki spędzone na szukaniu crasha, który zdarzał się tylko na jednym komputerze.
>
> W pewnym momencie, między tym wszystkim a sprawami, które nie mają tu znaczenia, skończyły mi się siły. Nic się nie stało z projektem ani z nikim ze społeczności. To dłuższa i bardziej moja historia, a dziś nie mam skąd wziąć tego, czego ten mod potrzebuje.
>
> Zabieram ze sobą to, jak razem biegaliście Los Santos, Badlands, Las Venturas, All Races i zabawne kategorie, czatowaliście w trakcie runu i biliście się o rekord o sekundy. I śmiech z bugów: własne auta znikające znikąd albo duch, który przewracał płotki drugiego gracza i psuł mu run. To się wydarzyło i zrobiliśmy to razem.
>
> Dzięki dla joak0o, aze47, adsharega, terkz, d4n1elit0_xd i każdego, kto biegał, zgłosił buga albo znosił zepsutą wersję bez narzekania (za bardzo). Specjalne podziękowania dla EzeKah, który testował wszystko, znajdował bugi, których nikt inny nie widział, i miał pomysły, jak przyciągnąć więcej ludzi. Na pewno o kimś zapomniałem: przepraszam, to też dla ciebie.
>
> — evadirlo

[![Najnowsza wersja](https://img.shields.io/github/v/release/pcamposu/salame-online?label=wersja)](../../releases/latest)
[![Pobrania](https://img.shields.io/github/downloads/pcamposu/salame-online/total?label=pobrania)](../../releases)
[![GTA San Andreas 1.0 US](https://img.shields.io/badge/GTA%20SA-1.0%20US-orange)](#wymagania)
[![Wymaga SpeedrunSilentPatchSA](https://img.shields.io/badge/wymaga-SpeedrunSilentPatchSA-blue)](https://ssp.gta.run/)
[![Discord](https://img.shields.io/badge/Discord-GTA%20Speedrun%20LATAM-5865F2?logo=discord&logoColor=white)](https://discord.gg/DcGSeSgkFG)

**San Andreas: Live Async Multiplayer Engine.** Wyścigi speedrunowe w GTA San Andreas przeciwko innym runnerom, na żywo.

Nazwa mówi, jak to działa. Każdy runner gra we własną grę i z nikim nie dzieli świata (stąd „asynchroniczny”), ale wszyscy startują w tej samej chwili i widzą się na ekranie podczas biegu (stąd „na żywo”). Pozostali gracze są widoczni jako duchy: nie zderzają się z tobą, nie zadają obrażeń i niczego nie zmieniają w twojej grze.

SA:LAME to projekt społeczności GTA Speedrun LATAM. Każdy może go pobrać i grać, nie trzeba należeć do społeczności. Na [Discordzie](https://discord.gg/DcGSeSgkFG) organizujemy wyścigi, ogłaszamy nowe wersje i zbieramy zgłoszenia problemów.

![Menu Online Races](imagenes/menu.jpg)

Mod dodaje do menu gry opcję Online Races. Stamtąd wchodzisz do lobby, tworzysz lub wybierasz pokój i zaczynasz bieg razem z innymi. Na koniec pokój pokazuje, kto był pierwszy i z jakim czasem.

Poza pokojem gra działa tak jak zawsze.

[Pobierz najnowszą wersję](../../releases/latest) · [Discord społeczności](https://discord.gg/DcGSeSgkFG)

## Co zawiera

### Lobby i pokoje

![Lista pokojów](imagenes/lobby-pl.png)

- Lista pokazuje nazwę każdego pokoju, typ biegu, graczy, lidera, hasło i stan.
- Możesz założyć własny pokój, z hasłem i limitem czasu.
- Gra pyta o twój nick tylko raz, w menu, i go zapamiętuje. Dwóch graczy może mieć ten sam nick: każdy ma obok swój numer, na przykład `ana (12)`.
- Pokój mieści do 1000 graczy. Twoja gra rysuje tylko graczy, którzy są blisko ciebie.
- Jeśli lider wyjdzie, pokój wybiera nowego. Pusty pokój jest usuwany.

![Tworzenie pokoju](imagenes/crear-sala-pl.png)

### Języki

Mod jest po polsku, angielsku, hiszpańsku i portugalsku. Język wybierasz w JĘZYK, nad listą pokojów.

### Typy biegu

- PEŁNA GRA i LOS SANTOS zaczynają się od nowej gry.
- BADLANDS, SAN FIERRO, DESERT, LAS VENTURAS i RTLS zaczynają się od stałego zapisu segmentu.
- ALL RACES: trzeba wygrać wszystkie wyścigi, w dowolnej kolejności.

Zapis i powtórka każdego segmentu pobierają się same, kiedy wchodzisz do pokoju. Nie musisz kopiować plików ani ruszać swoich zapisów.

### Przed startem

![Pokój w oczekiwaniu](imagenes/sala-pt.png)

- Każdy gracz zaznacza JESTEM GOTOWY, a lider startuje bieg. Przy każdym nicku widać ping.
- W ZASADACH lider zmienia typ biegu, limit czasu i hasło.
- Jest 3-sekundowe odliczanie i wszyscy wczytują grę jednocześnie.

![Odliczanie](imagenes/cuenta-regresiva.jpg)

### W trakcie biegu

![Start](imagenes/largada.png)

- Innych runnerów widzisz jako duchy, z nickiem i kropką na radarze.
- Zegar wyścigu jest na górze ekranu.
- Po prawej tabela pozycji na żywo, jak w LiveSplit: miejsce, czasy i misje. F8 przełącza ją między pełną, bez misji i skróconą.
- F9 ukrywa innych graczy. F10 ukrywa czat, tabelę i powiadomienia, jeśli wolisz biec bez rozpraszaczy.
- Żeby zresetować, w segmencie użyj Wczytaj grę na slocie 8, a w PEŁNEJ GRZE i LOS SANTOS Nowa gra. Więcej w [Zapisy i powtórki w pokoju](#zapisy-i-powtórki-w-pokoju).
- Zapisywanie i wczytywanie własnych zapisów w trakcie biegu jest dozwolone. Wczytanie zapisu spoza biegu oznacza DNF.
- F1, F2 i F3 działają jak w zwykłej grze, z osobną powtórką biegu.
- Możesz zostawić okno gry w tle, a pokój dalej działa.
- Jeśli padnie ci internet, gra sama się połączy ponownie, a serwer trzyma twoje miejsce przez 30 sekund. Twój czas dalej leci, a inni widzą, że straciłeś połączenie i wróciłeś.

![W trakcie biegu](imagenes/en-carrera.png)

### Dostosuj

![Dostosuj](imagenes/personalizar-en.png)

W Online opcja DOSTOSUJ otwiera grę testową z przykładowym CJ-em. Możesz tam:

- Przeciągnąć czat, tabelę, powiadomienia i sterowanie w inne miejsce oraz zmienić ich rozmiar kółkiem myszy albo za róg. Prawy przycisk przywraca panel na miejsce.
- Wybrać, jak bardzo widoczne są duchy: postać, auto, nick, paski i gwiazdki.
- Zmienić klawisze czatu, tabeli oraz ukrywania graczy i interfejsu.

Zapisz i wyjdź stosuje zmiany. Wyjdź bez zapisu je odrzuca.

### Zapisy i powtórki w pokoju

Segment to jak zaczęcie biegu od połowy: przychodzisz z zapisem i powtórką, które już były na twoim dysku. Pokój daje ci oba. Twoje własne pliki pozostają nietknięte.

**Zapis: slot 8**

- Po wejściu do pokoju segmentu slot 8 w menu Wczytaj grę pokazuje zapis segmentu, nie twój.
- Bieg zaczyna się od wczytania tego zapisu. Żeby zresetować, otwórz Wczytaj grę i wybierz slot 8: wracasz na początek segmentu.
- Jeśli zapiszesz grę w trakcie biegu, zapis trafia do twoich prawdziwych slotów. Ponowne wczytanie slotu 8 w pokoju znowu wczytuje zapis segmentu.
- Po wyjściu z pokoju slot 8 znowu pokazuje twoją grę.

**Powtórka: F1, F2 i F3**

- F1 odtwarza ostatnie sekundy, które właśnie zagrałeś.
- F2 zapisuje to nagranie.
- F3 odtwarza zapisane nagranie.

W pokoju F2 i F3 używają powtórki biegu, oddzielnej od twojego `replay.rep`:

- Na starcie to powtórka segmentu. Jeśli naciśniesz F3, zanim cokolwiek nagrasz, zobaczysz właśnie ją.
- Jeśli nagrasz coś F2 (na przykład PCJ w Life's a Beach albo moment przy przejściu ekranu), F3 odtworzy twoje nagranie.
- Każdy reset, czy to wczytanie slotu 8, czy Nowa gra, przywraca powtórkę segmentu. To, co nagrałeś F2, przepada, tak jakbyś zaczynał bieg od nowa.
- PEŁNA GRA i LOS SANTOS nie mają powtórki segmentu: F3 nic nie odtworzy, dopóki czegoś nie nagrasz F2.
- Inni runnerzy nie pojawiają się w twoich powtórkach: nie są nagrywani ani widoczni, kiedy jakąś oglądasz. Oni widzą twoją ostatnią pozycję, dopóki powtórka się nie skończy.
- Po wyjściu z pokoju F2 i F3 wracają do twojego zwykłego `replay.rep`.

### Czat

W menu pokoju naciśnij Y, żeby pisać. W trakcie biegu naciśnij T. To ta sama rozmowa w obu miejscach, a długie wiadomości przechodzą do następnej linii zamiast się ucinać.

### Meta i wyniki

- Mod wykrywa, kiedy docierasz do mety danego typu biegu, na przykład Mission Passed ostatniej misji segmentu.
- Czas zapisuje serwer, tak samo dla wszystkich.
- Kiedy ktoś skończy, na ekranie pojawia się powiadomienie. Na koniec widać tabelę wyników.
- Gdy pierwszy dotrze do mety, reszta ma 10 minut. Kto nie skończy, dostaje DNF.
- Sześć sekund po końcu wszyscy wracają do menu pokoju na następny bieg.

## Instalacja

### Wymagania

- GTA San Andreas na PC, wersja 1.0 US.
- SpeedrunSilentPatchSA, do pobrania na [ssp.gta.run](https://ssp.gta.run/). Bez niego menu pokazuje na czerwono *Online Races (needs SSP)* i nie pozwala wejść.

### Kroki

1. Zainstaluj SpeedrunSilentPatchSA według instrukcji na [ssp.gta.run](https://ssp.gta.run/).
2. Pobierz `salame-X.Y.Z.asi` z [Releases](../../releases/latest).
3. Skopiuj plik do folderu `scripts` gry. Jeśli go nie ma, utwórz go obok `gta_sa.exe`.
4. Uruchom grę, naciśnij Esc i wejdź do Online Races.
5. Wpisz swój nick i wybierz pokój.

Żeby zaktualizować, usuń stary `.asi` z `scripts` i skopiuj nowy. Serwer nie przyjmuje starych wersji: jeśli twoja się nie zgadza, gra powie, czy masz zaktualizować mod, czy serwer jeszcze nie został zaktualizowany.

Żeby odinstalować, usuń `.asi` z folderu `scripts`.

## Pytania

**Czy to zmienia moje zapisy albo moją powtórkę?**
Nie. Zapisy i powtórki segmentów są trzymane osobno. Po wyjściu z pokoju slot 8 znowu pokazuje twoją grę, a F2/F3 wracają do twojego `replay.rep`.

**Czy coś się zmienia, jeśli gram sam?**
Nie. Dopóki nie jesteś w pokoju, gra działa tak jak zawsze.

**Czy muszę należeć do społeczności, żeby grać?**
Nie. Każdy, kto pobierze `.asi`, może wchodzić do pokojów. Discord służy do znajdowania ludzi do wspólnych wyścigów.

**Gdzie zgłaszać problemy albo pomysły?**
Na [Discordzie społeczności](https://discord.gg/DcGSeSgkFG).

## Licencja

SA:LAME to oprogramowanie zamknięte. Każdy może je pobrać i używać za darmo. Nie wolno go rozpowszechniać, modyfikować ani sprzedawać. Szczegóły w [LICENSE](LICENSE).
