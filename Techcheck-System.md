In diesem Template ist ein Techcheck System.
Ob es verwendet wird ist dem Missionsbauer überlassen standart mässig ist es deaktiviert.

Der Sinn davon ist es das Leute selbstständig auf denn Server verbindet. Das heisst die Person hat das Richtig Modset ect.
Dann bekommt dieser Spieler ein Code der in seinem Profil gespeichert wird.

Kommt der Spieler dann später zur Mission wird der Code der im Profil gespeichert ist abgefragt.
Ist der Code richtig dann kann der Spieler ganz normal Spielen.
Ist der Code falsch dann wird der Spieler vom Server verwiesen mit der Meldung das er kein Techcheck gemacht hat.

Damit ist es möglich Techchecks zu machen ohne anwesend zu sein.


## Einstellungen für Missionsbauer

Als Missionsbauer hat das Template 3 Modi.

1. Test Modus
2. Missions Modus
3. Deaktiviert


Modus 1 in diesem Modus wird der Code übergeben.

Modus 2 in diesem Modus wird der Code abgefragt.

Modus 3 in diesem Modus ist das System deaktiviert das ist die Standart einstellung.


## Einstellungen des Codes

In der der Description.ext kann man denn Parameter voreinstellen.

Modifizieren des Codes selber findet so statt.

![Techcheck](http://ni441265-2.web12.nitrado.hosting/img/techcheck.png)

Öffnet die initPlayerLocal.sqf

1. Der voreingestellter Code ersetzen durch ein eigenen.
2. Der Code ersetzen durch Code von schritt eins.
3. Solltes du nicht Mitglied von TFW sein ersetze der Variabel TAG durch eine Eigen wie zum beispiel tac_techcheck.
