

In Arma 3 ist Logistik vielseitig und bereichert jede Mission.
Genauso vielseitig ist das Logistik System in disem Template.
Wir unterscheiden in 4 Module und zwar in ..

- Kisten Logistik
- Slingload Logistik
- Stomperdrohne Logistik
- Luftdrohne Logistik

Das ganze Logistik System ist natürlich auch wieder modular aufgebaut.
Benötigt wird aber ACE 3.


## Kisten Logistik

Kistenlogistik ist in Arma die Standart Logistik.
 
Um das Kistenlogistik Module zu einzurichten braucht es diese Dinge.

1. Helipad mit denn Namen kistelog_spawn

2. Dann muss die Kistenlogistik in der init.sqf aktiviert werden und zwar. 
mit der Funktion. [objekt] call TFW_fnc_kistelog_init;
Der Parameter objekt muss mit dem Namen des Objekts der als Controller verwendet wird, Das können Objekte wie Laptop sein oder auch Spieler oder Fahrzeuge.
Die funktion erkennt automatisch das Objekt und passt das ACE 3 Menü dementsprechend darauf an.

Beispiel: [drohnenterminal4] call TFW_fnc_kistelog_init;

### Kisten Logistik Inhalt

Der Inhalt kann für bestimmte Fraktionen anderst sein.
Die Kisten sind gedacht um ein Fireteam zu Versorgen.

#### Muntion Kiste

Inhalt | Anzahl
------------ | -------------
Sturmgewehr Mag. | 20
Marksman Mag. | 10

#### MG Muntion Kiste

Inhalt | Anzahl
------------ | -------------
LMG Mag. | 5
MMG Mag. | 5

#### AT Muntion Kiste

Inhalt | Anzahl
------------ | -------------
Einweg Launcher | 2
Mehrweg Launcher AT | 1
Mehrweg Launcher AA | 1
AT Muntion | 3
AA Muntion | 3

#### Granten Kiste

Inhalt | Anzahl
------------ | -------------
Rauchgrante Weiss | 8
Handgranate | 8
Unterlauf Granten | 12
Rauchgrante Violett | 4
Rauchgrante Rot | 4
Rauchgrante Grün | 4

#### Sprengstoff Kiste

Inhalt | Anzahl
------------ | -------------
Zünder | 2
Entschärfer Kit | 2
SLAM Mine | 4
Sprengladung | 6
Ruchsackladung | 1

#### Medizin Kiste

Inhalt | Anzahl
------------ | -------------
Kochsalzlösung 1L | 4
Kochsalzlösung 0.5L | 4
Elastische Bandage | 20
Mullbinde | 10
Tourniquet | 4
Epinephrine | 10
Morphine | 10
Operationsset | 1

#### Support Kiste

Inhalt | Anzahl
------------ | -------------
Funk klein | 2
Funk gross | 1
Vector | 1
Laserdesignator | 1
Laser Batterie | 1
Spraydose Grün | 1
Spraydose Rot | 1
Kabelbinder | 4
Spaten | 2
Kartenwerkzeug | 2
Taschenlampe | 2
Android | 2
Ctab Tablet | 1
DAGR | 1
Range Card | 1
Werkzeugkasten | 1
Rucksack | 1

#### Zigaretten Kiste

Inhalt | Anzahl
------------ | -------------
Zigaretten  | 20
Feuerzeug | 5
Streichhölzer | 5


