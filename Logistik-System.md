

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

### Kisten Inhalt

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

#### Granaten Kiste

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



## Slingload Logistik

Slingload Logistik ist in Arma eine Logistik Art die auf Mobilität legt.
 
Um das Slingloadlogistik Module zu einzurichten braucht es diese Dinge.

1. Helipad mit denn Namen airlog_spawn

2. Dann muss die Kistenlogistik in der init.sqf aktiviert werden und zwar. 
mit der Funktion. [objekt] call TFW_fnc_airlog_init;
Der Parameter objekt muss mit dem Namen des Objekts der als Controller verwendet wird, Das können Objekte wie Laptop sein oder auch Spieler oder Fahrzeuge.
Die funktion erkennt automatisch das Objekt und passt das ACE 3 Menü dementsprechend darauf an.

Beispiel: [drohnenterminal3] call TFW_fnc_airlog_init;

### Slingload Kisten Inhalt

Der Inhalt kann für bestimmte Fraktionen anderst sein.
Die Kisten sind gedacht um ein Squad zu Versorgen.

#### Muntion Kiste

Inhalt | Anzahl
------------ | -------------
Sturmgewehr Mag. | 40
Marksman Mag. | 10
LMG Mag. | 10
MMG Mag. | 10
Sniper Mag. | 10


#### AT Muntion Kiste

Inhalt | Anzahl
------------ | -------------
Einweg Launcher | 4
Mehrweg Launcher AT | 2
Mehrweg Launcher AA | 2
AT Muntion | 6
AA Muntion | 6

#### Granaten Kiste

Inhalt | Anzahl
------------ | -------------
Rauchgrante Weiss | 10
Handgranate | 10
Unterlauf Granten | 20
IR Granate | 5
Knicklicht Rot | 5
Knicklicht Weiss | 5
Knicklicht IR | 5
Rauchgrante Violett | 5
Rauchgrante Rot | 5
Rauchgrante Grün | 5
UGL Rauchgrante Weiss | 5
UGL Rauchgrante Grün | 5
UGL Rauchgrante Rot | 5
UGL Flar Weiss | 5


#### Sprengstoff Kiste

Inhalt | Anzahl
------------ | -------------
Zünder | 2
Zünder Gross | 2
Entschärfer Kit | 2
Minendetektor | 1
SLAM Mine | 10
Sprengladung | 10
Ruchsackladung | 5
AT Mine | 10
Claymore | 10
APSR Mine | 10
Stolperdraht Mine | 10
Spring Mine | 10

#### Medizin Kiste

Inhalt | Anzahl
------------ | -------------
Kochsalzlösung 1L | 20
Kochsalzlösung 0.5L | 30
Elastische Bandage | 80
Mullbinde | 40
Tourniquet | 10
Epinephrine | 40
Morphine | 40
Operationsset | 2
Erste Hilfe Kit | 2
Leichensäcke | 10


#### Support Kiste

Inhalt | Anzahl
------------ | -------------
Funk klein | 2
Funk gross | 2
Vector | 2
Laserdesignator | 2
Laser Batterie | 2
Spraydose Grün | 2
Spraydose Rot | 2
Kabelbinder | 10
IR Strobe | 10
Spaten | 4
Kartenwerkzeug | 2
Taschenlampe | 10
Android | 5
Ctab Tablet | 2
DAGR | 2
Bolzenschneider | 2
Range Card | 2
Helmkamera | 2
Kestrel | 2
Werkzeugkasten | 2
UAV Batterie | 2
Rucksack | 4


#### FOB Container

Inhalt | Anzahl
------------ | -------------
Sturmgewehr Mag. | 40
Marksman Mag. | 10
LMG Mag. | 10
MMG Mag. | 10
Sniper Mag. | 10
Einweg Launcher | 4
Mehrweg Launcher AT | 2
Mehrweg Launcher AA | 2
AT Muntion | 6
AA Muntion | 6
Rauchgrante Weiss | 10
Handgranate | 10
Unterlauf Granten | 20
IR Granate | 5
Knicklicht Rot | 5
Knicklicht Weiss | 5
Knicklicht IR | 5
Rauchgrante Violett | 5
Rauchgrante Rot | 5
Rauchgrante Grün | 5
UGL Rauchgrante Weiss | 5
UGL Rauchgrante Grün | 5
UGL Rauchgrante Rot | 5
UGL Flar Weiss | 5
Zünder | 2
Zünder Gross | 2
Entschärfer Kit | 2
Minendetektor | 1
SLAM Mine | 10
Sprengladung | 10
Ruchsackladung | 5
AT Mine | 10
Claymore | 10
APSR Mine | 10
Stolperdraht Mine | 10
Spring Mine | 10
Kochsalzlösung 1L | 20
Kochsalzlösung 0.5L | 30
Elastische Bandage | 80
Mullbinde | 40
Tourniquet | 10
Epinephrine | 40
Morphine | 40
Operationsset | 2
Erste Hilfe Kit | 2
Leichensäcke | 10
Funk klein | 2
Funk gross | 2
Vector | 2
Laserdesignator | 2
Laser Batterie | 2
Spraydose Grün | 2
Spraydose Rot | 2
Kabelbinder | 10
IR Strobe | 10
Spaten | 4
Kartenwerkzeug | 2
Taschenlampe | 10
Android | 5
Ctab Tablet | 2
DAGR | 2
Bolzenschneider | 2
Range Card | 2
Helmkamera | 2
Kestrel | 2
Werkzeugkasten | 2
UAV Batterie | 2
Rucksack | 4



#### Lazarett Container

Inhalt | Anzahl
------------ | -------------
Kochsalzlösung 1L | 40
Kochsalzlösung 0.5L | 40
Elastische Bandage | 160
Mullbinde | 80
Tourniquet | 20
Epinephrine | 80
Morphine | 80
Operationsset | 10
Erste Hilfe Kit | 10
Leichensäcke | 20


#### Reparatur Container

Inhalt | Anzahl
------------ | -------------
Werkzeugkasten | 5
Rucksack | 5


#### Treibstoff Container

Verfügt über Treibstoff.


#### Fahrzeug Munition Container

Verfügt über Fahrzeugmunition.






