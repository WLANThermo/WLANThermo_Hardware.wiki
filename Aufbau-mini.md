Diese Anleitung soll nur als Ergänzung zur Gesamtanleitung unter http://www.grillsportverein.de/forum/threads/wlan-thermometer-mini.250253/ dienen und dreht sich hauptsächlich um die Bestückung der Platine.
Ein Bild nach vollständiger Bestückung:
![WLANThermo mini bestückt](http://www.grillsportverein.de/forum/attachments/foto-23-01-16-13-04-45-jpg.1161456/)
# Bestückung
Meine Empfehlung ist es zuerst die flachen Teile zu Bestücken und zu verlöten.
Also beginnend mit den liegenden Widerständen:
* R5
* R6
* R7
* R8
* R9
* R10
* R11
* R12
* R13

Die 100nF Keramikkondensatoren
* C17
* C2
* C15

Die Widerstandsarrays
* R17
* R18

Die Dioden
* D1 (Ring nach oben, wie auf dem Bestückungsdruck!)
* D2 (Ring nach oben, wie auf dem Bestückungsdruck!)

Die IC-Sockel für die ICs, ICs noch nicht bestücken
* MAX604CPA
* MCP3208-CI/P
* TLC272ACP

Die Elkos (Polarität beachten, + ist auf der Platine gekennzeichnet, auf dem Elko meist -)
* C14 
* C16
* C1

Die Tantal Elkos (Polarität beachten, + ist auf der Platine gekennzeichnet, auf dem Kondensator meist ein kleines +)
* C11
* C12

Der Summer (muss von oben verlötet werden)
* Summer

Die Transistoren
* BC337-25 (flache Seite nach links)
* BD131-16 (Kühlfläche nach unten)

Die Folienkondensatoren
* C3
* C4
* C5
* C6
* C7
* C8
* C9
* C10

Die Steckverbinder
* Raspberry (20x2polig)
* Lüfter (2polig) Nase nach unten
* +5V In (2polig) Nase nach unten
* Servo (3polig) Nase nach links
* Kanal 1 (2polig) Nase nach oben
* Kanal 2 (2polig) Nase nach oben
* Kanal 3 (2polig) Nase nach oben
* Kanal 4 (2polig) Nase nach oben
* Kanal 5 (2polig) Nase nach oben
* Kanal 6 (2polig) Nase nach oben
* Kanal 7 (2polig) Nase nach oben
* Kanal 8 (2polig) Nase nach oben
* Erweiterung (4polig, vom 20poligen Verbinder abzubrechen)

Die stehenden Widerstände
* R4
* R2
* R1
* R3
* R14
* R16
* R15

Die Spule
* L1

Der Elko
* C13 - 680µF/16V

Das Displaykabel wird passend gekürzt (etwas länger lassen, um den Stecker noch gesteckt zu bekommen). Die Beschriftung passt 1:1 zum Display, RX/TX muss nicht vertauscht werden.
* Displaykabel

Jetzt sollten noch 3 ICs und der Step-Down Wandler IC übrig geblieben sein. Diese noch nicht montieren!

Das Step-Up IC LM2577-ADJ muss folgendermaßen gebogen werden, hierbei die Platine als Schablone nehmen. Die Anschlüsse auf keinen Fall direkt am Gehäuse umbiegen!
![Abbiegen der Anschlussbeine für den LM2577](http://www.grillsportverein.de/forum/attachments/foto-25-01-16-09-58-34-jpg.1161460/)

Je nach Gehäuseeinbau kann jetzt schon mal das Kabel für die 5V Versorgung passend zusammengelötet werden, es sollte aber noch nicht eingebaut werden.
Die restlichen Kabel können bereits für den Einbau passend gekürzt und an die Stecker angelötet werden.
Bitte die Polarität beachten! Bei den Sensoranschlüssen geht normalerweise rot auf die Spitze des Steckers, von dort darf keine Verbindung zur Außenhülle des Sensors bestehen! Dies entspricht an der Buchse folgender Belegung:
![Belegung der Klinkensteckerbuchsen](http://www.grillsportverein.de/forum/attachments/img_4234-jpg.1161478/)