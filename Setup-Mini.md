# Introduction
This manual serves as addon to the setup-information found on http://www.grillsportverein.de/forum/threads/wlan-thermometer-mini.250253/ and deals mainly with mounting and soldering the parts on the PCB
Picture of a fully equipped PCB as an example:
![WLANThermo mini w/parts](http://www.grillsportverein.de/forum/attachments/foto-23-01-16-13-04-45-jpg.1161456/)
Directions are given with Up and down like described on the Monitorscreen. That meand if PCB is lying in front of you up=back and down=front.

# Mounting the parts

My recommandation is to start mounting and soldering  the most flat parts.
So we start with the lying resitors:

* R5 - 47kOhm (blue-violet-black-red-brown)
* R6 - 47kOhm (blue-violet-black-red-brown)
* R7 - 47kOhm (blue-violet-black-red-brown)
* R8 - 47kOhm (blue-violet-black-red-brown)
* R9 - 47kOhm (blau-lila-schwarz-rot-braun)
* R10 - 47kOhm (blue-violet-black-red-brown)
* R11 - 47kOhm (blue-violet-black-red-brown)
* R12 - 47kOhm (blue-violet-black-red-brown)
* R13 - 3,3kOhm (orange-orange-black-brown-brown)

Ceramic capacitors
* C17 - 100nF (104)
* C2 - 100nF (104)
* C15 - 100nF (104)

Resistorarrays
* R17 - 4 x 1kOhm
* R18 - 4 x 1kOhm

Diodes
* D1 (The Ring upwards as indicated on the PCB-print!) - 1N5822
* D2 (The Ring upwards as indicated on the PCB-print!) - 1N5822

IC-sockets, don't mount ICs yet
* MAX604CPA - DIL8
* MCP3208-CI/P - DIL16
* TLC272ACP - DIL8

Die Elkos (Polarität beachten, + ist auf der Platine gekennzeichnet, auf dem Elko meist -)
* C14 - 10µF
* C16 - 10µF
* C1 - 4,7µF

Die Tantal Elkos (Polarität beachten, + ist auf der Platine gekennzeichnet, auf dem Kondensator meist ein kleines +)
* C11 - 0,1µF
* C12 - 0,33µF

Der Summer (muss von oben verlötet werden)
* Summer

Die Transistoren
* BC337-25 (flache Seite nach links)
* BD131-16 (Kühlfläche nach unten)

Die Folienkondensatoren
* C3 - 100nF
* C4 - 100nF
* C5 - 100nF
* C6 - 100nF
* C7 - 100nF
* C8 - 100nF
* C9 - 100nF
* C10 - 100nF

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
* R4 - 22kOhm (rot-rot-schwarz-rot-braun)
* R2 - 10kOhm (braun-schwarz-schwarz-rot-braun)
* R1 - 100kOhm (braun-schwarz-schwarz-orange-braun)
* R3 - 33kOhm (orange-orange-schwarz-rot-braun)
* R14 - 2,2kOhm (rot-rot-schwarz-braun-braun)
* R16 - 17,4kOhm (braun-lila-gelb-rot-braun)
* R15 - 2kOhm (rot-rot-schwarz-braun-braun)

Die Spule
* L1  - 100µH

Der Elko (Polarität beachten, + ist auf der Platine gekennzeichnet, auf dem Elko meist -)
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