Das hier ist nur für mich und etwaige Spezialisten aus den Artdatenzentren. Vorläufig ist es erst eine Idee.

Man könnte dem Dokument auch eine Liste (Array) von Taxonomien verpassen. Darin würden die Informationen aller Taxonomien aufgenommen, welche dieses Objekt beschreiben. Die Taxonomie sähe am Beispiel von Thlaspi repens Maire so aus:
```javascript
"Taxonomien": [
	{
		"Name": "SISF Index 2 (2005)",
		"Beschreibung": "D. Aeschimann & C. Heitz: Synonymie-Index der Schweizer Flora (2005). Zweite Auflage. Eigenschaften von 7973 Pflanzenarten. Arten mit NR > 1000000 von der FNS provisorisch ergänzt",
		"Datenstand": "2007.05.08",
		"Link": "http://www.infoflora.ch/de/daten-beziehen/standard-artenliste.html",
		"Daten": {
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
		"Name": "SISF Index 2 (2005)",
		"Beschreibung": "D. Aeschimann & C. Heitz: Synonymie-Index der Schweizer Flora (2005). Zweite Auflage. Eigenschaften von 7973 Pflanzenarten. Arten mit NR > 1000000 von der FNS provisorisch ergänzt",
		"Datenstand": "2007.05.08",
		"Link": "http://www.infoflora.ch/de/daten-beziehen/standard-artenliste.html",
		"Daten": {
			"Taxonomie ID": 419100,
			"Familie": "Brassicaceae",
			"Gattung": "Thlaspi",
			"Art": "rotundifolium",
			"Autor": "(L.) Gaudin s.str.",
			"Artname": "Thlaspi rotundifolium (L.) Gaudin s.str.",
			"Artname vollständig": "Thlaspi rotundifolium (L.) Gaudin s.str. (Rundblättriges Täschelkraut)",
			"Status": "akzeptierter Name",
			"Name Deutsch": "Rundblättriges Täschelkraut",
			"Referenzwerke": "Binz, A. & Ch. Heitz (1990). Schul- und Exkursionsflora für die Schweiz. Ed. 19  /  Lauber, K. & G. Wagner (2001). Flora Helvetica  /  Hess, H. & al. (1976-1980). Flora der Schweiz. Ed. 2  /  Welten, M. & R. Sutter (1982). Verbreitungsatlas der Farn- und Blütenpflanzen der Schweiz  /  Landolt, E. (1977). Ökologische Zeigerwerte zur Schweizer Flora  /  Landolt, E. (1991). Gefährdung der Farn- und Blütenpflanzen in der Schweiz mit gesamtschweizerischen und regionalen roten Listen"
	}
]
```

Vorteile:

- Taxonomien und Objekte sind sauber getrennt: Ein Objekt ist ein Objekt und wird beschrieben. Macht jemand eine Taxonomie und beschreibt darin dieses Objekt, so bleibt das eigentliche Objekt genau so bestehen, wie es ist. Der Taxonomist hat nur eine neue Taxonomie geschaffen, keine neuen Objekte
- Für Synonyme muss kein neues Objekt geschaffen werden.<br>
  Das ist besonders praktisch, wenn z.B. der nächste Index der Flora publiziert wird > einfach im bestehenden Objekt den SISF-Index 3 ergänzen. Sonst: Neues Objekt schaffen. Hm. Wo sollen jetzt die Datensammlungen dran hängen? Alle zügeln? Alle kopieren? Am alten Ort belassen und über die Beziehung managen? Das ist alles nicht schön oder aufwändig. Am besten ist wohl die letzte Variante
- Objekte haben automatisch alle Eigenschaften, welche mit Bezug auf andere Taxonomien erhoben wurden. Kein Aufwand in Exporten, Schnittstellen und der Benutzeroberfläche!
- Das Datenmodell ist einheitlicher und einfacher - eleganter
- Eigentlich ist klar: Synonym = dieselbe Art mit denselben Eigenschaften (die Praxis sieht leider anders aus)
- es sind bestimmt weitere taxonomische Beziehungen denkbar. Z.B. kann eine Taxonomie prinzipiell Objekte in unterschiedliche Kategorien klassieren, deren Verhältnis zueinander ganz spezifisch definiert sind. Die Taxonomie kann das mit diesem Modell genau so beschreiben, wie sie will

Nachteile:

- Der strukturelle Umbau (ist hoffentlich nicht so aufwändig)
- Der Umbau der Anwendung ist aufwändig und fehlerträchtig
- Synonymie ist datentechnisch gesehen eine Beziehung wie andere auch (z.B. "hierarchisch"). Beziehungen würden somit auf zwei unterschiedliche Arten behandelt
- Man kann nicht darstellen, dass eine Taxonomie ein Objekt einer anderen als Synonym bezeichnet, umgekehrt aber nicht (kommt das vor?). Man müsste dann wie bisher (nur) im einen Objekt eine (einseitige) Beziehung schaffen. Wenn man von so bezeichneten Synonymen die Informationen des Synonyms anzeigen will, muss man dazu doch extra Funktionalitäten einbauen. Ist aber durchaus möglich. Aber dann wird noch klarer, dass Beziehungen auf unterschiedliche Arten im Datenmodell abgebildet werden
- In Datensammlungen müsste in einem Feld beschrieben werden, mit welcher Taxonomie (bei Beziehungen: Taxonomien) sie ursprünglich erstellt wurden. Falls an der Synonymie einmal etwas geändert würde, können sie so wieder korrekt zugewiesen werden



Was machen, wenn zwei Synonyme dieselbe Datensammlung haben?

 - Flora Artwert: Denjenigen nehmen, bei dem "Information original" leer ist > keine Probleme
 - Flora FnsBis: 4 von über 3000 Arten
 - Flora RL02: 3 Synonyme (von über 3000) haben unterschiedliche Informationen
 - Flora Witt: 3 von 915 mit unterschiedlichen Informationen
 - Flora Zw77: 1 von 3340 mit geringen Unterschieden
 - Flora Zw2010: 37 von 6400 mit unterschiedlichen Informationen
 - Moose: Synonym über akzeptierte Referenz. RL04: 2 von 1200
 <br>Lösung: Zuerst akzeptierte Arten importieren und Objekte daraus machen. Danach Synonyme importieren: Wenn die Datensammlung schon existiert: Zusätzliche Datensammlung schaffen, z.B. "Witt (1995): Informationen zum Synonym mit Taxonomie ID x" (zweiter Teil des Titels aus den nachfolgenden Feldern geholt - Datensammlung darf nicht anderst heissen). Zwei neue Felder: Typ der Ds: "Synonym-Info" und "Synonym-Info für Taxonomie-Id" > in Exportformularen nicht darstellen (würde überladen) - kommt über die gleichen Feldnamen eh mit.<br>Nicht vergessen: Dieses komplizierte Vorgehen muss auch bei gewöhnlichen Importen gewählt werden!
- Die Suche muss für Taxonomische Einheiten erweitert werden, die nicht im Baum erscheinen


Wie machen:
- Darstellung im Datensatz:
	- Taxonomien werden gleich wie die bisherige angezeigt
	- Einfach potentiell mehrere
	- Standardtaxonomie oben
- Darstellung im Baum:
	- im Standard wird für die Darstellung im Baum die Taxonomie mit der eigenschaft "aktuelle Standardtaxonomie" = true verwendet
	- Schaltflächen für Gruppen haben rechts Aufklappsymbol
		- Der Benutzer kann hier eine andere Taxonomie wählen
		- Baum wird neu danach aufgebaut
		- Suchfeld findet Objekte aus der aktuell dargestellten Taxonomie
		- Die für die Baumdarstellung benutzte Taxonomie wird unter dem filterfenster angezeigt, z.b.: "Hierarchie nach CSCF (2009):"




Darstellungsvariante ohne Gruppen:

- Taxonomien können gruppenübergreifend sein
- Im Grunde muss man für die Darstellung eine Taxonomie wählen und nicht eine Gruppe
- Man kann Gruppen als Eigenschaft einer Taxonomie erfassen, um die Daten so zusammengefasst darzustellen:
	- statt Schaltlächen sind es Optionenfelder
	- es gibt auch "alle" (heisst: inkl. diejenigen ohne Gruppenangabe, d.h. gruppenübergreifend)
	- im Standard sind alle gewählt
- Strukturbaum: Oberste Ebene könnte sein: 
	"70'000 Objekte"
	- Taxonomie 1 (anzahl)
		- taxonomieeigene Hierarchie nach parent
	- Taxonomie 2 (anzahl)
		- taxonomieeigene Hierarchie nach parent
	- Objekte ohne Taxonomie (anzahl)
		- mit _id aufgelistet
- Taxonomien definieren ihre Hierarchie über das Feld "Parent"
	- so können Hierarchien gebaut werden, die auf beliebigen Stufen enden (Familie, Gattung, Art, Unterart...)
	- es gibt automatisch Objekte jeder Stufe. Niemand muss mehr Gattungen und Familien als Art erfassen
	- man kann ALLE Hierarchien importieren. Solange sie ein Feld "parent" und einen "Namen" haben. Sie brauchen keine anderen vordefinierten Felder
	- beschriftet wird eine Hierarchiestufe immer über ihr Feld "Name"
- Import von DS/BS:
	- es ändert sich nichts: DS und BS werden wie bisher als Objekte in die Arrays von "Datensammlungen" bzw. "Beziehungssammlungen" bestehender Objekte eingefügt
- Import von Taxonomien:
	- zuerst allfällige fehlende Objekte importieren
	- wichtig: Hierarchie muss vollständig vorliegen
		- Feld "Parent" muss immer eine GUID enthalten,
		- diese muss in arteigenschaften.ch existieren,
		- und für diesen Parent muss im Import ein die Taxonomie beschreibender Datensatz existieren
		- "Parent" = GUID heisst: Das ist die Beschreibung der Taxonomie
	- dann Taxonomien GENAU GLEICH wie DS importieren!
- Import von Objekten:
	- neu
	- einzige Bedingung: GUID
	- allfällige Informationen kommen danach als Taxonomie, BS oder DS
	- Export einer Liste von GUID's anbieten? Oder entsprechenden Dienst verlinken?
- Exportieren:
	- Gruppe entfällt. Zuerst werden Taxonomien gewählt
	- daraus wird die Liste der Felder generiert und filtern plus Eigenschaften wählen angeboten
	- In den Eigenschaften wird der Abschnitt Taxonomien gleich dargestellt wie Datensammlungen
- Taxonomische Beziehungen:
	- behalten: nötig für Taxonomien, die nicht nur akzeptierte Arten enthalten

Vorgehen:
- lokal Projekt für Datenumwandlung erstellen:
	- fehlende Objekte erstellen:
		- jedes Objekt laden
		- wenn docs mit den benötigten Hierarchiestufen noch nicht existieren, schaffen
			- Datensammlung beschreiben
			- "Daten": Felder der höheren Hierarchiestufen plus "Name" = Bezeichnung der zu schaffenden Hierarchiestufe
			- "Typ": "Hierarchiestufe"
			- "Bemerkungen": "Von der FNS hinzugefügt"
	- bestehende Objekte anpassen:
		- jedes Objekt laden
		- Taxonomie ausschneiden 
		- wenn nötig seine Eigenschaften anpassen
			- "Name" ergänzen
		- als Arrayobjekt einfügen
		- Objekt speichern
- Anwendung anpassen
- Import wiederholen