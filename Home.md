
## Sicherheitsbestimmungen 
Bei der Erstellung von Steuerungen müssen die Regeln für Steuerungstechnik nach VDE 0113 eingehalten werden. Zustände die Personen oder Maschinen gefährden sind zwingend zu vermieden. Nach einem Ausfall der Netzspannung dürfen Maschinen nicht selbsttätig wieder anlaufen.
Zusätzlich ist auf Drahtbruchsicherheit und Erdschlusssicherheit zu achten. Zum Ausschalten von Steuerungsfunktionen werden Öffner eingesetzt. Die Steuerung erwartet als Ausschaltbefehl dann ein 0-Signal. Ein Drahtbruch wird in diesem Fall von der Steuerung wie ein Ausschaltbefehl interpretiert.
Zum Einschalten werden Schließer verwendet. Die Steuerung erwartet zum Einschalten ein 1-Signal. Bei einem Erdschluss liegt ein 0-Signal an der Steuerung an. Bei einem Erdschluss führt das Eintasten zum Auslösen der Überstromschutz-einrichtung. Die Steuerung kann nicht eingeschalten werden.

Die VDE 0113 schreib auch den Einsatz von NOT-HALT-Schaltern und Reißleinenschalter vor. Bei einer Störung muss die Funktion von NOT-HALT-Schaltern und Sicherheits-Grenztastern auf alle Fälle wirksam bleiben.

Ein NOT-AUS-Taster darf daher nie softwaremäßig verarbeitet werden!

Bei STOPP-Funktionen wird zwischen verschiedenen Kategorien unterschieden:
+ Kategorie 0: Stillsetzen einer Maschine durch sofortiges Abschalten der Energie zum Antriebselement.
+ Kategorie 1: Gesteuertes Stillsetzen, bei dem die Energie zum Antriebselement bis zum Stillstand aufrechterhalten wird, z. B. bei Gegenstrombremsen.
+ Kategorie 2: Gesteuertes Stillsetzen, bei dem die Energie zum Antriebselement auch nach dem Stillstand bestehen bleibt, z. B. bei Servomotoren.

Eine Steuerung kann nicht erkennen, ob ein Schließer oder ein Öffner am Eingang angeschlossen ist oder ob der Zustand „1“ durch einen betätigten Schließer oder einen nicht betätigten Öffner zustande kommt. Bei der Programmierung muss daher überlegt werden, welche Signalzustände an den Eingängen anliegen.


## Haftungsausschluss:
Jeder Anwender ist für den sachgemäßen Betrieb seines LOGO!-Systems selbst verantwortlich. Die folgenden Programmvorschläge entheben nicht der Verpflichtung zu sicherem Umgang bei Anwendung, Installation, Betrieb und Wartung. Durch die Nutzung der folgenden Programm-Beispiele erkennst du an, dass das der Autor unter keinen Umständen für möglicherweise infolge der Nutzung auftretende Sach- und/oder Personenschäden haftbar gemacht werden können.

Für den sicheren Betrieb von Projekten und Lösungen ist es erforderlich, geeignete Schutzmaßnahmen nach VDE, IEC und DIN zu ergreifen und jede Komponente in ein ganzheitliches Schutz-Konzept zu integrieren, das dem aktuellen Stand der Technik entspricht. Dabei sind alle eingesetzten Produkte von allen Herstellern zu berücksichtigen.

Der Anschluss aller Steuerungskomponenten an 230V Netzspannung darf ausschließlich nur von einer Elektrofachkraft erfolgen!
