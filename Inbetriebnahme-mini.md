# Voraussetzungen
* Platine wie unter "Aufbau mini" beschrieben bestückt und gelötet
* ICs nicht bestückt
* Raspberry nicht verbunden
* Keine Sensoren angeschlossen
* 5V Versorgung über Handyladegerät o.ä. bereit, noch nicht angeschlossen
* Platine liegt auf nicht leitfähigem Untergrund, keine Drähte liegen drunter

## Zu den Messungen
* Es muss ein funktionsfähiges Messgerät vorhanden sein, idealerweise ein Digitalmultimeter
* eingestellter Spannungsmessbereich bis 5V. Bei den meisten Messgeräten wird dies also der 20V Bereich sein
* Bezugspotential für die folgenden Messungen ist immer GND, dies liegt z.B. an den Ringen um die Schraubenlöcher an. Damit wird der schwarze Anschluss des Messgerätes verbunden.
* Die beschriebenen Messungen werden von oben durchgeführt, mit der roten Messleitung am Mutltimeter, angeschlossen für Spannungsmessungen

## Lage der Messpunkte auf der Platine
![Lage der Messpunkte auf der mini Platine](http://madsciencelab.de/wp-content/uploads/2016/02/WLANThermo_messungen_mini.jpg)

# Inbetriebnahme
Ich weiß das es teilweise etwas müßig ist alles nochmal zu kontrollieren. Aber das ist in jedem Fall besser als später mit einem defekten Raspberry oder IC dazustehen. Diese Anleitung richtet sich vor allem an Anfänger mit wenig Erfahrung oder auch diejenigen, welche bei uns im Forum Hilfe suchen. Die Listen sind zum abhaken gedacht, dann kann man sichergehen alles kontrolliert zu haben

## Optische Kontrolle der Lötstellen
* Jede einzelne Lötstelle auf der Platinenunterseite kontrollieren, am besten unter einer Lupe, mindestens aber bei gutem Licht.
* Zweifelhafte Verbindungen nachlöten
* Lötbrücken entfernen

## Kontrolle der gepolten Bauelemente
1. IC-Sockel "MAX604CPA": Kerbe nach oben
1. IC-Sockel "MCP3208-CI/P": Kerbe nach links
1. IC-Sockel "TLC72ACP": Kerbe nach oben
1. Diode D1: Ring nach oben
1. Diode D2: Ring nach oben
1. Kondensator C16: - Markierung nach rechts
1. Kondensator C14: - Markierung nach links
1. Kondensator C1: - Markierung nach unten
1. Kondensator C13: - Markierung nach links
1. Tantalkondensator C12: + Markierung nach links
1. Tantalkondensator C11: + Markierung nach unten
1. Transistor BC337-25: Fläche nach links
1. Transistor BD131-16: Kühlfläche nach unten
1. Summer: abgeschrägte Ecke nach oben links

## Versorgungsspannung
1. 5V an "+5V In" anschließen
1. Messen an Punkt A - Erwartetes Ergebniss: 4,8 - 5,5V
1. 5V wieder trennen

## Referenzspannung Analogteil
1. IC "MAX604CPA" bestücken, Kerbe muss nach oben zeigen
1. 5V an "+5V In" anschließen
1. Messen an Punkt A - Erwartetes Ergebniss: 4,8 - 5,5V
1. Messen an Punkt B - Erwartetes Ergebniss: 3,15 - 3,45V
1. Messen an Punkt C1 - Erwartetes Ergebniss: 3,15 - 3,45V
1. Messen an Punkt C2 - Erwartetes Ergebniss: 3,15 - 3,45V
1. Messen an Punkt C3 - Erwartetes Ergebniss: 3,15 - 3,45V
1. Messen an Punkt C4 - Erwartetes Ergebniss: 3,15 - 3,45V
1. Messen an Punkt C5 - Erwartetes Ergebniss: 3,15 - 3,45V
1. Messen an Punkt C6 - Erwartetes Ergebniss: 3,15 - 3,45V
1. Messen an Punkt C7 - Erwartetes Ergebniss: 3,15 - 3,45V
1. Messen an Punkt C8 - Erwartetes Ergebniss: 3,15 - 3,45V
1. 5V wieder trennen

## Ausgangsspannung Step-Up
1. IC LM2577-ADJ bestücken
1. Lötstellen kontrollieren
1. Abstand der Beinchen auf der Oberseite kontrollieren
1. 5V an "+5V In" anschließen
1. Messen an Punkt A - Erwartetes Ergebniss: 4,8 - 5,5V
1. Messen an Punkt D - Erwartetes Ergebniss: 11,5V - 12,5V
1. 5V wieder trennen
1. IC TLC272ACP bestücken
1. 5V an "+5V In" anschließen
1. Messen an Punkt A - Erwartetes Ergebniss: 4,8 - 5,5V
1. Messen an Punkt D - Erwartetes Ergebniss: 11,5V - 12,5V
1. Messen an Punkt E - Erwartetes Ergebniss: 0V
1. 5V wieder trennen

## Restliche Bauelemente bestücken
1. MCP3208-CI/P bestücken
1. Raspberry Pi Zero mit beschriebener microSD aufstecken
1. Monitor an HDMI-Port anschließen
1. Tastatur an USB-Port anschließen
1. 5V an "+5V In" anschließen
1. Erwartetes Ergebniss: Bootvorgang ist auf dem Monitor zu sehen

Weiter geht es danach mit der Softwareinstallation nach Anleitung