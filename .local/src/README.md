# 🧰 SARBS Quellenverzeichnis

**Hier liegen die Quellen der SARBS-Programme, die du selbst anpassen willst.**

Es ist das Stammverzeichnis für sämtliche Git-Projekte. Die SARBS-Programme sind
der wichtigste Teil davon; die Ordnerstruktur folgt den üblichen Empfehlungen.
Als SARBS-Nutzer lernst du die Zusammenhänge dabei spielerisch kennen.

Diese Anleitung gehört zu den SARBS-Dotfiles und wird nach `~/.local/src/README.md`
deployt. Die Quellordner daneben sind deine eigenen Git-Checkouts – pacman verwaltet
sie nicht.

> **Kurz gesagt**
>
> - **AUR-Paket** = fertiges Programm unter `/usr/bin`, Updates über pacman.
> - **Eigener Build** = deine Version unter `/usr/local/bin`, Updates machst du selbst.
> - **Für dauerhafte Anpassungen:** erst lokal bauen und testen, dann das AUR-Paket
>   entfernen. So kann kein Paket-Update deine Änderungen überschreiben.

## 1. Wozu ist dieses Verzeichnis da?

Viele SARBS-Programme kommen aus der Suckless-Welt. Bei ihnen steckt die Konfiguration
nicht in einer Datei unter `~/.config`, sondern direkt im Quellcode – meist in einer
`config.h`. Um solche Programme anzupassen, brauchst du eine Kopie des Quellcodes,
die dir gehört und die du bearbeiten kannst.

Genau dafür ist `~/.local/src` da. Beispielhaft sieht das so aus:

```text
~/.local/src/
├── README.md				← diese Anleitung
├── dotfiles/				← die SARBS-Dotfiles selbst
├── dotfiles-privat/		← eigene Angepasste Dotfiles (siehe dotfiles-sarbs)
├── dwmblocks-async/		← Beispiel: Quellen der Statusleiste
├── dmenu/					← Quellen des Application Launchers
├── DWM/					← Quellen des Window Managers
├── st-terminal/			← Quellen des Terminals
└── weitere/				← Eigene Programme oder Git-Pakete
```

`~/.local/src/dotfiles` ist das öffentliche Dotfiles-Repository,
`~/.local/src/dotfiles-privat` ist der Platz für eigene, nicht veröffentlichte
Anpassungen (siehe `dotfiles-sarbs`). Daraus werden die Dotfiles in dein Home
verlinkt. Mehr zu Dotfiles und Dotfile-Management zeige ich auf meinem
YouTube-Kanal.

Die anderen Ordner sind Programmquellen und gehören dir. Du entscheidest, was du
klonst, wann du baust und wann du aktualisierst.

Wenn du nichts anpassen willst, kannst du dieses Verzeichnis ignorieren. Die über
das AUR installierten Programme funktionieren ohne die Quellen.

## 2. Paket oder eigener Build?

|                            | AUR-Paket                     | Eigener Build               |
|----------------------------|-------------------------------|-----------------------------|
| **Wo liegt das Programm?** | `/usr/bin/<programm>`         | `/usr/local/bin/<programm>` |
| **Wer verwaltet es?**      | pacman                        | du (Git + Make)             |
| **Updates**                | `pacman -Syu` bzw. AUR-Helper | `git pull` + neu bauen      |
| **Deinstallation**         | `pacman -R <paket>`           | `sudo make uninstall`       |
| **Gedacht für**            | einfach benutzen              | dauerhaft anpassen          |

Die Makefiles der Suckless-Programme installieren standardmäßig nach `/usr/local`.
Die SARBS-AUR-Pakete installieren dagegen nach `/usr/bin`. Deshalb können beide
Versionen nebeneinander existieren.

In der Regel steht `/usr/local/bin` in `$PATH` vor `/usr/bin`. Dein eigener Build
gewinnt also. Prüfen kannst du das so:

```bash
command -v dwmblocks
# /usr/local/bin/dwmblocks  ← eigener Build
# /usr/bin/dwmblocks       ← AUR-Paket
```

## 3. Warum das AUR-Paket entfernen?

Wenn du ein Programm dauerhaft selbst anpasst, solltest du das AUR-Paket
entfernen, sobald dein lokaler Build läuft:

- Es liegen sonst zwei Versionen auf dem System.
- pacman aktualisiert weiterhin die alte Version unter `/usr/bin`, obwohl du sie
  gar nicht mehr benutzt.
- Nach einem Update ist unklar, welche Version tatsächlich läuft.

**Wichtig:** `makepkg -si` mit demselben Paketnamen ist für dauerhafte eigene
Änderungen der falsche Weg. Dabei trägt pacman deinen Build wieder als Paket ein,
und ein späteres AUR-Update kann ihn überschreiben. Für dauerhafte lokale Builds
ist `make install` nach `/usr/local` die sauberere Lösung.

Das AUR-Paket entfernst du erst, **nachdem** dein lokaler Build erfolgreich
installiert wurde. Falls beim Bauen etwas schiefgeht, bleibt das alte Programm
so lange funktionsfähig.

**Teilen lohnt sich:** Wenn deine Anpassung auch für andere interessant ist,
stell sie als Issue oder Pull Request auf Codeberg. Co-Maintainer sind willkommen –
Verbesserungen, die ich aufnehme, kommen allen zugute.

## 4. Quellen holen

Immer als normaler Nutzer klonen – **nie mit `sudo`**:

Meine eigenen SARBS-Repos liegen auf Codeberg:
[codeberg.org/Sergius](https://codeberg.org/Sergius). Das ist die offizielle
Quelle für meine Projekte (bis es einen eigenen Git-Server gibt). Einzelne
Upstream-Projekte können woanders gehostet sein.

```bash
cd ~/.local/src
git clone https://codeberg.org/Sergius/dwmblocks-async.git
```

Der Ordnername entspricht dem Upstream-Repository, nicht dem AUR-Paketnamen.
Aus `sarbs-dwmblocks-async-git` wird also `dwmblocks-async`.

## 5. Beispiel: dwmblocks-async anpassen

`dwmblocks-async` eignet sich gut als erstes Beispiel: Die Änderung ist klein, das
Ergebnis sofort sichtbar, und du musst keinen C-Code verstehen.

### 5.1 Was ändere ich wo?

Bei der Statusleiste gibt es zwei Ebenen:

| Was du ändern willst           | Wo?                                     | Neu bauen? |
|--------------------------------|-----------------------------------------|------------|
| Text/Format eines Blocks       | `~/.local/bin/statusbar/sb-*`           | nein       |
| Welche Blöcke angezeigt werden | `~/.local/src/dwmblocks-async/config.h` | ja         |
| Intervall, Signal, Trenner     | `~/.local/src/dwmblocks-async/config.h` | ja         |

Die Skripte unter `~/.local/bin/statusbar/` sind ganz normale Shell-Skripte. Wenn
du nur die Ausgabe eines Blocks ändern willst, reicht es, dort das passende Skript
zu bearbeiten. Das ist eine Dotfile-Änderung: Wenn du sie dauerhaft behalten willst,
sichere sie im Dotfiles-Repo bzw. für private Anpassungen in
`~/.local/src/dotfiles-privat/` (siehe `dotfiles-sarbs`).

### 5.2 Quelle holen

```bash
cd ~/.local/src
git clone https://codeberg.org/Sergius/dwmblocks-async.git
cd dwmblocks-async
```

Wenn der Ordner bereits existiert, nur hineinwechseln:

```bash
cd ~/.local/src/dwmblocks-async
```

### 5.3 `config.h` anpassen

Öffne `config.h` mit deinem Editor. Ganz oben findest du den Trenner zwischen den
Blöcken:

```c
#define DELIMITER "·"
```

Ändere ihn zum Beispiel in:

```c
#define DELIMITER "|"
```

Etwas weiter unten stehen die Blöcke:

```c
X("", "sb-clock", 60, 26) \
```

Die vier Werte bedeuten:

```c
X("Symbol", "Befehl", Intervall in Sekunden, Signal)
```

Ändere das Intervall der Uhr von 60 auf 10 Sekunden:

```c
X("", "sb-clock", 10, 26) \
```

> **Tipp:** In meiner Neovim-Konfiguration verschieben `Shift+J` und `Shift+K`
> ganze Zeilen nach unten bzw. oben. Damit kannst du Blöcke in `config.h`
> umsortieren, ohne die Backslashes zu verlieren.

Nach dem Speichern muss das Programm neu gebaut werden.

**Blöcke hinzufügen oder entfernen:** Die Zeilen sind mit Backslashes (`\`)
verbunden. Die letzte Zeile hat keinen Backslash. Wenn du eine Zeile hinzufügst,
achte darauf, dass alle Zeilen außer der letzten mit `\` enden. Die Signale müssen
zwischen 1 und 30 liegen und eindeutig sein. In der aktuellen `config.h` sind
alle Nummern bereits vergeben – aktiv oder im auskommentierten Bereich am Ende.
Nimm für einen neuen Block am besten das Signal eines auskommentierten Blocks, den
du nicht brauchst.

Das Modul `sb-help-icon` ist absichtlich der letzte Block. Wenn du neue Blöcke
einfügst, setze sie davor und lasse `sb-help-icon` am Ende – dann bleibt die
Backslash-Struktur übersichtlich.

### 5.4 Bauen

```bash
make
```

Das erzeugt `build/dwmblocks`, ändert aber noch nichts am System. `make` läuft als
normaler Nutzer, nicht mit `sudo`.

Wenn du komplett neu bauen willst, ist das die Kurzvariante:

```bash
make clean && make && sudo make install
```

`make clean && sudo make install` (oder `sudo make clean install`) funktioniert
auch, aber dann kompiliert Make als root und `build/` gehört anschließend root.
Das zusätzliche `make` als Nutzer vermeidet das.

Fehlende Abhängigkeiten sind selten, wenn das AUR-Paket vorher installiert war.
Falls `make` etwas vermisst:

```bash
sudo pacman -S --needed base-devel libxcb pkgconf
```

### 5.5 Installieren

```bash
sudo make install
```

Das installiert `/usr/local/bin/dwmblocks`. Prüfe danach, welche Version im `PATH`
liegt:

```bash
command -v dwmblocks
# /usr/local/bin/dwmblocks
```

Zeigt der Befehl noch `/usr/bin/dwmblocks`, hilft meist `hash -r`.

### 5.6 Statusleiste neu starten

Die alte Instanz läuft noch mit dem alten Binary. Beende sie und starte die neue:

```bash
killall -q dwmblocks
setsid dwmblocks &
```

`setsid` löst den Prozess vom Terminal, damit er beim Schließen des Terminals
weiterläuft. Prüfen:

```bash
pidof dwmblocks
```

Wenn die Statusleiste nicht erscheint, starte `dwmblocks` einmal im Vordergrund,
um Fehlermeldungen zu sehen:

```bash
killall -q dwmblocks
dwmblocks
```

Mit `Ctrl-C` beendest du den Vordergrundprozess wieder. Danach die Ursache beheben
und erneut `make` bzw. `sudo make install` ausführen.

Wenn du die SARBS-Neovim-Konfiguration nutzt, übernimmt der Autocmd in
Abschnitt 5.9 den Neustart automatisch. Die manuellen Befehle hier brauchst du
nur, wenn du einen anderen Editor verwendest oder den Zeitpunkt selbst
kontrollieren willst.

### 5.7 AUR-Paket entfernen

Wenn dein lokaler Build läuft und du ihn dauerhaft behalten willst:

```bash
sudo pacman -R sarbs-dwmblocks-async-git
```

Lies dir die Ausgabe von pacman an. Ich empfehle hier `-R` ohne `-s`: `-Rns`
würde zusätzlich ungenutzte Abhängigkeiten entfernen. Wenn eine Bibliothek nur
für das AUR-Paket installiert war, könnte sie deinem lokalen Build fehlen.
Wenn andere Pakete von `sarbs-dwmblocks-async-git` abhängen, verweigert pacman
die Entfernung – dann nicht mit `-Rdd` erzwingen, sondern zuerst die
Abhängigkeit klären.

Nach der Entfernung bleibt `/usr/local/bin/dwmblocks` bestehen. Dass es keinem
pacman-Paket gehört, ist gewollt:

```bash
pacman -Qo /usr/local/bin/dwmblocks
# Fehler: /usr/local/bin/dwmblocks gehört keinem Paket
```

### 5.8 Zurück zum AUR-Paket

Falls du deine Anpassung rückgängig machen willst:

```bash
cd ~/.local/src/dwmblocks-async
sudo make uninstall
```

Danach das AUR-Paket wieder installieren – je nach deinem AUR-Helper:

```bash
yay -S sarbs-dwmblocks-async-git
# oder: paru -S sarbs-dwmblocks-async-git
# oder: im AUR-Checkout: makepkg -si
```

### 5.9 Automatisch mit Neovim

In den SARBS-Dotfiles ist für diese Datei bereits ein Autocmd eingerichtet:

```text
~/.local/src/dwmblocks-async/config.h
```

Beim Speichern führt es `make && sudo make install` aus und startet die
Statusleiste neu. Du siehst den Build und die Installation direkt in Neovim;
Fehler kannst du korrigieren und einfach erneut speichern. Beim ersten Mal kann
eine Passwortabfrage für `sudo` erscheinen.

Das ist der bequemste Weg, wenn du die SARBS-Neovim-Konfiguration nutzt. Wer einen
anderen Editor verwendet, nimmt die manuellen Befehle aus Abschnitt 5.4 bis 5.6.
Grundlegende Vim-Kenntnisse sind hilfreich, aber keine Voraussetzung – die
manuellen Befehle funktionieren mit jedem Editor. Das Autocmd funktioniert nur,
wenn der Ordner genau `dwmblocks-async` heißt.

## 6. Eigene Änderungen und Updates

Wenn du den Quellcode nur liest und keine eigenen Änderungen machst, kannst du
regelmäßig aktualisieren:

```bash
cd ~/.local/src/dwmblocks-async
git status
git pull --ff-only
make
sudo make install
killall -q dwmblocks
setsid dwmblocks &
```

**Hinweis:** Das ist der vorsichtige Standardweg. Wie Updates für SARBS am besten
aussehen, ist noch nicht final – Wünsche und Ideen sind auf Codeberg willkommen.

Wenn du eigene Änderungen hast, reicht für den Anfang eine Sicherungskopie:

```bash
cp config.h config.h.bak
```

**Für Fortgeschrittene:** Ein eigener Git-Branch ist die bessere Lösung:

```bash
git switch -c meine-anpassungen
git add config.h
git commit -m "Meine Statusleisten-Anpassung"
```

Später kannst du deine Änderungen mit dem Upstream zusammenführen:

```bash
git fetch origin
git rebase origin/main
```

Konflikte musst du dabei selbst auflösen. Ein `git reset --hard` löscht deine
Änderungen – nur benutzen, wenn du das wirklich willst. Wer Branches und Rebases
beherrscht, kann den Branch auch direkt als Pull Request auf Codeberg einreichen.

## 7. Sicherheit

`sudo make install` führt Code aus dem Makefile mit root-Rechten aus. Das ist
notwendig, um nach `/usr/local/bin` zu schreiben, aber es bedeutet auch: Baue nur
Quellen, denen du vertraust!

- Clone und baue immer als normaler Nutzer, nicht als root.
- Prüfe bei unbekannten Quellen das Remote: `git remote -v`.
- Führe `sudo make install` nur in einem Ordner aus, den du selbst kontrollierst.
- `git clean -fdx` löscht alle nicht versionierten Dateien – vorsichtig verwenden.
- Wenn du geänderte Programme oder Quellen weitergibst, beachte die jeweilige
  Lizenz (bei den SARBS-Suckless-Tools meist MIT; `dwmblocks-async` steht unter
  GPL-2.0-or-later).

## 8. Häufige Stolperfallen

- **`make: pkg-config: command not found`** → `sudo pacman -S --needed pkgconf`
- **`Package xcb-atom was not found`** → `sudo pacman -S --needed libxcb`
- **`Permission denied` in `build/`** → Der Build wurde einmal als root ausgeführt.
  `sudo chown -R "$USER:$(id -gn)" ~/.local/src/<tool>` oder `sudo rm -rf build`,
  danach `make` als Nutzer.
- **Statusleiste zeigt alte Werte** → Alte Instanz läuft noch:
  `killall -q dwmblocks; setsid dwmblocks &`
- **`command -v` zeigt `/usr/bin/...`** → `hash -r` ausführen; prüfen, ob
  `/usr/local/bin` vor `/usr/bin` in `$PATH` steht.
- **AUR-Paket lässt sich nicht entfernen** → Ein anderes Paket hängt davon ab.
  Abhängigkeit prüfen, nicht erzwingen.
- **`config.h`-Änderung bewirkt nichts** → Wurde `make` und `sudo make install`
  ausgeführt? Bei Neovim: Autocmd-Pfad prüfen.

## 9. Kurzreferenz

```bash
# Quelle holen
cd ~/.local/src
git clone https://codeberg.org/Sergius/dwmblocks-async.git
cd dwmblocks-async

# Anpassen
$EDITOR config.h

# Bauen und installieren
make
sudo make install

# Statusleiste neu starten
killall -q dwmblocks
setsid dwmblocks &

# Prüfen
command -v dwmblocks
pidof dwmblocks

# AUR-Paket entfernen, wenn der lokale Build dauerhaft bleiben soll
sudo pacman -R sarbs-dwmblocks-async-git

# Lokalen Build wieder entfernen
sudo make uninstall
```

## 10. Hilfe

Wenn etwas nicht funktioniert, hilfreich sind:

- das Programm und der Befehl, der fehlgeschlagen ist,
- die vollständige Fehlermeldung,
- `git -C ~/.local/src/<tool> status`,
- `command -v <programm>`,
- `pacman -Q <paketname>` bzw. `pacman -Qo <pfad>`.

Änderungen, die für alle SARBS-Nutzer sinnvoll sind, gehören upstream – am besten
als Issue oder Pull Request auf Codeberg. Lokale Sonderfälle kannst du dagegen
dauerhaft in deinem eigenen Quellordner behalten.

---

Diese Anleitung ist selbst Teil der Dotfiles. Wenn du sie dauerhaft ändern willst,
ändere sie im Dotfiles-Repo unter `.local/src/README.md`; die Kopie unter
`~/.local/src/README.md` wird daraus erzeugt.

**Hardlinks:** Bei bestehenden Installationen werden die Dotfiles oft per Hardlink
in dein Home eingebunden. Dann sind `~/.local/src/dotfiles/...` und `~/...`
dieselbe Datei: Eine Änderung im Home landet direkt im Repo. Das ist praktisch,
aber ohne Commit geht sie bei einem `git reset` verloren.
