# Aufgabe
Die Aufgabe des Scanners ist die Zerlegung des _Eingabestrings_, welcher aus dem Inhalt des _Java-Files_ besteht, in die definierten Tokens.
Diese Tokens werden anschließend an den Parser "übergeben", sodass dieser mit der vorgegebenen Grammatik validieren kann, ob es sich hierbei um ein Element dessen Sprache _(Java)_ handelt.
Falls der Token eine Zeichensequenz erhält, welcher er kein Token zuweisen kann, so soll dieser an der besagten Stelle abbrechen.
Falls der Parser die Sequenz an Tokens nicht durch seine Grammatik erzeugen kann, so soll dieser einen Fehler ausgeben.

# Scanner
Der Scanner wurde direkt mithilfe einer _Haskell-Funktion_ namens `scan` mit der folgenden Signatur implementiert: `scan :: String -> [Token]`. 
Die gesamte Funktion ist in der Datei _Scanner.hs_ zu finden.

Beispiel:
```haskell
can [] = []
scan (c:cs)
      | isSpace c = scan cs
      | isAlpha c = lexChars (c:cs)
      | isDigit c = lexNum (c:cs)
scan ('/':'/':cs) = scan rest
        where rest = 
                        let 
                              getTail ('\n':xs) = xs
                              getTail (x:xs) = getTail xs
                        in getTail cs     
scan ('&':'&':cs) = TOKEN_AND : scan cs
scan ('|':'|':cs) = TOKEN_OR : scan cs
```

# Parser
Der Parser wurde mithilfe des Tools _Happy_ erstellt. 
Die entsprechende Grammatik ist in der Datei _Parser.y_ zu finden.
Wichtig hierbei ist zu beachten, dass der Parser zuerst den "Token-Stream" in den Typ `ClassHybrid` umwandelt.
Dabei kann der Parser sowohl Attribute, als auch Methoden und Konstruktoren in einer beliebigen Reihenfolge einlesen.
Diese werden in dem Typ `ClassHybrid` in der selben Liste gespeichert.
Anschließend wandelt die Funktion `hybridClassToClass` die Funktion in den Typ `Class` um.
Dies gelingt mithilfe der Funktionen `getAttris`, `getKonst` und `getMethod`, welche die entsprechenden Typen aus der gemeinsamen Liste filtern und in separaten Listen abspeichern.
Sobald diese voneinander getrennt wurden, wird mithilfe der Funktion `defaultConst` ein _Default-Konstruktor_ erstellt, falls kein Konstrukt in dem _Java-File_ definiert wurde.

Beispiel:
```happy
statement: Klaauf_Gesch statements Klazu_Gesch { Block $2 }
        | Return Semikolon { Return Nothing}
        | Return expression Semikolon { Return (Just ($2))}
        | While Klaauf_Rund expression Klazu_Rund Klaauf_Gesch statements Klazu_Gesch { While ($3, Block $6) }
        | typ Bezeichner Semikolon { LocalVarDecl ($1,$2) }
        | If Klaauf_Rund expression Klazu_Rund Klaauf_Gesch statements Klazu_Gesch { If ($3, Block $6, Nothing) }
        | If Klaauf_Rund expression Klazu_Rund Klaauf_Gesch statements Klazu_Gesch Else Klaauf_Gesch statements Klazu_Gesch{ If ($3, Block $6, Just (Block $10)) }
        | stmtExpr Semikolon { StmtExprStmt $1 }
        | Semikolon { Empty }   
```

# Aufteilung
Der Scanner wurde von [Daniel Kröker](https://github.com/Daniel-Kroeker) erstellt.
Der Parser wurde von [Lukas Klein](https://github.com/LukasKlein00) und [Daniel Kröker](https://github.com/Daniel-Kroeker) erstellt.
[Etienne Zink](https://github.com/etienneZink) unterstützte die beiden bei der Erstellung des Parsers, mithilfe des aufgebauten _Know-Hows_ in Haskell.