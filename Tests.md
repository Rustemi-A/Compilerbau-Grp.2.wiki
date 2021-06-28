# Aufgaben
* Erstellung einer Testsuite an _Java-Files_, welche alle zu implementierenden Features beinhaltet
* Manuelle Übersetzung aller _Java-Files_ in die _abstrakte Syntax_
* Manuelle Übersetzung der _abstrakten Syntax_ in die _getypte abstrakte Syntax_
* Manuelle Übersetzung der _getypten abstrakten Syntax_ in den _abstrakten Bytecode_
* Automatisierte Tests, welche die implementierten Features anhand der Testdaten verifizieren

# Umsetzung
## Java-Files
Unter dem Pfad `Test/JavaClasses` sind die Beispiel-Java-Klassen mit den zu implementierenden Funktionen zu finden.
Die _Test-Klassen_ beinhalten hierbei die "Grenzfälle" der zu implementierenden Funktionen. 
Durch beliebiges Kombinieren der einzelnen Komponenten in den Klassen, kann eine abzählbar unendliche Menge an Java-Klassen erstellt werden.
Anhand der Induktion kann gezeigt werden, dass die Korrektheit dieser Klassen auf die der _Test-Klassen_ zurück zu führen ist.
Folglich wurde darauf verzichtet, komplexere Klassen zu testen und es wurde sich auf die "Basis-"_Test-Klassen_ beschränkt.