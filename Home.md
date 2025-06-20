Welkom op de wiki van labcontrol!
Deze pagina heeft tot doel het startpunt te zijn van alle documentatie op deze wiki. Het hoofddoel van de wiki is uit te leggen dat Labcontrol een tool is waarmee het doel "Guided labassignment" gehaald kan worden.

# Wat is Labcontrol?
Labcontrol is Computer Guided Labassignment:
1. Python: het is een verzameling van handige klassen.
2. Remote: alle lab apparatuur in een (elektronica) lab kan op afstand bestuurd worden met behulp van je computer en
3. Control: het maken van 'recepten' waardoor je middels een strak gecoördineerde samenwerking van labapparatuur vol automatische een complete karakterisatie kan trekken van de DUT (Device Under Test).

In onderstaande tekening zie je schematische weergave van een elektronische werkbank in het E-lab op Hogeschool Windesheim te Zwolle, bestaande uit:
* Een ruim aantal net aansluitingen,
* Een functiegenerator,
* Een labvoeding,
* Een oscilloscoop en een
* Digitale multimeter.

![afbeelding](https://github.com/user-attachments/assets/14b6918b-01e9-44c5-b921-7e2a2d21313c)

# Waarom Labcontrol?

De reden voor de ontwikkeling van Labcontrol komt uit de dagelijkse onderwijspraktijk: het steeds vaker mislukken van practica. De student kan de koppeling theorie-praktijk niet leggen. Waarom? Omdat de grafiek, die de student had moeten helpen de link te leggen, fout is. Gevolg: de student verlaat het lab in totale verwarring en frustratie. Uitvoering van het practicum heeft de situatie verergerd. Die concluderende grafiek is steeds vaker foutief, omdat de student in de weg er naar toe ook steeds meer missertjes en andere slordigheden begaat. Waarom, is de vraag, maar een aantal suggesties hiervoor zijn:
1. De gemiddelde student heeft meer en meer moeite met het kritisch en nauwgezet lezen van teksten. Dus ook met het lezen van practica instructies.
2. Dee trend lijkt ook te gelden voor algemeen algebraïsche rekenvaardigheden en het vlot symbolisch kunnen manipuleren.
3. De hele samenleving, dus ook de student, heeft meer haast, dus minder tijd, aandacht en geduld. Een trend die keihard haaks staat op een belangrijke houding die noodzakelijk is voor de uitoefening van bèta gebaseerde engineeringsdisciplines, dus ook voor Elektrotechniek. 
Bovenstaande puntenlijst is het resultaat van interpretatie, dus persoonlijk, onvolledig en mogelijk (meer of minder) incorrect.  

 vooral als het wat lastiger wordt. Daarmee wordt bedoeld, practica die de student de praktische toepasbaarheid en of fysische geldigheid van abstracte wiskundige bewerkingen (althans voor de meeste studenten).

, hoe feilbaar die mogelijk ook is

Zonder negatief te willen zijn over de 'jongere van deze tijd',  

 

## Why Labcontrol
Labcontrol is a system in development for circumventing some of today’s ‘educational trends ’ such as insufficient reading skills and having difficulties to memorize some important rules of thumbs. These problems prevent students from doing their labs the right way, yielding to incorrect measurements and there confusing results, preventing them to learn effectively. Labcontrol: a combination of “electronic laboratory” and “digital control”. It aims to  control test and measurement device to be found at a lab bench  of an educational institute and trying help the student during its lab, by forcing correct order of each step of the measurement, by assessing the results of each step and to check the final results and conclusions drawn by the student.
VISA is the standard for configuring, programming, and troubleshooting instrumentation systems. It's owned and maintained by National Instrument. 

## Background
The desire to control equipment remotely goes back to the very early days of computing. Hewlett Packard (HP), not only creator of early computing systems, also designed and produced very nice measurement equipment those days, which HP wanted to interconnect by a standard bus system. By the late 1960s, HP had gained and enormous experience in connecting equipment via bus systems. This resulted in het design of the so called ‘Hewlett-Packard Interface Bus or HP-IB’ during the early 1970s, which led to the IEEE48.1 standard in 1975, for defining he hardware and the IEEE48.2 in 1987, for the protocol and messages specification. In 1990 the successor of IEEE48.2 was founded: the Standard Commands for Programmable Instruments (SCPI), which defined not only classes of controllable instruments but also gave a standard syntax and commands for all programmable test and measurement devices. Although originally created for the IEEE-488.1 (GPIB) bus, SCPI nowadays works seamlessly with all kinds of communication protocols such as RS-232, RS-422, Ethernet and USB. [[1]](#1).


Oscilloscoopkunde: zie https://www.tek.com/en/documents/primer/oscilloscope-systems-and-controls

## References
<a id="1">[1]</a> 
https://www.hp9845.net/9845/tutorials/hpib/
