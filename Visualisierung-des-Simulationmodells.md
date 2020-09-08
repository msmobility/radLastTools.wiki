Das Hauptziel dieser Anwendung ist die Analyse von bereits simulierten Szenarien. Die Szenarien werden mit dem Modell FOCA simuliert (https://github.com/msmobility/foca). Nachdem man in der linken Spalte auf die Schaltfläche "Ergebnisse des Simulationsmodells" geklickt hat, gelangt man zur Anwendung.  

![Anwendung starten und Szenarien auswählen](https://github.com/msmobility/radLastTools/blob/master/wiki_images/start_foca_results_tool.JPG)

Die Spalte "Verfügbare Szenarien" enthält eine Liste der bereits simulierten Szenarien. Einzelheiten zum Setting dieser Szenarien sind im Abschnitt Fallstudien definiert. Der Benutzer kann nun beliebig viele Szenarien auswählen, um die Ergebnisse nach verschiedenen Indikatoren zu vergleichen. Ein Klick auf die Schaltfläche "Aktualisieren" zeigt die Ergebnisse im zentralen Panel an. 
 

Once the results are loaded, you can navigate in the following tabs: 
Parcels
* Tours
* Distance
* Time
* Emissions: shows the CO2 emissions derived from the last-mile deliveries (the emissions of the main run – long-distance are also plotted for comparison purposes). This tab contains two plots, in order to compare the effects of electrifying part of the diesel vehicles (we assume bicycles are always electric assisted). The bars within the box “basic settings” allow the user to define a certain percentage of electric vehicles. The results are automatically updated. The information contained in the input boxes entitled “Advanced settings” can be used to modify the emission factors. The parameters are provided with default values, and are defined as follows: 
    * Fuel consumption: consumption in l/100 km for diesel vehicles.
    * Fuel CO2 emissions: emissions produced by the combustion of a l of fuel, in g. 
    * Electric consumption of vans: consumption of an electric van in kWh/100 km. 
    * Electric consumption of cargo bikes: consumption of a cargo bike in kWh/100 km. 
    * CO2 emissions by electricity production: emissions produced to produce 1 kWh, in g. 
    * Costs: shows the cost of the last-mile delivery process, by market segment (subplot). Please select as many segments as desired to visualize the costs. The colors represent different cost types, according to the legend. By default, costs are calculated using default parameters. Please modify them using the controls of the left side. The cost parameters are defined as follows: 
* Map
* Density
