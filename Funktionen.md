Das TFW Template ist nicht nur für Loadouts und Logistik da. 
Es hat auch viele Funktionen die speziell für Missionsbau gedacht.
Dadurch wird der Missionsbau schneller und abwechslungreicher.
Auch kommen regelmassig neue hinzu oder werdern verbessert.


# Inhalt

- [TFW_fnc_groupattack](https://github.com/unheilligkeit/TFW_Template/wiki/Funktionen#tfw_fnc_groupattack)
- [TFW_fnc_groupdefens](https://github.com/unheilligkeit/TFW_Template/wiki/Funktionen#tfw_fnc_groupdefens)
- [TFW_fnc_grouppatrol](https://github.com/unheilligkeit/TFW_Template/wiki/Funktionen#tfw_fnc_grouppatrol)
- [TFW_fnc_hunting](https://github.com/unheilligkeit/TFW_Template/wiki/Funktionen#tfw_fnc_hunting)
- [TFW_fnc_spawnjet](https://github.com/unheilligkeit/TFW_Template/wiki/Funktionen#tfw_fnc_spawnjet)
- [TFW_fnc_disco](https://github.com/unheilligkeit/TFW_Template/wiki/Funktionen#tfw_fnc_disco)
- [TFW_fnc_aircommander](https://github.com/unheilligkeit/TFW_Template/wiki/Funktionen#tfw_fnc_aircommander)
- [TFW_fnc_drohnspawn](https://github.com/unheilligkeit/TFW_Template/wiki/Funktionen#tfw_fnc_drohnspawn)
- [TFW_fnc_clearcargo](https://github.com/unheilligkeit/TFW_Template/wiki/Funktionen#tfw_fnc_clearcargo)
- [TFW_fnc_farming](https://github.com/unheilligkeit/TFW_Template/wiki/Funktionen#tfw_fnc_farming)
- [TFW_fnc_ambient_sounds](https://github.com/unheilligkeit/TFW_Template/wiki/Funktionen#tfw_fnc_ambient_sounds)
- [TFW_fnc_loadoutchest](https://github.com/unheilligkeit/TFW_Template/wiki/Funktionen#tfw_fnc_loadoutchest)


## TFW_fnc_groupattack

Name: TFW_fnc_groupattack

Description:
    
	Ist eine Funktion die Einheiten Spawnt und einen Angriff startet beim Zielpunkt.
	[_spawn,_side,_unit,_ziel,_radius] spawn TFW_fnc_groupattack;
	
Parameters:
	
-   _spawn = Spawnpunkt auf Karte (Objekt)
-	_side =  Seite der Einheiten 
-	_unit =  Die Einheiten die gespawnt werden (Array)
-	_ziel =  Angriffspunkt auf der Karte (Objekt)
-	_radius = Der Angriffradius (Intiger)

	
Returns:
    
	Nothing

Examples:
   
   ````
   [sp1,east,["rhs_vdv_flora_efreitor","rhs_vdv_flora_grenadier_rpg","rhs_vdv_flora_machinegunner","rhs_vdv_flora_machinegunner_assistant"],at1,100] spawn TFW_fnc_groupattack;
   ````		
Author:
    Florian 
	

## TFW_fnc_groupdefens

Name: TFW_fnc_groupdefens

Description:
    
	Spawnt einheiten die im radius die Häuser und Geschütze besetzt. Je nach einstellung gibt es auch laufende Wachposten.
	[_spawn,_side,_unit,_radius,_patrol] spawn TFW_fnc_groupdefens;
	
Parameters:
	
-	_spawn = Spawnpunkt auf Karte (Objekt)
-	_side = Seite der Einheiten
-	_unit = Die Einheiten die gespawnt werden (Array)
-	_radius = Der Verteidigungs Radius (Intiger)
-	_patrol = Sollen sie patrullieren ja/nein (Boolean)

	
Returns:
    
	Nothing

Examples:
   
   ````
   [sp1,east,["rhs_vdv_flora_efreitor","rhs_vdv_flora_grenadier_rpg","rhs_vdv_flora_machinegunner","rhs_vdv_flora_machinegunner_assistant"],50,true] spawn TFW_fnc_groupdefens;
   ````		
Author:
    Florian
	

	
## TFW_fnc_grouppatrol

Name: TFW_fnc_grouppatrol

Description:
    
	Spawnt Einheiten die Patroulieren und nahe Gebäude durchsucht.
	[_spawn,_side,_unit,_radius] spawn TFW_fnc_grouppatrol;
	
Parameters:
	
-	_spawn = Spawnpunkt auf Karte (Objekt)
-	_side = Seite der Einheiten
-	_unit = Die Einheiten die gespawnt werden (Array)
-	_radius = Der Wegpunkt Radius (Intiger)

	
Returns:
    
	Nothing

Examples:
   
   ````
   [sp1,east,["rhs_vdv_flora_efreitor","rhs_vdv_flora_grenadier_rpg","rhs_vdv_flora_machinegunner","rhs_vdv_flora_machinegunner_assistant"],50] spawn TFW_fnc_grouppatrol;
   ````		
Author:
    Florian
	

	
## TFW_fnc_hunting

Name: TFW_fnc_hunting

Description:
    
	Spawnt Einheiten die eine Zufällig ausgwählter Spieler mit Hunden verfolgt.
	[_spawn,_side,_unit,_speed] call TFW_fnc_hunting;
	
Parameters:
	
-	_spawn = Spawnpunkt auf Karte (Objekt)
-	_side = Seite der Einheiten
-	_unit = Die Einheiten die gespawnt werden (Array)
-	_speed = Die Geschwindigkeit der Einheit 

	
Returns:
    
	Nothing

Examples:
   
   ````
   [spawn3,independent,["LOP_AFR_Infantry_TL","LOP_AFR_Infantry_Rifleman_2","LOP_AFR_Infantry_GL"],"FULL"] call TFW_fnc_hunting;
   ````		
Author:
    Florian
	

## TFW_fnc_spawnjet

Name: TFW_fnc_spawnjet

Description:
    
	Spawnt 5 Jets die denn Luftraum überwachen. 
	[pos1,1000,independent,"I_Plane_Fighter_03_AA_F","I_pilot_F",4000] call TFW_fnc_spawnjet;
	
Parameters:
	
-	_spawn = Spawnpunkt auf Karte (Objekt)
-	_hight = Spawnhöhe (Intiger)
-	_site = Seite der Einheit
-	_plane = Classname des Flugzeug (Classname)
-	_pilot = Classname des Piloten (Classname)
-	_radius = Radius der Wegpunkt

	
Returns:
    
	Nothing

Examples:
   
   ````
   [pos1,1000,independent,"I_Plane_Fighter_03_AA_F","I_pilot_F",4000] call TFW_fnc_spawnjet;
   ````		
Author:
    Florian
	
	

## TFW_fnc_disco

Name: TFW_fnc_disco

Description:
    
	Spawnt Lokal ein Licht die alle paar Sekunden die Lichtfarbe wechselt. 
	[_spawn] call TFW_fnc_disco;
	
Parameters:
	
-	_spawn = Spawnpunkt auf Karte (Objekt)


	
Returns:
    
	Nothing

Examples:
   
   ````
   [licht1] call TFW_fnc_disco;
   
   [licht1] remoteExec ["TFW_fnc_disco",0,true];
   ````		
Author:
    Florian
	

## TFW_fnc_aircommander

Name: TFW_fnc_aircommander

Description:
    
	Zeigt alle Lufteinheiten von allen Seite auf der Map.
	Die Lufteinheiten von der eignen seite werden mit namen und rolle beschrieben.
	[_minHightASL,_minHightAGL,_aircommanders ] call TFW_fnc_aircommander;
	
Parameters:
	
-	_minHightASL : Min. Höhe über Meer (Intiger)
-	_minHightAGL : Min. Höhe über Land (Intiger)
-	_aircommanders : Spieler die es auf der Map sehen können (Array)
	
Returns:
    
	Nothing

Examples:
   
   ````
   [20,80,["Zeus 1","Zeus 2"]] call TFW_fnc_aircommander;
   
   ````		
Author:
    Buur
	

## TFW_fnc_drohnspawn

Name: TFW_fnc_drohnspawn

Description:
    
	Spawnt eine Grosse Drohne in der Luft. (Unbewaffnet)
	[_spawn] call TFW_fnc_drohnspawn;
	
Parameters:
	
-	_spawn = Spawnpunkt auf Karte (Objekt)
	
Returns:
    
	Nothing

Examples:
   
   ````
   [spawn2] call TFW_fnc_drohnspawn;
   
   ````		
Author:
    Florian
	

## TFW_fnc_clearcargo

Name: TFW_fnc_clearcargo

Description:
    
	Löscht Inhalt von Kisten und Fahrzeugen.
	[_object] call TFW_fnc_clearcargo;
	
Parameters:
	
-	_object = Objekt das sein Inhalt gelöscht wird (Objekt)
	
Returns:
    
	Nothing

Examples:
   
   ````
   [kiste2] call TFW_fnc_clearcargo;
   
   ````		
Author:
    Florian
	
## TFW_fnc_farming

Name: TFW_fnc_farming

Description:
    
	Erstellt Zivilisten die der Feldarbeit nachgehen.
	[_spawn,_anzahl] spawn TFW_fnc_farming;
	
Parameters:

-	_spawn = Spawnpunkt auf Karte (Objekt)	
-	_anzahl = Anzahl der Arbeiter (Intiger)
	
Returns:
    
	Nothing

Examples:
   
   ````
   [farm6,1] spawn TFW_fnc_farming ;
   
   ````		
Author:
    Florian
	
## TFW_fnc_ambient_sounds

Name: TFW_fnc_ambient_sounds
Config: Will man weitere Sounds hinzufügen, so muss die genaue Länge des Sounds ergänzt werden. Um den die Länge herauszufinden, benutzt man von Arma 3 Tools, das AudioTool -> WSSDecoder. Die Sounds findet man im Arma Hauptverzeichnis -> Addons -> sounds_f.pbo

Description:
    
	Erstellt eine Kampfgeräusch Kulisse
	[_object] spawn TFW_fnc_ambient_sounds;
	
Parameters:
	
-	_object = Ort wo das Geräusch erzeugt wird (Objekt)
	
Returns:
    
	Nothing

Examples:
   
   ````
   [logik1] spawn TFW_fnc_ambient_sounds;
   
   ````		
Author:
    Florian
	
	
## TFW_fnc_loadoutchest

Name: TFW_fnc_loadoutchest

Description:
    
	Erstellt eine Loadout auswahl mit Ace Interaktion.
	[_object,_Boolean] call TFW_fnc_loadoutchest;
	
Parameters:
	
-	_object =  Objekt dem das Loadout dialog hinzugefügt wird. (Objekt)
-   _Boolean = True alle Loadouts werden angezeigt. / False nur die Loadouts der eingestelten Fraktion werden angezeigt. (Boolean)

Returns:
    
	Nothing

Examples:
   
   ````
   [kiste,false] call TFW_fnc_loadoutchest;
   
   ````		
Author:
    Florian
	
	


