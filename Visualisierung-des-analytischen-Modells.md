## Einführung zum Modell

Das Tool visualisiert die Ergebnisse des analytischen Modells zur Optimierung der Zustellung. Um zu diesem Bereich des Tools zu gelangen, wählen Sie bitte den Reiter "Optimierung der Zustellung" am linken Rand des Bildschirms:

<br>

<p align="center">
<img src="https://github.com/msmobility/radLastTools/blob/master/wiki_images/navigation.png" width="700">
</p>

<br>

Ziel des analytische Modells ist es erste Anhaltspunkte dafür zu geben, unter welchen Umständen eine (teilweise) Zustellung mit Lastenrädern rentabel ist. Dabei wird das betrachtete Gebiet in verschiedene Zonen unterteilt. Außerdem werden Pakete anhand ihres Volumens einer der vier Paketklassen XS, S, M und L zugeordnet. Das Modell definiert nun fünf Zustellungsmodi mit Hilfe derer eine Zone beliefert werden kann:

* Modus 1: Reine LKW Zustellung
* Modus 2: Lastenrad für XS; LKW für S, M und L
* Modus 3: Lastenrad für XS und S; LKW für M und L
* Modus 4: Lastenrad für XS, S und M; LKW für L
* Modus 5: Reine Lastenrad Zustellung  

Für jede Zone, welche von einem Verteilzentrum beliefert wird, schätzt das Modell die Kosten des jeweiligen Zustellungsmodus und wählt dann die kostengünstigste Option. Dafür benötigt das Tool Informationen zu den Kostenparametern, den Zonen, den Verteilzentren sowie zur Paketnachfrage. Erstere können im Bereich der roten Box angepasst werden: 

<br>

<p align="center">
<img src="https://github.com/msmobility/radLastTools/blob/master/wiki_images/cost_parameter.png" width="700">
</p>

<br>

Sobald die Kostenparameter eingestellt wurden, klicken Sie bitte auf "Aktualisieren", um die optimalen Zustellungsmodi zu ermitteln. Nach wenigen Sekunden Berechnungszeit zeigt das Tool die neuen Zustellungsmodi sowie weitere Statistiken zu Kosten, Transportträgern, Nachfrage und Stau in den jeweiligen Reitern:

<br>

<p align="center">
<img src="https://github.com/msmobility/radLastTools/blob/master/wiki_images/reiter.png" width="700">
</p>

<br>

Zum Start werden die Inputdaten geladen, welche sich in "radLastTools/mode_choice_visualizer/input/" befinden. Im Fall der aktuellen Implementierung sind das Beispieldaten für München. **Das Tool kann jedoch genauso für andere Gebiete benutzt werden,** indem der Nutzer Inputdaten zu den Zonen, Verteilzentren sowie der Paketnachfrage mittels Datei-Upload hochlädt.

## Datei-Upload

Um die nutzerspezifischen Inputdateien hochzuladen, klicken Sie bitte im folgenden Reiter auf "Browse...". Daraufhin öffnet sich ein neues Dialogfenster, in welchem Sie die gewünschten Dateien auf Ihrem lokalen Rechner auswählen können (pro Upload mehrer Dateien möglich).


Daraufhin klicken Sie bitte auf "Upload bestätigen". Das Tool wird die Dateien prüfen und Ihnen sofort eine Rückmeldung geben. Liegen die Dateien im benötigten Format vor, erscheint die Meldung "Inputdateien konsistent". Wenn Sie nun im Reiter "Optimierung der Zustellung" erneut auf "Aktualisieren" klicken, wird die Ermittlung der Zustellungsmodi für die hochgeladenen Inputdateien durchgeführt.

Um vom Tool verarbeitet werden zu können, müssen die Dateien in bestimmten Formaten vorliegen und korrekt benannt werden. Die korrekten Dateinamen sind:
* "area.csv": Flächenangaben der Zonen
* "distributionCenters.csv": Informationen zu den Verteilzentren
* "congestion.csv": Staufaktoren der Zonen
* "dxs.csv": Paketdichten pro Zonen und Verteilzentrum für XS
* "ds.csv": Paketdichten pro Zonen und Verteilzentrum für S
* "dm.csv": Paketdichten pro Zonen und Verteilzentrum für M
* "dL.csv": Paketdichten pro Zonen und Verteilzentrum für L
* "zones.zip": Shapefile der Zonen
