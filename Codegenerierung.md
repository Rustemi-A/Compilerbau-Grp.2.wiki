# Konstantenpool
## Aufgabe
Der Konstantenpool ist Teil eines Classfile und enthält die Klassenspizifischen Konstanten wie Fields, Methoden und Aufrufe. Um den Konstantenpool zu erstellen wird der getypte Abstrakte Syntaxbaum genutzt. Er wird nach den erforderlichen Daten durchsucht, und diese werden in eine neue Datenstruktur geschrieben, den Abstraken Konstantenpool, der Teil des Abstraken Classfile ist. 
## Erstellen Abstrakter Konstantenpool
Die Datenstruktur des Konstantenpools wird mit dem zu verfügung gestellten Modul Jvm umgesetzt. Im Module ClassFormat gibt es die Datensruktur `CP_Infos`, die ein Abstrakter Konstantenpool für haskell ist.

Der Konstantenpool enthält immer den Konstruktoraufruf der Superklasse. Da in der vereinfachten Form des Java keine Vererbung möglich ist, ist dies immer `Object` und kann dierekt in `CP_Infos` in die liste eingefügt werden.

Ein Konstruktoraufruf wird genuau wie ein Methodenaufruf gehandhabt. Es wird ein MethodRef_Info in CP_Infos hinzugefügt. Dieses verweist auf ein `Class_Info` mit der Klasse der Methode und ein `NameAndType_Info`. Das `NameAndType_Info` verweist auf den Konstantenpool, und zwar auf den namen der Methode (bei einem Konstruktor `<init>`) und die Typsignatur der Methode (Konstruktore haben hier den Rückgabewert void). Die Typsignatur besteht aus den Typen der Parameter in Klammern gefolgt vom Rückgabetyp.

Als Nächstes werden alle Attribute und Methoden der Klasse in `CP_Infos` eingefügt. Da diese bereits in einer Liste im Syntaxbaum vorliegen kann man sie direkt einfügen. Um das generieren der `Utf8_Info` auf alle Listenelemente anzuwenden, wird die Haskellfunktion `concatMap `verwendet.

Der kompliziertste Teil waren die Methoden aufrufe und die Attribut-Referenzen. Diese müssen im Syntaxbaum gesucht werden und dann wie oben beschrieben eingefügt werden. Dazu wird der Syntaxbaum Rekursiv dursucht und beim auffinden eines Methoden Aufrufs oder einer Attribut-Referenz werden die gewünschten Elemente eingefügt. Methoden aufrufe und die Attribut-Referenzen wurden in getrennten Funktionen abgearbeitet, dammit beim Programmieren eine bessere übersicht vorhanden war und einzeln besser getestet werden konnte. Da im Syntaxbaum zwischen einer Lokalen variable und einem Field kein unterschied gemacht wird muss bei `FieldRef_Info` noch mit der Liste von Fields geprüft werden ob es sich wirklich um eine Feldreferenz handelt. 
