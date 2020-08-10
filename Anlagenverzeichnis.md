### wird automatisch generiert
* hierbei gilt zu beachten
    * die Anlage muss sich in einer Umgebung vom Type `figure` oder `table` befinden
    * die Anlage benötigt eine Beschriftung `\caption{}`
* ein Label ist nicht nötig für eine automatischen Erstellung im Anlagenverzeichnis
* der vorgefertigte Befehl `\dhgefigure`, kann verwendet werden, da dieser beide Anforderungen erfüllt

#### Beispiel:
```
\begin{table}
    \caption{TestBeschriftung}
    \begin{tabular}{c | c}
        1 & 1 \\
    \end{tabular}
\end{table}
``` 