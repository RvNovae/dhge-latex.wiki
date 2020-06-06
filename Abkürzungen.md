# Abkürzungen
werden in `abKurz.tex` eingetragen. Jede Abkürzung wird mit folgender Syntax versehen: 
```
\acro {1} [2] {3}
```
1. ID der Abkürzung, damit wird im Fließtext später referenziert. 
2. Die Abkürzung selbst
3. Der ausgeschriebene Begriff

Beispielweise:
```
\acro {dhge} [DHGE] {Duale Hochschule Gera Eisenach}
```

Im Fließtext wird dann mit
```
\ac{dhge}
```
die Abkürzung aufgerufen.
Das Abkürzungsverzeichnis wird dann automatisch erstellt.

***

Für mehr Informationen kann die [Acronym Package Documentation](https://ctan.mc1.root.project-creative.net/macros/latex/contrib/acronym/acronym.pdf) gelesen werden