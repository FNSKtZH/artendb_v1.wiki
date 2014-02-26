# Voraussetzungen Software

Um ArtenDb zu hosten wird benötigt:

* CouchDb

Richtig, das ist alles, was es braucht!

O.k., bei der Installation von CouchDb wird auch noch Erlang installiert und ev. noch mehr. Aber das geschieht automatisch.

ArtenDb ist eine CouchApp. Sie ist ihr eigener Webserver. Auf einem virtuellen Server braucht es nur ein paar Einstellungen betreffend Ports. ArtenDb kann auf vielen Linux-Versionen, auf Windows und auf einem Mac gehostet werden. Letztere zwei sind als Webserver wenig verbreitet aber interessant, wenn man ArtenDb lokal installieren will.

# Voraussetzungen Hardware

ArtenDb läuft momentan auf digitalocean.com auf einem Droplet (virtuellen Server) mit diesen Werten:

* 1 CPU
* 1 GB RAM 
* 30 GB SSD Speicher

Das scheint bisher vollkommen adäquat.

ArtenDb auf einem Ubuntu Webserver installieren

# ArtenDb auf PC installieren

1. [CouchDb](http://couchdb.apache.org) installieren
1. Im Browser die Admin-Seite von CouchDb öffnen: [http://127.0.0.1:5984/_utils](http://127.0.0.1:5984/_utils)
1. Unten rechts: Link benutzen, um einen Admin-User zu erstellen (aus Sicherheitsgründen, ist bei einer lokalen Installation vermutlich nicht nötig)
1. Mit "Create database" eine neue Datenbank namens "artendb" erstellen
1. Die DB aus dem Web lokal replizieren
  1. Mit dem entsprechenden Menüpunkt bzw. [http://127.0.0.1:5984/_utils/replicator.html](http://127.0.0.1:5984/_utils/replicator.html)
  1. Links bei "remote database" die URL im Web einfügen: http://barbalex:dLhdMg12@arteigenschaften.ch/artendb
  1. Rechts bei "local database" "artendb" schreiben
  1. Auf "replicate" klicken
  1. Warten, bis ArtenDb repliziert wurde. Das dauert ein paar Minuten
1. ArtenDb im Browser lokal öffnen: [http://127.0.0.1:5984/artendb/_design/artendb/index.html](http://127.0.0.1:5984/artendb/_design/artendb/index.html)
1. Auf eine Artgruppe klicken. Das löst die Indexierung der Datenbank aus. Ca. 20 Minuten warten, dann ist ArtenDb bereit
1. fertig