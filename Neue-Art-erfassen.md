Vorläufig gibt es dafür noch keinen Import.

Für Einzelfälle eignet sich folgendes Vorgehen:

1. Einen Editor öffnen (NICHT Word!)
1. Eine der Vorlagen kopieren und gemäss den darin enthaltenen Tipps im Editor das Dokument bzw. den neuen Datensatz erstellen
    * [Vorlage für Flora](https://gist.githubusercontent.com/barbalex/9829874/raw/4e775ecc247d412e7e98e686da2958c959a1831c/artendb_vorlage_neue_floraart)
    * [Vorlage für Fauna](https://gist.githubusercontent.com/barbalex/9836162/raw/5747c7e392fd8a8d88fb8b72ff0bfc0afbd1bba1/artendb_vorlage_neue_faunaart)
    * Vorlage für Moose: pendent
    * Vorlage für Pilze: pendent
1. [Futon öffnen](http://46.101.183.102:5984/_utils)
1. [artendb wählen](http://46.101.183.102:5984/_utils/database.html?artendb)
1. ["New Document" klicken](http://46.101.183.102:5984/_utils/document.html?artendb)<br>Futon erstellt ein neues Dokument mit dem Feld "_id". Es enthält den [GUID](http://de.wikipedia.org/wiki/Globally_Unique_Identifier) des neuen Datensatzes
1. Diesen GUID kopieren und im vorbereiteten Dokument als "_id" einsetzen
1. WICHTIG: diesem GUID die benötigten Bindestriche ergänzen, gemäss Anleitung in der Vorlage
1. In Futon das vollständige Dokument markieren (wenn nötig: Register "Source" wählen und den Datensatz doppelklicken) und durch das vorbereitete Dokument ersetzen
1. In Futon "Save Document" klicken
1. Auf [arteigenschaften.ch](http://arteigenschaften.ch) kontrollieren, ob die neue Art in der gewünschten Form erscheint