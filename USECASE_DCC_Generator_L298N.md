# DCC Generator mit Hilfe einer L298N-Platine

Dieses Dokument beschreibt wohl den einfachsten Aufbau eines [DCC Generators](USECASE_DCC_Generator).

## Schaltplan / Aufbau

Die aktuelle Schaltung besteht aus einem NodeMCU (D1 oder ähnliches würde natürlich auch gehen), einer L298N Motor Platine, einem NPN-Transitor (2N2222A), zwei 1k Ohm Widerstände und einem Akku-Pack.

<kbd>![](img/L298nDCC.png)</kbd>

Natürlich können auch andere H-Bridge genutzt werden. Hier muss ggf. noch eine unabhängig 5V Versorgung hinzugefügt werden.


![](https://www.open4me.de/my-content/20170708_DCC_Generator.jpg)



## Erster Praxiseinsatz
Zoltan hat diesen Ansatz in seiner Harzkamel eingebaut.

Im Garten Bahn Forum hat er den Einbau [dokumentiert](http://www.gbforum.de/viewtopic.php?f=17&t=1087).

[![Harzkamel](https://img.youtube.com/vi/voZzVlcHkOM/0.jpg)](https://www.youtube.com/watch?v=voZzVlcHkOM)

<kbd>![](img/DCC_Generator1.jpg)Copyright by Zoltan Egyed</kbd>
<kbd>![](img/DCC_Generator2.jpg)Copyright by Zoltan Egyed</kbd>

Bestandteile:
* Nodemcu-Board
* L293D-Platine
* Widerstände + Transistor
* 4 16850 Akkus
* ESU LokSound 4 XL 

 