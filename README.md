<img src="logo.png" alt="" width="96">

# *phyla*

*English below.*

Interaktive Bestimmungsschlüssel für Windows, Mac und Linux, von Niklas Schwarzer.

| System | Download (Version 1.12.0 Beta) |
|---|---|
| **Windows** 10 oder 11 | **[⬇ phyla-Setup.exe](https://github.com/niklas-s-git/phyla-download/releases/latest/download/phyla-Setup.exe)** (27 MB) |
| **Mac** mit Apple-Chip (M1 oder neuer), ab macOS 13 | **[⬇ phyla-macOS.dmg](https://github.com/niklas-s-git/phyla-download/releases/latest/download/phyla-macOS.dmg)** (35 MB) |
| **Linux**: Ubuntu ab 22.04, Debian ab 12, Mint ab 21 | **[⬇ phyla-Linux.deb](https://github.com/niklas-s-git/phyla-download/releases/latest/download/phyla-Linux.deb)** (207 MB) |
| **Linux**: andere, 64 Bit | **[⬇ phyla-Linux.tar.gz](https://github.com/niklas-s-git/phyla-download/releases/latest/download/phyla-Linux.tar.gz)** (262 MB) |

*phyla* ist eine **Beta**: Es enthält noch Fehler, und manches wird sich ändern. Am meisten erprobt ist die Version für Windows; sie ist auch neuer als die für Mac und Linux. PRÜFE REGELMÄßIG AUF UPDATES.

Der Code wurde fast ausschließlich von Claude Opus 5.5 und 5.6 geschrieben. Ideen zur Funktionsweise und Layout stammen von mir. 

## Was *phyla* kann

- **Bestimmen** mit dichotomen Schlüsseln oder Matrixschlüsseln, mit Bildern und Infos zu den Taxa
- **Protokoll** der Bestimmungen mit Fotos und Fundorten, Export als CSV 
- **Eigene Schlüssel** schreiben oder aus Text, PDF und Fotos importieren
- **Lernen** mit Karteikarten zu den Taxa
- **Stammbäume** zeichnen, importieren und mit Schlüsseln vergleichen

Mitgeliefert werden 18 Schlüssel zu den europäischen Insektenordnungen und zugehörigen Familien. 
Bestimmungsschlüssel aus Büchern, Skripten und PDFs sind meistens urheberrechtlich geschützt. Importiere nur Vorlagen, die du benutzen darfst, und gib sie nur mit Zustimmung der Rechteinhaber weiter.

## Installieren

*phyla* ist noch nicht digital signiert. Windows und macOS warnen deshalb beim ersten Mal.

**Windows:** `phyla-Setup.exe` öffnen; Administratorrechte sind nicht nötig. Meldet Windows »Der Computer wurde durch
Windows geschützt«, startet **Weitere Informationen › Trotzdem ausführen** die Installation. Erscheint später beim Start
»Failed to start embedded python interpreter«, hat wahrscheinlich ein Virenscanner Dateien von *phyla* in Quarantäne
verschoben.

**Mac:** `phyla-macOS.dmg` öffnen und *phyla* auf »Programme« ziehen. *phyla* einmal öffnen; macOS meldet, dass es den
Entwickler nicht überprüfen kann. Dann unter **Systemeinstellungen › Datenschutz & Sicherheit** ganz unten **Dennoch öffnen**
wählen (vor macOS 15 geht auch Rechtsklick auf *phyla* › **Öffnen**).

**Linux:** Die `.deb`-Datei per Doppelklick oder mit `sudo apt install ./phyla-Linux.deb` installieren. Bei anderen Systemen
`phyla-Linux.tar.gz` entpacken und darin `./installieren.sh` ausführen.

## Deine Daten

Bestimmungen und Fotos bleiben auf deinem Rechner, im Ordner `Dokumente/phyla`, auch nach dem Deinstallieren. Bilder,
Karten und Namen holt *phyla* aus dem Internet, unter anderem von Wikimedia Commons, iNaturalist, GBIF und OpenStreetMap.

---

# English

Interactive identification keys for Windows, Mac and Linux, by Niklas Schwarzer.

| System | Download (version 1.12.0 beta) |
|---|---|
| **Windows** 10 or 11 | **[⬇ phyla-Setup.exe](https://github.com/niklas-s-git/phyla-download/releases/latest/download/phyla-Setup.exe)** (27 MB) |
| **Mac** with Apple chip (M1 or newer), macOS 13 or later | **[⬇ phyla-macOS.dmg](https://github.com/niklas-s-git/phyla-download/releases/latest/download/phyla-macOS.dmg)** (35 MB) |
| **Linux**: Ubuntu 22.04+, Debian 12+, Mint 21+ | **[⬇ phyla-Linux.deb](https://github.com/niklas-s-git/phyla-download/releases/latest/download/phyla-Linux.deb)** (207 MB) |
| **Linux**: others, 64-bit | **[⬇ phyla-Linux.tar.gz](https://github.com/niklas-s-git/phyla-download/releases/latest/download/phyla-Linux.tar.gz)** (262 MB) |

*phyla* is a **beta**: it still contains bugs, and some things will change. The Windows version is the best tested
and also newer than the ones for Mac and Linux. CHECK FOR UPDATES REGULARLY.  

The code was almost exclusively written by Claude Opus 5.5 and 5.6. Ideas about functions and layout are my own. 

- **Identify** with dichotomous or matrix keys, with pictures and information on the taxa
- **Log** your identifications with photos and localities, export as CSV 
- **Write your own keys** or import them from text, PDFs and photos
- **Learn** taxa with flashcards
- **Draw phylogenetic trees**, import them and compare them with keys

It comes with 18 keys (in German) on the European insect orders and their respective families. Identification keys from books, scripts and PDFs are usually protected by copyright. Only import sources that you are allowed to use and only pass them on with the permission of the copyright holder. 

## Installing

*phyla* is not digitally signed yet, so Windows and macOS warn you the first time.

**Windows:** open `phyla-Setup.exe`; no administrator rights needed. If Windows says it "protected your PC", choose
**More info › Run anyway**. If *phyla* later reports "Failed to start embedded python interpreter", an antivirus program has
probably moved some of its files to quarantine.

**Mac:** open `phyla-macOS.dmg` and drag *phyla* to "Programme" (Applications). Open *phyla* once; macOS says it cannot verify
the developer. Then go to **System Settings › Privacy & Security** and choose **Open Anyway** at the bottom (before macOS 15 you can also
right-click *phyla* › **Open**).

**Linux:** install the `.deb` with a double-click or `sudo apt install ./phyla-Linux.deb`. On other systems unpack
`phyla-Linux.tar.gz` and run `./installieren.sh` inside it.

**Your data** stays on your computer in `Documents/phyla`. Pictures, maps and names are loaded from the internet.

---

Prüfsummen / checksums (SHA-256):

```
d14b454b701438d9eb6eee7c7010d33f20222c8d9c91991088fd7a4aa03315f0  phyla-Setup.exe
8c8639ab09c52d24d875e2c6dcdd7318ddac96e6d86570fe9df9eeb9ac3c75ec  phyla-macOS.dmg
0ba60a76618b2913f09421bc9e5a3aa6d45cb8589107ad9595dce5d0fa21d5a2  phyla-Linux.deb
3fddaa9339c510f516e49f85847061ec5719a3d0d3f0a8396e77f7da3058891a  phyla-Linux.tar.gz
```

© Niklas Schwarzer. Lizenzen der enthaltenen Software / licences of the bundled software:
[Windows](licenses/Windows.txt), [Mac](licenses/macOS.txt), [Linux](licenses/Linux.txt)
