# Entwicklungsumgebung

Sofern euch die [fertig kompilierten Dateien](https://github.com/littleyoda/littleyoda-DCC-Decoder/releases) nicht reichen oder ihr selber entwickelt möchtet, benötigt ihr eine Entwicklungsumgebung.

Die ArduinoIDE reicht für das kompilieren dieses Frameworks zwar aus, wirklich Spaß damit ein Projekt dieser Größe zu bearbeiten macht es aber nicht. Ich empfehle dann Eclipse aus Entwicklungsumgebung.

## ArduinoIDE
Auf der Arduino Webseite gibt es eine [Installationsanleitung](https://www.arduino.cc/en/Guide/Windows). Bitte beachtet, dass auch Java installiert sein muss.

### ESP8266 hinzufügen
Das die ArduinoIDE standardmäßg nicht kennt, muss der esp8266 gemäß [dieser Anleitung](https://github.com/esp8266/Arduino#installing-with-boards-manager) hinzugefügt werden.

### Projekt auschecken
TODO

### Projekt öffnen
Über "Datei/Öffnen" kann das Projekt geladen werden, in dem die Datei littleyoda-DCC-Decoder.ino in dem entsprechenden Verzeichnis ausgewählt wird.

### Einstellungen
Unter "Werkzeuge/Board" muss das passende ESP8266 ausgewählt werden

### Überprüfen und Hochladen
Über das Häkchen-Symbol kann das Programm zum ersten mal kompiliert werden. Dieser Vorgang kann je nach Rechner schon eine Minute dauern. Sollte der Prozess erfolgreich gewesen sein, erscheint im unteren Drittel des Fensters die Meldung "Kompilieren abgeschlossen".

Über das "Pfeil-nach-Rechts"-Symbol kann das Programm auf das ESP8266 Board übertragen werden.



## Eclipse
### Eclipse mit Sloeber 
* [Java installieren](https://java.com/de/download/)
* [Eclipse mit Sloeber](http://eclipse.baeyens.it/) installieren

    Fertige Pakete zum installieren: [Linux](http://eclipse.baeyens.it/stable.php?OS=Linux) [Windows](http://eclipse.baeyens.it/stable.php?OS=Windows)
### Eclipse für den esp8266 konfiguieren
- Eclipse starten
- Windows/Preferences
- In dem Preferences-Dialog unter "Arduino/Platforms and Boards" die Option "esp8266/esp8266/2.3.0" auswählen und Apply klicken
- In dem Preferences-Dialog unter "Arduino/Library Mangeer" folgende Libraries auswählen und Apply klicken

	| Libary | Version |
	| ------ | ------ |
	| ArduinoJson | 5.11.1 |
	| LinkedList | 1.2.3 |
	| Adafruit_MCP23017 | 1.0.1 |
     
Diese Versionen geben den letzten erfolgreich getesteten Stand an. Neue Versionen werden wahrscheinlich auch funktionieren, aber sie sind nicht getestet.
    
### Projekt auschecken
TODO

### Projekteinstellungen
- Projekt auswählen
- Unter Properties:
	- "C/C++ General"
	- "Paths and Symbols"
	- Tab "Source Location"
	- Ersten Eintrag auswählen
	- "Edit Filter"
	- Und über ADD, den folgenden Eintrag hinzufügen
	- "libraries/ArduinoJson/fuzzing/"
- Unter Arduino/"Add a library to the selected Projekt
 	Hier müssen die folgenden Library aktiviert werden:
	![](img/EU_Libs1.png)