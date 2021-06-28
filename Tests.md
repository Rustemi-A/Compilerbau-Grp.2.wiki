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
Die _abstrakte Syntax_ befindet sich in den jeweiligen `.hs` Dateien unter `Test/AbstractTranslations`.
Diese wurde jeweils in den entsprechenden Dateien gemäß der Klassennamen als Funktionen angelegt, um auf diese über das definierte Modul zu zugreifen.

Beispiel:
```haskell
methodObjectZeroReturnAbstractSyntax =
  Class
    ( [Public],
      "MethodObjectZeroReturn",
      [],
      [ Method
          ( [Public],
            "void",
            "MethodObjectZeroReturn",
            [],
            Block []
          )
      ],
      [ Method
          ( [Public],
            "Object",
            "foo",
            [],
            Block
              [ Return
                  ( Just
                      ( StmtExprExpr
                          ( New
                              ( "Object",
                                []
                              )
                          )
                      )
                  )
              ]
          )
      ]
    )
```

## Getypte Abstrakte Syntax
Die _getypte abstrakte Syntax_ befindet sich ebenfalls in den entsprechenden Dateien der _abstrakten Syntax_.
Auch diese wurde als Funktion "abgespeichert", um über das Modul auf diese zugreifen zu können.

Beispiel:
```haskell
methodObjectZeroReturnAbstractTypedSyntax =
  T.Typed
    "MethodObjectZeroReturn"
    ( T.Class
        [Public]
        "MethodObjectZeroReturn"
        []
        [ T.Typed
            "void"
            ( T.Method
                [Public]
                "void"
                "MethodObjectZeroReturn"
                []
                (T.Typed "void" (T.Block []))
            )
        ]
        [ T.Typed
            "Object"
            ( T.Method
                [Public]
                "Object"
                "foo"
                []
                ( T.Typed
                    "Object"
                    ( T.Block
                        [ T.Typed
                            "Object"
                            ( T.Return
                                ( Just
                                    ( T.Typed 
                                        "Object" 
                                            ( T.StmtExprExpr 
                                                ( T.Typed 
                                                    "Object" 
                                                        ( T.New 
                                                            "Object" []
                                                        )
                                                )
                                            )
                                    )
                                )
                            )
                        ]
                    )
                )
            )
        ]
    )
``

## Abstrakter Bytecode
Der _abstrakte Bytecode_ wurde erstellt, indem die Testsuite an _Java-Files_ durch den _J2SE-1.5_ Compiler von _Eclipse_ kompiliert wurde.
Anschließend wurde der _abstrakte Bytecode_ mithilfe der in der Vorlesung vorgestellten _decodeClassFile_-Funktion synthetisiert und erneut in den entsprechenden Dateien, wie auch bereits die _abstrakte Syntax_ und _getypte abstrakte Syntax_ abgespeichert.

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

## Aufteilung
Diese Thematik wurde von [Etienne Zink](https://github.com/etienneZink?tab=following) betreut. [Daniel Kröker](https://github.com/Daniel-Kroeker) unterstütze diesen hierbei bei der Erstellung der Tests zur abstrakten Syntax nach einer Einweisung hierzu.