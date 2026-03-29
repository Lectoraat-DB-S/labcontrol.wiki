# Introductie 
Deze pagina is bedoeld voor diegene die vooraf willen weten wat ze met het uitvoeren Labcontol-installer "in huis halen". Een terechte vraag met als het korte antwoord:
1. De NI-VISA windows driver software.
2. Een Python runtime

In onderstaande paragrafen wordt nader uitgelegd waarom deze pakketten zijn gekozen.

## De kern van labcontrol: VISA

Elk serieus meetapparaat heeft, naast de functionele aansluitbussen op de voorkant, extra diagnostische aansluitingen op de achterkant. Op de achterkant vind je o.a. aansluitingen voor synchronisatie (in- of output BNC connectoren) en remote control. In onderstaand figuur zie je een meetapparaat van een iets beter merk met een flink aantal aansluitingen op de achterkant. 

![afbeelding](https://github.com/user-attachments/assets/73e22645-5a29-4b40-8f48-57dd14e3ada8)

Alleen de remote control bussen op de achterkant zijn van belang voor labcontrol, bovenstaand plaatje. Om met verschillende bussen te kunnen communiceren, moet er op een Windows computer de NI-VISA driver geïnstalleerd worden. National Instruments (NI) is het bedrijf dat de zogenaamde Virtual Instrument System Architecture (VISA) beheert. De taak van VISA is te zorgen voor een standaard control interface, voor alle gangbare meetbussen.
Dankzij VISA kan je via Python scripts met Labcontrol eenvoudig commando's sturen en data opvragen van meetapparatuur. Onderstaand figuur geeft het concept van Labcontrol grafisch weer.

![conceptLabcontrol-werkbankDUThandmatig drawio](https://github.com/user-attachments/assets/89105562-2bf7-4a24-b9f1-03f76f0b3ddb)

In bovenstaand plaatje zie je weer de DUT op de werkbank staan, klaar om getest te worden. In plaats van een handmatige meting, wordt nu labcontrol gebruikt. Daarvoor is de werkbank uitgebreid met:
1. Een USB hub
2. Een USB kabel die de meetbus van het meetapparaat met de hub verbindt.
Er is voor USB gekozen, omdat er op Windesheim minder restricties gelden voor USB dan voor netwerk communicatie.

Vervolgens wordt de USB hub op een (Windows) computer aangesloten, waarop een labcontrol omgeving, bestaande uit Python en VISA, al geïnstalleerd is.

# labcontrol bestaat al
Het credo: alles wat ik bedenk, zal vast al bestaan. Dat klopt zeker voor labcontrol en die opvatting had ik voordat ik begon met het schrijven van labcontrol. Hieronder is een lijstje met links naar videos, sites, blogs of repos die ik interessant vond. 

1. https://instrumental-lib.readthedocs.io/en/stable/
2. https://core-electronics.com.au/guides/automating-test-equipment-with-python/
3. https://github.com/psychogenic/psytestbench
4. Een Youtube video van Element14 over python en VISA: https://www.youtube.com/watch?v=1HQxnz3P9P4
5. https://github.com/lxi-tools/lxi-tools

Windows driver en hardware ontwikkeling: https://learn.microsoft.com/en-us/windows-hardware/drivers/

opensource ethernet tool: https://github.com/lxi-tools/lxi-tools/blob/master/README.md
