# Cursor 1.0

<img src="kepek/cursor.png" alt="CURSOR TVC GAME" width="50%">

**Te vagy a villogó kurzor – ugrálj, pörögj és gurulj végig a feliratokból és vonalakból épült pályán.**

A játék deybacsi [Cursor](https://deybacsi.itch.io/cursor) című, eredetileg C64-es hangulatú programjának TVC-s
változata. A teljes eredeti pálya benne van (kb. 20 × 5 képernyőnyi terület), minden irányba görgetve, a kocka pedig
ugyanúgy pörög a levegőben, gurul és pattan a sarkán, mint az eredetiben. A feliratokat „TVC-sítettük”: a TVC saját
betűkészletével jelennek meg, ékezetekkel együtt, a Commodore helyett a Videotonról szólnak, és van benne egy piros
VIDEOTON logó is.

![Kezdés](kepek/kezdes.png)
![Lépcső](kepek/lepcso.png)
![VIDEOTON logó](kepek/videoton.png)

Videó (20 mp): [cursor_tvc_20mp.mp4](cursor_tvc_20mp.mp4)

## Mi kell hozzá

- **TV-Computer 64 KB memóriával** (32K-s gépen nem fut: a program a felső 16 KB-ot is használja),
- lemezegység / SD Dual / NanoSD, vagy kazettás betöltéshez a `CURSOR.CAS`.

Emulátorban (freeTVC, lemezről) sokat kipróbálva, SD-kártyáról és **valódi gépen még nem** – ha kipróbálod, szívesen veszem a visszajelzést.

## Indítás

| Honnan | Mit kell tenni |
|---|---|
| **Lemezről** (floppy vagy lemezkép) | tedd be a `CURSOR.dsk`-t, BASIC-ben `LOAD "CURSOR"` – a játék magától elindul |
| **SD-kártyáról** (SD Dual, NanoSD) | a kártyára a `CURSOR.CAS`, aztán `LOAD "CURSOR"` (NanoSD-n a menüből is) |

## Kezelés

| Gomb | Mit csinál |
|---|---|
| **O** / **P** vagy balra / jobbra (nyilak, belső joystick) | mozgás – lendülettel; ugrás közben pörgeti a kockát |
| **Q** vagy fel, tűz, szóköz | ugrás – minél tovább nyomod, annál magasabbra |
| **ESC** | újrakezdés |

## Amire figyelni kell

- Ha leesel a pályáról, a játék elölről kezdődik.
- A kocka a betűkön is megáll, a betűk lépcsőnek is jók – van, ahol csak így lehet továbbjutni.
- Néhol láthatatlan fal van (mint az eredetiben).

## Tartalom

| Fájl | Mi ez |
|---|---|
| `CURSOR.CAS` | a játék (TVC program) |
| `CURSOR.dsk` | lemezkép, rajta a `CURSOR.CAS` |
| `cursor_tvc_20mp.mp4` | 20 másodperces videó (freeTVC-ben felvéve) |
| `kepek/` | a kiadási kép és képernyőképek |

## Hogyan működik?

4 színű grafikus módban (256 × 240, fekete–zöld–fehér–piros) fut. A görgetés a TVC hardveres képernyő-kezdőcímével
történik: vízszintesen 4, függőlegesen 4 képpontos lépésekben, és lépésenként csak a belépő oszlopot vagy sort rajzolja
ki – így minden képkockában marad idő a kocka mozgatására. A pálya (630 × 153 karakter) tömörítve 8,5 KB, az ütközés
képpontra pontos. TRSE-ben (Turbo Rascal) készült, Bery (Bertók Zsolt) GE unitjával.

## English

**Cursor** – a TVC (Videoton TV-Computer) version of deybacsi's [Cursor](https://deybacsi.itch.io/cursor): you are the
blinking cursor, jumping, spinning and rolling through a level made of text and lines. The full original level is
included with 4-way hardware scrolling, the texts are redrawn with the TVC's own character set and tell about the TVC
instead of the C64. Needs a 64 KB TVC. Start with `LOAD "CURSOR"`. Keys: O / P (or arrows, internal joystick) move,
Q (or up, fire, space) jumps, ESC restarts.

Az eredeti játék és pálya: deybacsi (https://deybacsi.itch.io/cursor). A TVC-s adatok forrása: tvc.homeserver.hu.

Cursor – L@M3rZ (LaM3rzLG), 2026.
