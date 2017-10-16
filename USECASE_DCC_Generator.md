# DCC Generierung

In diesem Fall erzeugt der ESP8266 mit Hilfe einer [H-Bridge](Begriff-H-Bridge) ein DCC-Signal mit welchem ein normaler DCC-Decoder gesteuert werden kann.

Die Befehlen können z.B. per WLAN an den ESP8266 verschickt werden, dieser generiert ein DCC-Signal für eine H-Bridge. Mit diesem DCC-Signal wird dann ein klassischer DCC-Decoder angesteuert, der dann den Motor regelt.

Z21 App oder Wlan-Maus => WLAN => ESP8266 => H-Bridge => DCC-Signal => DCC-Decoder => Motor / Sound

Es ist darauf zu achten, dass die H-Bridge ausreichend dimensioniert ist. Im Spassbahn-Forum gab es die Diskussion, ob die H-Bridge überhaupt so stark sein muss oder ob es nicht ausreichen würde, den Decoder über den PowerPack-Eingang zu versorgen und eine "schwache" H-Bridge zu nutzen. (Diesen Test überlasse ich gerne anderen Personen) 

## Funktionsumfang
* Generiert ein DCC-Signal mit
    * 128 Fahrstufen
    * 28 Funktionstasten


## Ansteuerung

Die Lösung kann über 2 Wege gesteuert werden:

* Der Decoder kann sich über WLAN mit einer Z21 verbinden und von dort die Befehle erhalten.
* Der Decoder kann eine Z21 simulieren und ein WLAN-Netz aufspannen.
   Anschließend kann man den Decoder direkt und ohne die Notwendigkeit einer Z21 ansteuern. Die Z21-App oder die WLAN-Maus kann zur Steuerung genutzt werden.


## Schaltplan / Aufbau

Die aktuelle Schaltung besteht aus einem NodeMCU (D1 oder ähnliches würde natürlich auch gehen), einer L298N Motor Platine, einem NPN-Transitor (2N2222A), zwei 1k Ohm Widerstände und einem Akku-Pack.

<kbd>![](img/L298nDCC.png)</kbd>

Natürlich können auch andere H-Bridge genutzt werden. Hier muss ggf. noch eine unabhängig 5V Versorgung hinzugefügt werden.

## Technischer Hintergrund

Das Signal wird im ESP8266 über den SPI-Ausgang erzeugt. Dieser Ausgang hat einen Hardware-Buffer, so dass sichergestellt ist, dass das DCC-Timing eingehalten werden. Es wird also immer ein DCC-Paket erzeugt, in das notwendige SPI-Format gewandelt und anschließend in den Hardware-Buffer geschrieben. Bei den ersten Tests stellt sich heraus, dass die SPI-Library beim Senden so lange blockiert, bis das Paket komplett verschickt wurde. Desweiteren blockierte die Library direkt drei GPIO für MISO, MOSI, SCK. Also habe ich die SPI-Library genommen und sie auf das nötigste reduziert. Jetzt wird nur noch ein Pin (13 bzw. D7) genutzt. Dieser Pin ist fest, da er der einzige nutzbare Port mit Hardware-mäßiger SPI Unterstützung ist.

"Halbes" DCC
An D7 liegt aber nur eine Art "positive Halbwelle" des DCC-Signales an. (siehe das erste Signal in der folgenden Grafik).
Da das DCC-Signal aber eine Wechselspannung ist, benötigt man aber auch noch die "negative Halbwelle". Aus diesem Grund wird das Signal von D7 einmal über einen Transistor invertiert (siehe zweites Signal).
An DCC-Paketen wird einmal ein Paket für die Geschwindigkeit und Richtung erzeugt und danach die ganzen Pakete für den Zustand von F0 bis F28.

## Konfiguration

[Konfigfile](https://github.com/littleyoda/littleyoda-DCC-Decoder/tree/master/Config-Templates/DCCSignalGenerator)


## Warum dieser Ansatz?

Zwei Gründe (wovon ich aber nur den ersten wirklich teile)

1. Nutzung von Sound

   Obwohl es auch möglich wäre, Sound über den ESP8266 abzuspielen, ist die Nutzung eines klassischen DCC-Sounddecoder doch sehr viel einfacher.

2. bessere Qualität der Motoransteuerung

   Bei der Nutzung einer einfachen H-Bridge zur Motorsteuerung wird meistens nur ein einfaches lastunabhängiges PWM-Signal generiert. Hier sind die DCC-Decoder deutlich weiter.



## Prototypen

Da Julian Zimmermann, der diesen Ansatz im Spassbahn-Forum [vorgestellt](http://www.spassbahn.de/forum/index.php?thread/11462-spa%C3%9Flan-topfschlagen-im-minenfeld/&postID=117854) hatte, keine Zeit hatte ihn zu verfeinern und mich das Technische interessierte, habe ich ihn um die Sourcen gebeten, damit ich es in mein Framework integrieren kann. Nach einigen frustrierenden Abenden habe ich einen Prototypen zum laufen gebracht: Der Motorblock reagierte endlich auf die generierten DCC-Befehle.


![](https://www.open4me.de/my-content/20170708_DCC_Generator.jpg)

[Entwicklungsgeschichte](http://gartenbahntechnik.de/forum/viewtopic.php?f=22&t=418)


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

## Mögliche Weiterentwicklungen
Entwicklung einer Platine mit zwei [H-Bridge](Begriff-H-Bridge) vom Typ [DRV8870](http://www.ti.com/product/DRV8870) zur Reduzierung des Platzbedarfes. 

