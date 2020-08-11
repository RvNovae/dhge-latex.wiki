```latex
\dhgefigure[1]{2}{3}{4}{5}[6][7]
```
kann mit bis zu sechs Argumenten aufgerufen werden:
1. **Optional** Float Position, standardmäßig `h`
1. Relativer bild-path mit oder ohne Dateiendung (relativ zum `./assets/img` Ordner, kann in `template.tex` angepasst werden)
1. `\includegraphics` Optionen (leer lassen für Standard)
1. Bildunterschrift
1. Label für die Figure/Grafik
1. **Optional:** ID
1. **Optional:** "Postnote", beispielsweise um Seitenzahlen anzugeben

**Beispiel:**
```latex
\dhgefigure[h]{mapi_outgoing_illustration}{scale=0.75}{Absenden einer MAPI Nachricht}{fig:mapi}[mapi][S. 17ff]
```

***

Wir empfehlen den Befehl als Snippet im Text-Editor zu hinterlegen.
In Visual Studio Code kann ein Snippet folgendermaßen konfiguriert werden:
1. _CTRL+Shift+P_
1. `Preferences: Configure User Snippets`
1. bereits existierenden latex Snippet File auswählen **oder** `New Global Snippets File`...
1. Snippet einfügen:
```json
"DHGE Figure": {
    "prefix": "dhgefigure",
    "body": "\\dhgefigure[H]{${1:filename}}{scale=${6:1.0}}{${2:Caption}}{fig:${3:label}}[${4:biblatex_id}][${5:Postnote}]",
    "description": "Insert \\dhgefigure"
}
```
