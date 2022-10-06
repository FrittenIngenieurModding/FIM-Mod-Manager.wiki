# Kurzanleitung zur Bedienung vom FIM Mod Manager für den Landwirtschafts Simulator 2022

Im Folgenden wird die grundlegende Funktionsweise vom Mod Manager für den Landwirtschafts Simulator 2022 (LS22) beschrieben.

**Hinweis: Der Mod Manager funktioniert nur mit installiertem Landwirtschafts Simulator 2022**

## Erster Start
Wird der Mod Manager zum ersten Mal gestartet, wird das folgende Fenster angezeigt.

![](https://fritteningenieur.de/wp-content/uploads/2022/10/erster_start_nosteam.png)

In der Regel findet der Mod Manager den Pfad zum Mod-Verzeichnis sowie zur gameSettings.xml automatisch. Sollten die Pfade nicht gefunden werden, sind die Felder leer, die Hinweistexte rot und die Schaltflächen mit den 3 Punkten neben den Textfeldern aktiviert. In diesem Fall müssen die Pfade manuell ausgewählt werden.

Wurde der LS22 über Steam installiert, kann der Haken bei **Landwirtschafts Simulator läuft über Steam** gesetzt werden. Bei einer normalen Installation muss der Pfad ausgewählt werden. Dies geschieht über die Schaltfläche mit den 3 Punkten neben dem leeren Textfeld. Es ist die **FarmingSimulator2022.exe** (wie im Bild) auszuwählen!

Ist die Prüfung der Datei erfolgreich, kann der Dialog mit der Schaltfläche **Speichern** geschlossen werden.

## Hauptfenster

![](https://fritteningenieur.de/wp-content/uploads/2022/10/main_form.png)

Das Hauptfenster ist in vier Bereiche unterteilt. Oben findet man die **Einstellungen** sowie alle Aktionen für Mod-Ordner bzw. Server. Zudem kann hier der LS22 gestartet werden (dazu später mehr). Mit der Schaltfläche Bugreport wird der Bugreport auf GitHub geöffnet. _Wenn Ihr Probleme habt, Euch weitere Features wünscht, oder Hilfe braucht, nutzt gerne den Bugreport oder die Discussions!_

Wenn Ihr meine Arbeit richtig toll findet, dann könnt Ihr gerne die Schaltfläche **Spenden** benutzen und mir einen Kaffee ausgeben! Vielen Dank schon jetzt an jeden Spender!

Der linke Bereich **Lokale Mods** zeigt den aktiven Mod-Ordner, welcher in der Verzeichnisstruktur dem Ordner **mods** entspricht. 

Im mittleren Fenster werden die Mods auf dem gewählten FTP-Server (Gameserver) angezeigt.

Rechts werden Informationen zu Mods angezeigt. Ein Doppelklick auf einen lokalen Mod füllt die Felder auf der rechten Seite.

**Hinweis: Dieses Feature funktioniert aktuell nur mit lokalen Mods!**

In der Statusleiste unten wird der aktuelle Status vom LS22 angezeigt. Auf dem Bild steht aktuell inaktiv. Der LS22 läuft also aktuell nicht. Wird er gestartet, wechselt die Anzeige zu aktiv und ist grün hinterlegt.

# Einstellungen
## FTP-Server anlegen

## Mod-Ordner verwalten
### Neue Mod-Ordner anlegen

Nicht selten kommt es vor, dass man mehrere Spielstände hat und entsprechend viele Mods zu den Spielständen. Daher bietet der Mod Manager die Möglichkeit beliebig viele Mod-Ordner anzulegen und zu verwalten.

Diese Option wird über die **Einstellungen** im Hauptfenster erreicht. Im neuen Fenster auf den Tab **Mod-Ordner** wechseln. Nun ist die nachfolgend gezeigte Ansicht zu sehen.

![](https://fritteningenieur.de/wp-content/uploads/2022/10/mod_ordner.png)

Über die Schaltfläche **Neuen Mod-Ordner anlegen** kann ein neuer Ordner angelegt werden. Hierzu muss der Name für den neuen Ordner eingetragen werden. Die Auswahl eines FTP-Servers ist optional. Dieser kann auch zu einem späteren Zeitpunkt eingetragen werden.

Ein Klick auf **Speichern** legt den neuen Mod-Ordner im Dateisystem an und trägt diesen im Mod Manager ein.

### Mod-Ordner bearbeiten
Um einen Mod-Ordner zu bearbeiten, muss dieser zunächst in der linken Liste mit einem Doppelklick ausgewählt werden. Nun können Name und FTP-Server angepasst werden. Die Änderungen werden mit **Speichern** übernommen.

### Mod-Ordner löschen

Um einen Mod-Ordner zu löschen, muss dieser zunächst in der linken Liste mit einem Doppelklick ausgewählt werden. Die Schaltfläche **Mod-Ordner löschen** löscht nach einer Rückfrage den Ordner inkl. aller Mods von der Festplatte!

**Achtung: Diese Aktion löscht den Mod-Ordner inkl. der Mods von der Festplatte!!!**


## GameSettings 

# Automatisches Update

Der FIM Mod Manager bietet die Möglichkeit eines automatischen Updates. Bei jedem Systemstart wird automatisch geprüft, ob auf GitHub eine neue Version verfügbar ist. Sollte eine neue Version verfügbar sein, wird dies durch die grüne Schaltfläche in der Taskleiste angezeigt. 

Ein Klick auf die Schaltfläche schließt den Mod Manager und öffnet den Updater, der automatisch die neuste Version herunterlädt und installiert. Anschließend wird der Mod Manager wieder gestartet. Der ganze Prozess dauert nur wenige Sekunden.