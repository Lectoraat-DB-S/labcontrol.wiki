Welkom op de wiki van labcontrol!
Deze pagina heeft tot doel het startpunt te zijn van alle documentatie op deze wiki.

# Wat is Labcontrol?
Labcontrol is:
1. Python: het is een verzameling van handige klassen.
2. Remote: alle lab apparatuur in een (elektronica) lab kan op afstand bestuurd worden met behulp van je computer en
3. Control: Niet de besturing van een afzonderlijk meetapparaat op de werkbank, maar juist de wens om alle beschikbare apparatuur samen te laten werken, is de reden voor de ontwikkeling van Labcontrol. Met die gecontroleerde samenwerking van jouw computer kun 'recepten' maken zodat je automatisch een volledige karakterisatie van DUT (Device Under Test) kan uitvoeren. Denk dus aan amplitude of fase responsie of andere vormen van overdrachtsfuncties.

In onderstaande tekening zie je schematische weergave van een elektronische werkbank in het E-lab op Hogeschool Windesheim te Zwolle, bestaande uit:
* Een ruim aantal net aansluitingen,
* Een functiegenerator,
* Een labvoeding,
* Een oscilloscoop en een
* Digitale multimeter.

![afbeelding](https://github.com/user-attachments/assets/14b6918b-01e9-44c5-b921-7e2a2d21313c)

# Waarom Labcontrol?

Labcontrol's primaire doel is gecoördineerde samenwerking van labapparatuur vanaf de computer. De oorzaak van die wens komt uit de dagelijkse praktijk van het onderwijs. Een constatering, die ik na ruim 20 jaar hoger onderwijs kan maken, is dat practica, vaker mislukken, vooral als het wat lastiger wordt. Daarmee wordt bedoeld, practica die de student de praktische toepasbaarheid en of fysische geldigheid van abstracte wiskundige bewerkingen (althans voor de meeste studenten). Met 'mislukken' wordt bedoeld dat de student, na uitvoering van het practicum, de koppeling theorie-praktijk niet kan zien, omdat de grafiek op basis van gedane metingen foutief is, waardoor de student met onbegrip, verwarring en/of frustratie het lab verlaat. Een zeer ongewenst, totaal tegengesteld resultaat van het betreffende practicum. Mogelijke redenen voor deze trend:
1. Dat de gemiddelde student, bij aanvang van de studie, minder nauwgezet geschreven tekst kan of wil lezen.
2. Die observatie geldt ook voor algemeen algebraïsche rekenvaardigheden en al helemaal typische wiskundig B vaardigheden zoals het vlot kunnen omgaan met symbolisch manipuleren, integreren en differentiëren.
3. De hele samenleving, dus ook de student, heeft minder tijd, minder geduld. Een hele duidelijk gedragstrend die keihard haaks staat op de vereiste grondhouding die hoort bij de bèta gebaseerde engineeringsdisciplines, dus ook voor Elektrotechniek. 
Bovenstaande puntenlijst is het resultaat van interpretatie, dus persoonlijk, onvolledig en mogelijk (meer of minder) incorrect.  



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
