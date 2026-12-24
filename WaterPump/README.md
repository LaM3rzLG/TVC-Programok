# Water Pump 1.1

<img src="kepek/waterpump.png" alt="WATER PUMP TVC GAME" width="50%">

**Telepíts víznyerő pumpákat egy idegen bolygón, és védd meg őket – mert nem vagy egyedül.**

A Föld élhetetlenné vált, az egyetlen remény a WateRock043 nevű bolygó mélyén rejlő víz. Minden pályán adott számú
pumpát kell felépíteni: a pumpák pénzt termelnek, a pénzből újabb pumpák és eszközök vehetők. Közben meteorok hullanak,
és terjed egy idegen vírus, amely felfalja a pumpákat. Fallal, bombával és rezonancia-töltettel védekezhetsz.

- **11 pálya** egy játékosnak, vagy kettőnek közösen (**co-op**): külön pénz, közös cél
- **VS mód**: ketten egymás ellen, 6 külön pályán, állítható szabályokkal
- animált intró, 16 színű töltőkép és főmenü, menüzene, digitalizált robbanások
- pályakódok, hogy ne kelljen mindig elölről kezdeni

A játék magyar nyelvű, a szabályok, a jelmagyarázat és az irányítás a főmenüből is olvasható.

![Intró](kepek/intro.png)
![Főmenü](kepek/menu.png)
![Terjed a vírus](kepek/virus.png)
![Co-op](kepek/coop.png)
![VS mód](kepek/parbaj.png)

Videó (1 perc, hanggal): [waterpump_bemutato.mp4](waterpump_bemutato.mp4)

## Mi kell hozzá

- **TV-Computer 64 KB memóriával**,
- lemezegység vagy SD-kártyás illesztő (SD Dual). Kazettáról nem indul: a játék az adatait fájlokból tölti be.

freeTVC emulátorban (lemezről és SD-kártyáról) és TMC20-on kipróbálva. Eredeti TV-Computeren még nem futott – ha
kipróbálod, szívesen veszem a visszajelzést.

## Indítás

| Honnan | Mit kell tenni |
|---|---|
| **Lemezről** (floppy vagy lemezkép) | tedd be a `WATERPG.dsk`-t |
| **SD-kártyáról** | az `SD_KARTYA` mappa **mind a 12 fájlját** másold egy mappába a kártyára, és lépj be oda |

Aztán BASIC-ben:

| Parancs | Mi indul |
|---|---|
| `LOAD "WATERPG"` | intró + játék (az intróból **ESC**-kel lehet kilépni a játékba) |
| `LOAD "WPGAME"` | csak a játék |

Mindkettő magától elindul. Ha betöltés közben a keret piros vagy lila lesz, valamelyik adatfájl hiányzik vagy hibás.

## Kezelés

| | 1. játékos (kék keret) | 2. játékos (zöld keret) |
|---|---|---|
| mozgás | kurzorgombok / joystick | **W A S D** / 2. joystick |
| lerakás, választás | **SPACE** / tűz | **E** / tűz |
| eszközváltás | **M** | **Y** |

Joystickkal: vidd a keretet a pálya teteje fölé, az ikonokhoz. Amelyik ikonon a keret áll, az lesz a kiválasztott eszköz.

| Gomb | Mit csinál |
|---|---|
| **ESC** | szünet; utána **Q** = kilépés, bármely más gomb = folytatás |
| **R** | a pálya újrakezdése (egy életbe kerül) |
| **Z** (a főmenüben) | zene ki / be |
| **K** (a főmenüben) | köszönet |

## Mi micsoda a képernyőn?

![Mi micsoda](kepek/mi_micsoda.png)

## Amire figyelni kell

- Ha nincs pumpád, és pénzed sincs újra, a pálya elveszett. Öt életed van.
- Vigyázz a bázisra! A rezonancia-töltet mindenhol elpusztítja, és több pályán a vírus is megeheti. A bomba és a meteor
  nem árt neki.
- VS módban mindkét játékosnak saját bázisa van: akié elpusztul, az veszít.
- A teljesített pálya után kapott ötbetűs kóddal (főmenü, PÁLYA KÓD) később onnan folytathatod.

## Tartalom

| Fájl | Mi ez |
|---|---|
| `WATERPG.dsk` | lemezkép, rajta minden: intró + játék |
| `SD_KARTYA/` | ugyanaz a 12 fájl külön, SD-kártyához |
| `waterpump_bemutato.mp4` | 1 perces videó (a kísérőzene a menüzene áthangszerelve, csak a videóban szól; a felvételhez a pályák több induló pénzt kaptak) |
| `kepek/` | a kiadási kép, a magyarázó kép és képernyőképek |

## Hogyan működik?

A játék 4 színű grafikus módban fut, az intró, a töltőkép és a főmenü 16 színű. A robbanások digitalizált hangok a TVC
4 bites hangkimenetén, a menüzene többszólamú. TRSE-ben (Turbo Rascal) és Z80 assemblyben készült, Bery (Bertók Zsolt) GE unitjával.

Kb. 40%-ban Claude AI segítségével készült: optimalizálás, intró, zene, assembly kód.

Az alapötletet a Commocore [Aqualique 1.0](https://commocore.itch.io/aqualique-10) című C64-es játéka és DeyBacsi
[Aqualique X](https://deybacsi.itch.io/aqualique-x) változata adta.

## Változások

**1.1** (2026-12-24)
- animált intró, új töltőkép és főmenü, menüzene (Z gombbal kikapcsolható), KÖSZÖNET képernyő
- villogó vírus figyelmeztet, ha a bázis veszélyben van
- IRÁNYÍTÁS oldal a szabályoknál, bekúszó képernyők
- VS mód: két bázis, új választó (cél: pumpa vagy pénz; bázis, vírus, meteor állítható)
- a szünet és a kilépés az ESC gombon, a külön P gomb megszűnt
- TMC20-on is betölt, gyorsabb játék, új pályacélok

**1.0** (2026-12-12): első kiadás

## English

**Water Pump** is a strategy game for the Videoton TV-Computer (in Hungarian). Build water pumps on an alien planet, earn
money, and hold back meteors and a spreading alien virus with walls, bombs and resonance charges. 11 levels for one
player or two players in co-op, plus 6 versus levels. Needs a 64 KB TVC with a disk drive or SD card interface.
`LOAD "WATERPG"` starts the intro and the game (ESC skips the intro), `LOAD "WPGAME"` starts the game only.
Player 1: cursor keys / joystick, space = place, M = next tool. Player 2: W A S D / 2nd joystick, E, Y.
ESC = pause, then Q = quit; R = restart level (costs a life). About 40% was made with the help of Claude AI
(optimization, intro, music, assembly code). Inspired by Commocore's Aqualique 1.0 and DeyBacsi's Aqualique X.

Water Pump – L@M3rZ (LaM3rzLG) és Claude, 2026.
