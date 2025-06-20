Welkom op de wiki van labcontrol!
Deze pagina heeft tot doel het startpunt te zijn van alle documentatie op deze wiki. Het hoofddoel van de wiki is uit te leggen dat Labcontrol een tool is waarmee het doel "Guided labassignment" gehaald kan worden.

# Wat is Labcontrol?
Labcontrol is Computer Guided Labassignment:
1. Python: het is een verzameling van handige klassen.
2. Remote: alle lab apparatuur in een (elektronica) lab kan op afstand bestuurd worden met behulp van je computer en
3. Control: het maken van 'recepten' waardoor je middels een strak gecoördineerde samenwerking van labapparatuur vol automatische een complete karakterisatie kan trekken van de DUT (Device Under Test).

In onderstaande tekening is een schematische weergave van een werkbank in het Elektronica laboratorium op Hogeschool Windesheim te Zwolle:
* Een functiegenerator,
* Een labvoeding,
* Een oscilloscoop en een
* Digitale multimeter.

![afbeelding](https://github.com/user-attachments/assets/14b6918b-01e9-44c5-b921-7e2a2d21313c)

# Waarom Labcontrol?

De reden voor de ontwikkeling van Labcontrol komt uit de dagelijkse onderwijspraktijk: het steeds vaker mislukken van practica. De student kan de koppeling theorie-praktijk niet leggen. Waarom? Omdat de grafiek, die de student had moeten helpen de link te leggen, fout is. De student verlaat daardoor steeds vaker het lab in totale verwarring en frustratie. Fouten ontstaan, steeds meer en steeds makkelijker, tijdens de weg ernaartoe. Waarom is de hamvraag, maar om aantal 'educated guesses' te noemen:
1. Studenten hebben meer en meer moeite met het kritisch en nauwgezet lezen van teksten en vooral met het lezen van instructies.
2. Dit geldt ook voor algebraïsche rekenvaardigheden en symbolische manipulatie.
3. 'Aandacht' en 'geduld'. Daar is gewoon minder van, veel minder. Een vervelende trend, want aandacht en geduld zijn onmisbaar in  de uitoefening van bèta gebaseerde engineeringsdisciplines. 

Hoe dan ook: in plaats van dat een practicum behulpzaam is in de bouw van het kennishuis van de student, lijkt het meer afbreuk te doen. 

# Technische achtergrond

Besturen van apparatuur op afstand is oud. Hewlett Packard (HP), niet alleen de maker van vroege computersystemen, ontwierp en produceerde destijds ook zeer hoogwaardige meetapparatuur, die HP via een standaard bussysteem met elkaar wilde verbinden. Tegen het einde van de jaren zestig had HP enorme ervaring opgedaan met het verbinden van apparatuur via bussystemen. Dit resulteerde begin jaren zeventig in het ontwerp van de zogenaamde 'Hewlett-Packard Interface Bus of HP-IB', wat in 1975 leidde tot de IEEE48.1-standaard voor het definiëren van de hardware en in 1987 tot de IEEE48.2-standaard voor het protocol en de berichtspecificaties. In 1990 werd de opvolger van IEEE48.2 opgericht: de Standard Commands for Programmable Instruments (SCPI), die niet alleen klassen van bestuurbare instrumenten definieerden, maar ook een standaardsyntaxis en commando's voor alle programmeerbare test- en meetapparatuur vastlegden. Hoewel SCPI oorspronkelijk ontwikkeld werd voor de IEEE-488.1 (GPIB)-bus, werkt het tegenwoordig naadloos met allerlei communicatieprotocollen, zoals RS-232, RS-422, Ethernet en USB.


The desire to control equipment remotely goes back to the very early days of computing. Hewlett Packard (HP), not only creator of early computing systems, also designed and produced very nice measurement equipment those days, which HP wanted to interconnect by a standard bus system. By the late 1960s, HP had gained and enormous experience in connecting equipment via bus systems. This resulted in het design of the so called ‘Hewlett-Packard Interface Bus or HP-IB’ during the early 1970s, which led to the IEEE48.1 standard in 1975, for defining he hardware and the IEEE48.2 in 1987, for the protocol and messages specification. In 1990 the successor of IEEE48.2 was founded: the Standard Commands for Programmable Instruments (SCPI), which defined not only classes of controllable instruments but also gave a standard syntax and commands for all programmable test and measurement devices. Although originally created for the IEEE-488.1 (GPIB) bus, SCPI nowadays works seamlessly with all kinds of communication protocols such as RS-232, RS-422, Ethernet and USB. [[1]](#1).


Oscilloscoopkunde: zie https://www.tek.com/en/documents/primer/oscilloscope-systems-and-controls

## References
<a id="1">[1]</a> 
https://www.hp9845.net/9845/tutorials/hpib/
