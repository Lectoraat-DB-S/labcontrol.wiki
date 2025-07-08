# Intro
Deze pagina bevat aantekeningen over het ontwerp/structurering van code binnen Labcontrol en over het besturen van apparatuur met Python.
Een belangrijke keuze in het ontwikkelproces is die voor communicatie via een USB i.p.v. via een netwerk verbinding, omdat TCP/IP communicatie binnen Windesheim snel lastig wordt. USB was toendertijd de 'easy way out'.

# VISA
Virtual instrument software architecture (VISA) is tijdens de ontwikkeling van labcontrol het fundamentele uitgangspunt. VISA is dé 'application programming interface' (API) van veel Test & Measurement (T&M) apparatuur producerende bedrijven. De VISA standaard specificeert communicatie tussen computer en apparaat, niet alleen over de specifieke T&M bussen als GPIB en VXI, maar beschrijft ook protocollen over PC intefaces zoals TCP/IP (via VXI-11 specificatie) en USB (middels USBTMC). VISA wordt tegenwoordig beheerd door [IVI Foundation](http://www.ivifoundation.org/).
Op IVI Foundation site is veel documentatie te vinden, waaruit blijkt dat de grote T&M bedrijven veelal een eigen VISA driver ter beschikking hebben. Dit zou een goede alternatief kunnen zijn voor de installatie van de standaard NI-VISA drivers software, waarmee je direct ook een enorme berg aan 'bloatware' op jouw computer installeert. Helaas zijn die drivers vaak (alleen) beschikbaar op de NI site die niet echt uitblinkt in gebruiksvriendelijkheid, zeker niet in de sectie 'third party drivers'.

# NI-VISA over USB: langzaam
Labcontrol ging uit van NI-VISA als de standaard driver 'for-all', omdat geraadpleegde websites dat adviseerden. Nu de implementatie van labcontrol wat verder gevorderd is blijkt dat NI-VISA "out-of-the-box" enorm traag is. Met "out-of-the-box" wordt bedoeld:
* Een "kaal en vers geïnstalleerde" Windows 11 laptop, waarbij de laptop qua geheugen en processorkracht zeker niet de bottleneck kan zijn.
* Op deze laptop een verse NI-VISA driver en Python (3.13.3) is geïnstalleerd.
* En vervolgens het uitvoeren van een AC sweep procedure in Python, waarbij na instellen van een frequentie op een functiegenerator, een oscilloscoop een aantal maal bevraagd werd voor specifieke meetwaarden. Juist dat laatste kostte per meting een redelijk aantal seconden. Irritant, omdat de uitvoering hiervan in een loop wel heel erg lang begint te worden en daarmee de bruikbaarheid van labcontrol min of meer onderuit haalt.

## Aanpassingen NI-VISA
Bijvoorbaat zijn er wel een aantal opties om te proberen dingen aan te passen om hierboven beschreven situatie te verbeteren:
1. Het updaten van de usbdriver in Windows. Hier heb ik wat ervaring mee opgedaan tijdens het schrijven van de code voor OWON functiegenerator. Dit OWON apparaat lijkt de IVI standaard niet te volgen, omdat in apparaat beheer de OWON verschijnt als een USBTMC apparaat. Daarom wil de OWON SCPI via USB praten en dat blijk via de usb1.0 driver van Windows 11 niet te werken. Na onderzoek bleek usb1.0 de oudste variant te zijn met de minste mogelijkheden. Usb1.1 is moderner en ken een aantal implementaties waaronder WinUSB. Of Winusb ook zorgt voor een sneller VISA over USB verbinding is onbekend, althans ik kon dat niet op Internet vinden en ChatGPT gaf daarover ook geen uitsluitsel geven. 

Opties die geprobeerd zijn:
- wel of geen read/write termination of andere termination proberen => geen effect
- een kortere timeout =>dat lijkt iets effect te hebben, maarv vooral dat scripts voortijdig crashen wegens een timeout.

## VISA, serieel en USB
Op het vlak van seriële communicatie met instrumenten kent VISA een aantal mogelijkheden: 
1. ASRL: een seriële RS232 achtige verbinding, al dan niet over een "USB virtual comport"
2. USB INSTR: VISA's manier om de door IVI beheerde TMC standaard over USB aan te geven. Deze standaard wordt ook wel USBTMC genoemd, wat de afkorting is voor USB Test & Measurement Class.
3. USB RAW: deze wordt gebruikt wanneer een instrument geen USBTMC implementeert, maar wel kan communiceren over USB. Zie deze [link](https://documentation.help/NI-VISA/UsingNIVISAtoCommunicatewithYourUSBDevice.html) voor informatie.

## USB Test & Measurement Class
De USBTMC is een protocol bedoeld om een gestandaardiseerde interface te bieden naar meetapparatuur via USB. Eén van de doelen is het bieden over GPIB achtige protocolling over USB. Er blijken Python implementaties te zijn van USBTMC. Interessant, want naast het omzeilen van NI-VISA middels een driver van de fabrikant van het instrument, zou USBTMC een ander alternatief kunnen zijn. Hopelijk (veel) sneller, maar bij voldoende functionaliteit, scheelt het enorm veel bloatware op mijn laptop en die van de student.

### USBTMC en Python
Een korte zoektocht over Internet leverde de volgende (niet uitputtende) selectie van URLs op:

* https://github.com/python-ivi/python-usbtmc. Dit lijkt een serieus en stabiel stukje software te zijn. De 'Python USBTMC Readme' van deze github, zie [link](https://github.com/python-ivi/python-usbtmc?tab=readme-ov-file#python-usbtmc-readme) geeft als eerste een link naar een [wiki info pagina](https://alexforencich.com/wiki/en/python-usbtmc/start) over Python USBTMC. De readme bevat een ook een [paragraaf](https://github.com/python-ivi/python-usbtmc?tab=readme-ov-file#windows-setup) voor installatie op Windows. Voor installatie op Windows zijn twee zaken nodig: 1. [pyusb](http://sourceforge.net/projects/pyusb/) en 2. [libusb-win32](http://www.libusb.org/wiki/libusb-win32). De link naar libusb-win32 werkt niet. Op diverse fora staat genoemd dat deze verplaatst is naar [libusb.info](https://libusb.info/). De libusb site meldt ook dat de oude site (.org) uit de lucht is. Via de hierboven genoemde pyusb link kom je, net als via libusb.info, wel op de juiste sites voor libusb-win32, waaronder de [github site](https://github.com/mcuee/libusb-win32) van libusb-win32. Deze github noemt kort en duidelijk het doel van deze driver: 'libusb-win32 is a port of the libusb-0.1 API for Windows with some additional asynchronous transfer support. The library allows user space applications to access many USB device on Windows.' Overigens lijkt Microsoft zelf ook een driver te hebben in de vorm van WinUSB, zie ook elders op deze pagina.
https://pypi.org/project/python-usbtmc/ en

https://pypi.org/project/universal_usbtmc/

https://sourceforge.net/p/pyusb/wiki/Home/

https://sourceforge.net/projects/libusb-win32/ (maar dit is oud of zoiets, moet ik uitzoeken.)

### libusb
1. https://libusb.info/
2. https://sourceforge.net/projects/libusb/
3. github.com/libusb/libusb/wiki


https://github.com/dqtick/TekTronix-TDS2024C-usbtmc-com_cntrl-

https://github.com/MarkHedleyJones/pyLabInstruments

https://www.eevblog.com/forum/testgear/download-speed-from-rigol-ds1054z-or-similar-oscilloscope-to-a-pc/25/

## USB en Windows
De documentatie van en over USBTMC en libusb laat zien dat de software oorspronkelijk voor Linux/Unix gebasseerde systemen is geschreven. Dus werkt het (sneller/beter/makkelijker) op Linux of MacOS, omdat e.e.a. al in het besturingssysteem zit. Voor Windows lijkt dat anders. Hoe precies is de vraag, want er zijn veel projectjes en andere URL's te vinden op Internet. Wat wel bekend is, dat Microsoft een eigen 'WinUSB' driver systeem heeft. zie hiervoor:
1. https://en.wikipedia.org/wiki/WinUSB
2. https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/winusb-installation
3. https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/automatic-installation-of-winusb

Voor het makkelijk installeren van WinUSB op een Windows systeem kan het tooltje 'Zadig' gebruikt worden, zie: https://zadig.akeo.ie
. 

# Klassendiagram BaseOscilloscope
Labcontrol is ontstaan via het betere 'jatwerk'. Daarbij is er alleen gejat wat ook begrepen werd. Op een gegeven moment werd het teveel een 'zooitje', met name de implementatie van de TDS2002B en SDS12012XE oscilloscopen. Daarom is er een begin gemaakt met het structuren van de Python implementatie van de oscilloscoop. Omdat Labcontrol geschikt wordt gedacht voor gebruik buiten het E-lab alleen, is het belangrijk om de structurering zo algemeen mogelijk te houden. Daarom is de structureren op basis van de buitenkant, zoals bijvoorbeeld een TDS2002B:

![afbeelding](https://github.com/user-attachments/assets/4089baab-6937-4623-9cd2-e3bb7fb6da9e)

Een TDS2002B heeft, display buiten beschouwing latend, 4 secties:
1. Vertical
2. Horizontal
3. Trigger
4. De rest ('utility').

Die opdeling is terug te vinden in het ontwerp klassendiagram oscilloscopen binnen Labcontrol:
![afbeelding](https://github.com/user-attachments/assets/a9d204be-c18f-4e34-9c5a-dda943024bf5)

[Hier](https://github.com/Lectoraat-DB-S/labcontrol/blob/development/design/Labcontrol_classdiagram.drawio) kun je het brondocument vinden. Zoals je kunt zien leunt het klassendiagram vooral op twee uitgangspunten: 
1. Het klassendiagram kent (vrijwel) dezelfde indeling als de buitenkant van een gemiddelde oscilloscoop
2. De opbouw van de code reflecteert daardoor de wijze van gebruik. Als voorbeeld: Een gebruiker stel de timebase van een oscilloscoop in via 'horizontal'. Dat moet een gebruiker van Labcontrol dat dan ook in de code doen.



## Factory-like implementatie in Python

V.w.b. de implementatie in Python bestond de voorkeur om iets van factory-achtig patroon te kunnen gebruiken. Eerste pogingen waren mislukt, maar na verloop van tijd en gepruts leer je dat Python iets als `classmethod` kent (zie [link](https://pynative.com/python-class-method/)). Via een  artikel dat uitlegt wanneer je `__new__` zou moeten gebruiken i.p.v. `__init__` (zie [link](https://mathspp.com/blog/customising-object-creation-with-__new__)), kwam ik op een stackoverflow pagina waar werd verwezen naar [pep487](https://peps.python.org/pep-0487/). Hier wordt ingegaan op het zogenaamde "autoregistratie van afgeleide klassen". Deze aanpak is als basis gebruikt voor de verdere factory-implementatie 

### Autoregistratie van sub-klassen
Sinds Python 3.6 kunnen subclasses zich automatisch laten registreren bij de ouderklasse. Op basis van enige testcode is er code geschreven waarbij:
1. BaseScope de zgn `__init_subclass__` implementeert, waarbij subclasses in een lijst worden opgenomen. Subclasses moeten dan wel in het "import pad" staan, anders wordt een gedefinieerde subclasse niet geregistreerd. 
2. De `__new__ `functie van BaseScope een lijst met geabonneerde objecten afloopt, waarbij 
3. De subclass, via een eigen overridden `getDevice` methode, controleert of er een match is, op basis van een VISA url of IDN response. Als er een match is, retourneert `getDevice` het specifieke object van de subclass. 

De werkwijze voor auto registratie van Scope subklassen:
1. Een nieuw toe te voegen besturing voor een oscilloscoop moet geïmplementeerd worden als een subklasse van BaseScope, bijvoorbeeld:

```Python
class TekScope(BaseScope):
```

2. De implementatie van een oscilloscoop moet de methode `getDevice(cls,url)` implementeren, bijvoorbeeld:
```Python
 @classmethod
    def getDevice(cls, urls, host):
        """
            Tries to get (instantiate) this device, based on matched url or idn response
            This method will ONLY be called by the BaseScope class, to instantiate the proper object during
            creation by the __new__ method of BaseScope.     
        """    
        urlPattern = "USB" #fix for now, TODO: make more robust e.g. able to connect to TCP or serial.
        if host == None:
            for url in urls:
                if urlPattern in url:
                    rm = visa.ResourceManager()
                    mydev = rm.open_resource(url)
                    mydev.timeout = 10000  # ms
                    mydev.read_termination = '\n'
                    mydev.write_termination = '\n'
                    desc = mydev.query("*idn?")
                    if desc.find("TEKTRONIX,TDS") > -1: #Tektronix device found via IDN.
                        cls.visaInstr = mydev
                        return cls        
        else:
            try:
                ip_addr = socket.gethostbyname(host)
                addr = 'TCPIP::'+str(ip_addr)+'::INSTR'
                mydev = rm.open_resource('TCPIP::'+str(ip_addr)+'::INSTR')
                cls.visaInstr = mydev
                return cls
            except socket.gaierror:
                
                return None
        
        return None
```
3. Tijdens creatie van BaseScope, wordt `__new__` aangeroepen. Deze loopt de lijst met aangemelde (sub) Scope klassen af:

```Python
rm = visa.ResourceManager()
devUrls = rm.list_resources()
for scope in cls.scopeList:
  dev = scope.getDevice(devUrls)
```
Bovenstaande bestaat op het moment alleen nog in een dummy implementatie. Er is een klasse FakeScopie aangemaakt, waarvan de methode getDevice() niks anders doet dan een nieuw FakeScope object te retourneren. Niet nuttig, maar zoals hieronder te zien is, één die wel lijkt te werken:
![afbeelding](https://github.com/user-attachments/assets/9f4c5a85-adc4-496c-b48a-63519ee896f1)

Te zien is dat variabele scope een referentie bevat naar FakeScopie en niet slechts naar een BaseScope object. Daarom is het te verwachten dat je op deze manier nieuw gemaakt BaseScope subclasse (bijvoorbeeld voor Owon, Hantek, Rigol etc) op eenvoudige wijze in labcontrol 'kan hangen'. Het enige punt is of de registratie van nieuwe subklassen ook soort van automatisch gaat. Misschien kan dat door gebruik te maken het `__init__.py` bestand, dat in elke map van de src boom te vinden is.

## Iets over Descriptors
De hier bovengenoemde PEP487 heeft ook invloed op klasse-attributen en descriptoren. Dat laatste is een interessante, maar lastige feature van Python. Die dingen kan je overal voor gebruiken binnen Python, zo zou met descriptoren "getters/setters" functionaliteit kunnen maken, iets wat met decorators ook zou moeten kun, maar wat mij nog niet gelukt is.  Gelukkig zijn er verschillende tutorials en blogs over Python Descriptors te vinden. Een goede vind je [hier](https://medium.com/@dawranliou/writing-descriptors-in-python-3-6-b26affd15a0a)



## Iets over Python property() of @property decoration
Op [python docs datamodel](https://docs.python.org/3/reference/datamodel.html#invoking-descriptors) staat onder de paragraaf over het aanroepen van o.a. properties het volgende 
![afbeelding](https://github.com/user-attachments/assets/465aec3e-04b8-47c1-900d-300a100ffaa4)

Dit past, helaas, bij de ervaringen met properties: als de baseclass al een property geïmplementeerd heeft door er iets van een waarde te retourneren, lukte het bijv. niet meer om via een subclass implementatie i.p.v. de waarde nu een object te retourneren.  

Update 17 maart 2025: de pesterij met Python is dat a) er behoorlijke nog aan de taal geknutseld wordt b) dat er van alles en nog wat geschreven wordt en c) ik weet er gewoon te weinig van. Maar dan lees je op https://realpython.com/python-property/#overriding-properties-in-subclasses :
![afbeelding](https://github.com/user-attachments/assets/71e2466b-7a42-4c91-bc9d-db55e9ae8ff8)

Dus zeggen deze gasten dat het wel kan.... AAAAhhhh..... Het realpython artikel is van december 2024 en uitgaande dat deze gasten weten wat ze doen (namelijk hun stuff gestest) zal het wel betekenen dat ik iets ergens anders verprutst heb, of dat schrijver van dit artikel (per ongeluk) een (oudere) versie van Python draait die niet gelijk is aan de versie waarover de Python organisatie boven overschrijft, of ik heb een oude versie van de officiële documentatie onder de neus gehad.
Hoe dan ook: 15 maart heb ik alle properties uit de code gegooid. Het werkt nu als een zonnetje.

#Python weetjes 
Hier staan een aantal python zaken die tijdens het coderingsproces waren weggezakt en die toch wel handig bleken bij de hand te hebben.

## Init methode
De init methode initialiseert het object. En je moet dat strikt letterlijk nemen: initten, niet creëren. Als init wordt uitgevoerd, bestaat het object al. Daarom mag de init methode ook niets retourneren, daar zijn ander methoden voor.
Init kan je aanroepen met vaste parameters, maar ook met een variabele argumentenlijst:

```Python
class MyClass:
    def __init__(self, *args, **kwargs):
        self.args = args
        self.kwargs = kwargs

# Example usage
obj = MyClass(1, 2, a=3, b=4)
print(obj.args)    # Output: (1, 2)
print(obj.kwargs)  # Output: {'a': 3, 'b': 4}
```

## Links naar diverse artikelen.

Descriptoren: 
-https://python-course.eu/oop/introduction-to-descriptors.php
-https://elfi-y.medium.com/python-descriptor-a-thorough-guide-60a915f67aa9


[Vragen over het retourneren van objecten d.m.v. methods](https://stackoverflow.com/questions/25158930/how-to-return-objects-from-methods-in-python)

[introspectie](https://www.geeksforgeeks.org/code-introspection-in-python/)
[Casts en objecten](https://stackoverflow.com/questions/9112300/how-to-cast-object-in-python)

[Uitgebreid verhaal of decoration in Python](https://stackoverflow.com/questions/739654/how-do-i-make-function-decorators-and-chain-them-together)

[Python documentatie over compound statements](https://docs.python.org/3/reference/compound_stmts.html#function)

[Over naming en binding](https://docs.python.org/3/reference/executionmodel.html#naming)

Artikel over new: zie [hier](https://mathspp.com/blog/customising-object-creation-with-__new__)
 
Artikel over gebruik class_method als een soort factory, zodat er een object van het juiste type wordt geretourneerd. Die truuk wordt hier uitgelegd; https://pynative.com/python-class-method/
Artikel over het verschil tussen new en init, legt ook uit welke functie eerst wordt aangeroepen.: https://builtin.com/data-science/new-python
Artikel over metaclasses: https://www.geeksforgeeks.org/python-metaclass-__new__-method/
Artikel over opties van classes en functies over meerdere bestanden: https://python-forum.io/thread-41515.html

