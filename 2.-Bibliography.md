**Every time you change one or more bibliography entries, you need to perform the following steps:**
1. Add a bibliography entry to bib.bib
2. Compile the project once (`pdflatex.exe -synctex=1 -interaction=nonstopmode "template".tex`, if compiled manually)
3. Run Biber (`biber.exe "template"`, if compiled manually)
4. Compile once more