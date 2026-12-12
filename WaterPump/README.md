# Water Pump 1.0

<img src="kepek/waterpump.png" alt="WATER PUMP TVC GAME" width="50%">

**Telepíts víznyerő pumpákat egy idegen bolygón, és védd meg őket – mert nem vagy egyedül.**

A Föld élhetetlenné vált, az egyetlen remény a WateRock043 nevű bolygó mélyén rejlő víz. Minden pályán adott számú
pumpát kell felépíteni: a pumpák pénzt termelnek, a pénzből újabb pumpák és eszközök vehetők. Közben meteorok hullanak,
és terjed egy idegen organizmus, amely mindent felfal. Fallal, bombával és rezonancia-töltettel védekezhetsz.

11 pálya egy játékosnak vagy kettőnek közösen (co-op), és 6 párbajpálya (versus). A játék magyar nyelvű, a szabályok
és a jelmagyarázat a főmenüből olvashatók.

![Főmenü](kepek/menu.png)
![Terjed a vírus](kepek/virus.png)
![Párbaj](kepek/parbaj.png)

Videó (1 perc, hanggal): [waterpump_promo.mp4](waterpump_promo.mp4)

## Mi kell hozzá

- **TV-Computer 64 KB memóriával**,
- lemezegység vagy SD-kártyás illesztő (SD Dual). Kazettáról nem indul: a játék az adatait induláskor fájlokból tölti be.

Emulátorban (freeTVC, lemezről) kipróbálva; ez a kiadás **valódi gépen még nem futott** – ha kipróbálod, szívesen
veszem a visszajelzést.

## Indítás

| Honnan | Mit kell tenni |
|---|---|
| **Lemezről** (floppy vagy lemezkép) | tedd be a `WATERPG.dsk`-t, BASIC-ben `LOAD "WATERPG"` – a játék magától elindul |
| **SD-kártyáról** | az `SD_KARTYA` mappa **mind a 6 fájlja** egy mappába a kártyára, aztán onnan `LOAD "WATERPG"` |

Ha betöltés közben a keret piros vagy lila lesz, valamelyik adatfájl hiányzik vagy hibás.

## Kezelés

| | 1. játékos | 2. játékos |
|---|---|---|
| mozgás | nyilak / belső joystick | **W A S D** / 2. joystick |
| lerakás, választás | **szóköz** / tűz | **E** / tűz |
| eszközváltás | **M** | **Y** |

Az eszközt a keretet a felső ikonsorba vive, tűzzel is ki lehet választani.

| Gomb | Mit csinál |
|---|---|
| **P** | szünet |
| **R** | a pálya újrakezdése (egy életbe kerül) |
| **ESC** / **Q** | kilépés a főmenübe |

## Amire figyelni kell

- Ha nincs pumpád, és pénzed sincs újra, a pálya elveszett. Öt életed van.
- A pályák egy részén a bázist is meg kell védeni a vírustól.
- A rezonancia-töltet mindent elpusztít maga körül – a saját bázisodat is.
- A teljesített pálya után kapott ötbetűs kóddal (főmenü, PÁLYA KÓD) később onnan folytathatod.

## Tartalom

| Fájl | Mi ez |
|---|---|
| `WATERPG.dsk` | lemezkép, rajta minden, ami kell |
| `SD_KARTYA/` | ugyanazok a fájlok külön, SD-kártyához |
| `waterpump_promo.mp4` | 1 perces videó (a kísérőzene csak a videóban szól; a felvételhez a pályák több induló pénzt kaptak) |
| `kepek/` | a kiadási kép és képernyőképek |

## Hogyan működik?

4 színű grafikus módban (256 × 240) fut, a főmenü 16 színű. A robbanások digitalizált hangok a TVC 4 bites
hangkimenetén. TRSE-ben (Turbo Rascal) készült, Bery (Bertók Zsolt) GE unitjával.

## English

**Water Pump** is a strategy game for the Videoton TV-Computer (in Hungarian). Build water pumps on an alien planet, earn
money, and hold back meteors and a spreading alien organism with walls, bombs and resonance charges. 11 levels for one
player or two players in co-op, plus 6 versus levels. Needs a 64 KB TVC with a disk drive or SD card interface. Start
with `LOAD "WATERPG"`. Player 1: arrows / internal joystick, space = place, M = next tool. Player 2: W A S D, E, Y.
P = pause, R = restart level (costs a life), ESC / Q = quit.

A játékot a Commocore [Aqualique](https://commocore.itch.io/aqualique-10) című C64-es játéka ihlette.

Water Pump – L@M3rZ (LaM3rzLG) és Claude, 2026.
