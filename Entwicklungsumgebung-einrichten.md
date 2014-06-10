# 1. Benötigte Software installieren

## 1.1 couchdb
1. Auf [http://couchdb.apache.org](http://couchdb.apache.org) die passende Version holen und lokal installieren
1. Administrationsoberfläche öffnen (futon): [http://127.0.0.1:5984/_utils](http://127.0.0.1:5984/_utils)
1. Benutzer mit Admin-Rechten erstellen: Den Link in futon unten rechts dafür verwenden

## 1.2 couchapp

[Hier](https://github.com/couchapp/couchapp) die passende Version holen und gemäss Anleitung installieren.

## 1.3 gulp

[Gulp](http://gulpjs.com) global installieren (windows powershell verwenden):
```
npm install gulp -g
```

In den Projektordner wechseln:
```
cd artendb
```

Benötigte plugins installieren:
```
npm install gulp-autoprefixer gulp-minify-css gulp-concat gulp-uglify gulp-notify --save-dev
```

Windows-Benutzer müssen auch [Growl](http://www.growlforwindows.com/gfw/default.aspx) installieren, damit gulp-notify's Meldungen funktionieren.

#2. Daten klonen

1. Datenbank "artendb" erstellen: In [futon](http://127.0.0.1:5984/_utils) "create database" klicken
1. In [futon](http://127.0.0.1:5984/_utils) rechts aussen "Replicator" klicken
1. Remote database ist: "http://arteigenschaften.ch/artendb", local database ist "artendb"
1. "Replicate" klicken und warten

#3. Projekt klonen
1. [Diese github repo](https://github.com/FNSKtZH/artendb) lokal klonen (z.B. klicken auf: "Clone in Desktop")

#4. Entwickeln

Diese Dateien:
* `/vendor/couchapp/_attachments/artendb.js` (Code)
* `/_attachments/index.html` (html, event-code)
* `/_attachments/style/artendb.css` (CSS)
* `/lists` (JS-Code, der Daten auf dem Server manipuliert)
* `/views` (JS-Code um Indizes aufzubauen)

...mit dem eigenen Editor der Wahl öffnen und bearbeiten.

Danach in der Befehlszeile in den Projektordner wechseln:
```
cd apflora
```

.css- und .js-files concatenaten und minifien:
```
gulp
```

#5. Lokal testen

1. Anwendung in die Datenbank "artendb" pushen: ```couchapp push artendb http://benutzer:passwort@127.0.0.1:5984/artendb```<br>
oder, damit die Anwendung nach jeder Änderung automatisch aktualisiert wird: ```couchapp autopush artendb http://benutzer:passwort@127.0.0.1:5984/artendb```<br>
Benutzer und Passwort des in Schritt 1.1 geschaffenen Admin-Benutzers verwenden
1. Anwendung im Browser öffnen: [http://127.0.0.1:5984/artendb/_design/artendb/index.html](http://127.0.0.1:5984/artendb/_design/artendb/index.html)

Achtung: Wenn ArtenDb neu installiert oder ein View verändert wurde, baut CouchDb alle Indizes neu auf, sobald zum ersten mal ein view beansprucht wird. Das dauert ca. 15 Minuten. Solange reagiert ArtenDb nicht. 

# 6. arteigenschaften.ch aktualisieren
1. ```couchapp push artendb http://benutzer:passwort@146.185.175.198:5984/artendb```<br>Benutzer und Passwort: bei der FNS erfragen
1. Neurechnung der Indizes provozieren, indem der Strukturbaum geöffnet wird