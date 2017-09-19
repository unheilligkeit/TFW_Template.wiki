Das TFW Template ist nicht nur für Loadouts und Logistik da. 
Es hat auch viele Funktionen die speziell für Missionsbau gedacht.
Dadurch wird der Missionsbau schneller und abwechslungreicher.
Auch kommen regelmassig neue hinzu oder werdern verbessert.


# Inhalt

-[TFW_fnc_groupattack]()





## TFW_fnc_groupattack

Name: TFW_fnc_groupattack

Description:
    
	Ist ein Funktion die Einheiten Spawnt und einen Angriff startet beim Ziel punkt.
	[_spawn,_side,[_unit],_ziel,_radius] spawn TFW_fnc_groupattack;
	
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
	


