**Zitat als Fußnote einfügen**

Dafür wird der `footcite` Befehl genutzt. Dieser bietet folgende Syntax: 
```
\footcite[Postnote]{literatur_id}
```

**Beispiel:** 
```
\footcite[S. 42]{mapi}
```

Alternativ kann nun auch der `supercite` Befehl verwendet werden:
```
\supercite[S. 42]{mapi}
```

***

**Bei jeder Änderung in `literatur.bib` müssen folgende Schritte durchgeführt werden:**
1. Das Projekt kompilieren (`pdflatex.exe -synctex=1 -interaction=nonstopmode "template".tex`)
1. Bieber ausführen (`biber.exe "template"`)
1. Das Projekt 2x kompilieren
***
Werden die oben genannten Schritte nicht durchgeführt, kommt es zu Darstellungsfehlern bei Zitaten und dem Literaturverzeichnis.

***

## Tipps
### Firma als Autor
Wird als "Autor" eine Firma verwendet, sollten doppelte `{}` in der `literatur.bib` verwendet werden.
Das bewirkt Wunder.
### Mehrere Autoren
Mehrere Autoren können mit `and` verknüpft werden. Beispielsweise: `author={Felix Prillwitz and Oliver Kogel and 谭九鼎}`