Willkommen im WLANThermo Hardware Wiki!
Es gibt folgende Versionen der Hardware:
# Version 1
Dies ist die erste Version 
![WLANThermo Version 1](http://madsciencelab.de/wp-content/uploads/2016/02/WLANThermo_v1.jpg)
Sie enthält neben dem AD-Wandler nur einen Transistor für einen Summer.
Die spätere Pitmasterfunktion wurde hier meistens über einen Fahrtenregler am Add-On Anschluss realisiert, auf der Platine ist diese noch nicht vorgesehen.
# Version 2
Diese ist weitestgehend identisch zur Version 1 aufgebaut. Lediglich die Anordnung von Messwiderstand und Temperatursensor ist vertauscht. Im Bild ist eine Version 2 zu sehen, man beachte die gegenüber der Platinenbeschriftung vertauschte Bestückung.
![WLANThermo Version 2](http://madsciencelab.de/wp-content/uploads/2016/02/WLANThermo_v2.png)
# Version 3
Hier versorgt ein Step-Down Wandler die Schaltung und den Raspberry aus einem 12V Eingang mit 5V.
Eine Pitmaster Schaltung erlaubt den Anschluss eines Lüfters zur automatischen Temperaturregelung
Ein 20x4 Text-LCD ist vorgesehen um direkt am Grill die Temperaturen ablesen zu können
Displaybeleuchtung und Raspberry werden von einem ATtiny ein- und ausgeschaltet
![WLANThermo Version 3](http://madsciencelab.de/wp-content/uploads/2016/02/WLANThermo_v3_THT.png)

Es gibt auch eine eher seltene SMD-Version:
![WLANThermo Version 3 SMD ](http://madsciencelab.de/wp-content/uploads/2016/02/WLANThermo_v3_SMD.png)
# Mini
Hier werden die 12V für den Lüfter per Step-Up aus 5V erzeugt, dadurch ist die Versorgung mit einer USB-Powerbank möglich. Das Display wurde gegen ein Nextion-TFT getauscht und der ATtiny wurde weggelassen.
Es wurde auch ein Gehäuse zum 3D-Druck designt.
![WLANThermo mini](http://madsciencelab.de/wp-content/uploads/2016/02/WLANThermo-mini.jpg)