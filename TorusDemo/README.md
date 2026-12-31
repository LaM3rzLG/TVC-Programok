# Torus Demo 1.0

<img src="kepek/torusdemo.png" alt="TORUS TVC DEMO" width="50%">

**3D techdemó Videoton TV-Computerre és a TVC 256K++ kártyára.**

Egy arany tórusz útja egy vonalas tájon, egy csövön és egy városon át, és még tovább: 16 színű 3D, végig zenére
szinkronizálva. A végét nem áruljuk el. A töltés alatt sem kell unatkozni: Ede gondoskodik róla.

![Töltés Edével](kepek/toltes.png)
![A csőben](kepek/cso.png)
![Város](kepek/varos.png)
![Krómtórusz](kepek/krom.png)

## Mi kell hozzá

- **TV-Computer 64 KB memóriával**,
- **TVC 256K++ kártya** (dikdom kártyája; 0.24-es firmware-rel kipróbálva) – nélküle a demó csak kiírja, hogy szükség van rá,
- **FAT32-es pendrive** a kártyában,
- a hanghoz a **kártya hangkimenete**: a zene a kártya SID-jén szól.

Valódi gépen kipróbálva. Emulátorban: freeTVC, bekapcsolt 256K++ kártyával.

## Indítás

1. Másold a `torus1.cas` és a `torus.bin` fájlt a pendrive gyökerébe (mappa nélkül, átnevezés nélkül).
2. Dugd a pendrive-ot a kártyába, és kapcsold be a gépet.
3. `LOAD "TORUS1"` – ha nem indul el magától: `RUN`

## Amire figyelni kell

- A demó nagy része menet közben töltődik be: a pendrive maradjon bent, amíg a töltés eléri a 100 %-ot.
- Az első kör kb. 5 és fél perc. A végén a demó magától újraindul, akkor már töltés nélkül.
- Ami az elején hibának látszik, az a demó része.
- Ha a keret lila, és a demó megáll: a `torus.bin` hiányzik a pendrive-ról, vagy hibás a másolat.

## Tartalom

| Fájl | Mi ez |
|---|---|
| `torus1.cas` | a demó programja |
| `torus.bin` | a demó adatai, tömörítve (4,1 MB) |
| `OLVASSEL.txt` | rövid leírás |
| `kepek/` | a kiadási kép és képernyőképek |

## Hogyan működik?

A képet a kártya rajzolja: vonalakat és háromszögeket, 256 × 240-es, 16 színű képre, kettős puffereléssel, másodpercenként
25 képpel. A 3D jelenetek nem videók: a testek koordinátákból épülnek fel, részben előre kiszámolt táblákból, részben a
TV-Computer Z80-as processzora számolja őket menet közben. A táj, a cső gyűrűi és a takarás élőben készül. A tömörített
adatokat a kártya bontja ki a saját 8 MB-os memóriájába. A program TRSE-ben (Turbo Rascal) és Z80 assemblyben készült.

## English

**Torus Demo** – a 3D tech demo for the Videoton TV-Computer (64 KB) with the **TVC 256K++ card** (tested with firmware
0.24). 16-colour 3D scenes at 25 frames per second, synchronised to music played on the card's SID. Copy `torus1.cas` and
`torus.bin` to the root of a FAT32 USB drive, plug it into the card, then type `LOAD "TORUS1"` (and `RUN` if it does not
start by itself). Keep the drive plugged in until loading reaches 100 %. The first run takes about 5.5 minutes, then the
demo restarts without loading. Tested on a real machine.

A TVC 256K++ kártya: dikdom (Vass Sándor), https://github.com/dikdom/tvc256kplusplus

Torus Demo – L@M3rZ (LaM3rzLG), 2026.
