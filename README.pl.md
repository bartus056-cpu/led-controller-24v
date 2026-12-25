# Sterownik adresowalnych pasków LED 24 V

[English](README.md) · **Polski**

Mała płytka z ESP32-C3 i pudełko z drukarki 3D, które sterują adresowalnym paskiem RGBW 24 V przez Wi-Fi, z programem [WLED](https://kno.wled.ge/). Działa z Home Assistant.

![Otwarte pudełko](images/box-open.png)

- **Płytka:** 79 × 25 mm, dwie warstwy, tylko części z nóżkami, więc łatwo ją polutować ręcznie
- **Pudełko:** 248 × 69 × 24 mm, z uszami 272 mm. Płytka, oprawki i złączki wskakują na zatrzaski, bez śrubek
- **Zasilanie:** tylko 24 V, trzy bezpieczniki, dwa punkty zasilania na ok. 10 m paska po 15 W/m

> [!WARNING]
> **To wersja 1 i nikt jej jeszcze nie zbudował ani nie wydrukował.** Płytka przechodzi testy w KiCadzie, a pudełko było sprawdzane tylko na komputerze. Najpierw wydrukuj próbkę zatrzasków, a płytkę sprawdź w kolejności podanej niżej.
>
> **Pudełko jest tylko na 24 V DC.** Podłączenie zasilacza do 230 V to praca dla elektryka z uprawnieniami.

## Pliki

| Co | Gdzie |
|---|---|
| Płytka, gotowa do zamówienia | [gerber.zip](hardware/pcb/fab/gerber.zip) |
| Płytka, projekt KiCad | [hardware/pcb](hardware/pcb) |
| Płytka, do trawienia w domu (drukuj w skali 100%) | [etching-1to1.pdf](hardware/pcb/fab/etching-1to1.pdf) |
| Pudełko, do druku | [hardware/enclosure/print](hardware/enclosure/print) |
| Pudełko, źródła | [hardware/enclosure/source](hardware/enclosure/source) |
| Lista części | [BOM.csv](BOM.csv) |
| Rysunki | [polskie](docs/pl), [angielskie](docs/en) |
| Modele 3D do obracania | [viewer](viewer): pobierz folder i otwórz `box.pl.html` albo `board.pl.html` (potrzebny internet) |

## Jak to jest połączone

![Połączenia](docs/pl/wiring.png)

Plus paska nie idzie przez płytkę. Płytka robi 5 V tylko dla siebie i wysyła dane.

![Schemat](docs/pl/schematic.png)

## 1. Zamów płytkę

Wgraj `gerber.zip` u producenta płytek: 2 warstwy, 1,6 mm, miedź 1 oz, dowolny kolor. Bez montażu części i bez szablonu (stencil). Do trawienia w domu jest PDF; bez metalizowanych otworów lutuj nóżki z każdej strony, z której dochodzi ścieżka.

## 2. Polutuj

![Części](docs/pl/board-parts.png)

Zacznij od najniższych części: R1, diody, podstawka U2, C2, potem C1, PS1, złącza i ESP32.

- Pasek diody przy literze **K**, dłuższa nóżka C1 przy **+**, wycięcie U2 w stronę ESP32
- Nóżka 1 PS1 po stronie D1, gniazdo USB w ESP32 na zewnątrz płytki
- Sprawdź, czy Twój ESP32-C3 SuperMini ma dwa rzędy po 8 pinów co **15,24 mm**, a pin 5V trafia w napis 5V

## 3. Wydrukuj pudełko

1. Najpierw wydrukuj `clip-test` i przymierz oprawkę oraz złączki. U różnych producentów mają różne wymiary.
2. Wydrukuj `base` (dół) i `lid` (pokrywa): 4 ścianki, wypełnienie 100%, bez podpór. Dół leży po przekątnej stołu 256 mm lub większego. Pokrywa drukuje się napisami w dół.
3. Użyj trudnopalnego PETG (UL94 V-0). Zwykłe PLA mięknie od ciepła.

![Zamknięte pudełko](images/box-closed.png)

Napisy na pudełku są po angielsku: INPUT to wejście, DATA to dane, DO NOT USE LARGER FUSES to „nie wkładaj większych bezpieczników”, NEVER CONNECT MAINS to „nigdy nie podłączaj 230 V”.

## 4. Sprawdź płytkę i złóż całość

1. Bez ESP32 i bez paska podaj 24 V przez bezpiecznik 1 A i zmierz napięcie między **5V** i **G** w miejscu na ESP32: ok. 4,7–5 V. Jeśli jest inne, wyłącz i szukaj błędu.
2. Wyłącz zasilanie i włóż ESP32.
3. Wsuń tylny brzeg płytki pod zaczepy, potem wciśnij przód. Wciśnij złączki i oprawki.
4. Ułóż przewody jak na rysunku i przymocuj każdy kabel opaską.
5. **Zmierz + i − na wyjściach 1 i 2, zanim podłączysz pasek.**

![Wnętrze](images/box-inside.png)

## 5. Ustaw WLED

1. **Odłącz 24 V**, podłącz USB i wgraj WLED ze strony [install.wled.me](https://install.wled.me).
2. Typ LED **SK6812/WS2814 RGBW**, dane **GPIO 4**. Przycisk (opcja): **GPIO 3**.
3. W paskach 24 V jeden piksel steruje zwykle kilkoma diodami. Wpisz liczbę pikseli, a nie diod.
4. Jeśli kolory są zamienione, zmień kolejność kolorów.
5. Ustaw limit prądu ok. 6000 mA. To tylko szacunek, prawdziwą ochroną są bezpieczniki.
6. Segmenty pozwalają sterować częściami paska osobno, także z Home Assistant.

## Bezpieczeństwo

- Bezpieczniki 5 A, 5 A i 1 A. Nigdy nie wkładaj większych.
- Nigdy nie łącz N z 230 V z minusem 24 V.
- Pasek przyklej na profil aluminiowy, a zasilacz zostaw nieprzykryty i z dostępem.
- Nie podłączaj USB i 24 V jednocześnie.

## Licencja

[CC BY-NC-SA 4.0](LICENSE.md). Możesz drukować, budować i przerabiać ten projekt. Jeśli udostępniasz go albo swoją wersję, podaj **Bartosza Rożka** jako głównego autora i zostaw tę samą licencję. Nie wolno sprzedawać ani oryginału, ani przerobionej wersji.

Made by Bartosz Rożek, z pomocą Claude (AI).
