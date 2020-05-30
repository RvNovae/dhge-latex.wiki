**Hier eine kurze Anleitung für das Minted Package. Damit lässt sich Code mit Syntaxhervorhebung direkt in LaTeX einfügen.**

1. Python installieren
1. Sicherstellen, dass die Python Umbebungsvariable gesetzt ist
1. Pygments installieren (`pip install Pygments`)
1. `\usepackage	[cache=false]{minted}` in `build/package.config.tex` hinzufügen
1. `--shell-escape` flag im Compiler-Aufruf setzen
1. [Minted Kurz-Anleitung](https://www.overleaf.com/learn/latex/Code_Highlighting_with_minted#Colours_and_style_sheets) oder [Minted Documentation](https://ctan.mc1.root.project-creative.net/macros/latex/contrib/minted/minted.pdf) lesen

***

Bei Proxy-Problemen mit pip, kann auch das `Pygments.whl` file runtergeladen und dann mit pip installiert werden.  
[Pygments Download](https://pypi.org/project/Pygments/#files)