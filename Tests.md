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

## Abstrakte Syntax

## Getypte Abstrakte Syntax

## Abstrakter Bytecode

## Automatisierung
Der automatisierte Test befindet sich in der Datei `HaskellTests.hs`.
Hierbei handelt es sich um ein Programm, welches alle Tests hintereinander ausführt.
Aufgrund der Beschränkung auf die Kommandozeile, können die Tests nicht farblich ausgewertet werden.
Daher wurden die Tests derart implementiert, sodass bei Gelingen eines Tests dieser `true` zurück liefert und bei Fehlschlag `false`.
Bei Ausführung des Tests, werden die Features anhand der oben genannten Reihenfolge gegenüber den Testdaten verifiziert.
Sollte eine `Exception` innerhalb eines _Features_ auftreten, so bricht der gesamte Test ab.
Für die einzelnen Test wurden Funktionen implementiert, welche das _Testdatum (korrektes Ergebnis)_ als eines der _Parameter_ akzeptiert.
Den anderen _Parameter_ stellt die _Eingabe_, des zu testenden _Features_, dar.
Jede implementierte Funktionen führt daraufhin das _Feature_, auf Basis des _Eingabedatums_, aus und verifiziert die Gleichheit des berechneten Ergebnisses, mit dem zu erwartenden Ergebnis.
Das Ergebnis dieser _Verifikation_ wird wie bereits erwähnt, anhand eines _boolschen Wertes_ dargestellt.