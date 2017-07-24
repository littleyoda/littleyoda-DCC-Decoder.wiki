#Debug über die serielle Schnittstelle

Wenn man den Computer über ein USB-Kabel mit dem Computer verbindet, kann auf dem ESP8266 über die serielle Schnittstelle zugegriffen werden. Als Baudrate ist 115200 einzustellen.

Im laufenden Betrieb werden zum einen die Logmeldeungen über die serielle Schnittstelle ausgeben, zum anderen stehen verschiedene Befehle zur Verfügung. Diese Befehle werden über einzelne Buchstaben ausgelöst. Groß- und Kleinschreibung sind releant

Folgende Befehle sind implementiert

'd': 
	Zeigt diverse Informatioen über den ESP8266 inkl. Speicher, Wifi an.
	
'r': 
	Startet den ESP8266 neu. Dieser Weg ist relativ unzuverlässig, so dass man ihn ggf. doch aus- und wieder einschalten muss.

'D':
	löscht das aktuelle Konfig-FIle. Nach dem Neustarten dese ESP8266 ist er wieder über das WLAN-Netz "Hallo World" und der IP-Adresse 192.168.4.1 erreichbar.
'a':
	Aktiviert den AccessPoint-Modus unabhängig von dem Konfig-File. Die genutzte IP-Adresse kann über die 'd'-Funktion angezeigt werden.