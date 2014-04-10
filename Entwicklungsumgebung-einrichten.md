# 1. Benötigte Software installieren

## couchdb
1. Auf [http://couchdb.apache.org](http://couchdb.apache.org) die passende Version holen und lokal installieren
1. Administrationsoberfläche öffnen (futon): [http://127.0.0.1:5984/_utils](http://127.0.0.1:5984/_utils)
1. Benutzer mit Admin-Rechten erstellen: Den Link in futon unten rechts dafür verwenden

## couchapp

[Hier](https://github.com/couchapp/couchapp) die passende Version holen und gemäss Anleitung installieren.

#2. Daten von arteigenschaften.ch lokal synchronisieren

1. Datenbank "artendb" erstellen: In [futon](http://127.0.0.1:5984/_utils) "create database" klicken
1. arteigenschaften.ch lokal synchronisieren: 
  1. In [futon](http://127.0.0.1:5984/_utils) rechts aussen "Replicator" klicken
  1. Remote database ist: "http://arteigenschaften.ch/artendb", local database ist "artendb"
  1. "Replicate" klicken und warten

# 2. Projekt klonen
1. [Diese github repo](https://github.com/FNSKtZH/artendb) lokal klonen (z.B. klicken auf: "Clone in Desktop")

# 3. Entwickeln

Diese Dateien:
* /vendor/couchapp/_attachments/artendb.js (Code)
* /_attachments/index.html (html, event-code)
* /_attachments/style/artendb.css (CSS)
* /lists (JS-Code, der Daten auf dem Server manipuliert)
* /views (JS-Code um Indizes aufzubauen)

...mit dem eigenen Editor der Wahl öffnen und bearbeiten.

# 4. Lokal testen

1. Anwendung in die Datenbank "artendb" pushen: ```couchapp push artendb http://benutzer:passwort@127.0.0.1:5984/artendb```<br>
oder, damit die Anwendung nach jeder Änderung automatisch aktualisiert wird: ```couchapp autopush artendb http://benutzer:passwort@127.0.0.1:5984/artendb```
1. Anwendung im Browser öffnen: [http://127.0.0.1:5984/artendb/_design/artendb/index.html](http://127.0.0.1:5984/artendb/_design/artendb/index.html)

Achtung: Wenn ArtenDb neu installiert wurde oder ein View verändert wurde, baut CouchDb alle Indizes neu auf. Das dauert ca. 15 Minuten. Solange reagiert ArtenDb nicht. 

# 5. arteigenschaften.ch aktualisieren
```couchapp push artendb http://benutzer:passwort@146.185.175.198:5984/artendb```

Neurechnung der Indizes provozieren.

Benutzer und Passwort bei FNS erfragen