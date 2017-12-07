Parser.y und Scanner.l sind unsere.

Ausführen der Skripte:

1. cmd öffnen und in entsprechenden Ordner wechseln in der die Dateien Parser.y und Scanner.l liegen.
2. flex Scanner.l
3. bison -dy Parser.y
4. gcc lex.yy.c y.tab.c -o a.exe
5. echo "1+2" | a.exe
