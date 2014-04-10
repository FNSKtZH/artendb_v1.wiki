# 1. Benötigte Software installieren

## couchdb installieren
###installieren
Auf [http://couchdb.apache.org](http://couchdb.apache.org) die passende Version holen und lokal installieren.

###Benutzer mit Admin-Rechten erstellen

## couchapp installieren

#2. arteigenschaften.ch lokal synchronisieren
##Datenbank "artendb" erstellen

##Daten synchronisieren
http://benutzer:passwort@arteigenschaften.ch/artendb

# 2. Projekt klonen
1. [Diese github repo](https://github.com/FNSKtZH/artendb) lokal klonen (z.B. klicken auf: "Clone in Desktop")

# 3. Entwickeln

Diese Dateien:

Mit dem eigenen Editor der Wahl öffnen und bearbeiten.
# 4. Lokal testen

http://127.0.0.1:5984/artendb/_design/artendb/index.html
```couchapp push artendb http://benutzer:passwort@127.0.0.1:5984/artendb```
```couchapp autopush artendb http://benutzer:passwort@127.0.0.1:5984/artendb```
# 5. arteigenschaften.ch aktualisieren
couchapp push artendb http://benutzer:passwort@146.185.175.198:5984/artendb
Benutzer und Passwort bei FNS erfragen