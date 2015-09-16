# 1. Voraussetzungen

## 1.1 Software

Um ArtenDb zu betreiben wird benötigt:

* [CouchDb](http://couchdb.apache.org)

Richtig, das ist alles!

O.k., bei der Installation von CouchDb wird auch noch Erlang installiert und ev. noch mehr. Aber das geschieht automatisch.

ArtenDb ist eine [CouchApp](http://couchapp.org). Eine CouchApp ist eine spezielle Form der Datenbank [CouchDb](http://couchdb.apache.org). Sie kombiniert (Web-)Anwendung, Webserver und Datenbank in der Datenbank selber. Dieselbe CouchApp kann als Web-Anwendung auf einem Webserver betrieben werden. Oder als lokale Anwendung, die im Browser öffnet. Unterstützte Betriebssysteme sind viele Linux-Versionen, Windows und Mac OsX.

Lokal wird ein moderner Browser vorausgesetzt: aktuelle Versionen von Chrome, Firefox, Safari, Opera. Internet Explorer ab Version 10 gut, ab Version 9 leidlich.

## 1.2 Hardware

ArtenDb läuft momentan auf [www.digitalocean.com](www.digitalocean.com) in Frankfurt auf einem Droplet (virtuellen Server) mit diesen Werten:

* 1 CPU
* 1 GB RAM 
* 30 GB SSD Speicher

Das scheint bisher vollkommen adäquat.

# 2. CouchDb installieren
## 2.1 Lokal auf PC, Mac oder Linux

1. [couchdb.apache.org](http://couchdb.apache.org) besuchen
1. "Download" klicken
1. Passende Version herunterladen
1. Datei doppelklicken und den Anweisungen folgen


## 2.2 Auf einem Ubuntu Webserver
### 2.2.1 Installieren
1. Geeigneten Hoster suchen. Z.B. [www.digitalocean.com](www.digitalocean.com)
1. Virtuellen Server erstellen, der die oben genannten Hardware-Anforderungen erfüllt
1. CouchDB installieren [(Anleitung)](https://launchpad.net/~couchdb/+archive/ubuntu/stable)

### 2.2.2 Sicherheit gewährleisten
Nach [dieser](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04) Anleitung:

* Neues, starkes root-Passwort vergeben
* Neuen User mit root-Privilegien erzeugen
* Zugriff als root von aussen sperren
* SSH-Port: Statt 22 einen eigenen wählen

Firewall installieren und konfigurieren:
* Nach [dieser](https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server) Anleitung
* den SSH-Port freigeben
* den Port 5984 freigeben, den CouchDB benutzt

fail2ban installieren [(Anleitung)](https://www.digitalocean.com/community/tutorials/how-to-protect-ssh-with-fail2ban-on-ubuntu-14-04).

Ev. weitergehende Sicherheit gewährleisten, nach [dieser](https://www.digitalocean.com/community/tutorials/an-introduction-to-securing-your-linux-vps) Anleitung.

### 2.2.3 Konfigurieren
**local.ini**
* local.ini öffnen: `sudo nano /etc/couchdb/local.ini`
* in Sektion [httpd]: `port = 5984`
* in Sektion [httpd]: `bind_address = 0.0.0.0`
* in Sektion [vhosts]: `arteigenschaften.ch = /artendb/_design/artendb/_rewrite`
* in Sektion [vhosts], darunter: `www.arteigenschaften.ch = /artendb/_design/artendb/_rewrite` und `arteigenschaften.ch = /artendb/_design/artendb/_rewrite`
* in Sektion [admins]: den admin-User ergänzen
* Änderungen anwenden: `sudo service couchdb restart`

**Port 80 an Port 5984 weiterleiten**

Die Couchapp ist auf Port 5984 erreichbar, arteigenschaften.ch auf Port 80. Anfragen treffen daher in Port 80 ein und müssen auf den Port 5984 weitergeleitet werden. Manuel geht das so:

```sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-ports 5984```

Damit die Weiterleitung nach jedem reboot des Servers funktioniert, muss mit` cd /etc/init` und `sudo nano` eine neue Datei angelegt werden, mit folgendem Inhalt:

```
# leitet port 80 an port 5984 weiter
# nötig für die couchapp

start on startup

script
        iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-ports 5984
end script
```

Datei speichern mit `ctrl+x` und einen passenden Namen vergeben, z.B. `redirect_80_5984.conf`.

### 2.2.4 Cross-Domain-Zugriff von Sites ermöglichen, welche Daten beziehen wollen

* in futon "configuration" wählen
* in section "httpd" "enable_cors" "true" setzen
* folgende neue Werte setzen (jeweils zuunterst: "Add a new section" wählen):
  * "section" = "cors", "option" = "credentials", "value" = "true"
  * "section" = "cors", "option" = "headers", "value" = "accept, authorization, content-type, origin, referer, x-csrf-token"
  * "section" = "cors", "option" = "methods", "value" = "GET, PUT, POST, HEAD, DELETE"
  * "section" = "cors", "option" = "origins", "value" = "*"

### 2.2.5 Monitoring einrichten

Ziele: 
* Der Admin wird sofort benachrichtigt, wenn artbeobachtungen.ch nicht erreichbar sein sollte
* Die von der Anwendung benötigten Ressourcen sind bekannt. Somit kann der optimale virtuelle Server gewählt werden. Wenn nötig kann seine Leistung kurzfristig erhöht werden

Momentan wird dazu [monitis.com](monitis.com) verwendet. Vorgehen:

1. Auf [monitis.com](monitis.com) ein Konto eröffnen
1. Im dashboard einen uptime monitor für http einrichten für http://arteigenschaften.ch
1. Auf dem Webserver den agent downloaden. Z.b. `cd /root` > `wget http://dashboard.monitis.com/downloader/monitis-agent-linux-64bit.tar.gz` (das ist der agent für die bezahlte Version - bei der gratis-Version lautet die url "http://dashboard.monitor.us/downloader/monitorus-agent-linux-64bit.tar.gz")
1. Den Agenten installieren und sicherstellen, dass er bei jedem reboot des Servers neu gestartet wird, nach [dieser Anleitung](http://www.monitis.com/support/server-device-monitoring/install-linux-agent/)
1. In dashboard.monitis.com einen cpu-Monitor ergänzen

# 3. ArtenDb installieren

ArtenDb wird am einfachsten von einer existierenden Installation repliziert. Repliziert werden Daten und Anwendung (die Anwendung nur, wenn Sie auf dem Zielcomputer in CouchDb Adminrechte besitzen).

1. Im Browser die Admin-Seite von CouchDb öffnen: [http://127.0.0.1:5984/_utils](http://127.0.0.1:5984/_utils). Auf einem Webserver muss die IP-Adresse des Servers gewählt werden, also z.B. [http://146.185.175.198:5984/_utils](http://146.185.175.198:5984/_utils)
1. Unten rechts als admin anmelden (bei der lokalen Installation muss jetzt der Admin-User erstellt werden)
1. Mit "Create database" eine neue Datenbank namens "artendb" erstellen
1. Vorhandene ArtenDb replizieren. Beispiel: Die DB von arteigenschaften.ch
  1. Mit dem entsprechenden Menüpunkt bzw. [http://127.0.0.1:5984/_utils/replicator.html](http://127.0.0.1:5984/_utils/replicator.html)
  1. Links bei "remote database" die URL im Web einfügen: http://user:password@arteigenschaften.ch/artendb
  1. Rechts bei "local database" "artendb" schreiben
  1. Auf "replicate" klicken
  1. Warten, bis ArtenDb repliziert wurde. Das dauert ein paar Minuten
1. ArtenDb im Browser öffnen: [http://127.0.0.1:5984/artendb/_design/artendb/index.html](http://127.0.0.1:5984/artendb/_design/artendb/index.html)
1. Auf eine Artgruppe klicken. Das löst die Indexierung der Datenbank aus. Ca. 20 Minuten warten, dann ist ArtenDb bereit

Um nach Updates der Webversion auch lokal die neuste Version zu haben, muss einfach die Replikation wiederholt werden.

Um in der lokalen Version neu importierte Daten in die Webversion zu replizieren, muss die Replikation einfach umgekehrt durchgeführt werden. 

Sollte in der Zwischenzeit auf dem Zielcomputer jemand anders am selben Datensatz etwas geändert haben, wird Ihre Änderung ignoriert und nach Abschluss der Replikation eine entsprechende Meldung angezeigt. Sie müssen dann zuerst vom Zielcomputer zu ihrem replizieren, den Datensatz anpassen und wieder auf den Zielcomputer replizieren.

**Achtung (nur für Nutzer innerhalb der Verwaltung des Kantons Zürich)**: Replikationen werden von der Firewall des Kantons Zürich geblockt. Hier zwei Ansätze, um damit umzugehen:

1. Manuelle Installation mit den Programmen [curl](http://curl.haxx.se) und [couchapp](https://github.com/couchapp/couchapp) anhand einer zuvor ausserhalb der kantonalen Firewall erzeugten Kopie der CouchApp. Um die Webversion mit lokal erzeugten Daten zu aktualisieren, müsste die lokale Version mit derselben Methode auf einem Computer ausserhalb der Firewall kopiert und die Daten anschliessend mit arteigenschaften.ch repliziert werden
1. Einen Server einrichten, der durch das Intranet UND das Internet erreichbar ist und von dem aus die Replikation funktioniert. Auf diesem Server wird eine "continuous" replication mit arteigenschaften.ch eingestellt. Die lokale Version repliziert via Intranet (ja nach Bedürfnissen continuous oder auf Befehl) mit der ArtenDb auf diesem Server und diese wiederum mit derjenigen auf arteigenschaften.ch. Das wäre die beste Lösung