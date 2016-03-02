## Ausgangslage

Ausgegangen bin ich von drei Problemen:

1. Lebensräume bearbeiten
Die Implementation hat sich als sehr komplex und fehleranfällig erwiesen. Die Ursache liegt darin, dass die taxonomische Hierarchie, die im Strukturbaum dargestellt wird, bei der Bearbeitung eines Lebensraums oft auch angepasst werden muss. Mehr weiter unten.

2. Exporte sind langsam
Wenn man mit http://erfassen.ch exportieren will, kann das manchmal ganz schön lange dauern. Nicht immer. Aber manchmal viel zu lange.

3. Gruppen laden ist langsam.

    Mehr dazu weiter unten.

Das zweite Problem lässt sich relativ einfach lösen: Mit Indizes. Bloss können spezifische Indizes mit dem aktuellen Stand der verwendeten Technologie nicht effizient lokal (d.h. im Browser) aufgebaut werden (vielleicht geht das in Zukunft). Also werde ich einfach wie in der bisherigen Anwendung die gewählten Kriterien dem Server übermitteln, der dann den Export erzeugt.

Das erste Problem ist grundlegend. Nachfolgend mein Versuch, es und die Lösung zu erklären. Das wird ein langes und kompliziertes mail. Ich komme gerne in die FNS, um es mit dir zu besprechen.

## Taxonomien besser lösen

Wir haben in arteigenschaften v2 (= http://erfassen.ch) die Taxonomien angepasst. Das war eine gute Sache: Ein Objekt kann jetzt zu n Taxonomien gehören. Es ging aber nicht weit genug.

Bisher wurden die Taxonomien innerhalb des Objekts beschrieben. Bei einer Fauna-Art z.B. so: https://gist.github.com/barbalex/6c68fa0e4dfa407b9634

Beachte:

- die Taxonomie selbst (in diesem Fall "CSCF (2009)") ist in jedem Objekt unter "Taxonomien" beschrieben (im Beispiel nicht sichtbar)
- wie diese Taxonomie das Objekt beschreibt, steht im Feld "Eigenschaften"
- die Position des Objekts in der Hierarchie ist unter "Hierarchie" beschrieben (Insider wissen, wie sich sich aus den Eigenschaften aufbaut)
- aus dem letzten Punkt ergibt sich: die hierarchische Struktur einer Taxonomie lässt sich nur nachvollziehen bzw. aufbauen, wenn alle "Hierarchie"-Felder aller Objekte ausgewertet werden. Das ist kein Problem, der Computer macht das mit grossem Fleiss - es war aber einer der Gründe, wieso das Laden von neuen Gruppen in arteigenschaften v2 bisher so lange dauerte: Dafür (und für die weiter unten erwähnten Suchbegriffe) musste eine Art Index aufgebaut werden
- Aus den obigen Punkten kann man lesen: Bisher legte die Struktur von arteigenschaften.ch den Fokus auf die Objekte. Taxonomien waren weniger wichtig, bzw. wurden als Eigenschaft der Objekte behandelt - genau so wie in den Datenlieferungen der Zentren. Entsprechend gab es bisher in der Datenbank nur einen einzigen Typ Dokumente: Objekte.

Die hierarchische Struktur aufzubauen mag kein Problem sein. Sie zu verändern hingegen schon :-(

Nehmen wir an, jemand ändert die "Beschreibung" der Taxonomie. Diese Änderung muss jetzt in allen Objekten der Taxonomie nachgetragen werden.

Nehmen wir das Beispiel eines Lebensraums: https://gist.github.com/barbalex/03e2c05a7e27a24cd037

Angenommen, jemand ändert den Namen des bisherigen Lebensraums "2: Vegetation der Ufer und der Feuchtgebiete". Diese Änderung muss jetzt in allen hierarchisch darunter liegenden Lebensräumen nachgetragen werden.

Angenommen, jemand will den Lebensraum "2: Vegetation der Ufer und der Feuchtgebiete" löschen. Die Anwendung muss nun in allen Objekten suchen, ob es hierarchisch tiefer liegende gibt, welche davon betroffen würden.

Diese Vorgänge sind

- kompliziert
- nur möglich, wenn speziell dafür kreierte Indizes verwendet werden. Ich bin letztlich daran gescheitert, diesen Index manuell zu bauen und bei jeder Änderung nachzuführen

In arteigenschaften 1.0 war Punkt 2 kein Problem, weil dafür auf dem Server vorhandene Indizes benutzt werden (deren Aufbau allerdings zu periodischen Nicht-Verfügbarkeiten des Servers führen können). Punkt 1 war aber genau so problematisch und hat auch bewirkt, dass Lebensräume bearbeiten nur selten richtig funktionierte.

## Die Lösung: Taxonomien aufwerten

Taxonomien werden neu als eigene Dokumente gespeichert (Typ: **Taxonomie**). 

Als "children" dieser Objekte gibt es Taxonomie-Hierarchie-Objekte (Typ: **Taxonomie-Hierarchie**):

- Sie beschreiben die Hierarchiestufen der Taxonomie, z.B. "Coleoptera" oder "2: Vegetation der Ufer und der Feuchtgebiete"
- Sie können weitere "children" auflisten, z.B. für "Coleoptera" wären es die id's der Taxonomie-Hierarchie-Objekte "Aderidae", "Aegialiidae" etc.
- Sie können direkt auf ein Objekt verweisen, z.B. bei "2: Vegetation der Ufer und der Feuchtgebiete"
- Um Datenzugriffe zu beschleunigen, wird in den Objekten das nun redundante Feld "Taxonomien" beibehalten. Aufgelistet werden aber nur noch die id's der Taxonomie-Hierarchie-Objekte, welche das Objekt beschreiben.

Wieso zwei neue Dokumenttypen? Man könnte auch die gesamte Hierarchie einer Taxonomie in einem einzigen Dokument beschreiben. Das wäre zwar einfacher. Es würde aber verhindern, dass mehrere Personen gleichzeitig dieselbe Taxonomie bearbeiten könnten.

Damit Objekte mit dieser neuen Struktur importiert werden können, muss es neu auch die Möglichkeit geben, **Taxonomien** zu **importieren** bzw. die Hierarchie-Objekte einer bestehenden Taxonomie zu ergänzen. Sonst könnten die Objekte zwar importiert werden, würden aber in keinem Taxonomie-Baum angezeigt (man könnte die Suche so bauen, dass diese Objekte auf diesem Weg angezeigt werden können).

Dieser Import ist nun aber recht einfach zu realisieren. Und er wäre früher oder später eh nötig geworden - dafür haben wir ja die Struktur der Taxonomien zuletzt angepasst.

## Gruppen und Suchbegriffe besser lösen

Es gibt zwei weitere ähnlich gelagerte Probleme, die analog gelöst werden können:

1. **Gruppen** (Fauna, Flora etc.):
    
    Neu soll es ein eigenes Dokument geben, welches die Gruppen auflistet und für jede Gruppe die Taxonomien, welche Objekte dieser Gruppe beschreiben (Typ: Gruppen).
    - Das ermöglicht die bisherige Darstellung der Arten nach Gruppen.
    - Aber auch, künftig potentiell gruppenübergreifende Taxonomien darzustellen (das ist theoretisch denkbar wird aber ev. nie praktische Bedeutung erlangen).

2. **Suchbegriffe**, um Objekte zu finden:
    
    Die Namen der Knoten im Strukturbaum sind wohl die idealen Suchbegriffe. Sie können sehr einfach aus den neuen Dokumenten extrahiert werden.

    Falls sich hier herausstellen sollte, dass das Benutzerseitig immer noch stark bremst, könnte ich dafür immer noch auf dem Server einen Index erstellen. Jedenfalls ist das heute neben dem Aufbau der taxonomischen Hierarchie der zweite Faktor, der das Laden von Gruppen stark bremst.

## Zusammenfassung und Wertung

Neue Struktur:
![](http://barbalex.ch/downloads/strukturArteigenschaften.png)
arteigenschaften.ch wird von fünf Begriffen geprägt:

- **Objekt**: Arten und Lebensräume
- **Eigenschaften- und Beziehungssammlungen**: Informationen, welche die Objekte unabhängig von taxonomischer Sichtweise beschreiben
- **Taxonomie**: System, um Objekte zu klassifizieren und aus dieser taxonomischen Sicht zu beschreiben
- **Gruppen**: Ein übersichtlicher Satz von Begriffen, der es dem Benutzer vereinfacht, in den Taxonomien und Objekten zu navigieren

Ich glaube, mit der vorgeschlagenen Strukturänderung hat nun jeder dieser Begriffe in der Datenstruktur die "richtige" Darstellung und Rolle erhalten.

Was konzeptionell stimmt ist meist auch am einfachsten umzusetzen.

Womit sich die Schlange in den Schwanz beisst: Denn darum bin ich endlich darauf gekommen.