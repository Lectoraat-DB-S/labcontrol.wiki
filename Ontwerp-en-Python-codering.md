# Intro
Deze pagina bevat aantekeningen over het ontwerp/structurering van code binnen Labcontrol

# BaseOscilloscope
[Hier](https://github.com/Lectoraat-DB-S/labcontrol/blob/development/design/Labcontrol_classdiagram.drawio.pdf) staat het klassendiagram dat de opbouw van een standaard oscilloscoop weergeeft.
De basis methodes per klasse moeten nog worden uitgewerkt, net als de combinatie van die methodes z.d.d. er een meting met een willekeurige oscilloscoop kan worden uitgevoerd.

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

[introspectie]([https://www.geeksforgeeks.org/code-introspection-in-python/](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.geeksforgeeks.org%2Fcode-introspection-in-python%2F&data=05%7C02%7Ce.snijder%40windesheim.nl%7C3f4b01b44db9491c542008dd63ad3838%7Ce36377b770c44493a338095918d327e9%7C0%7C0%7C638776317811996794%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=nMhdW%2FhrewHDOj4qCE%2FT32Qs1slekcXHwsphP1F8kGk%3D&reserved=0)) 

[Casts en objecten]([https://stackoverflow.com/questions/9112300/how-to-cast-object-in-python](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fstackoverflow.com%2Fquestions%2F9112300%2Fhow-to-cast-object-in-python&data=05%7C02%7Ce.snijder%40windesheim.nl%7Cb52654dfce524b16dcd108dd63ad06d2%7Ce36377b770c44493a338095918d327e9%7C0%7C0%7C638776316977003570%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=DlLOJOn%2FzRuUrK%2F4heLFvuh3bq7kSm%2Fa3FKEX4HecoE%3D&reserved=0))

[Uitgebreid verhaal of decoration in Python]([https://stackoverflow.com/questions/739654/how-do-i-make-function-decorators-and-chain-them-together](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fstackoverflow.com%2Fquestions%2F739654%2Fhow-do-i-make-function-decorators-and-chain-them-together&data=05%7C02%7Ce.snijder%40windesheim.nl%7Ce0078ac6cea9436e58ff08dd63acf9e8%7Ce36377b770c44493a338095918d327e9%7C0%7C0%7C638776316791198744%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=D%2FjHnaYUQB9ZXoGZzr%2Bzy3xTn47OvDVjVqITcPJLaLY%3D&reserved=0))


Artikel over new: zie [hier](https://mathspp.com/blog/customising-object-creation-with-__new__)
 
Artikel over gebruik class_method als een soort factory, zodat er een object van het juiste type wordt geretourneerd. Die truuk wordt hier uitgelegd; https://pynative.com/python-class-method/
Artikel over het verschil tussen new en init, legt ook uit welke functie eerst wordt aangeroepen.: https://builtin.com/data-science/new-python
Artikel over metaclasses: https://www.geeksforgeeks.org/python-metaclass-__new__-method/
Artikel over opties van classes en functies over meerdere bestanden: https://python-forum.io/thread-41515.html

