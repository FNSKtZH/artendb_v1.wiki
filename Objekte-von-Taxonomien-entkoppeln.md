Das hier ist nur für [mich](mailto:alex@gabriel-software.ch) und etwaige Spezialisten aus den Artdatenzentren gedacht. Vorläufig ist es erst eine Idee. Rückmeldungen und Anregungen sind erwünscht!

##Ausgangslage

In ArtenDb wird die Taxonomie eines Objekts heute so beschrieben (Beispiele von Thlaspi repens Maire):
```javascript
{
   "_id": "001B5F1F-93DB-473F-9B10-E38D577CF98C",
   "_rev": "10-16028ee9470aafea63418b82611f7727",
   "Gruppe": "Flora",
   "Typ": "Objekt",
   "Taxonomie": {
       "Name": "SISF Index 2 (2005)",
       "Beschreibung": "D. Aeschimann & C. Heitz: Synonymie-Index der Schweizer Flora (2005). Zweite Auflage. Eigenschaften von 7973 Pflanzenarten. Arten mit NR > 1000000 von der FNS provisorisch ergänzt",
       "Datenstand": "2007.05.08",
       "Link": "http://www.infoflora.ch/de/daten-beziehen/standard-artenliste.html",
       "Eigenschaften": {
           "Taxonomie ID": 419000,
           "Familie": "Brassicaceae",
           "Gattung": "Thlaspi",
           "Art": "repens",
           "Autor": "Maire",
           "Artname": "Thlaspi repens Maire",
           "Artname vollständig": "Thlaspi repens Maire",
           "Status": "Synonym",
           "Name Französisch": "Tabouret à feuilles rondes, Tabouret rampant",
           "Name Italienisch": "Erba storna rotondifoglia",
           "Referenzwerke": "Aeschimann, D. & H. M. Burdet (2005). Flore de la Suisse et des territoires limitrophes. Le Nouveau Binz. Ed. 3"
       }
   },
   "Eigenschaftensammlungen": [],
   "Beziehungssammlungen": []
}
```

Die Taxonomie ist eine Eigenschaft des Objekts. Daher kann ein Objekt (nur) eine Taxonomie haben. Es ist an sie gekoppelt.

##Idee

Man könnte dem Dokument auch eine Liste (Array) von Taxonomien verpassen. Darin würden die Informationen aller Taxonomien aufgenommen, welche dieses Objekt beschreiben. Die Taxonomie sähe beispielsweise so aus:
```javascript
"Taxonomien": [
	{
		"Name": "SISF Index 2 (2005)",
		"Beschreibung": "D. Aeschimann & C. Heitz: Synonymie-Index der Schweizer Flora (2005). Zweite Auflage. Eigenschaften von 7973 Pflanzenarten. Arten mit NR > 1000000 von der FNS provisorisch ergänzt",
		"Datenstand": "2007.05.08",
		"Link": "http://www.infoflora.ch/de/daten-beziehen/standard-artenliste.html",
		"Eigenschaften": {
			"Taxonomie ID": 419000,
			"Familie": "Brassicaceae",
			"Gattung": "Thlaspi",
			"Art": "repens",
			"Autor": "Maire",
			"Artname": "Thlaspi repens Maire",
			"Artname vollständig": "Thlaspi repens Maire",
			"Status": "Synonym",
			"Name Französisch": "Tabouret à feuilles rondes, Tabouret rampant",
			"Name Italienisch": "Erba storna rotondifoglia",
			"Referenzwerke": "Aeschimann, D. & H. M. Burdet (2005). Flore de la Suisse et des territoires limitrophes. Le Nouveau Binz. Ed. 3"
		}
	},
	{
		"Name": "Aeschimann, D. & H. M. Burdet (2005)",
		"Beschreibung": "Flore de la Suisse et des territoires limitrophes. Le Nouveau Binz. Ed. 3",
		"Datenstand": "irgendwann",
		"Link": "http://www.irgendwo.ch",
		"Eigenschaften": {
			"Taxonomie ID": xxx,
			"Artname vollständig": "xx",
			"weitere Felder": "yy"
	}
]
```

###Vorteile

- arteigenschaften.ch kann **beliebig viele Taxonomien darstellen**

- die Hierarchie ist nur noch abhängig vom Feld "Parent". **Die Taxonomen sind frei, ihre Taxonomie und deren Hierarchie nach ihrem Gusto zu beschreiben** 

- **Taxonomien und Objekte sind klar getrennt**: Heute kann ein Objekt (nur) genau einer Taxonomie zugewiesen werden. Daten- und Beziehungssammlungen haben daher heute immer einen (implizierten) Bezug zu einer Taxonomie. Mit dem Array haben Sie nur noch einen Bezug zum Objekt
    - das hat noch folgenden Vorteil: Änderungen von Taxonomien bei Arten wirken sich nicht auf Eigenschaften- oder Beziehungssammlungen aus. Wichtig, da künftig unterschiedliche Organisationen eigene Eigenschaften- und Beziehungssammlungen unterhalten. Wäre doch schade, wenn Info Flora den Index der Flora anpasst und damit unwissentlich Informationen von Kantonen in den Datenhimmel befördert - oder auch nur auf falsche Arten anwendet 

- **Ein Objekt ist ein Gegenstand**. Er kann beobachtet und beschrieben werden. In ArtenDb interessieren Arten, Lebensräume und Ähnliches (z.B. Strukturen). Ein Objekt hat zunächst mal nichts mit Taxonomien zu tun. Es wird unabhängig von taxonomischen Betrachtungen beschrieben (auch wenn taxonomische Zuweisungen mit den Eigenschaften des Objekts begründet werden)

- **Eine Taxonomie ist ein Konzept**. Eine Sicht der Welt, bzw. der biologischen Systematik. Erstellt jemand eine Taxonomie und beschreibt darin ein Objekt, so bleibt das eigentliche Objekt genau so bestehen, wie es ist. Der Taxonomist hat ihm lediglich eine Rolle in seiner Sicht der Welt zugewiesen<br>Diese Informationen sind konzeptionell vom Objekt unabhängig und könnten somit auch getrennt gespeichert werden - mit einem Verweis über die GUID des Objekts. Weil sie aber fast immer gemeinsam mit dem Objekt abgefragt werden, werden sie im Objekt in die Eigenschaft "Taxonomien" eingefügt.

- Eine Taxonomie muss **Arten aus anderen Taxonomien** nicht (mehr) beschreiben:
  - Beispielsweise enthält der SISF Index 2 auch nicht anerkannte Arten. Das wäre mit dieser Methodik nicht nötig: Bei der entsprechenden Art würde einfach die andere Taxonomie erfasst, inklusive des darin verwendeten Namens bzw. der allenfalls nur leicht abweichenden Schreibweise
  - Entsprechend muss für Synonyme auch kein neues Objekt geschaffen werden: Es ist dasselbe Objekt, einfach taxonomisch beschrieben.

  > Das ist besonders praktisch, wenn z.B. der nächste Index der Flora publiziert wird<br>> einfach im bestehenden Objekt unter "Taxonomien" den SISF-Index 3 ergänzen<br>Sonst: Neues Objekt schaffen. Hm. Wo sollen jetzt die Eigenschaften- und Beziehungssammlungen dran hängen? Alle zügeln? Kopieren? Am alten Ort belassen und über die Beziehung managen? Das ist alles nicht schön oder aufwändig

- Neben "synonym" sind bestimmt weitere taxonomische Beziehungen denkbar. Z.B. kann eine Taxonomie prinzipiell Objekte in unterschiedliche Kategorien klassieren, deren Verhältnis zueinander ganz spezifisch definiert sind. Mit diesem Datenmodell kann wohl ziemlich alles beschrieben werden

- **Objekte haben automatisch alle Eigenschaften, welche mit Bezug auf andere Taxonomien erhoben wurden**. Kein Aufwand in Exporten, Schnittstellen und der Benutzeroberfläche!

- Das Datenmodell ist einheitlicher und einfacher - eleganter

###Nachteile

- Die Daten müssen strukturell umgebaut werden (ist aber wenig aufwändig)
- Die Anwendung muss aufwändig umgebaut werden

Technische Notiz: Lebensräume bearbeiten: Schaltflächen müssen vom Abschnitt Taxonomie in das Objekt verschoben werden (oder in den Strukturbaum)

##Realisierung

###Darstellung im Datensatz
- Taxonomien werden gleich wie die bisherige angezeigt. Einfach potentiell mehrere
- Die Standardtaxonomie (wenn man denn eine definiert) wird zuoberst angezeigt

###Darstellung im Baum

####Variante 1: Ausschliesslich nach Gruppen, Standard-Taxonomie betont

Im Standard wird für die Darstellung im Baum die Taxonomie mit der eigenschaft `"aktuelle Standardtaxonomie" = true` verwendet.

Schaltflächen für Gruppen haben rechts ein Aufklappsymbol:
- Der Benutzer kann hier eine andere Taxonomie wählen
- Der Baum wird danach neu aufgebaut
- Das Suchfeld findet Objekte aus der aktuell dargestellten Taxonomie
- Die für die Baumdarstellung benutzte Taxonomie wird unter dem filterfenster angezeigt, z.b.: "Hierarchie nach CSCF (2009):"

####Variante 2: Gruppenübergreifende Taxonomien ermöglichen

#####Grundidee

Taxonomien können gruppenübergreifend sein. Im Grunde muss man für die Darstellung eine Taxonomie wählen und nicht eine Gruppe. Genauso, wie man für die Bestimmung das Bestimmungswerk benutzt.

#####Umsetzung
Wenn man **Gruppen** behalten will, kann man sie als Eigenschaft einer Taxonomie erfassen (statt wie bisher als Eigenschaft des Objekts), um die Daten so zusammengefasst darzustellen:
  - statt Schaltlächen sind es Optionenfelder
  - es gibt auch "alle" und "gruppenübergreifend" (erst, wenn eine solche Taxonomie existiert)
  - im Standard sind alle gewählt

**Strukturbaum**: Oberste Ebene könnte sein:

```
70'000 Objekte
- Taxonomie 1 (anzahl)
	- taxonomieeigene Hierarchie nach parent
- Taxonomie 2 (anzahl)
	- taxonomieeigene Hierarchie nach parent
- Objekte ohne Taxonomie (anzahl)
	- mit _id aufgelistet
```

Taxonomien definieren ihre **Hierarchie** über das Feld "Parent":
- So können Hierarchien gebaut werden, die auf beliebigen Stufen enden (Familie, Gattung, Art, Unterart...)
- Es gibt automatisch Objekte jeder Stufe. Niemand muss mehr Gattungen und Familien als Art erfassen
- Man kann alle Hierarchien importieren. Solange sie ein Feld "parent" und einen "Namen" haben. Sie brauchen keine anderen vordefinierten Felder
- Beschriftet wird eine Hierarchiestufe immer über ihr Feld "Namen"

### Funktionalitäten

**Import von Eigenschaftensammlung/Beziehungssammlung**: Es ändert sich nichts: Eigenschaftensammlung und Beziehungssammlung werden wie bisher als Objekte in die Arrays von "Eigenschaftensammlungen" bzw. "Beziehungssammlungen" bestehender Objekte eingefügt.

**Import von Taxonomien**:
- Zuerst allfällige fehlende Objekte erzeugen
- Wichtig: Die Hierarchie muss vollständig vorliegen
  - Feld "Parent" muss immer die GUID eines Objekts enthalten,
  - dieses muss in arteigenschaften.ch existieren,
  - und für diesen Parent muss in den Importdaten ein Datensatz existieren
  - "Parent" = GUID des eigenen Objekts heisst: Das ist die Beschreibung der Taxonomie (die oberste Stufe der Hierarchie)
- dann Taxonomien gleich wie Eigenschaftensammlung importieren

**Objekte importieren/erzeugen** (neu):
- Einzige Bedingung: GUID
- Allfällige Informationen kommen danach als Taxonomie, Beziehungssammlung oder Eigenschaftensammlung
- ArtenDb erstellt intern die gewünschte Anzahl Objekte
- Der Benutzer erhält die GUID's als Download
- Er kann danach die entsprechende Taxonomie importieren

**Exportieren**:
- Gruppe entfällt. Zuerst werden Taxonomien gewählt
- Daraus wird die Liste der Felder generiert und "filtern" plus "Eigenschaften wählen" angeboten
- In den Eigenschaften wird der Abschnitt "Taxonomien" gleich dargestellt wie "Eigenschaftensammlungen"

**Taxonomische Beziehungen**: Funktionalität behalten. Sie wird weiterhin benötigt für Taxonomien, die auch nicht akzeptierte Arten enthalten.

###Vorgehen

- lokal Projekt für Datenumwandlung erstellen:
	- fehlende Objekte erstellen:
		- jedes Objekt laden
		- wenn Dokumente mit den benötigten Hierarchiestufen noch nicht existieren, neu schaffen
			- Datensammlung beschreiben
			- "Daten": Felder der höheren Hierarchiestufen plus "Name" = Bezeichnung der zu schaffenden Hierarchiestufe
			- "Typ": "Hierarchiestufe"
			- "Bemerkungen": "Von der FNS hinzugefügt"
	- bestehende Objekte anpassen:
		- jedes Objekt laden
		- Taxonomie ausschneiden 
		- wenn nötig seine Eigenschaften anpassen
			- "Name" ergänzen
		- in den Array "Taxonomien" einfügen
		- Objekt speichern
- Anwendung anpassen
- Import wiederholen

###Was machen, wenn zwei Synonyme dieselbe Datensammlung haben, mit unterschiedlicher Information?

Tja. Das kommt vor:

 - "Flora FnsBis": 4 von über 3000 Arten
 - "Flora RL02": 3 Synonyme (von über 3000)
 - "Flora Witt": 3 von 915
 - "Flora Zw77": 1 von 3340 (mit geringen Unterschieden)
 - "Flora Zw2010": 37 von 6400
 - "Moose": Synonym über akzeptierte Referenz. "RL04": 2 von 1200

Würde man nun die Objekte von nicht akzeptierten Arten auflösen und ihre Informationen der akzeptierten Art anfügen, gäbe es (unverständliche aber) schwierige Entscheidungen zu fällen.

Lösung: Die von SISF Index 2 geschaffenen Objekte, welche nicht akzeptierte Arten beschreiben, werden am besten in der Datenbank belassen. Diese drängt sich auch deshalb auf, weil der SISF Index 2 nicht verändert werden sollte und wir nicht zuständig sind. 