Ein Hinweis vorab: 
Fertige Dekoder oder Bausätze biete ich nicht aus rechtlichen Gründen nicht an. Platinen könnt ihr, so lange Vorrat reicht, bei mir gegen Unkostenbeitrag + Porto erhalten und ich bin gerne dabei euch Bezugsquellen für die einzelnen Bauteile zu nennen, wenn es hier Probleme gibt.

Die folgenden Platinen bzw. Schaltungsaufbauten sind im Laufe der Zeit entstanden:

# Weichendecoder
Ein einfacher Weichendecoder, der zwei Weichenmotoren ansteuern kann.
Die Befehle werden entweder per DCC von den Schienen empfangen oder per WLAN von einer Z21.

[Weitere Informationen](http://spurg.open4me.de/wordpress/784/Weichendecoder)

[Konfigfile](https://github.com/littleyoda/littleyoda-DCC-Decoder/tree/master/Config-Templates/WeichenDecoder)

# Lokdekoder 1
Ein einfacher Lokdekoder, der eine fertige [H-Bridge](Begriff-H-Bridge) nutzt.
Die Befehle werden entweder per DCC von den Schienen empfangen oder per WLAN von einer Z21.

[Weitere Informationen](http://spurg.open4me.de/wordpress/786/Lokdekoder)

# Lokdekoder (DRV8870)
Ein einfacher Lokdekoder, der einen [DRV8870](http://www.ti.com/product/DRV8870) als [H-Bridge](Begriff-H-Bridge) nutzt.
Bedingt durch die Bauform des DRV8870 nicht so ganz einfach zu löten.

[Weitere Informationen](http://gartenbahn-45-mm.phpbb8.de/allgemein-f29/lok-akku-und-wlan-nahtlose-z21-integration-t8336-15.html#p105953)

[Konfigfile, Befehle von einer Z21-Zentrale](https://github.com/littleyoda/littleyoda-DCC-Decoder/blob/master/Config-Templates/LocoPWM%20DRV8860%20Platine/config.json)

[Konfigfile, inkl. Z21 Simulation](https://github.com/littleyoda/littleyoda-DCC-Decoder/tree/master/Config-Templates/LocoPWMwithSimulatesZ21)

# WLAN nach DCC Decoder
Ein Deocder, der ein DCC Signal generiert, mit denen klassische DCC-Decoder betrieben werden kann.
Sinnvoll, wenn man auf die Funktionalität von klassischen DCC-Decodern (Sound, ...) nicht verzichten will, aber DCC über Schienen nicht nutzen will.

[Weitere Informationen](http://gartenbahntechnik.de/forum/viewtopic.php?f=22&t=418)

[Konfigfile und weitere Informationen](https://github.com/littleyoda/littleyoda-DCC-Decoder/tree/master/Config-Templates/DCCSignalGenerator)
