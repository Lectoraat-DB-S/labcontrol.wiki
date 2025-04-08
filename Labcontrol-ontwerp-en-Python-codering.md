# Intro
Deze pagina bevat aantekeningen over het ontwerp/structurering van code binnen Labcontrol

# Klassendiagram BaseOscilloscope
In onderstaande figuur staat het klassendiagram voor een oscilloscope:
![afbeelding](https://github.com/user-attachments/assets/a9d204be-c18f-4e34-9c5a-dda943024bf5)

[Hier](https://github.com/Lectoraat-DB-S/labcontrol/blob/development/design/Labcontrol_classdiagram.drawio) kun je het brondocument vinden. Het ontwerp gemaakt op basis van de volgende twee uitgangspunten: 1. het volgt dezelfde indeling als de buitenkant van een gemiddelde oscilloscoop, met andere woorden: wat een gebruiker ziet, vind hij/zij in de API. 2. De indeling reflecteert de wijze van gebruik van de scoop: dus manipulatie van de timebase gaat via de horizontal sectie. 
## Factory-like implementatie in Python

V.w.b. de implementatie in Python had ik nog steeds de voorkeur om iets van factory-achtig patroon te kunnen gebruiken. Eerste pogingen waren mislukt, maar via een pagina dat de classmethod in Python uitlegt (zie [link](https://pynative.com/python-class-method/)) en een ander artikel dat uitlegt wanneer je `__new__` zou moeten gebruiken i.p.v. `__init__` (zie [link](https://mathspp.com/blog/customising-object-creation-with-__new__)), kwam ik op een stackoverflow pagina waar werd verwezen naar [pep487](https://peps.python.org/pep-0487/). Sinds Python 3.6 kunnen subclasses zich automatisch laten registreren bij de ouderklasse. Op basis heb ik testcode kunnen schrijven waarbij a) BaseScope de zgn `__init_subclass__` implementeert, waarbij subclasses in een lijst worden opgenomen. Subclasses moeten dan wel in het "import pad" staan, anders wordt een gedefinieerde subclasse niet geregistreerd. b) dat de `__new__ `functie van BaseScope een lijst met geabonneerde objecten afloopt, waarbij d) de subclass via de getDevice methode (een overridden classpath methode van BaseScope) controleert of er op basis van de VISA url of IDN een match is. Zo ja, dan retourneert deze een object van de subclass en dus niet van de BaseScope klasse. 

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

## Iets over Python property() of @property decoration
Op [python docs datamodel](https://docs.python.org/3/reference/datamodel.html#invoking-descriptors) staat onder de paragraaf over het aanroepen van o.a. properties het volgende 
![afbeelding](https://github.com/user-attachments/assets/465aec3e-04b8-47c1-900d-300a100ffaa4)

Dit past, helaas, bij de ervaringen met properties: als de baseclass al een property geïmplementeerd heeft door er iets van een waarde te retourneren, lukte het bijv. niet meer om via een subclass implementatie i.p.v. de waarde nu een object te retourneren.  

Update 17 maart 2025: de pesterij met Python is dat a) er behoorlijke nog aan de taal geknutseld wordt b) dat er van alles en nog wat geschreven wordt en c) ik weet er gewoon te weinig van. Maar dan lees je op https://realpython.com/python-property/#overriding-properties-in-subclasses :
![afbeelding](https://github.com/user-attachments/assets/71e2466b-7a42-4c91-bc9d-db55e9ae8ff8)

Dus zeggen deze gasten dat het wel kan.... AAAAhhhh..... Het realpython artikel is van december 2024 en uitgaande dat deze gasten weten wat ze doen (namelijk hun stuff gestest) zal het wel betekenen dat ik iets ergens anders verprutst heb, of dat schrijver van dit artikel (per ongeluk) een (oudere) versie van Python draait die niet gelijk is aan de versie waarover de Python organisatie boven overschrijft, of ik heb een oude versie van de officiële documentatie onder de neus gehad.
Hoe dan ook: 15 maart heb ik alle properties uit de code gegooid. Het werkt nu als een zonnetje.

## Auto registratie van klassen
Een kleine zoektocht op Internet over hoe je klassen automatisch kan registreren op het moment van definitie van die klasse of aanroepen ervan, leverde heel snel een interessante info. Zo wordt [hier](https://stackoverflow.com/questions/5189232/how-to-auto-register-a-class-when-its-defined) een aantal opties beschreven. De meest interessantste optie is een verbeterde manier om subclasses te registreren die sinds Python 3.6 geboden wordt, zie uitleg [hier](https://peps.python.org/pep-0487/#subclass-registration)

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

