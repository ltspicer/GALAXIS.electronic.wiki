Ich hatte leider unter Win10 32bit das Problem, das PythonGit nicht funktionierte.

Dies wird für den automatischen Update gebraucht.

Ich schaffte es nicht, das zum laufen zu bringen.

Die aktuelle Version von Hand runterladen sollte aber funktionieren.

Das Spiel selber läuft auch ohne das.

Bei weiteren Probleme unter Windows, benutzt einfach die galaxis.exe.

Unter Win10 und 11 (beide 64bit) konnte ich keine Probleme feststellen.

Der Updater ist bei den "exe Versionen" in einer Batch Datei (updater.bat). Diese habe ich bis Win7 runter getestet.

Es lohnt sich allemal, einen Blick in die Anleitung.txt zuwerfen.

Da ist auch Beschrieben, welche Einstellungen in der config.ini gemacht werden können.

zBsp die Sprache oder den standard Start ändern.

Ich bin über jegliche Rückmeldung froh. Bitte melden, wenn ihr ein Problem oder auch Anregung habt.

**Installationsanleitung**

**English**

Installation:

Windows users must install Python 3.7 or higher (see https://bodo-schoenfeld.de/installation-von-python-unter-windows-10/ ).

It's important to set mark „Add Python 3.x to PATH“ there.

Reboot after installation!

Or start directly galaxis.exe (no Python is needed).

Virus warnings can only arise with the exe. But this is 100% virus-free!

Python3.x should already be pre-installed in Linux systems. However, possibly pip3 has to be installed afterwards (sudo apt install python3-pip).

Unzip the zip and start galaxy.py in the resulting directory (Linux users have to select "run in terminal").

Missing libraries should be installed automatically on first start.

In Linux, if no "run in terminal" option is available or a launcher is created, run starter.sh (adjust the path).

Or create launcher with command line (e.g. MATE Desktop):

mate-terminal -e /home/user/galaxis.electronic/starter.sh # Adjust the path!

The terminal is only necessary for the online game so that the chat is displayed.

You can adjust the language in the config.ini (language = en).

The config.ini file and the data directory are always necessary.

----------------------------------------

**Deutsch**

Installation:

Windows-User müssen Python 3.7 oder höher installieren (siehe https://bodo-schoenfeld.de/installation-von-python-unter-windows-10/ ).

Es ist wichtig, ein Häkchen bei „Add Python 3.x to PATH“ zu setzen.

Nach der Installation einen Reboot machen!

Oder gleich galaxis.exe starten (keine Python Installation notwendig).

Virenwarnungen können nur bei der exe entstehn. Das rührt davon, weil die py ohne Zertifikat compiliert wurde. Diese ist aber 100% virenfrei!

In Linux Systemen sollte Python3.x bereits vorinstalliert sein. Allerdings muss da möglicherweise pip3 nachinstalliert werden ( sudo apt install python3-pip ).

Zip entpacken und galaxis.py im entstandenen Verzeichnis starten (in Linux "im Terminal ausführen" auswählen).

Fehlende Bibliotheken sollten beim Erststart automatisch installiert werden.

In Linux, wenn keine Option "im Terminal ausführen" zur Verfügung steht oder ein Starter angelegt wird, starter.sh (den Pfad anpassen) ausführen.

Oder Starter anlegen mit Befehlszeile (zBsp MATE Desktop):

mate-terminal -e /home/user/galaxis.electronic/starter.sh # Den Pfad anpassen!

Das Terminal ist nur für das online Game notwendig, damit der Chat angezeigt wird.

Die Sprache kann in der config.ini eingestellt werden (language = de).

Die config.ini Datei und das Verzeichnis data sind immer notwendig.
