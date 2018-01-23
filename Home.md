Parser.y und Scanner.l sind unsere.

Ausführen der Skripte:

1. bash öffnen und in entsprechenden Ordner wechseln in der die Dateien Parser.y und Scanner.l liegen.
2. flex Scanner.l
3. bison -dy Parser.y
4. g++ symtab.cpp ast.c lex.yy.c y.tab.c -o a.out
5. ./a.out < testpl0.pl0
