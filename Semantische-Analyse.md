Hier war die Aufgabe, die ungetypte Abstrakte Syntax zu typisieren. 
Während dem Typisierungsprozess wird außerdem auf semantische Korrektheit überprüft, das heißt die kontextsensitiven Nebenbedingungen, die von unserem Parser nicht überprüft werden können.


# getypte Abstrakte Syntax (`TypedAST.hs`)

Zuerst muss der Datentyp der ungetypten Abstrakten Syntax (AST) so erweitert werden, dass jedem Knoten des darunterliegenden Baumes ein Typrepräsentation hinzugefügt werden kann.
Dazu dient der Hilfstyp `data Typed ast = Typed U.Type ast` , wobei `ast` eine Typvariable ist und für den typisierten Knoten steht. Also hat eine typisierte Expression beispielsweise den Typ `Typed Expr`.
`U.Type` ist in unserem Fall nur ein String der den Namen des Typs enthält.

Nun wird der Datentyp des AST für `Class, Field, Method, Expr, StmtExpr und Stmt` neu definiert, wobei bei jedem rekursiven Verweis auf einen dieser Typen der oben beschriebene Hilfstyp eingesetzt wird. Also z. B.:
```haskell
data Stmt
	= ...
	| If (Typed Expr) (Typed Stmt) (Maybe (Typed Stmt))
	| ...
```
Auch kommt bei der Expression der Fall `StaticClass` hinzu, um Zugriffe auf statische Klassen zu ermöglichen.


# Semantische Analyse (`TypeCheck.hs`)

Da die Datentypen für die ungetypte und getypte AST oft gleiche Namen und Konstruktoren haben, werden die getypten mit dem Präfix `T` importiert.

## Hilfsfunktionen /-typen

Hier werden zuerst einige Funktionen zum Extrahieren von Feldern aus dem ungetypten AST definiert.

Auch wird die Funktion `~=` definiert, die unsere Java-Typ-Repräsentation auf "Java-Gleichheit" überprüft. Z. B. ist `null` in jedem nicht primitivem Typ enthalten.

Da später bei der eigentlichen Analyse manchmal die aktuelle Klasse benötigt wird (z. B. bei Zugriff auf Instanzfelder), muss die aktuelle Klasse von fremden Klassen unterschieden werden. Um dies typsicher zu gestalten wird der Typ `ClsList` eingeführt, der sowohl die aktuelle Klasse (`this` in Java), als auch alle anderen Klassen enthält.
Auch werden einige Hilfsfunktionen hierfür definiert (`this, allClss, findClass`).

Während die anderen Teile des Compilers mit Runtime Exceptions bei Fehlern arbeiten, wird in diesem Modul `Either` verwendet mit String als Error-Case.
Die Funktion `typeCheck` kapselt dies und ermöglicht nach außen hin ein Arbeiten mit Exceptions. Außerdem wird die Class-Liste befüllt.
Hier werden auch Klassen von `java.lang`, die in Java ohne import verwendet werden können, hinzugefügt damit diese auch im Source Code genutzt werden können (`Object, String`).

Auch wird hier der Datentyp `Context` definiert, der später angibt, ob sich der Typchecker gerade in einer statischen Methode, Konstruktor oder Instanzmethode befindet.

Als letztes wird noch ein Hilfstyp für die eigentlichen Funktionen der semantischen Analyse definiert: `TypeChecker u t`, wobei `u` und `t` Typvariablen für den Datentyp des ungetypten bzw. des getypten AST sind.
Also zum Beispiel `TypeChecker Class T.Class` für die Funktion der Analyse von `Class`. Zurückgegeben wird entweder eine Fehlermeldung oder der Typisierte Teil des AST (`Either String (T.Typed t)`).


## Semantische Analyse

Hier gibt es für `Class, Field, Method, Expr, StmtExpr und Stmt` jeweils eine Funktion vom Typ `TypeChecker u t`, die das jeweilige Element analysiert und typisiert. 
Als Parameter bekommt die Funktion zuerst die Symboltabelle `symtab`, die alle lokalen Variablen mit Namen und Typ enthält. Das nächste Argument ist die Klassenliste, die alle zugreifbaren Klassen enthält (+ java.lang.{Object, String}, im Javacode ohne 'java.lang').
Das vorletzte Argument ist der aktuelle Kontext.
Darauf kommt das Element des ungetypten AST.

Generell ist der Ablauf der Analyse immer gleich, wobei alle Schritte je nach Fall nicht nötig ausgeführt werden):

1. Lokale Variablen werden der Symboltabelle hinzugefügt.
2. Der Typchecker wird rekursiv auf Kindelemente angewandt (mit der Tabelle aus 1.)
3. Die resultierenden Typen aus 2. werden auf Bedingungen überprüft. Bei Erfolg wird das typisierte Element zurückgegeben, andernfalls eine Fehlernachricht.

Im Folgenden soll nur auf besondere Fälle eingegangen werden.

### Statements

**Block:** Hier gibt es die Hilfsfunktionen `mightReturn` und `willReturn`, die angeben, ob sich in einem Block ein return-Statement befindet. Nur in diesem Fall kann der Block einen Typ, der nicht `void` ist, haben.
Sind in einem Block mehrere Statements, muss

1. sichergestellt werden, dass nur das letzte Statement returnt,
2. bei Variablendeklaration die Symboltabelle gefüllt und
3. falls mehrere Statments returnen könnten (z. B. mehrere Ifs), die Typen übereinstimmen.


### Statement-Expressions

**Assign:** Hier muss neben dem Typcheck noch überprüft werden, ob ein finales Feld verändert wird. Dies kann nur der Fall sein wenn `exprLeft` der Fall `LocalOrFieldVar` oder `InstVar` ist. Falls der Typchecker im Kontext des Konstruktors ist, muss es jedoch erlaubt werden.

**New / MethodCall:** Hier muss neben den Typen der Parameter auch überprüft werden, ob ein Konstruktor bzw. eine Methode mit derselben Anzahl an Parametern und denselben Typen existiert, wie im Konstruktor-/ Methodenaufruf angegeben wurde. Die Funktion `matchParams` übernimmt dies.
Bei Methode wird außerdem auf passenden Namen und Kontext überprüft.


### Expressions

**Binary:** Bei einem binären Ausdruck ist der resultierende Typ je nach Operator verschieden: `10 + 2 :: int` und `10 == 2 :: boolean`. Dies wird hier überprüft.

**LocalOrFieldVar:** Hier werden folgende drei Schritte nacheinander ausprobiert, wobei der erste funktionierende Fall die Funktion erfolgreich beendet:

1. Lokale Variablen in `symtab`
2. Instanzfelder (mit Überprüfung auf Kontext)
3. Statische Klassen (Hier wird dann auch der neue Fall aus dem typisierten AST `StaticClass` zurückgegeben)

**InstVar:** Auch hier wird auf Kontext überprüft.

## java.lang Klassen

Schließlich sind noch einige Standard-Klassen definiert, damit diese Typen im Code verwendet werden können (da wir keine imports haben).

