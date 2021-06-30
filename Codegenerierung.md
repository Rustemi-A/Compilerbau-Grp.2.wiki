# Konstantenpool(ConstPool.hs)
## Aufgabe
Der Konstantenpool ist Teil eines Classfile und enthält die Klassen spezifischen Konstanten wie Fields, Methoden und Aufrufe. Um den Konstantenpool zu erstellen, wird der getypte abstrakte Syntaxbaum genutzt. Er wird nach den erforderlichen Daten durchsucht, und diese werden in eine neue Datenstruktur geschrieben, den abstrakten Konstantenpool, der Teil des abstrakten Classfile ist. 
## Abstrakter Konstantenpool
Die Datenstruktur des Konstantenpools wird mit dem zu Verfügung gestellten Modul Jvm umgesetzt. Im Module ClassFormat gibt es die Datenstruktur `CP_Infos`, die ein abstrakter Konstantenpool für Haskell ist.

Der Konstantenpool enthält immer den Konstruktoraufruf der Superklasse. Da in der vereinfachten Form des Java keine Vererbung möglich ist, ist dies immer `Object` und kann direkt in `CP_Infos` in die Liste eingefügt werden.

Ein Konstruktoraufruf wird genau wie ein Methodenaufruf gehandhabt. Es wird ein MethodRef_Info in CP_Infos hinzugefügt. Dieses verweist auf ein `Class_Info` mit der Klasse der Methode und ein `NameAndType_Info`. Das `NameAndType_Info` verweist auf den Konstantenpool, und zwar auf den Namen der Methode (bei einem Konstruktor `<init>`) und die Typsignatur der Methode (Konstruktoren haben hier den Rückgabewert void). Die Typsignatur besteht aus den Typen der Parameter in Klammern, gefolgt vom Rückgabetyp.
### Methoden und Attribute (`buildFields buildMethods`)
Als Nächstes werden alle Attribute und Methoden der Klasse in `CP_Infos` eingefügt. Da diese bereits in einer Liste im Syntaxbaum vorliegen kann man sie direkt einfügen. Um das Generieren der `Utf8_Info` auf alle Listenelemente anzuwenden, wird die Haskellfunktion `concatMap `verwendet.
### Methoden- und Attribut-Aufrufe (`buildMethodCalls buildFieldCalls`)
Der kompliziertste Teil waren die Methoden aufrufe und die Attribut-Referenzen. Diese müssen im Syntaxbaum gesucht werden und dann wie oben beschrieben eingefügt werden. Dazu wird der Syntaxbaum rekursiv dursucht und beim Auffinden eines Methodenaufrufs oder einer Attribut-Referenz werden die gewünschten Elemente eingefügt. Methodenaufrufe und die Attribut-Referenzen wurden in getrennten Funktionen abgearbeitet, damit beim Programmieren eine bessere Übersicht vorhanden war und einzeln besser getestet werden konnte.

Da im Syntaxbaum zwischen einer Lokalen variable und einem Field kein Unterschied gemacht wird, muss bei `FieldRef_Info` noch mit der Liste von Fields geprüft werden, ob es sich wirklich um eine Feldreferenz handelt. Field Calls sind Ähnlich wie Method Calls aufgebaut.
