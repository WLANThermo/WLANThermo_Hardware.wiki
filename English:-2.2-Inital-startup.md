# Prerequisits
* mounted and soldered PCB as described 
* ICs not set
* Raspberry not connected
* Sensors not connected
* 5V Micro-USB Powersupply ready, not connected
* PCB is lying on a non conducting, clean surface

## Measuring
* A functional Multimeter must be available (ideal digital type)
* Voltage range up for 5V. Usually it's the 20V range then.
* Measuring always agains GND. GND can be found at the rings around screwholes. Connext black cable of multimeter with GND.
* Measuring is done from the top of the PCB with the red cable. Multimeter in Voltage-mode.

## Where are the measuring points on the PCB
![measuringpoints mini PCB](http://madsciencelab.de/wp-content/uploads/2016/02/WLANThermo_messungen_mini.jpg)

# Startup
I know it's boring to check everything again but its better than ending up with a fried Raspberry (might taste nice but...) or a non working PCB. Especially when you are not trained in soldering PCBs. This description is adressing electronics-rookies with litlle or no experience and those seeking help in the forum. If you go thru the checklists and check every item, you can be sure that you have checked everything that's relevant.

## Optical inspections of the soldering
* Check every solderingspot on the lower side of the PCB for good soldering. Use magnifying glass and/or at least ensure good lighting-conditions!
* If in doubt, resolder!
* remove short circuits (solder-beads)
* remove soldering residues with alcohol.

## check of polarity-relevant components
1. IC-socket "MAX604CPA": notch up
1. IC-socket "MCP3208-CI/P": notch left
1. IC-socket "TLC72ACP": notch up
1. Diode D1: ring up
1. Diode D2: ring up
1. capacitor C16: - marking right
1. capacitor C14: - marking left
1. capacitor C1: - marking down
1. capacitor C13: - marking left
1. Tantalcapacitor C12: + marking left
1. Tantalcapacitor C11: + marking down
1. Transistor BC337-25: flat side left
1. Transistor BD131-16: cooling surface down
1. Beeper: cutoff corner up right

## DC Power
1. connect 5V to "+5V In" 
1. Check **point A** - expected result: 4.8 - 5.5V
1. disconnect 5V 

## Referencevoltage Analog
1. put in IC "MAX604CPA" notch up
1. connect 5V to "+5V In"
1. Check **point A** - expected result: 4.8 - 5.5V
1. Check **point B** - expected result: 3.15 - 3.45V
1. Check **point C1** - expected result: 3.15 - 3.45V (more exactly like **point B**)
1. Check **point C2** - expected result: 3.15 - 3.45V (more exactly like **point B**)
1. Check **point C3** - expected result: 3.15 - 3.45V (more exactly like **point B**)
1. Check **point C4** - expected result: 3.15 - 3.45V (more exactly like **point B**)
1. Check **point C5** - expected result: 3.15 - 3.45V (more exactly like **point B**)
1. Check **point C6** - expected result: 3.15 - 3.45V (more exactly like **point B**)
1. Check **point C7** - expected result: 3.15 - 3.45V (more exactly like **point B**)
1. Check **point C8** - expected result: 3.15 - 3.45V (more exactly like **point B**)
1. disconnect 5V 

## Outputvoltage Step-Up
1. solder in IC LM2577-ADJ 
1. check solderpoints
1. check distance of the pins on the upper side of PCB - no short circuits!
1. connect 5V to "+5V In"
1. Check **point A** - expected result: 4.8 - 5.5V
1. Check **point D** - expected result: 11.5V - 12.5V
1. disconnect 5V
1. Mount IC TLC272ACP 
1. connect 5V to "+5V In"
1. Check **point A** - expected result: 4.8 - 5.5V
1. Check **point D** - expected result: 11.5V - 12.5V
1. Check **point E** - expected result: <0.2V 
1. disconnect 5V

## mount remaining parts
1. mount MCP3208-CI/P 
1. mount Raspberry Pi Zero with configured SD-card
1. connect monitor to HDMI-Port 
1. connect keyboard to USB-Port 
1. connect 5V to "+5V In"
1. Expected result: see RasPi booting on screen

Continue with softwareinstallation according to description.