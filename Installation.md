## 1 LaTeX Installation
Eine Installation von MikTeX über [proTeXt](https://www.tug.org/protext/) wird empfohlen.
Als Editor bieten sich beispielsweise [TeXstudio](https://www.texstudio.org/) und [Visual Studio Code](https://code.visualstudio.com/) an.

## 2 Setup
1. Das Repository downloaden, clonen, oder die Template Funktion nutzen, um ein eigenes Repository zu erstellen.
1. Mit der Update-Datei (OS abhängig .bat/.sh) kann das Template aktualisiert werden
* ### **ACHTUNG** die Update-Datei (entsprechend OS) 
    * **überschreibt** die Dateien im build Ordner
        * eigene Anpassungen sollten über die Dateien im Root-Ordner geschehen
    * **löscht** die mit git in Zusammenhang stehenden Ordner und Dateien (.git, .gitignore, .gitkeep)

Das Projekt sollte sich nun bauen lassen.

Wir empfehlen den `latexmk` Befehl zum kompilieren des Projekts (erfordert eine Perl Installation).