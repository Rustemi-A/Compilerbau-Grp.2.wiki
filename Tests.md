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
```

## Abstrakter Bytecode
Der _abstrakte Bytecode_ wurde erstellt, indem die Testsuite an _Java-Files_ durch den _J2SE-1.5_ Compiler von _Eclipse_ kompiliert wurde.
Anschließend wurde der _abstrakte Bytecode_ mithilfe der in der Vorlesung vorgestellten _decodeClassFile_-Funktion synthetisiert und erneut in den entsprechenden Dateien, wie auch bereits die _abstrakte Syntax_ und _getypte abstrakte Syntax_ abgespeichert.

Beispiel:
```haskell
methodIntZeroReturnAbstractByteCode = ClassFile {magic = Magic, minver = MinorVersion {numMinVer = 0}, maxver = MajorVersion {numMaxVer = 49}, count_cp = 18, array_cp = [Class_Info {tag_cp = TagClass, index_cp = 2, desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 19, cad_cp = "MethodIntZeroReturn", desc = ""}, Class_Info {tag_cp = TagClass, index_cp = 4, desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 16, cad_cp = "java/lang/Object", desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 6, cad_cp = "<init>", desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 3, cad_cp = "()V", desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 4, cad_cp = "Code", desc = ""}, MethodRef_Info {tag_cp = TagMethodRef, index_name_cp = 3, index_nameandtype_cp = 9, desc = ""}, NameAndType_Info {tag_cp = TagNameAndType, index_name_cp = 5, index_descr_cp = 6, desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 15, cad_cp = "LineNumberTable", desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 18, cad_cp = "LocalVariableTable", desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 4, cad_cp = "this", desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 21, cad_cp = "LMethodIntZeroReturn;", desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 3, cad_cp = "foo", desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 3, cad_cp = "()I", desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 10, cad_cp = "SourceFile", desc = ""}, Utf8_Info {tag_cp = TagUtf8, tam_cp = 24, cad_cp = "MethodIntZeroReturn.java", desc = ""}], acfg = AccessFlags [1, 32], this = ThisClass {index_th = 1}, super = SuperClass {index_sp = 3}, count_interfaces = 0, array_interfaces = [], count_fields = 0, array_fields = [], count_methods = 2, array_methods = [Method_Info {af_mi = AccessFlags [1], index_name_mi = 5, index_descr_mi = 6, tam_mi = 1, array_attr_mi = [AttributeCode {index_name_attr = 7, tam_len_attr = 47, len_stack_attr = 1, len_local_attr = 1, tam_code_attr = 5, array_code_attr = [42, 183, 0, 8, 177], tam_ex_attr = 0, array_ex_attr = [], tam_atrr_attr = 2, array_attr_attr = [AttributeLineNumberTable {index_name_attr = 10, tam_len_attr = 6, tam_table_attr = 1, array_line_attr = [(0, 2)]}, AttributeGeneric {index_name_attr = 11, tam_len_attr = 12, rest_attr = B.packChars "\NUL\SOH\NUL\NUL\NUL\ENQ\NUL\f\NUL\r\NUL\NUL"}]}]}, Method_Info {af_mi = AccessFlags [], index_name_mi = 14, index_descr_mi = 15, tam_mi = 1, array_attr_mi = [AttributeCode {index_name_attr = 7, tam_len_attr = 44, len_stack_attr = 1, len_local_attr = 1, tam_code_attr = 2, array_code_attr = [4, 172], tam_ex_attr = 0, array_ex_attr = [], tam_atrr_attr = 2, array_attr_attr = [AttributeLineNumberTable {index_name_attr = 10, tam_len_attr = 6, tam_table_attr = 1, array_line_attr = [(0, 4)]}, AttributeGeneric {index_name_attr = 11, tam_len_attr = 12, rest_attr = B.packChars "\NUL\SOH\NUL\NUL\NUL\STX\NUL\f\NUL\r\NUL\NUL"}]}]}], count_attributes = 1, array_attributes = [AttributeSourceFile {index_name_attr = 16, tam_len_attr = 2, index_src_attr = 17}]}
```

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